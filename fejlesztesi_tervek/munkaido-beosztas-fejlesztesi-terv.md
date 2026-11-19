# Munkaidő és beosztás – fejlesztési terv (belső változat)

Állapot: **munkaverzió András részére**, 2026-11-30. A döntések (5. fejezet) 2026-11-30-án lezárva; a fejlesztői változat ebből készül.

Források:

- Fejlesztői specifikáció: `Infinity_HR_Beosztas_Fejlesztoi_Spec_v1.docx` (ORC, v1.0, 2026-08-04) – a továbbiakban **Spec**
- Kattintható prototípus: `hr_beosztas_v3.html` – a továbbiakban **Prototípus**
- Élő állapot: `https://demo.infinityhu.eu/partner/work-schedule-planner` (a release-en ugyanez fut) – a továbbiakban **Jelenlegi**
- Infinity Design Rulebook v3 – a továbbiakban **Rulebook**

---

## 1. Összefoglaló

A Spec és a Prototípus jó irányt ad: négy nézet (nap, hét/munkavállaló, hét/óra, hónap részletes/összesítő), fogd-és-vidd, a munkarend visszaírása három hatókörrel, ütközésvizsgálat, fókusz mód, XLSX export.

A terv három ponton tér el attól, ahogy a Spec most le van írva:

1. **A Spec új táblákat tervez olyan adatokra, amelyek a rendszerben már megvannak.** A HR → Beállítások alatt ma is van Munkarendek (1–4 hetes ciklussal, napi naptípussal, műszakkal, munkaközi szünettel, ünnepnap-kezeléssel), Műszakok (pótlék %-kal), Munkaidőkeret, Naptípus (benne a távolléttípusokkal), Helyszín, Divízió, és a munkavállalói adatlapon a Munkarend fül (terv / túlóra / tény, hónapzárás). Ha a fejlesztő a Spec szerint `hr_munkarend`, `hr_munkarend_nap`, `hr_tavollet`, `hr_helyszin` táblákat hoz létre, két párhuzamos munkarend-rendszer lesz. A terv ezért **a meglévő törzseket bővíti**, és csak a beosztás-táblát és a naplót hozza létre / alakítja át.
2. **A Jelenlegi rendszer tud olyat, amit a Spec kihagy:** nap / hét / hónap másolása, éjfélen átnyúló beosztás (a demóban van 08:30–01:30 rekord, és van „Éjszakai műszak 18:00–00:00”). Ezek nélkül az átállás visszalépés lenne, ezért a terv ezeket az 1. fázisba veszi.
3. **A Prototípus és a Spec több helyen ellentmond egymásnak** (write-back logika, ütközési szabályok, státuszkezelés). A fejlesztőnek egyértelműen meg kell mondani, melyik az irányadó – a 4. fejezet tételesen felsorolja.

Becslés: a Spec 12–16 fejlesztői napot ír az 1. fázisra, tesztelés nélkül. A meglévő törzsekbe való bekötéssel, a migrációval, a másolással és az éjszakai műszakkal együtt reálisan **28–30 fejlesztői nap + 4–5 nap tesztelés, összesen 32–35 nap** (részletek a 7. fejezetben).

---

## 2. Kiinduló állapot (Jelenlegi, demo, 2026-11-30)

### 2.1 A Munkaidő és beosztás oldal

| Elem | Jelenlegi működés |
|---|---|
| Technológia | Szerveroldali Yii2 nézet, jQuery + Kartik widgetek, select2. Nincs React a lapon. |
| URL | `/partner/work-schedule-planner/index?scheduleFrom=YYYY-MM` |
| Nézet | Csak havi naptár (hétfőtől vasárnapig, 6 hét). Nincs napi és heti nézet. |
| Navigáció | Hónapválasztó mező. A kézzel beírt érték (pl. `2026-08` + Enter) nem tölti újra a lapot, csak a naptár-felugróból választás. Nincs Előző / Következő / Ma gomb. |
| Beosztás blokk | Szín = divízió. Tartalom: `08:30 - 17:30 - 9h`, divízió neve, helyszín, munkavállaló neve. Hoverre ceruza (Módosítás) és kuka (Törlés). |
| Létrehozás | Napcellánként „+” → „Elem létrehozása” modál, egy oszlopban: Időpont*, Kezdete* (alap 08:30), Vége* (alap 17:30), Szünet (0/10/15/20/30/45/60 perc), Divízió*, Helyszín, Munkavállaló* (egy fő). |
| Szerkesztés | Modál, címe a munkavállaló neve, két oszlopban (eltér a létrehozástól). A munkavállaló nem módosítható, Törlés gomb nincs a modálban. |
| Másolás | Napcella-, hét- és hónapszintű „Másolás” ikon (`/copy?date=…`, `&week=1`, `&month=1`). Modál: „Dátum: 2025-09-29 másolása”, egy felirat nélküli céldátum mező, Mentés / Mégsem. |
| Szűrés, keresés, csoportosítás | Nincs. |
| Fogd-és-vidd, ütközésvizsgálat, export, KPI | Nincs. |
| Munkarend-kapcsolat | Nincs: a beosztás a munkarendtől függetlenül, kézzel rögzül (a Spec 1.1 is ezt írja). |

Megfigyelések, amelyek a tervet befolyásolják:

- **Éjfélen átnyúló rekord már létezik:** 2025-09-02 „08:30 - 01:30 - 17h”. Az új adatmodellnek ezt helyesen kell migrálnia (vég = következő nap 01:30), és a felületnek meg kell tudnia jeleníteni.
- **A Munkavállaló lista nem csak munkavállalókat ad:** szerepel benne pl. „Abdul Abdullah” (Partnerek alatt magánszemélyként van felvéve), „CRM user”, „Aláíró User”, „Munkaidőkeretes Munkarend”. Az új modulban a lista forrása az aktív munkaviszonnyal rendelkező munkavállaló legyen (M0-ban ellenőrizendő, mi a mostani forrás).
- A divízió törzsben teszt jellegű nevek vannak („Divízió”, „próba”, „pü”, „Test”), a demo adat tehát nem alkalmas a 60+ fős teljesítményteszthez – külön tesztadat-generátor kell (M11).

### 2.2 Meglévő törzsek és kapcsolódó funkciók (HR → Beállítások)

| Menüpont | URL | Tartalom (amit láttam) | Viszony a Spechez |
|---|---|---|---|
| Munkarendek | `/partner/work-order/index` | Név, Hét típus (1–4 hét = ciklus), Munkaközi szünet (Igen/Nem), Munkaórák száma; kapcsolók: munkaszüneti napok, kötelező szabadnapok, áthelyezett munkanapok, áthelyezett pihenőnapok, fél napos munkanapok figyelmen kívül hagyása. Naponként (hetente): Naptípus, Műszak, tól, ig, munkaközi szünet (része-e a munkaidőnek, tól, ig, minimum napi munkaidő a szünethez: 06:00). „Minden hét ugyanaz”, „Minden nap ugyanaz” gombok. Sorművelet: Szerkesztés, Másolás, Törlés. | Ez a Spec `hr_munkarend` + `hr_munkarend_nap` táblája, **gazdagabb formában**. A ciklikus munkarend (Spec 2. fázis) részben már megvan. |
| Műszakok | `/partner/shifts/index` | Név, tól, ig, pótlék %. Demo: Nappali 08:00–16:00 0%, Éjszakai 18:00–00:00 50%. | A Spec nem említi. A bérpótlék-számítás erre épül, a beosztásnak hivatkoznia kell rá. |
| Munkaidőkeret | `/partner/work-time-frame/index` | Év × hónap óraszám (pl. 2025: 20, 10, 60, 20). | A Spec nem említi. A heti 48 órás szabály keretben átlagolva értelmezendő (Mt. 99. §). |
| Naptípus | `/partner/day-type/index` | munkanap, pihenőnap, szabadság, betegszabadság, fizetés nélküli szabadság, áthelyezett munkanap, áthelyezett pihenőnap, munkaszüneti nap, kötelező szabadnap, táppénz, felhasznált túlóra, tanulmányi szabadság. | A Spec `hr_tavollet_tipus` táblája ezt duplikálná. |
| Áthelyezett munkanapok | `/partner/transferred-workday/index` | Áthelyezett munka- és pihenőnapok. | A generálásnak figyelembe kell vennie. |
| Bérpótlék | `/partner/wage-supplement/index` | Időablakos, naptípusos pótlékok. | A beosztás nem számol bért, de az éjszakai/hétvégi jelölés innen jöhet. |
| Helyszín | `/partner/partner-location` | Telephelyek (Központ Debrecen, Lokáció 1–3, Újvilág 50–52). | A Spec `hr_helyszin` táblája ezt duplikálná. |
| Divízió | `/partner/division/index` | | A Spec `divizio_id` erre hivatkozik. |
| „Beosztások” | `/partner/employee-position/index` | Valójában munkakör-törzs. | **Névütközés:** az új modulban a „beosztás” a műszakbeosztást jelenti. Javaslat: a menüpont neve legyen „Munkakörök”. |
| Munkavállaló adatlap → Munkarend fül | `/partner/partner/view?id=…` | Időszakszűrő, Export, Jelenléti ív, Szabadságok, Nyitás (hónap zárás/nyitás). Táblázat naponként: terv (nap, naptípus, tól, ig, óra), Túlóra, Tény (nap, tól, ig, óra, megrendelés). Tény rögzítése: `/partner/partner-work-time/add`. | A „tény” a Spec 3. fázisa, de **már létezik**. A hónapzárás a Spec `zarolt` státuszának természetes forrása. |
| Szabadság kezelés | Súgó 10.11 | Kérelem, jóváhagyás. | A Spec szerint a modul csak olvassa a távolléteket – innen kell olvasni. |

