# Mechanische Tekeningen — Line-Follower Robot (Plan A)

Deze map bevat de 2D-constructietekening en mechanische opbouw van de line-follower robot (**Plan A**), uitgewerkt in CAD volgens de Europese projectiemethode (**ISO-E**) op schaal **1:1** (A3-formaat, eenheid in `mm`).

## Bestanden in deze map

| Bestand | Beschrijving |
| :--- | :--- |
| `Mechanische_tekening_PlanA.dwg` | Bewerkbaar CAD-bronbestand (AutoCAD / ZWCAD) inclusief lagenstructuur en bemating. |
| `Mechanische_tekening_PlanA.pdf` | Geëxporteerde samenstellingstekening op A3-formaat (voor-, boven- en zijaanzicht). |

## Belangrijkste mechanische specificaties

* **Chassis / PCB:** `80 × 120 × 1,6 mm` met M2-montagegaten (`Ø 2,2 mm`, steekmaat `70 × 105,5 mm`).
* **Totale afmetingen:** spoorbreedte `124 mm`, maximale bouwhoogte `42 mm` (bovenkant wielen).
* **Aandrijving:** 2× N20-reductiemotor (`25 × 12 × 10 mm`, `Ø 3 mm` D-as) gemonteerd met metalen U-beugels op de PCB.
* **Wielen & ondersteuning:**
  * Aandrijfwielen: `Ø 42 × 19 mm`
  * Zwenkwiel (vooraan gecentreerd): stalen kogel `Ø 9,5 mm`, wielbasis `70 mm` ten opzichte van de achteras.
* **Lijnsensor (QTR-8A):**
  * Volledige module (`75 × 13 × 1,6 mm`, niet ingekort; kanalen 2 t.e.m. 7 gebruikt).
  * Gemonteerd onder de PCB met 2× M2-afstandsbussen (`Ø 4 mm`) op een vaste rijhoogte van **`3 mm`** boven het rijoppervlak.
* **Grondspeling PCB:** `14,4 mm` boven het rijoppervlak (`11,4 mm` afstand tussen onderkant PCB en bovenkant QTR-8A).

## Tekenafspraken & lagenstructuur (`.dwg`)

* **Projectiemethode:** Europees (ISO-E) — Vooraanzicht (linksboven), Bovenaanzicht (linksonder), Zijaanzicht (rechtsboven).
* **`0_Contour`:** Zichtbare omtreklijnen en componentcontouren.
* **`1_Verborgen`:** Verborgen randen en achterliggende onderdelen (stippellijn).
* **`2_Hartlijnen`:** Grondlijnen en hartkruisen van cirkels/boringen.
* **`3_Bemating`:** Hoofdmaten, steekmaten en diameters (`mm`).
