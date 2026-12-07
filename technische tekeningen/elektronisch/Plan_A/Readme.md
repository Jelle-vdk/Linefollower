# Elektronisch schema – Plan A (Uitbreiding / Custom PCB)

Elektrisch schema voor de definitieve custom PCB-versie van de linefollower, getekend in **EasyEDA (Standard Edition)** als vervolg op het Plan B-prototype.

## Inhoud
* `Elektrisch_Schema_PlanA.pdf` / `.png`: Exporteerbare weergave van het schema.
* `easyeda_linefollower_planA.json`: Bewerkbaar EasyEDA-bronbestand.

## Uitbreidingen t.o.v. Plan B
* **Voeding & bescherming:** Toevoeging van een afvlakcondensator (`47 µF`) en keramische ontstoorcondensatoren (`100 nF` op zowel de 5 V- als 3,3 V-lijn).
* **PCB-connectiviteit & montage:** Schroefklemmen (`WJ500V-5.08-2P`) voor batterij en N20-motoren, female headers voor de modules en vier M2-bevestigingsgaten (`HOLE_M2`) conform de uitgebreide Plan A-BOM.
* **Validatie:** Electrical Rule Check (ERC) uitgevoerd met **0 errors en 0 warnings**.