Nyitott (M0-ban kideríteni a kódból): hogyan rendelődik a munkavállalóhoz a munkarend (dátumtól? dátumig? verziózva?), és a Munkarend fül „terv” oszlopa a munkarendből számolódik-e menet közben, vagy le van mentve. Erre épül a write-back egész logikája.

---

## 3. Cél és hatókör

### 3.1 Az 1. fázisban elkészül

- Négy nézet ugyanarra az adathalmazra: Nap (idővonal), Hét / Munkavállaló sorok, Hét / Óra sorok, Hónap (Részletes / Összesítő).
- Beosztás létrehozása, módosítása, törlése; jóváhagyás (tömegesen is); zárolás a hónapzárásból.
- Fogd-és-vidd: dátum, időpont, időtartam, munkavállaló, és csoportosítástól függően projekt / helyszín váltása.
- Munkarend visszaírás három hatókörrel (egyszeri / ettől a naptól / teljes), a meglévő Munkarendek törzsbe.
- Beosztás generálása munkarendből (horizont: aktuális hónap + 3 hónap), igény szerinti materializálás lapozáskor.
- Csoportosítás és színezés: divízió, projekt, helyszín, munkakör, (csoportosításnál) munkavállaló, (színezésnél) státusz.
- Szabad szavas keresés (szóköz = ÉS, vessző = VAGY, ékezetfüggetlen), pill szűrők, 5 KPI csempe.
- Fókusz mód (Kiemelés / Csak ő) „mikor dolgozik” szalaggal.
- Ütközésvizsgálat (HIBA / FIGY / INFO), konfigurálható határértékekkel, munkaidőkeret-figyelemmel.
- XLSX export szerveroldalon, három munkalappal.
- **A Jelenlegi funkciók megtartása:** nap / hét / hónap másolása, éjfélen átnyúló beosztás.
- Audit napló minden változásról.
- Jogosultságok és adat-hatókör, önkiszolgáló (csak saját, csak olvasás) nézet.

### 3.2 Későbbre (2. és 3. fázis)

- 2. fázis: ciklikus munkarend teljes felületi támogatása a beosztás-nézetben (a törzs már tud 1–4 hetet), tömeges generálás varázsló, jóváhagyási workflow értesítésekkel, e-mail sablon finomítása, munkaközpont dimenzió, képesítés-ellenőrzés (KEPESITES).
- 3. fázis: terv–tény összevetés a nézetben (a tény adat már létezik a Munkarend fülön), mobil önkiszolgáló nézet, projekt kapacitástervezés, automatikus beosztásjavaslat.

---

## 4. Spec ↔ Prototípus ↔ Jelenlegi: mi az irányadó

A fejlesztő a Prototípust **viselkedési mintának** használja, a Specet **szabálynak**. Ahol eltérnek, az alábbi tábla dönt.

### 4.1 Üzleti logika

| # | Téma | Prototípus | Spec | Irányadó |
|---|---|---|---|---|
| L1 | „Ettől a naptól” write-back | A közös munkarendet helyben átírja (minden ugyanazon munkarendű dolgozót érint), verzió nélkül. | Klónozza a munkarendet, és csak az érintett dolgozó hozzárendelését váltja át a dátumtól. | **Spec.** |
| L2 | „Teljes időszakra” write-back | Csak a betöltött nézet időszakát (period.from) írja át, és csak a célmunkavállaló beosztásait generálja újra. | A mintát helyben módosítja, minden nyitott (terv) beosztást újragenerál – de az algoritmus is csak `uj.munkavallalo_id`-ra generál újra. | **Javítani kell mindkettőt:** a helyben módosított minta minden hozzárendelt dolgozót érint, ezért mindegyiküknél újra kell generálni a nyitott beosztásokat, és a dialógusnak ki kell írnia: „N fő, M beosztás érintett”. Lásd D4. |
| L3 | Áthelyezés más napra ugyanannál a dolgozónál, „ettől” / „teljes” hatókörrel | Az eredeti napot pihenőnappá teszi a munkarendben. | Az eredeti napot csak munkavállaló-váltásnál törli. | **Döntés kell** (D3). |
| L4 | Mely beosztásokat írhatja át az újragenerálás | Mindent, aminek `forras = munkarend` (a jóváhagyottat is). | Nem írja át: jóváhagyott (konfigurálható), zárolt (soha), `felulirt = 1`, `forras = import`. | **Spec.** |
| L5 | Az áthelyezett beosztás forrása write-back után | `forras = munkarend`. | Nem mondja ki. | `forras = munkarend`, `felulirt = 0`, `munkarend_nap_id` az új verzió napjára mutat. |
| L6 | ZAROLT szabály | Nincs ellenőrizve, a zárolt blokk húzható. | HIBA, 422. A zárolt blokk nem is húzható (`draggable = false`, nincs nyújtófogantyú). | **Spec**, plusz a felületen eleve tiltva. |
| L7 | PIHENO_HETI, SZUNET, EJSZAKAI, MUNKAREND_SZABAD | Nincs megvalósítva. | Szerepel a szabálytáblában. | **Spec.** |
| L8 | HETI_MAX (48 óra) | Naptári hétre, csak a betöltött adatból. | Naptári hétre. | Szerveren, a teljes hétre (a betöltött időszaktól függetlenül). Ha a dolgozónak munkaidőkerete van, a heti 48 óra a keret átlagában értendő: kereten belül FIGY helyett INFO, a keret végén átlagra FIGY. Jogi jóváhagyással (Spec 7.1 megjegyzés). |
| L9 | Napi pihenőidő (11 óra) | Csak az előző és következő naptári nap beosztásával, éjfél nélkül. | Datetime-alapon. | **Spec:** `kezdet_ts` – előző `veg_ts` különbség, éjszakai műszakkal együtt. |
| L10 | Szünet | Szabad választás, ellenőrzés nélkül. | SZUNET szabály: 6 óra fölött legalább 20 perc. | Spec, a küszöb a munkarend „Munkaközi szünethez szükséges minimum napi munkaidő” mezőjéből (ma 06:00), ha nincs, a tenant-konfigurációból. |
| L11 | Munkakör dimenzió | A munkavállaló alap munkakörét veszi. | A beosztás saját `munkakor_id`-ja, ha eltér. | **Spec:** `COALESCE(beosztas.munkakor_id, munkavallalo.munkakor_id)`. |
| L12 | Divízió szerinti csoportosítás | A munkavállaló törzs-divíziója szerint, akkor is, ha a beosztás más divízióra szól. | `divizio_id` a beosztáson. | A sor a munkavállaló törzs-divíziója szerinti csoportban jelenik meg, de a blokk a saját divíziója színét kapja; a csoport óraösszege a beosztás `divizio_id`-ja szerint számol. Lásd D8. |
| L13 | Státusz a szerkesztő űrlapon | Szabadon választható legördülőből (Terv / Jóváhagyott / Zárolt). | Jóváhagyás és zárolás külön joghoz kötött. | Az űrlapon a státusz **csak olvasható** címke. Jóváhagyás: külön gomb / tömeges művelet `hr_schedule.approve` joggal. Zárolás: a hónapzárás állítja (lásd M1.6). |
| L14 | Beosztatlan munkanap KPI | Hétköznapokat számol (dow ≤ 5), minden dolgozóra, a szűrőtől függetlenül. | Nem definiálja. | Azok a (dolgozó, nap) párok, ahol a munkarend szerint munkanap van, nincs távollét, és nincs beosztás – **a szűrt dolgozói körre**. |
| L15 | Pill szűrő darabszám | Az összes betöltött beosztásból számol. | – | A keresés és fókusz utáni, de a pill szűrő előtti halmazból (különben a szám nem egyezik a kattintás eredményével). |
| L16 | Időtengely | Fix 06:00–22:00, a 24:00 a maximum. | Fix 06:00–22:00, éjszakai műszak 2. fázis. | Dinamikus: alapból 06–22, de ha a nézetben van korábbi vagy későbbi beosztás, a tengely kiterjed (legfeljebb 00:00–24:00, éjfélen átnyúlónál a következő nap 06:00-ig). Lásd D6. |
| L17 | Oldalsávból behúzás olyan napra, ami a munkarendben szabadnap | 8 órás alapérték a kattintás idejétől / 08:00-tól. | T09: 8 órás alapérték, `forras = egyedi`, INFO toast. | Spec. A kezdés a dolgozó munkarendjének legközelebbi munkanapi kezdése, ha nincs, 08:00. |

