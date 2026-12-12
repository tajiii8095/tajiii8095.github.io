# Volvo FH456 Compatibility layer

**Verzia hry:** Euro Truck Simulator 2 – 1.62.x
**Autor:** tajiii8095 (Claude help)

Compatibility patch, vďaka ktorému tieto mody pre Volvo FH4 / FH5 / FH6 fungujú spolu bez úpravy ktoréhokoľvek z nich:

- **Low deck chassis addon for SCS Volvo FH4/5/6** od Sogard3 (povinný)
- **Volvo FH4 LNG + 6x2 Midlift Pack (1.62)** od tajiii8095
- **Low deck FH4/5/6 – raised 5th wheel (+11 cm) addon** od tajiii8095 (voliteľný)
- **VOLVO 56A ADDONS** od Umri20 (voliteľný)

Pôvodné mody ostávajú nezmenené. Patch obsahuje zlúčené verzie súborov, ktoré definujú dva alebo viac z týchto modov, takže sa nič nestratí bez ohľadu na to, ktorý mod by inak vyhral.

---

## Súbory v balíku

| Súbor | Pre koho |
|---|---|
| `volvo_fh456_compatibility_layer` | **Pre všetkých.** Funguje s VOLVO 56A ADDONS aj bez neho. |
| `volvo_fh456_compatibility_layer_56a_addon` | **Len ak používaš VOLVO 56A ADDONS.** Bez 56A ho nezapínaj. |

Prečo dva súbory? ETS2 nevie načítať časť modu len vtedy, keď je zapnutý iný mod. Aby sa diely z 56A dali dať na low deck, treba prepísať ich súbory. Bez 56A by sa tie diely v obchode objavili bez modelov, preto je táto časť v samostatnom doplnku.

---

## Load order

Hore = najvyššia priorita.

1. Volvo FH456 Compatibility layer – VOLVO 56A addon *(len s 56A)*
2. Volvo FH456 Compatibility layer
3. Low deck FH4/5/6 – raised 5th wheel (+11 cm) addon *(voliteľný)*
4. Volvo FH4 LNG + 6x2 Midlift Pack (1.62)
5. VOLVO 56A ADDONS *(voliteľný)*
6. Low deck chassis addon for SCS Volvo FH4/5/6 by Sogard3

Úplne hore musí byť len compatibility layer (a nad ním 56A addon). Poradie ostatných modov nie je dôležité.

---

## Čo robí Compatibility layer

- Kabíny l2h1 / l2h2 / l2h3 dostupné na LNG, 6x2 midlift, low deck aj raised podvozkoch
- Dieselové motory na low deck a raised podvozkoch, predvolený motor D13C460 (opravuje pád hry „Engine accessory is missing!“ na FH4 low deck)
- Low deck nádrže, zadné blatníky, bočnice, vzduchojemy, zadné kryty rámu a zásterky aj na raised podvozkoch s točňou +11 cm
- Low deck FH4 / FH5: štandardné káble k návesu majú názov a ikonu, takže sa dajú vybrať vedľa iných káblov
- S VOLVO 56A:
  - predné nasávania a svetlá FH6 Aero fungujú s nárazníkmi z 56A aj s low deck aero nárazníkmi
  - štandardný zadný kryt rámu FH5 ostáva aj na low deck a raised podvozkoch
  - štandardné káble k návesu FH4 ostávajú na podvozkoch z 1.62 (6x2, 6x2/4, 6x4 …)

## Čo robí 56A addon

Diely z VOLVO 56A ADDONS na low deck a raised podvozkoch:

- **FH6 Aero:** všetky predné masky / nasávania, svetlá na podvozku a spodné mriežky z 56A aj s low deck aero nárazníkmi (Stock Ld / Plastic Ld)
- **FH5:** UM Kelsa a Custom air bary na všetkých low deck podvozkoch
- **FH4 / FH5 / FH6:** zadné nárazníky UM (+Cover, Custom v1–v3) na X-Low a X-Low 3.7
- **FH5 / FH6:** zadné kryty rámu Thor / Centurion / Diva na X-Low a X-Low 3.7
- **FH5 / FH6:** nádrže UM 600+340 a 520+315 na X-Low, X-Low v2 a X-Low v2 3.7

---

## Známe obmedzenia

- Bočnice a bočné výfuky z 56A na low decku nie sú – low deck má nižší rám a potreboval by vlastné znížené modely.
- Nádrže z 56A nie sú na X-Low 3.7 (pri krátkom rázvore nie je dosť miesta).
- Interiéry UM pre FH6 z VOLVO 56A ADDONS sú v 1.62 rozbité aj bez tohto patchu – je to chyba samotného 56A.

---

## Poďakovanie

- **Sogard3** – Low deck chassis addon for SCS Volvo FH4/5/6
- **Umri20** – VOLVO 56A ADDONS (3 ikony v compatibility layeri, aby fungoval aj bez 56A)
- **SCS Software** – Volvo FH4 / FH5 / FH6
- **tajiii8095** – LNG pack, raised 5th wheel addon, tento compatibility patch

Prosím, nereuploaduj. Zdieľaj pôvodný odkaz na stiahnutie.