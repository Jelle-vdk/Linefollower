# Elektronisch schema – Plan A (Custom PCB)

Elektrisch schema voor de definitieve PCB-versie van de linefollower, getekend in **EasyEDA (Standard Edition)**.

## Inhoud
* `Elektrisch_Schema_PlanA.pdf` / `.png`: Exporteerbare weergave van het schema.
* `easyeda_linefollower_planA.json`: Bewerkbaar EasyEDA-bronbestand.

## Belangrijkste kenmerken
* **Voeding & bescherming:** Hoofdschakelaar (`SW2`), voedings-LED (`U7`), MINI 560 PRO DC-DC step-down converter (5 V) met afvlak- (`47 µF`) en ontstoorcondensatoren (`100 nF` op 5 V en 3,3 V).
* **Microcontroller & sensoren:** ESP32 DevKit V1 (30-pin) en QTR-8A lijnsensor-array (6 actieve kanalen, 3,3 V).
* **Motorsturing:** DRV8833 dubbele H-brug driver met schroefklemmen voor batterij en N20-motoren.
* **Bediening & indicatie:** Start/stop-drukknop met externe 10 kΩ pull-down weerstand en 2 status-LEDs.
* **Validatie:** Electrical Rule Check (ERC) uitgevoerd met **0 errors en 0 warnings**.