### 4.2 Prototípus-hibák, amelyeket **nem** kell átvenni

| # | Hely a Prototípusban | Hiba |
|---|---|---|
| P1 | Editor, Szünet mező: `set('szünet', …)` | Ékezetes kulcsra ír, ezért a szünet módosítása elveszik. (Egyben sérti a Spec 8.3 „nem ASCII azonosító” szabályát.) |
| P2 | Editor lábléc: `byId(MR_SEED, …)` | A kiinduló munkarendet mutatja, nem az esetleg már visszaírt aktuálisat. |
| P3 | `'2026-08-04'` több helyen | A „Ma” gomb és a mai nap jelölése be van égetve. Élesben szerveridő (tenant időzóna). |
| P4 | `react@18`, `react-dom@18` CDN | Nincs verzióra pinelve. Élesben pontos verzió, lehetőleg saját assetként. |
| P5 | Toast lista: `concat(...).slice(-3)` | Az új toast alulra kerül; Rulebook: az új a régiek fölé. |
| P6 | DayPopover kuka, Editor Törlés | Megerősítés nélkül töröl. Rulebook: törlés-dialógus (bi-trash3-fill, piros Törlés + Mégsem). |
| P7 | DayPopover „Megtekintés” ikon | Nincs funkciója. Vagy működjön (csak olvasható részletek), vagy ne legyen. |
| P8 | WeekView `onDelete` prop | Átadva, de nem használt; nincs törlés a heti rácsból. Döntés: sor-ikon hoverre (mint a Jelenlegiben) vagy csak a szerkesztőből. Javaslat: hoverre ceruza + kuka, ahogy most is. |
| P9 | Felületi szövegek ékezet nélkül | „Munkaidő modositasa”, „Megtekintes”, „mas sorba”, „szele”, „munkarendbol”, „ezert”, „-tol kezdodo”, „Gyor üzem”. Minden szöveg a nyelvi fájlból (Yii::t), ékezettel. |
| P10 | `overlap()` | Időpont-sztringeken hasonlít, éjfélen átnyúló beosztásnál hibás. Datetime-on kell. |
| P11 | Havi cella `drop` | Távollétes napra is „zöld” drop-jelzést ad (a heti rács `nodrop`-ot mutat). Egységesen: távollétnél piros keret és tiltott kurzor. |
| P12 | `uid()` kliensoldali azonosító | Élesben a szerver ad azonosítót; a kliens csak ideiglenes kulcsot használ az optimista megjelenítéshez. |
| P13 | Kereső placeholder és megjelenés | Rulebook: teljesen lekerekített (9999 px), 300–320 px fix szélesség, SVG nagyító. |

---

## 5. Döntések

### 5.1 Meghozott döntések (András, 2026-11-30)

| # | Téma | Döntés |
|---|---|---|
| D1 | Frontend technológia | **A fejlesztő dönt**, a platform meglévő gyakorlata alapján. Feltételek: a választást és indokát az M0 végén írásban rögzíti; React esetén pontos (pinelt) verzió; böngészős Babel esetén 7.29.x pinelve, `data-presets="react"`, és érvényesek a Spec 8.3 kódolási tilalmai; a 9. fejezet teljesítményelvárásai (T33) bármelyik megoldással teljesüljenek. |
| D2 | Táblák | **A meglévő törzsek bővítése.** Új csak a beosztás- és a naplótábla (6. fejezet). |
| D3 | Eredeti nap write-backnél | **Jelölőnégyzet** a dialógusban („Az eredeti nap legyen pihenőnap a munkarendben”), **alapból bejelölve**. |
| D4 | „Teljes időszakra” közös munkarenden | **Megengedett**, munkarend-módosítási joggal (`hr_pattern.update`), a dialógus kiírja az érintett létszámot és beosztásszámot, külön megerősítéssel. |
| D5 | Egyéni munkarend-változatok | **Egyéni változat, a listában alapból rejtve**, a dolgozó meglévő egyéni változata verziózódik tovább. |
| D6 | Éjfélen átnyúló beosztás | **1. fázis.** |
| D7 | Jóváhagyott beosztás újragenerálása | **Nem**, tenant-beállításban engedélyezhető. |
| D8 | Heti összeg oszlop projekt / helyszín csoportosításnál | **A csoport órái**; a dolgozó teljes heti órája az oldalsávban és a tooltipben. |
| D9 | Zárolás forrása | **A Munkarend fül meglévő hónapzárása.** Külön Zárolás gomb nincs a modulban. |
| D10 | E-mail értesítés | **1. fázis, egyszerű, fix szövegű levél**, a jelölőnégyzet alapból nincs bejelölve. Sablonkezelős változat: 2. fázis. |
| D11 | „Beosztások” menüpont | **Átnevezés „Munkakörök”-re** (a súgóval együtt). |
| D12 | Régi beosztások státusza | **Idő szerint:** lezárt hónap → zárolt, múlt → jóváhagyott, mától → terv; mind egyedi / felülírt jelöléssel. |
| D13 | Régi nézet | **1 hónapig elérhető** „Régi nézet” linkkel, utána törlődik. |

### 5.2 A döntések háttere

A javaslatok és az elvetett alternatívák, hogy a döntés indoka visszakereshető legyen. Mindegyiknél az első oszlop volt a javaslat.

| # | Kérdés | Javaslat | Alternatíva |
|---|---|---|---|
| D1 | Frontend technológia. A Spec szerint a platform „build lépés nélküli, böngészőben transzpilált JSX” – a Jelenlegi lap viszont jQuery/Yii. | React 18 (pinelt UMD), a JSX **előfordítva** (a fejlesztő gépén `babel` → sima `.js` asset a repóban), így nincs böngészős Babel élesben. A Spec 8.3 kódolási tilalmai (`?.`, `??`, stb.) így is maradjanak, hogy a régi böngészők is vigyék. | Böngészős Babel 7.29.x pinelve (a Spec szerint) – lassabb első betöltés, nagy oldalnál érezhető. Vagy jQuery-s újraírás – a fogd-és-vidd és a négy nézet miatt nem javaslom. |
| D2 | Új `hr_*` táblák vagy a meglévő törzsek bővítése? | **Meglévők bővítése** (Munkarendek, Naptípus, Helyszín, Szabadság), csak a beosztás és a napló új / átalakított. Részletek: 6. fejezet. | A Spec szerinti új táblák – két munkarend-rendszer, szinkronizálási gond. |
| D3 | Ha „ettől” / „teljes” hatókörrel hétfőről keddre húzok egy beosztást ugyanannál a dolgozónál: a hétfő legyen pihenőnap a munkarendben? | A dialógusban külön jelölőnégyzet: „Az eredeti nap (hétfő) legyen pihenőnap a munkarendben”, alapból **bejelölve**, mert áthelyezésnél ez a szokásos szándék; a hatás-sor mutatja mindkét nap változását. | Mindig pihenőnap (Prototípus) / soha (Spec). |
| D4 | „Teljes időszakra” egy közös munkarendet ír át (pl. 40 fő „Normál munkarend”). | Megengedett, `hr_pattern.update` + külön megerősítés, a dialógus mutatja: „A Normál munkarend 40óra/hét 40 munkavállalóhoz tartozik. 312 nyitott beosztás frissül.” | Csak egyéni verzión engedni (akkor a teljes hatókör = „ettől” a nyitott időszak elejétől). |
| D5 | Az „ettől” hatókör minden használatkor új munkarend-verziót hoz létre – a Munkarendek lista elszaporodik. | Az egyéni verzió jelölést kap (`egyeni = 1`, `alap_munkarend_id`), neve: „Normál munkarend 40óra/hét – Teszt Gergely, 2026-12-07-től”. A Munkarendek listában alapból rejtve, „Egyéni változatok mutatása” kapcsolóval. Ha ugyanannak a dolgozónak már van egyéni verziója, azt verziózza tovább, nem az alapot. | Verziók szűrés nélkül a listában. |
| D6 | Éjfélen átnyúló beosztás: 1. vagy 2. fázis? | **1. fázis**, mert ma is van ilyen adat és „Éjszakai műszak” törzs. Adatmodell, megjelenítés, ütközés és szerkesztés is. A naptári nap a kezdés napja (Spec 15/1 javaslata). | 2. fázis – akkor a migráció után a meglévő éjszakai rekordok rosszul jelennének meg. |
| D7 | Jóváhagyott beosztást újragenerálhat-e a write-back? | Nem; tenant-konfigurációval engedélyezhető (Spec javaslata). | – |
| D8 | Projekt / helyszín szerinti csoportosításnál egy dolgozó több csoportban is megjelenhet. A heti összeg oszlop mire vonatkozzon? | A csoportra (projektre), a dolgozó teljes heti órája az oldalsávban és tooltipben (Spec javaslata). | – |
| D9 | Zárolás forrása. | A Munkarend fül meglévő hónapzárása („Nyitás”) zárolja az adott dolgozó adott hónapjának beosztásait (`statusz = zarolt`), a nyitás visszaállítja `jovahagyott`-ra. Külön „Zárolás” gomb a beosztás-modulban nem kell. | Külön zárolás a modulban `hr_schedule.lock` joggal. |
| D10 | Értesítés e-mailben (dialógus jelölőnégyzet). | 1. fázisban egyszerű, fix szövegű e-mail a meglévő levelező sorból (queue job), a sablonkezelős változat 2. fázis. Alapértelmezés: nincs bejelölve. | Jelölőnégyzet csak a 2. fázisban. |
| D11 | A HR → Beállítások → „Beosztások” menüpont (munkakör-törzs) átnevezése. | „Munkakörök”, hogy ne ütközzön az új modul fogalmával. | Marad. |
| D12 | A meglévő, kézzel rögzített beosztások státusza a migráció után. | Lezárt hónap → `zarolt`; múltbeli, nem lezárt → `jovahagyott`; mai naptól → `terv`. Mind `forras = egyedi`, `felulirt = 1` (hogy a generálás ne írja felül). | Minden `terv`. |
| D13 | A régi nézet elérhetősége átálláskor. | Funkciókapcsolóval 1 hónapig elérhető („Régi nézet” link), utána törölhető. | Azonnali csere. |

