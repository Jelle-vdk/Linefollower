# Elektronisch schema – Plan A (Uitbreiding / Custom PCB)

Elektrisch schema voor de definitieve custom PCB-versie van de linefollower, getekend in **EasyEDA (Standard Edition)** als vervolg op het Plan B-prototype.

## Inhoud
- `Elektrisch_Schema_PlanA.png`: Exporteerbare weergave van het schema.
- `easyeda_linefollower_planA.json`: Bewerkbaar EasyEDA-bronbestand.

## Uitbreidingen t.o.v. Plan B
- **Voeding & bescherming:** Toevoeging van keramische ontstoorcondensatoren (`100 nF` op zowel de 5 V- als 3,3 V-lijn).
- **PCB-connectiviteit & montage:** Schroefklemmen (`WJ500V-5.08-2P`) voor batterij en N20-motoren, female headers voor de modules en vier M2-bevestigingsgaten (`HOLE_M2`) conform de uitgebreide Plan A-BOM.
- **Lijnsensor-aansluiting (QTR-8A):** De QTR-8A-module blijft mechanisch intact (`75 mm`) zodat beide buitenste M2-montagegaten gebruikt kunnen worden voor een stevige bevestiging onder de PCB. Elektrisch zijn **kanalen 1 t.e.m. 6** aangesloten identiek aan Plan B (van links naar rechts in de rijrichting: kanaal 6 op `VP`/GPIO 36 t.e.m. kanaal 1 op `D33`/GPIO 33; kanalen 7 en 8 zijn niet aangesloten). Hierdoor sluit het schema direct aan op de firmware-array `{36, 39, 34, 35, 32, 33}` zonder spiegeling van links en rechts.
- **Validatie:** Electrical Rule Check (ERC) uitgevoerd met **0 errors en 0 warnings**.
