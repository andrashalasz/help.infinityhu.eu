# Könyvelés (8) – új fejezetek leképezése

Forrás: `uj_fejezetek/konyveles/*.hu.html` (HU). A slug a fájlnév `.hu.html` nélkül.
A belső linkek `/hu/<slug>` formában hivatkoznak egymásra.

| Fájl | Slug | Cím | Kiváltja (régi élő slug) | „?” gomb – Infinity útvonalak |
|---|---|---|---|---|
| 8-konyveles.hu.html | `8-konyveles` | 8 Könyvelés | `8-konyveles` (szöveg csere) | – (főfejezet; tartalék minden `booking/*` útvonalhoz, amelyhez nincs pontosabb) |
| 8-1-attekintes-havi-zaras.hu.html | `8-1-attekintes-havi-zaras` | 8.1 Áttekintés, havi zárás | új | `site/index?tab=booking` (főoldal Könyvelés fül), `finance/import-bank-statement/index` (amíg nincs saját banki fejezet a Könyvelésben) |
| 8-2-konyveles-inditasa.hu.html | `8-2-konyveles-inditasa` | 8.2 Könyvelés indítása | új | `booking/setup/index` |
| 8-3-szamlatukor.hu.html | `8-3-szamlatukor` | 8.3 Számlatükör | `8-10-szamlatukor` | `booking/main-book-core/index`, `booking/main-book-core/create`, `booking/main-book-core/update` (mindkét típus: főkönyvi szám és költséghely) |
| 8-4-szamlak-beerkezese.hu.html | `8-4-szamlak-beerkezese` | 8.4 Számlák beérkezése | új | `finance/invoice/nav-incoming-index`, `finance/incoming-invoice-nav/view`, `finance/invoice-inbox/index` |
| 8-5-kontirozas.hu.html | `8-5-kontirozas` | 8.5 Kontírozás | `8-3-automata-kontirozas`, `8-4-fokonyv` | `booking/posting-review/index`, `booking/posting-setup/index`, `booking/autokontir/index`, `booking/autokontir/create`, `booking/autokontir/update`, `booking/main-book-contouring-data/edit`, `booking/booking-main-book-job-number/index` |
| 8-6-e-afa.hu.html | `8-6-e-afa` | 8.6 E-ÁFA | új | `finance/evat-item/index`, `finance/evat-rule/index`, `finance/evat-report/index`, `finance/evat/index` (E-ÁFA kódok listája, ha a menüben ez az útvonal) |
| 8-7-targyi-eszkozok.hu.html | `8-7-targyi-eszkozok` | 8.7 Tárgyi eszközök | `8-5-ertekcsokkenes-tipusok`, `8-6-eszkozcsoportok`, `8-7-tarolohelyek`, `8-8-targyi-eszkoz`, `8-9-targyi-eszkoz-mozgas-tipusok` | `booking/tangible-device/index`, `booking/tangible-device/create`, `booking/tangible-device/update`, `booking/tangible-device/from-invoice-item`, `booking/tangible-device/from-stock`, `booking/tangible-device/import`, `booking/tangible-device/monthly-depreciation`, `booking/tangible-device/quick-movement`, `booking/device-group/*`, `booking/depreciation-type/*`, `booking/storage-place/*`, `booking/tangible-device-movement-type/*` |
| 8-8-kimutatasok.hu.html | `8-8-kimutatasok` | 8.8 Kimutatások | új (a régi `8-4-fokonyv` lekérdező része is ide került) | `booking/financial-statement/index`, `booking/financial-statement/opening-balance`, `booking/financial-statement/lines` |
| 8-9-idoszakzaras-es-atadas.hu.html | `8-9-idoszakzaras-es-atadas` | 8.9 Időszakzárás és átadás | `8-2-gazdasagi-idoszakok` | `booking/economic-period/index`, `booking/economic-period/monthly`, `booking/economic-period/create`, `booking/economic-period/update`, `finance/finance-package/index`, `finance/finance-package/view`, `finance/finance-package/create`, `finance/finance-package/update` |
| 8-10-beallitasok.hu.html | `8-10-beallitasok` | 8.10 Beállítások | `8-1-beallitasok` | `booking/booking-setting/index` (a nézet fájlja `update.php`, de az action az `index`) |
| 8-11-adatbetoltes.hu.html | `8-11-adatbetoltes` | 8.11 Adatbetöltés | új | `booking/setup/data-import` |

## Megszűnő régi slugok

A régi `8-1-beallitasok` … `8-10-szamlatukor` fejezetek törlendők vagy átirányítandók a fenti táblázat szerint.
Figyelem: két régi slug **szám szerint ütközik** az újjal, de más tartalommal:

- régi `8-3-automata-kontirozas` → új 8.3 a Számlatükör (`8-3-szamlatukor`); a régi slug a `8-5-kontirozas`-ra irányítandó.
- régi `8-10-szamlatukor` → új 8.10 a Beállítások (`8-10-beallitasok`); a régi slug a `8-3-szamlatukor`-ra irányítandó.

A régi fejezetekből megtartott, még érvényes tartalom: két időszaktípus és az állapotok (8.9), az értékcsökkenés típusai
(lineáris, periódusvezérelt, azonnali megszüntetés – 8.7), a számlatükör fa szerkezete, könyvelhető / gyűjtő számlák,
számlacsoport és Excel-betöltés mintafájllal (8.3), a „kontírozott csak akkor, ha T = K és minden sorban van főkönyvi szám”
szabály (8.5), költséghely és projekt alapbizonylatonként (8.10).

## Képernyőkép-helyek

Minden fejezetben 2–3 `<!-- KÉP: leírás | útvonal | mit mutasson -->` sor jelzi, hova kell kép.
Az útvonalakban lévő `id=1` / `fii=1` csak minta, valós rekordra kell cserélni a képkészítéskor.