---

## 6. Adatmodell

A meglévő táblák pontos nevét az M0 feltárás adja; az alábbi nevek a funkciót jelölik. **Szabály:** angol tábla- és mezőnév, ha a kódbázis többi része angol (a URL-ek alapján az: `work-order`, `shifts`, `partner-work-time`). A Spec magyar nevei (`hr_beosztas` stb.) ehhez igazodjanak; a terminológiai táblát (Spec 2.) a nyelvi fájlok használják.

### 6.1 Megfeleltetés

| Spec | Megvalósítás |
|---|---|
| `hr_munkarend` | Meglévő munkarend-tábla (Munkarendek, `work-order`) + új mezők: `parent_id` (verzio_szulo_id), `is_individual` (egyéni verzió), `base_id` (melyik alapból készült), `active`. |
| `hr_munkarend_nap` | Meglévő munkarend-nap tábla. A `nap_index` = (hét sorszáma – 1) × 7 + ISO-nap (1–28). Új mező: `end_next_day` (veg_masnap), ha a meglévő tábla nem kezeli. A szabadnapot a **naptípus** jelöli (pihenőnap), nem a sor hiánya – ez eltér a Spec 3.3 megjegyzésétől, és a meglévő törzshöz igazodik. |
| `hr_munkavallalo_munkarend` | Meglévő hozzárendelés (dátumtól). Ha nincs „dátumig” és verziózás, ki kell egészíteni: `valid_from`, `valid_to NULL`, egy dolgozóra időben nem átfedő sorok (egyedi ellenőrzés mentéskor). |
| `hr_beosztas` | A mostani planner-tábla átalakítása (lásd 6.2), vagy új tábla + adatmigráció, ha a mostani szerkezet túl távol van. |
| `hr_beosztas_log` | Új tábla (6.3). |
| `hr_tavollet`, `hr_tavollet_tipus` | **Nem jön létre.** Olvasó réteg (`AbsenceProvider`) a Szabadság modul jóváhagyott kérelmeiből és a dolgozó napi naptípusából (szabadság, betegszabadság, táppénz, fizetés nélküli, tanulmányi, kötelező szabadnap). A típus színe új mező a Naptípus törzsben (`color`) és „munkaidőnek számít” jelző (`counts_as_work`). |
| `hr_helyszin` | **Nem jön létre.** Meglévő Helyszín (`partner-location`). |
| munkakör | Meglévő „Beosztások” (`employee-position`) törzs. |
| projekt | CRM → Projektek. |
| divízió | Meglévő Divízió. Új mező: `color` (a csoport- és blokkszínhez), ha nincs. Ugyanez Helyszínre, Munkakörre és Projektre: `color` mező, alapértelmezett palettából kiosztva. |
| műszak | Meglévő Műszakok. Új mező a beosztáson: `shift_id NULL` (melyik műszakból jött), hogy a pótlék-számítás és a jelmagyarázat tudja. |
| küszöbértékek | Új tenant-beállítás (HR → Beállítások → Munkaidő és beosztás alatt egy „Ütközésvizsgálat” űrlap): napi max (12 óra), heti max (48), napi pihenő (11), heti pihenő (48), szünet-küszöb (6 óra / 20 perc), éjszakai max (8), generálási horizont (+3 hónap), jóváhagyott újragenerálható-e (nem). Változáskor naplózva. |

### 6.2 Beosztás tábla (a Spec 3.4 alapján, kiegészítve)

| Mező | Típus | Megjegyzés |
|---|---|---|
| `id` | bigint PK AI | |
| `employee_id` | int FK | Csak aktív munkaviszonyú munkavállaló. |
| `date` | date | Naptári nap = a kezdés napja. |
| `start_at` | datetime | |
| `end_at` | datetime | `end_at > start_at`, legfeljebb 24 óra hossz. |
| `break_minutes` | smallint | |
| `net_minutes` | int GENERATED STORED | `TIMESTAMPDIFF(MINUTE, start_at, end_at) - break_minutes`, indexelve. MySQL-verziótól függően STORED kell az indexhez. |
| `division_id` | int FK | Kötelező. |
| `project_id` | int FK NULL | |
| `location_id` | int FK NULL | |
| `position_id` | int FK NULL | Munkakör, ha eltér az alaptól. |
| `shift_id` | int FK NULL | **Új a Spechez képest.** |
| `status` | enum(plan, approved, locked) | |
| `source` | enum(pattern, manual, import, copy) | **`copy` új:** a másolás funkció eredménye (statisztikához, a viselkedés = manual). |
| `pattern_day_id` | int FK NULL | |
| `pattern_id` | int FK NULL | A generáló munkarend-verzió; a nap-azonosító mellé, mert a verziók napjai klónozódnak. |
| `overridden` | tinyint(1) | |
| `note` | varchar(255) NULL | |
| `approved_by`, `approved_at` | | |
| `version` | int | Optimistic lock. |
| `created_at`, `updated_at`, `created_by`, `updated_by` | | Timestamp + Blameable. |
| `deleted_at` | datetime NULL | **Új:** puha törlés, hogy a napló és a bérvita-visszakövetés megmaradjon. A lekérdezések alapból kizárják. |

Indexek: Spec szerint, plusz `(employee_id, start_at)` a pihenőidő-lekérdezéshez és `(pattern_id, date)` a write-back újragenerálásához.

Generálási egyediség: `UNIQUE(employee_id, date, pattern_day_id)` a `source = pattern` sorokra (vagy alkalmazásszintű ellenőrzés, ha a MySQL-verzió nem tud részleges indexet), hogy az ismételt generálás ne duplikáljon.

### 6.3 Napló tábla

A Spec 3.5 szerint, kiegészítve: `pattern_id_before`, `pattern_id_after` (write-backnél), `warnings_json` (az elfogadott FIGY tételek), `conflict_override` (tinyint, ha HIBA-t írt felül vezető), `ip`, `request_id` (egy művelet több sorát összeköti). Műveletek: create, update, delete, move, resize, approve, unapprove, lock, unlock, generate, copy, pattern_writeback.

### 6.4 Migráció (M1)

1. A mostani planner-rekordok átírása: `start_at = date + kezdet`; ha `vég ≤ kezdet`, `end_at = date + 1 nap + vég`, különben `date + vég`. A 2025-09-02 08:30–01:30 rekordnál ez 17 óra – a migrációs riport listázza a 14 óránál hosszabb beosztásokat kézi ellenőrzésre.
2. Státusz, forrás, felülírt: D12 szerint.
3. Hiányzó divízió vagy nem munkavállaló partner: riportba, nem törlődik; a nézet „Nincs divízió” csoportban mutatja.
4. Visszaállítható: a migráció előtt táblamentés, `down()` metódus.
5. Futtatás sorrendje: release → teszt (M11) → demo → éles tenantok.

