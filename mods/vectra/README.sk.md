---
VECTRA Systems je informačný systém pre cestujúcich v autobusoch v Euro Truck Simulator 2, všetko v jednom mode. Pridáva funkčné LED cieľové tabule, terminál vodiča a navigačný displej. Všetky ukazujú živé údaje z tvojho aktuálneho autobusového jobu. Mod je určený hlavne pre mod **Iveco Evadys** a funguje aj s autobusmi z **Coaches DLC**.
 
### Funkcie
 
**LED cieľové tabule**
- **Iveco Evadys:** v hornom riadku je konečná, v dolnom bežia nasledujúce zastávky.
- **Scania Touring, MAN Lion's Coach a Volvo 9700 (Coaches DLC):** keď je mod aktívny, VECTRA LED automaticky nahradí pôvodnú LED cieľovú tabuľu. V servise netreba nič kupovať. Tabuľa je svetlejšia ako na Evadyse, aby bola čitateľná aj cez deň.
- Text na paneli Iveco Evadys si vyberieš: **DLC text** alebo **VECTRA LED**.
 
**Terminál vodiča**
- **Iveco Evadys:** terminál s validátorom lístkov, v slote *Dashboard Sets*.
- **Autobusy z Coaches DLC:** samotný displej (asi 10″) na krátkom držiaku na palubnej doske, v slote *Dashboard Sets*. Je pri vodičovi a otočený k nemu.
- Terminál ukazuje linku, konečnú, zoznam zastávok s plánovanými časmi, počet vystupujúcich a zostávajúcu vzdialenosť.
 
**Navigačný displej**
- V Scanii, MANe a Volve ukazuje druhá stránka vstavanej GPS prehľad linky VECTRA. Funguje aj palubná doska Volva s mph.
 
**Menu v hre (Ctrl + Alt + F10)**
- Živý náhľad LED tabule.
- Nastavenie čísla linky, automaticky z `linky.txt` alebo vlastné.
- Text na tabuli, keď nemáš žiadny job.
- Tlačidlo **Test linka**: spustí ukážkovú linku 745 Bratislava AS – Žilina AS bez jobu, takže tabule a terminál vyskúšaš bez zapínania autobusového jobu. **Ďalšia zastávka >** posúva linku po zastávkach.
 
### Požiadavky
- Euro Truck Simulator 2 (testované na 1.62)
- **Coaches DLC**, pre časti do Scanie, MANu a Volva
- Mod **Iveco Evadys**, pre časti do Evadysu
- Windows 64-bit (plugin je DLL pre DirectX 11)
 
### Inštalácia
1. Skopíruj `vectra_systems.scs` do `Dokumenty\Euro Truck Simulator 2\mod` a zapni ho v Mod Manageri. Daj ho nad ostatné mody na autobusy a palubné dosky.
2. Skopíruj `vectra_led_v1.1.dll` do `<priečinok ETS2>\bin\win_x64\plugins`. Ak priečinok `plugins` neexistuje, vytvor ho.
3. Z toho priečinka vymaž staršie `vectra_led_*.dll`. Nechaj tam len jednu verziu.
4. Pri štarte hra zobrazí okno o pokročilých funkciách SDK. Potvrď ho.
 
### Nahrádza tieto staršie mody
`vectra_led`, `drvterm_mod`, `drvterm_mod_NEW`, `coachline_nav_display`. Vypni ich alebo vymaž.
 
### Kompatibilita
- Mod prepisuje definície cieľových tabúľ z Coaches DLC a UI súbory GPS displeja pre Scaniu, MAN a Volvo. Iné mody, ktoré menia tie isté súbory, budú v konflikte a vyhrá ten, ktorý je v zozname modov vyššie.
- Terminál používa slot *Dashboard Sets*, takže môžeš mať namontovaný buď terminál, alebo pôvodný dashboard set.
- Ak mal autobus v uloženej hre súčasť zo staršej verzie, hra ju pri načítaní môže odstrániť. Stačí ju v servise vybrať znova.
 
### Poďakovanie
- Mod, modely a plugin: Matej
- Plugin používa Dear ImGui a MinHook (pozri `THIRD_PARTY.txt`)
- SCS Software za Telemetry SDK a Coaches DLC
---