---

## 7. Fejlesztési mérföldkövek

A becslés fejlesztői nap, backend + frontend együtt. A tesztelés külön sor.

| M | Tartalom | Becslés | Függ |
|---|---|---|---|
| M0 | Feltárás, technológiaválasztás | 1,5–2 | – |
| M1 | Adatmodell, migráció, jogosultság-kulcsok, beállítások | 3 | M0 |
| M2 | Szolgáltatásréteg (munkarend-feloldó, generátor, ütközésmotor, write-back, adat-hatókör) | 5–6 | M1 |
| M3 | API végpontok | 2 | M2 |
| M4 | Frontend váz: állapot, eszköztár, kereső, pill szűrők, KPI, oldalsáv, jelmagyarázat | 2,5 | M3 |
| M5 | Nézetek (hét/munkavállaló, hónap, hét/óra, nap) | 5 | M4 |
| M6 | Fogd-és-vidd, áthelyezés-dialógus, szerkesztő, napi lista, munkarend-modál, másolás | 3,5 | M5 |
| M7 | Fókusz mód | 1 | M5 |
| M8 | XLSX export | 1 | M3 |
| M9 | Önkiszolgáló nézet, jogosultsági finomítás | 1 | M6 |
| M10 | Teljesítmény (virtualizálás, aggregált végpont, gyorsítótár) | 1,5 | M5 |
| M11 | Tesztelés (automata + kézi, release-en) | 4–5 | M1–M10 |
| M12 | Átállás, súgó, régi nézet kivezetése | 1 | M11 |
| | **Összesen** | **32–35 nap** (ebből tesztelés 4–5) | |

A 2. fázis (Spec 8–10 nap) csökken, mert az éjszakai műszak és a ciklikus munkarend alapja már az 1. fázisba kerül.

### M0 – Feltárás, technológiaválasztás (1,5–2 nap)

Feladatok:

1. A mostani planner tábla, a munkarend- és munkarend-nap tábla, a hozzárendelés, a `partner-work-time`, a Szabadság és a Naptípus tábla sémájának leírása (mezők, indexek, FK-k) egy belső dokumentumba.
2. Kideríteni: a munkavállaló Munkarend fülének „terv” oszlopa menet közben számolódik a munkarendből, vagy le van mentve? Ha le van mentve, az lesz-e az új beosztás tábla (akkor nem kell külön planner-tábla), vagy a kettőt szinkronizálni kell. **Ez a legfontosabb architekturális kérdés** – a válasz megváltoztathatja M1-et.
3. Kideríteni: honnan jön a mostani Munkavállaló legördülő lista (miért van benne magánszemély partner).
4. Kideríteni: a platform más moduljában van-e már React / böngészős Babel, és ez alapján a frontend technológia kiválasztása (D1 – a fejlesztő dönt, az 5.1 feltételeivel).
5. Adat-audit a demón, release-en és a legnagyobb éles tenanton: beosztások száma havonta, éjfélen átnyúló rekordok, divízió nélküli rekordok, munkavállalók száma (60 fő fölött Összesítő az alap).

Kész, ha: a séma-leírás és a technológiaválasztás indoka írásban megvan, és a 6.1 megfeleltetés minden sora konkrét táblára mutat.

### M1 – Adatmodell, migráció, jogosultság, beállítások (3 nap)

1. Migráció a 6.2 beosztás táblára (új tábla vagy ALTER), indexekkel.
2. Napló tábla (6.3).
3. Munkarend-bővítés: `parent_id`, `is_individual`, `base_id`, `active`, napi `end_next_day`; hozzárendelés `valid_from` / `valid_to`.
4. `color` mezők: Divízió, Helyszín, Munkakör, Projekt, Naptípus (alapértelmezett palettával feltöltve, a törzs-űrlapokon szerkeszthető színválasztóval).
5. Tenant-beállítások űrlap a küszöbértékekhez (6.1 utolsó sor).
6. Hónapzárás-kötés (D9): a Munkarend fül zárása / nyitása állítsa a beosztások státuszát, naplózva.
7. RBAC kulcsok (Spec 4.1) felvétele, az admin szerepkörhöz mind, a munkavállalóhoz `hr_schedule.view_own`. A jogosultsági nevek és leírások nyelvi fájlból.
8. Adatmigráció (6.4), riporttal.

Kész, ha: a migráció a demo adatbázis másolatán hibátlanul fut oda-vissza, a riport kijön, és a régi naptár a migrált adatból ugyanazt mutatja.

### M2 – Szolgáltatásréteg (5–6 nap)

Külön, unit-tesztelhető osztályok, a kontrollerek csak hívják őket.

**M2.1 `PatternResolver`** – egy dolgozó + dátum → az aznapi minta (kezdet, vég, szünet, műszak, naptípus) vagy „pihenőnap”.
- Hozzárendelés kiválasztása dátum szerint (`valid_from ≤ dátum < valid_to`).
- Ciklus: `nap_index = ((napok_száma(ciklus_kezdete, dátum) mod (hetek × 7)) + 1)`. A ciklus kezdete a hozzárendelés `valid_from` hetének hétfője (ha a törzs mást tárol, az irányadó).
- Munkaszüneti nap, áthelyezett munka-/pihenőnap, fél napos munkanap: a munkarend kapcsolói szerint (meglévő logika újrahasznosítása a Munkarend fülből).
- Éjszakai műszak: `end_next_day` vagy `vég ≤ kezdet` → következő nap.
- Eredmény gyorsítótárazva kérésen belül (dolgozó × hét).

**M2.2 `AbsenceProvider`** – dolgozó + időszak → távollét napok (típus, szín, munkaidőnek számít-e), a Szabadság modul jóváhagyott kérelmeiből és a napi naptípusból. A függőben lévő kérelem INFO szintű jelzés (2. fázisban workflow).

**M2.3 `ScheduleGenerator`**
- `generate(employeeIds, from, to)`: minden (dolgozó, nap) párra, ahol a minta munkanap, nincs távollét, és nincs még `source = pattern` beosztás ezzel a `pattern_day_id`-val → létrehoz `plan` státusszal.
- `regenerate(employeeIds, from, to)`: a Spec 6.3 kizárásaival (jóváhagyott konfig szerint, zárolt soha, `overridden = 1` soha, `import` soha) átírja vagy törli (ha a minta szerint már pihenőnap) a `pattern` forrású beosztásokat. Törlésnél puha törlés + napló.
- Horizont: aktuális hónap + 3 hónap; a GET végpont a kért időszak hiányzó napjait lustán generálja (`ensureGenerated(from, to)`), egy zárral a párhuzamos generálás ellen (`GET_LOCK` vagy mutex).
- Éjszakai cron: a horizont végét minden nap egy nappal előbbre tolja.
- Idempotens: kétszeri futás ugyanazt az eredményt adja (teszt).

**M2.4 `ConflictEngine`**
- Bemenet: jelölt beosztás (új vagy módosított), opcionálisan a többi érintett változás (write-backnél a teljes újragenerált halmaz).
- Kimenet: lista `{code, level, message_key, params, ref}`; a szöveg a nyelvi fájlból.
- Szabályok (Spec 7.1 + kiegészítés):

| Kód | Szint | Számítás |
|---|---|---|
| ZAROLT | HIBA | `status = locked` vagy a hónap le van zárva. |
| TAVOLLET | HIBA | Az `AbsenceProvider` szerint aznap távollét. Ha a távollét „munkaidőnek számít” (pl. felhasznált túlóra), csak FIGY. |
| ATFEDES | HIBA | Ugyanannak a dolgozónak `start_at < más.end_at AND más.start_at < end_at`, napi határtól függetlenül. |
| NAPI_MAX | FIGY | Naptári napra eső nettó perc (éjszakainál a kezdés napjára) > küszöb. |
| HETI_MAX | FIGY / INFO | ISO hét nettó összege > küszöb. Munkaidőkeretben lásd L8. |
| PIHENO_NAPI | FIGY | Előző beosztás `end_at` és e `start_at` közt, illetve e `end_at` és a következő `start_at` közt < 11 óra. |
| PIHENO_HETI | FIGY | Az érintett 7 napos ablakban nincs 48 óra megszakítás nélküli szünet (gördülő ablak a jelölt hetére). |
| SZUNET | FIGY | Nettó idő > szünet-küszöb (munkarend vagy tenant) és `break_minutes` < 20. |
| EJSZAKAI | FIGY | A 22:00–06:00 sávba eső rész > 0 és a beosztás hossza > 8 óra. |
| MUNKAREND_SZABAD | INFO | A minta szerint pihenőnap. |
| KERET | INFO | **Új:** a munkaidőkeret havi óraszáma a beosztással túllépve. |
| KEPESITES | – | 2. fázis. |

- A szerveroldali eredmény az irányadó; a kliens ugyanezt a szabálykészletet **egyszerűsítve** futtatja azonnali visszajelzésre (ZAROLT, TAVOLLET, ATFEDES, NAPI_MAX, SZUNET a betöltött adatból), és a dialógus megnyitásakor meghívja a `validate` végpontot.

**M2.5 `WritebackService`** – a Spec 6.2 algoritmusa a 4.1 L1–L5 javításaival:
- Egy DB tranzakció; optimistic lock (`version`) → 409.
- `once`: a beosztás új értékei, `source = manual`, `overridden = 1`.
- `from_date`: a dolgozó aktuális (dátumra érvényes) munkarendjéből egyéni verzió (D5) – ha már egyéni, annak új verziója; a napi minta módosul; D3 szerint az eredeti nap pihenőnapra áll; munkavállaló-váltásnál a forrás-dolgozónak is új egyéni verzió, abban az eredeti nap pihenőnap; hozzárendelés-váltás a dátumtól (régi sor `valid_to` = dátum, új sor `valid_from` = dátum); `regenerate(érintett dolgozók, dátum, horizont)`.
- `full`: a minta helyben módosul (D4), `regenerate(a mintához rendelt összes dolgozó, nyitott időszak eleje, horizont)`; a nyitott időszak eleje = a legkorábbi nem zárolt hónap első napja.
- Válasz: módosított beosztás, `affected_count`, `affected_employee_count`, a munkarend új állapota, figyelmeztetések.
- Dry-run mód ugyanazzal a kóddal (tranzakció + rollback), hogy a dialógus pontos „N fő, M beosztás” számot mutasson.

**M2.6 `CopyService`** – a Jelenlegi másolás funkció megtartása:
- Nap → céldátum, hét → célhét (hétfő), hónap → célhónap; a szűrt dolgozói körre (vagy mindenkire, ha nincs szűrő).
- Minden másolt tétel átmegy a `ConflictEngine`-en; HIBA-s tétel kimarad, a többi létrejön `source = copy`, `overridden = 1`, `status = plan`.
- Eredmény: „24 beosztás másolva, 3 kihagyva (távollét: 2, átfedés: 1)”, a kihagyottak listája letölthető vagy a dialógusban lenyitható.

**M2.7 Adat-hatókör** – ActiveQuery behavior a Spec 4.2 szerint, minden beosztás-lekérdezésre (lista, aggregált, export, validálás, másolás). Divízióvezető: a hozzárendelt divíziók + azok a beosztások, amelyek projektje az ő divíziójához tartozik.

Kész, ha: az M2 osztályok unit-tesztjei zöldek (a 9. fejezet T-esetei backend szinten), és a write-back dry-run és éles futás ugyanazt a számot adja.

### M3 – API végpontok (2 nap)

A meglévő kontroller alá, a platform útvonal-konvenciójával (`/partner/work-schedule-planner/...`), JSON válasszal. A Spec 5.1 végpontjai így képeződnek le:

| Spec | Javasolt útvonal | Jog |
|---|---|---|
| GET /hr/beosztas | GET `.../api/list?from&to&…` | view / view_own |
| GET /hr/beosztas/aggregalt | GET `.../api/aggregate?from&to&group_by&…` | view |
| POST /hr/beosztas | POST `.../api/create` | create |
| PUT /hr/beosztas/{id} | POST `.../api/update?id=` | update |
| POST /hr/beosztas/{id}/athelyez | POST `.../api/move?id=` (`dry_run=1` támogatással) | update (+ pattern.update a from_date / full hatókörhöz) |
| POST /hr/beosztas/validal | POST `.../api/validate` | create / update |
| DELETE /hr/beosztas/{id} | POST `.../api/delete?id=` | delete |
| POST /hr/beosztas/generalas | POST `.../api/generate` | create |
| POST /hr/beosztas/jovahagyas | POST `.../api/approve` (`ids[]` vagy szűrő), és `.../api/unapprove` | approve |
| – (új) | POST `.../api/copy` (`mode=day|week|month`, `source`, `target`, szűrők, `dry_run`) | create |
| GET /hr/munkarend | GET `.../api/patterns` | pattern.view |
| PUT /hr/munkarend/{id} | a meglévő Munkarendek űrlap marad; a modul csak a write-backen át módosít | pattern.update |
| GET /hr/beosztas/export | GET `.../export?…` (streamelt XLSX) | export |
| – (új) | GET `.../api/masterdata` (divíziók, projektek, helyszínek, munkakörök, naptípusok, munkavállalók színekkel; ETag-gel gyorsítótárazva) | view |

Követelmények:
- A lista válasz tartalmazza a `pattern_day` objektumot (Spec 5.2 megjegyzés) **minden dolgozó minden napjára**, akinek nincs beosztása, de a minta szerint dolgozna – különben az üres cellás „munkarend szerinti idő” nem rajzolható. Javasolt külön tömb: `meta.pattern_hints: [{employee_id, date, start, end, break, pattern_name}]`.
- A `meta.absences` a láthatósági körre szűrve.
- Hibakódok: 403 (jog), 404, 409 (verzió), 422 (`{errors:[…], warnings:[…]}` a ConflictEngine formátumában).
- CSRF a POST-okon (Yii alap).
- Minden szöveg kulcsként jön, a kliens fordít; vagy a szerver a kérés nyelvén fordít – egységesen, a platform gyakorlata szerint.

Kész, ha: minden végponthoz van funkcionális teszt (jogosultság, adat-hatókör, 409, 422).

### M4 – Frontend váz (2,5 nap)

Komponensfa és állapot: Spec 8.1–8.2. Kiegészítések:

- **URL-szinkron:** `view`, `anchor`, `weekMode`, `monthMode`, `groupBy`, `colorBy`, `q`, `pills`, `focus` a query stringben, hogy a nézet linkelhető és frissítés után visszaálljon. A „Régi nézet” link (D13) ugyanide mutat `?legacy=1`-gyel.
- **Gyorsítótár:** kulcs `[from, to, filters, q]`; a `groupBy` / `colorBy` / `weekMode` / `monthMode` váltás nem indít kérést (T10).
- **Eszköztár 1. sor:** ‹ Ma › | időszak-címke („2026. augusztus 3. – 9. (32. hét)”) | Nap / Hét / Hónap szegmens | Csoportosítás | Színezés. A „Ma” a szerver mai dátumára áll.
- **Eszköztár 2. sor (Rulebook lista-fejléc):** kereső (300–320 px, kerek) | Export (semleges) | Munkarendek (semleges) | Másolás (semleges, legördülő: Nap / Hét / Hónap) | Jóváhagyás (semleges, csak joggal, a látható terv státuszú tételekre) | Új beosztás (kék) | jobb oldalon a nézetfüggő kapcsolók (Sorok: Munkavállaló / Óra; Részletes / Összesítő; Kompakt).
- **Pill szűrők:** Rulebook 5. (r8, 4/12 padding, 12/500, aktív = típusszín háttér, inaktív = fehér, típusszín szöveg, #E5E7EB keret), csak létező értékek, darabszámmal (L15), „Szűrő törlése”.
- **KPI csempék (5):** Beosztott óra, Érintett létszám (x / y fő), Beosztások, 48h feletti hetek, Beosztatlan munkanap (L14). A 4. és 5. sárga keretes, ha > 0, és kattintásra szűr (48h feletti dolgozókra / beosztatlan napokra).
- **Oldalsáv:** munkavállalók a szűrt körből, divízió-szín monogrammal, munkakör + divízió kód, időszaki óraszám (piros, ha a heti 48 / napi 12 / havi keret felett); kattintás = fókusz; húzás = létrehozás munkarendből. Saját kereső 15 fő fölött.
- **Toastok:** Rulebook 9. (jobb felső, max 3, az új felül, hiba nem tűnik el).
- **Betöltés / üres / hiba állapot:** csontváz a rácsban betöltéskor; „Ebben az időszakban nincs beosztás” üres állapot „Generálás munkarendből” és „Új beosztás” gombbal; hálózati hiba → hiba toast + „Újrapróbálás”.
- **Nyelv:** minden felirat Yii::t kulcs, a JS-be egy szótár-objektumban jut le.

### M5 – Nézetek (5 nap)

Közös szabályok minden nézetre:
- Blokk: Spec 11. (r4, fehér szöveg, szín a colorBy szerint, egyedi eltérésnél bi-pin-angle-fill), jóváhagyottnál kis pipa, zároltnál lakat ikon és `cursor: not-allowed`.
- Tooltip: név, idő, nettó óra, divízió / projekt / helyszín, megjegyzés, státusz, forrás, figyelmeztetések.
- Távollét: 45°-os sávozás (#FEF3C7 / #FDE68A, #92400E szöveg), a típus nevével.
- Munkarend-hint: szaggatott #E5E7EB keret, #C9CDD4 dőlt szöveg, hoverre kék, kattintásra létrehoz (`source = pattern`).
- Éjfélen átnyúló blokk: a kezdés napján jelenik meg, a vég „+1” jelöléssel (`22:00 – 06:00⁺¹`); időtengelyes nézetben a következő nap oszlopában halvány folytatásként (nem húzható rész).
- Csoportfejléc: 34 px, #F1F5F9, 4 px csoportszín-sáv, összecsukható, létszám / beosztásszám / óra; az összecsukás állapota böngészőben megjegyezve.

**M5.1 Hét / Munkavállaló sorok** (Spec 9.2): 238 px sticky névoszlop, 7 nap, 84 px összeg oszlop (48 óra felett piros). Cellánként több blokk egymás alatt. Fogd-és-vidd HTML5 drag eventtel.

**M5.2 Hónap** (Spec 9.4): Részletes – naponta 3 (Kompakt: 6) chip, „+N további” → napi lista. Összesítő – csoportonként „n fő / óra”, fókuszban a kiemelt dolgozó sora elöl. 60 fő fölött Összesítő az alapértelmezés. A más hónapba eső napok halványak. Napfejlécben „+” (új) és másolás ikon (a Jelenlegihez hasonlóan).

**M5.3 Hét / Óra sorok** (Spec 9.3): 46 px/óra, félóránként pontozott vonal, átfedésnél sávokra bontás (2 sáv fölött monogram), egér-eseményes húzás 15 perces rácsra, felső / alsó szél nyújt (min. 30 perc), dupla kattintás → létrehozás a kiszámolt dátummal és időponttal. Napfejlécben „n fő / óra”. A dinamikus tengely (L16) itt a legfontosabb.

**M5.4 Nap** (Spec 9.1): sorok = dolgozók csoportonként, x = idő (15 perces rács), a munkarend szerinti sáv halvány csíkos háttér, blokk közepe = áthelyezés (más sorba is), széle = nyújtás, dupla kattintás a sávon = új beosztás a kattintás helyén.

### M6 – Interakciók és dialógusok (3,5 nap)

**M6.1 Fogd-és-vidd mátrix:** Spec 9.5, plusz:
- Esc a húzás közben megszakítja, a blokk visszaáll.
- A húzott elem szellemképe `pointer-events: none` (Spec 9.5).
- Zárolt blokk nem húzható; távollétes cellára nem ejthető (piros jelzés).
- Ha a változás nem érdemi (ugyanaz a dátum, idő, dolgozó), nincs dialógus (T06).
- Optimista megjelenítés: a blokk azonnal az új helyén látszik halványan, amíg a dialógus nyitva; Mégsem → visszaugrik.

**M6.2 Áthelyezés-dialógus** (a modul kulcsa) – Rulebook „Megerősítés” típus, 600 px helyett széles változat:
- Fejléc: bi-question-circle-fill, „Beosztás áthelyezése” / „Munkaidő módosítása”.
- Eredeti → Új összevetés, a változott elemek kéken kiemelve (dátum, idő, dolgozó, projekt / helyszín, ha csoportváltás volt – T11).
- HIBA panel (piros) / FIGY panel (sárga) / INFO sor, a `validate` válasza alapján; betöltés közben a Mentés letiltva.
- „Mit rögzítsünk?” három rádiógomb (egyszeri / ettől a naptól / teljes időszakra) a hatás-sorral; a két erősebb opció `hr_pattern.update` nélkül tiltott, tooltippel (Spec 4.1 megjegyzés).
- D3 jelölőnégyzet (eredeti nap pihenőnap).
- Hatás-összegzés a dry-run alapján: „Teszt Gergely munkarendje 2026-12-07-től: kedd 09:00–17:30. 18 további nap frissül.” / teljesnél „40 fő, 312 beosztás”.
- Munkavállaló-váltás figyelmeztetés (Prototípus szövege szerint, ékezettel).
- „Munkavállaló értesítése e-mailben” jelölőnégyzet (D10).
- HIBA esetén `hr_schedule.override_conflict` joggal „Ütközés felülírása” jelölőnégyzet → második megerősítés („Biztosan menti az ütközés ellenére?”), a napló rögzíti.
- Lábléc: Mentés (zöld, bal) – Mégsem (semleges, fekete X doboz, jobb).

**M6.3 Szerkesztő modál** (létrehozás / szerkesztés, egy űrlap mindkettőre – megszünteti a Jelenlegi egy- és kétoszlopos eltérését):
- Mezők: Munkavállaló* (kereshető select2; szerkesztéskor is módosítható – ekkor áthelyezésként megy, write-back dialógussal), Dátum*, Kezdete*, Vége* (ha Vége ≤ Kezdete: „+1 nap” jelzés és éjszakai műszakként ment), Műszak (opcionális; kiválasztva kitölti az időket), Szünet (0/10/15/20/30/45/60 perc – a Jelenlegi listája, benne a 10 perc is), Divízió*, Projekt, Helyszín, Munkakör (ha eltér), Megjegyzés. A státusz csak olvasható címke (L13).
- Munkavállaló választásakor kitöltés a munkarendből (idő, szünet, műszak) és a törzsből (divízió, helyszín, alap projekt).
- Lábléc-információ: nettó munkaidő, munkarend neve, a minta szerinti idő („Munkarend szerint: 08:00–16:00”).
- Élő ütközéslista (kliens + debounced `validate`).
- Lábléc: Mentés (zöld, bal); jobbra szerkesztéskor Törlés (piros, fehér kuka) – Rulebook törlés-dialógussal –, Mégsem.
- Többes létrehozás (opcionális, javaslat): a Munkavállaló mező több fő kiválasztását is engedi; ekkor mindenkinek a saját munkarendje szerinti idő az alap, ha „Saját munkarend szerint” be van jelölve. Ez a mai egyesével rögzítést váltja ki.

**M6.4 Napi lista modál** (havi „+N további”): Prototípus DayPopover, működő Megtekintés ikonnal (P7), törlés-megerősítéssel (P6), csoportosítva és idő szerint rendezve.

**M6.5 Munkarendek modál:** csak olvasható áttekintés (munkarend × hét napjai, létszám), egyéni verziók külön szakaszban, link a Munkarendek törzsre. A write-back után a módosított cella 3 másodpercig kiemelve.

**M6.6 Másolás dialógus** (a Jelenlegi funkció új formában): Forrás (nap / hét / hónap, alapból a nézet aktuális időszaka), Cél (dátum / hét / hónap választó, **felirattal**), Kör (az aktív szűrők, kiírva), „Meglévő beosztások a célidőszakban: megtartás / felülírás” (felülírás csak `plan` + nem `overridden` tételekre), dry-run eredmény („24 létrejön, 3 kimarad”), Mentés / Mégsem.

### M7 – Fókusz mód (1 nap)

Spec 9.6 + Prototípus FocusBar. Kiegészítés: a szalag skálája dinamikus (L16); a KPI-k között „Heti max” és „Pihenőidő-sértés (db)”; a szalag oszlopára kattintás napi nézetre vált (Spec); a fókusz az URL-ben marad (T12).

### M8 – XLSX export (1 nap)

Spec 10.: szerveroldali PhpSpreadsheet, streamelt válasz, adat-hatókörrel. Munkalapok: Beosztások (autofilter, nettó óra numerikus, éjszakainál a vég dátummal), Összesítő (plusz oszlop: munkaidőkeret óra / beosztott óra), Paraméterek (a szűrők kiírva, nem „2 aktív pill”). Fájlnév: `beosztas_2026-08-03_2026-08-09.xlsx`. A sorszám = a képernyőn látható darabszám (T14). Siker toast: „Export elkészült – Az XLSX fájl letöltése elindult (78 sor, 3 munkalap).”

### M9 – Önkiszolgáló nézet és jogosultsági finomítás (1 nap)

`view_own` joggal: csak saját sor, nincs oldalsáv, nincs fogd-és-vidd, nincs Új / Másolás / Jóváhagyás / Export gomb (vagy export csak saját adatra – döntés), a blokk kattintásra csak olvasható részletet nyit. Minden gomb a jogosultság szerint jelenik meg vagy tűnik el – szerveroldalon is ellenőrizve.

### M10 – Teljesítmény (1,5 nap)

- Erőforrás-rács virtualizálása 150 sor fölött (react-window vagy saját ablakozás).
- Havi Összesítő az `aggregate` végpontból, tételek nélkül.
- Törzsadat külön, ETag-gel gyorsítótárazva.
- Mérési célok (200 fő, hónap, release szerveren): első megjelenés < 2 s, nézetváltás (azonos időszak) < 200 ms, húzás közbeni képkocka > 30 fps, áthelyezés-dialógus megnyitás < 500 ms (validate-tel).
- Tesztadat-generátor parancs (`yii schedule/seed --employees=200 --months=3`) csak teszt-környezetben.

### M11 – Tesztelés (4–5 nap)

Lásd 9. fejezet. Release-en, „TESZT” jelölésű dolgozókkal és munkarenddel; a teszt-adat bent maradhat.

### M12 – Átállás (1 nap)

1. Migráció futtatása tenantonként, riport ellenőrzése.
2. Funkciókapcsoló: új nézet alapértelmezett, „Régi nézet” link 1 hónapig (D13).
3. Súgó 10.10 újraírása (a mostani fejezet általános és pontatlan), képernyőképekkel az anvalor teszt-rendszerről.
4. HR → Beállítások „Beosztások” → „Munkakörök” átnevezés (D11).
5. Kivezetés után a régi nézet kódjának törlése.

---

## 8. Design-ellenőrzőlista (Rulebook v3 + Spec 11.)

| Elem | Elvárás |
|---|---|
| Oldalcím | 20 px / 700 / #1E293B, Inter. |
| Gombok | 36 px, r6. Mentés / Jóváhagyás zöld (#16A34A); Új beosztás kék; Törlés piros (fehér kuka emoji); Mégsem, Export, Munkarendek, Másolás semleges. Mégsem soha nem piros. |
| Modál | 600 px alap (az áthelyezés-dialógus széles), r8, fejléc 56 px ikonnal, tartalom 24 px padding, lábléc 64 px: elsődleges bal, Mégsem jobb, fekete X doboz. |
| Sorművelet ikon | 28 × 28, átlátszó alap, hover-színek a Rulebook szerint. |
| Pill | r8, 4/12, 12/500. |
| Kereső | r9999, 300–320 px, SVG nagyító, szóköz = ÉS, vessző = VAGY, ékezetfüggetlen. |
| Mezők | 36 px, r6, #D1D5DB keret, #3A4254 szöveg, 12 px vízszintes padding. |
| Toast | jobb felső, 340–420 px, 4 px bal sáv, típusonkénti szín és ikon, max 3, új felül, hiba kézzel zárható. |
| Csoportfejléc | 34 px, #F1F5F9, 4 px színsáv. |
| Munkarend-hint, távollét, ghost, kiemelt blokk | Spec 11. táblázat szerint. |

---

## 9. Tesztesetek

A Spec T01–T16 esetei változatlanul érvényesek. Kiegészítések:

| # | Eset | Elvárt eredmény |
|---|---|---|
| T17 | Éjszakai beosztás létrehozása 22:00–06:00. | Egy rekord, `end_at` = másnap 06:00, nettó 8 óra (szünettel kevesebb), a kezdés napján látszik „+1” jelöléssel; EJSZAKAI szabály nem jelez (8 óra nem több 8-nál). |
| T18 | Másnap 07:00-kor kezdődő beosztás az előző éjszakai után. | PIHENO_NAPI figyelmeztetés (1 óra pihenő). |
| T19 | Migráció: a 2025-09-02 08:30–01:30 rekord. | `end_at` = 2025-09-03 01:30, a riportban szerepel (> 14 óra). |
| T20 | 2 hetes munkarend (Hét típus = 2 hét) generálása 4 hétre. | Az 1. és 3. hét, illetve a 2. és 4. hét azonos mintát kap. |
| T21 | Munkaszüneti napra eső munkanap, „munkaszüneti napok figyelmen kívül hagyása” kikapcsolva. | Nem generálódik beosztás; a cellában „munkaszüneti nap” jelölés. |
| T22 | Áthelyezett munkanap (szombat). | Generálódik beosztás, és az ideje pontosan az, amit a dolgozó Munkarend fülének „terv” oszlopa ugyanarra a napra mutat (a két számítás nem térhet el). |
| T23 | „Ettől a naptól” hétfő → kedd, ugyanaz a dolgozó, D3 jelölőnégyzet bejelölve. | Egyéni munkarend-verzió jön létre: kedd = új idő, hétfő = pihenőnap; a jövőbeli hétfők törlődnek (puha törlés, napló), a keddek frissülnek; a múlt nem változik. |
| T24 | Ugyanez másodszor ugyanannak a dolgozónak. | Nem új alapból klónoz, hanem az egyéni verziót verziózza tovább; a Munkarendek listában egy egyéni változat-lánc látszik. |
| T25 | „Teljes időszakra” egy 3 fős közös munkarenden. | A dialógus „3 fő, N beosztás” számot mutat; mentés után mindhárom dolgozó nyitott beosztásai frissülnek, a jóváhagyott és zárolt nem. |
| T26 | Hónapzárás a Munkarend fülön. | Az adott dolgozó adott havi beosztásai `locked`; a nézetben lakat ikon, nem húzhatók; nyitás után `approved`. |
| T27 | Hét másolása a következő hétre, ahol egy dolgozó szabadságon van. | A többi tétel létrejön `source = copy`; a szabadságos nap kimarad, a dialógus ezt listázza. |
| T28 | Munkavállaló legördülő. | Csak aktív munkaviszonyú munkavállalók; magánszemély partner nincs benne. |
| T29 | Munkaidőkeret: havi keret 160 óra, beosztott 168. | KERET INFO a dialógusban; HETI_MAX kereten belül nem FIGY. |
| T30 | Nyelvváltás EN / DE. | Minden felirat, toast, dialógus és export-fejléc lefordul; nincs ékezet nélküli magyar szöveg. |
| T31 | Optimista megjelenítés + 422 a szervertől. | A blokk visszaugrik az eredeti helyére, a hibalista a dialógusban marad, a Mentés tiltott. |
| T32 | URL megosztása (heti nézet, projekt csoportosítás, fókusz). | Másik böngészőben megnyitva ugyanaz a nézet jelenik meg (a jogosultság szerinti adattal). |
| T33 | 200 fő, havi nézet. | Összesítő az alap, első megjelenés < 2 s; Részletesre váltva naponta max. 3 chip. |
| T34 | Generálás kétszer egymás után ugyanarra az időszakra. | Nincs duplikált beosztás. |
| T35 | Törlés. | Rulebook törlés-dialógus után puha törlés, napló sor, a nézetből eltűnik, export nem tartalmazza. |

---

## 10. Kockázatok

| Kockázat | Hatás | Kezelés |
|---|---|---|
| A Munkarend fül „terv” oszlopa és az új beosztás tábla kettős igazságforrás lesz. | A bérpótlék és a jelenléti ív mást számol, mint a beosztás-nézet. | M0/2. pont: egy igazságforrás kijelölése még az M1 előtt. |
| Az „ettől” hatókör sok egyéni munkarend-verziót hoz létre. | Átláthatatlan Munkarendek lista. | D5: egyéni jelölés, rejtett lista, verziólánc. |
| „Teljes” hatókör közös munkarenden. | Egy húzás 40 ember beosztását írja át. | D4: dry-run szám, külön jog, kettős megerősítés. |
| Munkajogi szabályok pontossága. | Téves figyelmeztetés vagy hiányzó figyelmeztetés. | Spec 7.1: jogi jóváhagyás, küszöbök konfigurációból. |
| Böngészős Babel teljesítménye (ha a fejlesztő ezt választja, D1). | Lassú első betöltés nagy oldalon. | A T33 teljesítményteszt átvételi feltétel; ha nem teljesül, előfordítás. |
| Régi adat minősége (teszt-divíziók, nem munkavállaló partnerek). | Furcsa csoportok a nézetben. | Migrációs riport, „Nincs divízió” csoport. |

---

## 11. Ami a fejlesztőnek megy (átadási csomag)

A fejlesztői változat ebből a dokumentumból készül:

1. Ez a terv a 2–10. fejezettel; az 5. fejezetből csak az 5.1 (meghozott döntések) kerül bele, az 5.2 háttér nem.
2. A Spec v1.0 – a 4. fejezet táblázata mondja meg, hol írja felül ez a terv.
3. A Prototípus HTML – viselkedési mintaként, a 4.2 hibalistával.
4. Rulebook v3.
5. Képernyőképek a Jelenlegi állapotról (havi naptár, létrehozás- és szerkesztés-modál, másolás-dialógus, Munkarend-szerkesztő, Munkarend fül).
6. Átvételi feltétel: T01–T35 a release-en, Andrással közösen végigkattintva.
