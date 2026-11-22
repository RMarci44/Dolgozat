# 2. Összefoglaló

A villamos szervokormány (EPS) mezőorientált szabályozásához ismerni kell a forgórész helyzetét. Szenzor nélküli becslését kis fordulatszámon a gyenge indukált feszültség, nagy terhelésnél a mágneses telítődés és a kereszttelítődés nehezíti. A dolgozat egy két háromfázisú tekercsrendszerű, belső állandómágneses szinkronmotor hibrid helyzetbecslőjének fejlesztését és vizsgálatát mutatja be.

A helyzetbecslő alapja a motor méréssel azonosított fluxustérképe. Kis fordulatszámon a nagyfrekvenciás feszültséginjektáláson (HFI) alapuló becslő a mért áramválaszt a teljes fluxustérképből származtatott differenciális induktivitásmátrixszal számított válasszal veti össze. Nagyobb fordulatszámon az áramfüggő átlagfluxus-térképet használó csúszómód megfigyelő (SMO) becsüli a forgórész helyzetét. Közös koordinátor kezeli az állóhelyzeti indulást, a két becslő közötti átváltást és a követés helyreállítását.

A beágyazott algoritmus vizsgálata szimulációban és motorpróbapadon történt. A végleges vezérlőszoftver mind a 35 próbapadi állóhelyzeti indításnál helyesen azonosította a mágneses polaritást, és a két becslő közötti 56 mért átváltás is hibajelzés nélkül zajlott le. Az öt próbapadi kormányzási profil követési mintáin a villamos szöghiba effektív értéke (RMS) $4{,}02^\circ$ volt. Az első tekercsrendszer gyors motorvezérlő hívásának mért csúcsa a $39\ldots42\ \mu\text{s}$-os tartományba esett, $100\ \mu\text{s}$-os szabályozási periódus mellett.

A visszajátszásban hat becslőágváltás időpontja $20\ \text{ms}$-on belül egyezett a mért időponttal. A próbapadi szöghiba nagysága és terhelésfüggése eltért a szimulációban kapott eredménytől. Egy szimulációs kontrollvizsgálatban a mágneses modell eltérése jó helyzetkövetés mellett is növelte a nyomatékhibát. A próbapadi eredmények egyetlen motor vizsgálatán alapulnak, ezért más motorokon és üzemi körülmények között további ellenőrzés szükséges.

---

# 3. Abstract

Field-oriented control of an electric power steering (EPS) drive requires knowledge of rotor position. Sensorless estimation is limited by weak induced voltage at low speed and by magnetic saturation and cross-saturation under high load. This thesis presents the development and evaluation of a hybrid rotor-position observer for a dual three-phase interior permanent-magnet synchronous motor.

At low speeds, the high-frequency voltage injection (HFI) estimator compares the measured current response with a prediction based on the differential inductance matrix derived from the experimentally identified full motor flux map. At higher speeds, a sliding-mode observer (SMO) estimates the rotor position using a current-dependent mean flux map. A common coordinator manages standstill startup, transitions between the two estimators and tracking recovery.

The embedded algorithm was evaluated in simulation and on a motor test bench. The final control software correctly identified the magnetic polarity in all 35 standstill starts, and all 56 transitions between the estimators completed without error flags. The root-mean-square (RMS) electrical angle error was $4.02^\circ$ across the tracking samples of the five steering profiles. The measured peak execution time of the fast motor-control call for the first winding system fell within the $39$–$42\ \mu\text{s}$ interval, with a $100\ \mu\text{s}$ control period.

The replay reproduced the timing of six estimator transitions within $20\ \text{ms}$. The magnitude and load dependence of the angle error differed between the simulation and the bench test. In a controlled simulation, a mismatch in the magnetic model increased the torque error even when position tracking remained accurate. The bench results are based on a single motor, so further verification is needed for other motors and operating conditions.

---

# 12. Függelék

## 12.1. Nyilatkozat generatív mesterséges intelligencia alkalmazásáról

☐ Nem használtam semmilyen generatív MI segédeszközt.

☒ Használtam generatív MI segédeszközt. Az MI-vel generált tartalmakat ellenőriztem, a generált kimenetek valóságtartalmáról meggyőződtem, az alábbi táblázatban megfelelően jelöltem minden használatot.

| Felhasználási módok | Generatív MI eszköz(ök) neve | Érintett részek (fejezet, oldalszám, hivatkozás) | Használat becsült aránya (felhasználási módonként) |
|---|---|---|---|
| Irodalomkutatás | GitHub Copilot, OpenAI Codex | 4. fejezet (4.1–4.2. alfejezet), 7. fejezet (7.1–7.2. alfejezet, 7-1. táblázat), irodalomjegyzék ([1]–[68] hivatkozás) | 20% |
| Prompt lényegi része | A források azonosítása, a DOI-k és a bibliográfiai adatok ellenőrzése, a hivatkozott állítások és források egyeztetése. A diplomamunkára vonatkozó formai és terjedelmi követelmények összegyűjtése. | | |
| Programkód generálása | GitHub Copilot, OpenAI Codex | 6., 9. és 10. fejezet (6.2–6.6., 9.4–9.6., 10.1–10.6. alfejezet) és a 12.2. függelék (12-1. táblázat): kiértékelő, szimulációfuttató, ábra- és táblázatgeneráló programok, tesztek | 25% |
| Prompt lényegi része | Mérési és szimulációs adatok feldolgozása, a MIL-futtatások automatizálása, az ábrák és táblázatok előállítása és a regressziós tesztek elkészítése a szerző által megadott módszer szerint. | | |
| Új ötletek, megoldási javaslatok generálása | GitHub Copilot | 9. és 10. fejezet (9.6., 10.5–10.8. alfejezet) és a 12.4. függelék | 15% |
| Prompt lényegi része | Az elkészült fejezetek átnézése, hiányzó ellenvizsgálatok, kontrollszimulációk és érvényességi korlátok javaslata. | | |
| Vázlat létrehozása (szövegstruktúra, vázlatpontok) | GitHub Copilot | A főszöveg (4–10. fejezet) és a 12.1–12.11. függelék felosztása a terjedelmi korlát szerint | 20% |
| Prompt lényegi része | A részletes fejezetvázlat tömörítése a megengedett oldalszámra, a tartalom áthelyezése a függelékbe. | | |
| Szövegblokkok létrehozása | GitHub Copilot, OpenAI Codex | Nyelvi és formai átdolgozás az egész dolgozatban (Összefoglaló, Abstract, 4–10. fejezet, 12.1–12.11. függelék) | 20% |
| Prompt lényegi része | A szerző szakmai tartalmának tömörebb, következetes terminológiájú megfogalmazása, a korlátok és az érvényességi kör pontosítása. | | |
| Képek generálása illusztrációs célból | OpenAI képgeneráló (Codex) | Érintett illusztráció: a 6-1. ábra szerinti Kelvin-mérés | 100% (egy ábra) |
| Adatvizualizáció, grafikonok generálása adatpontok alapján | GitHub Copilot | 5–10. fejezet ábrái és a 12.3–12.7. függelék (12-1–12-3. ábra és 12-4–12-16. ábra) | 25% |
| Prompt lényegi része | Mérési és szimulációs adatsorok megjelenítése a szerző által meghatározott jelekkel és időablakokkal. | | |
| Prezentáció készítése | – | – | – |
| Egyéb (nevezze meg) | – | – | – |
| Összesített százalékos érték (a feladat érdemi részére nézve) | | | 20% |
| Összesített érték rövid, szöveges indoklása | A hibrid szenzor nélküli megfigyelő (teljes fluxustérképes HFI, implicit Super-Twisting SMO, koordinátor) elméleti kidolgozását, beágyazott C-nyelvű megvalósítását, Simulink MIL-integrációját és próbapadi méréseit a szerző önállóan végezte. A generatív MI-eszköz a kiértékelő és ábrageneráló szkriptek automatizálásában, a bibliográfiai ellenőrzésben, valamint a szöveg nyelvi és formai egységesítésében nyújtott támogatást, ami a teljes mérnöki munka mintegy 20%-át teszi ki. A 20% az egyes felhasználási területeken becsült arányok súlyozott összesítése, nem önálló mérés. | | |

Minden matematikai levezetésért, algoritmikus és szabályozástechnikai tervezési döntésért, szimulációs modellért, beágyazott C-kódért, próbapadi mérésért, valamint a dolgozatban szereplő műszaki állítások és eredmények hitelességéért a szerző teljes körű szakmai felelősséget vállal. A használt generatív MI-eszközök a GitHub Copilot, az OpenAI Codex és az OpenAI képgeneráló eszköze voltak. A szerző a javaslatokat a rendelkezésre álló forrásokkal és vizsgálatokkal ellenőrizte. Az eredmények korlátait és a további igazolást igénylő állításokat a megfelelő fejezetekben feltünteti.

## 12.2. Adatforrások és reprodukciós feltételek

Az alábbi összesítés a modellparamétereket, a gerjesztési profilokat, a kezdeti feltételeket, a kiértékelési időablakokat, a feldolgozási eljárásokat és a teljes pontosságú hibamutatókat rendeli a dolgozat vizsgálataihoz. A bemenetek ellenőrzőösszegei az adatváltozatok azonosítását szolgálják. A korábbi mérések és a későbbi modellvizsgálatok közötti kapcsolat csak azonosított program- és kalibrációváltozat esetén tekinthető közvetlen reprodukciónak.

| Vizsgálati terület | Értékelt mérés- és szimulációcsoport | Feldolgozási és ellenőrzési eljárás |
|---|---|---|
| Motorazonosítás és táblaváltozások (6. fejezet) | Állórész-ellenállás hőmérsékletfüggése, nagyfrekvenciás differenciális induktivitásmátrix és kétdimenziós fluxusraszter | Gauss–Newton paraméterillesztés, hőmérséklet-korrekció és a táblaváltozatok konzisztencia-ellenőrzése |
| A tárolt induktivitásmátrix interpolációja és kvázistatikus jelöltköltsége (8. fejezet) | Bilineárisan interpolált $2\times 2$-es differenciális induktivitásmátrix és jelöltszög-költséggörbék a teljes $(i_d, i_q)$ tartományban | Mátrix-szimmetrizálás, sajátérték- és irányérzékenység-vizsgálat, kvázistatikus költségfüggvény-kiértékelés |
| Korábban lefutott MIL-szimulációsorozatok a teljes fluxustérképes becslőről (9.6. alfejezet) | Zárt hurkú MIL-futások: 34 pontos HFI-rámpa, 9 pontos dinamikus profil, 15 zavarelhárítási pont és 9 zavareset | Körszöghelyes szöghiba-, sebességhiba- és nyomatékkövetés-értékelés az állandósult és tranziens időablakokban |
| A paraméter-perturbációs vizsgálat újrafuttatása szoftverállapotonként (9.6.4. alfejezet, 12.8. függelék) | Kilenc paraméter-eltérítési forgatókönyv két munkaponti profilon, szoftverállapotonként 18 futás | Párosított futtatás elkülönített modellmásolaton és a beállt szöghiba RMS-értékének összevetése |
| Állóhelyzeti indulás $90^\circ$ és $180^\circ$ kezdőszögről: tesztkeret-futás és teljes munkaponti ellenőrzés (12.6. függelék) | 16 kezdőszögű állóhelyzeti sorozat, valamint $90^\circ$, $150^\circ$, $180^\circ$ és $270^\circ$ kontrollfutások felharmonikusokkal és azok nélkül | Kezdőszög-pásztázó szimuláció és háromlépcsős ($0\to 5\to 20\ \text{N}\,\text{m}$) nyomatékrámpa-ellenőrzés $0{,}1\ \text{A}$ áramzaj mellett |
| Párosított fluxuseltérítés, SMO hatodik harmonikus korrekció, prediktor-összehasonlítás és dinamikus referenciakövetés (9.6.4–9.6.5. alfejezet) | Párosított $\pm 10\%$ fluxus- és induktivitásskálázási futások, SMO harmonikus kompenzáció ki/be kapcsolása és parkolási kormányzási profil | Azonos gerjesztésű és zajmagú szimulációs párok különbségi kiértékelése a motor $10\ \mu\text{s}$-os és a szabályozó $100\ \mu\text{s}$-os időalapján |
| Próbapadi szöghiba, időalapok, erőforrásadatok és mintavételi átváltáspárok (10.1–10.4. alfejezet) | Próbapadi alapfelvételek (rövid hibrid, hosszú hibrid, nagy sebességű és $\pm2000\ \text{min}^{-1}$-es profil) különálló lassú ($2\ \text{ms}$) és gyors ($100\ \mu\text{s}$) XCP-időalapjai | Szenzor nélküli visszacsatolású minták szűrése, áram- és fordulatszámsávos bontás, szomszédos átváltáspárok kiválasztása |
| Hidegindítási alapfelvétel: jelenetek, zárolási idők, szöghiba-statisztika és hibakódok (10.5. alfejezet, 12.5. függelék) | Tizenkét jelenetes hidegindítási és üzemmódváltási próbapadi alapfelvétel álló és forgó munkapontokon | Engedélyezési élek, első zárolási idők, B és C szakaszbeli szöghiba-RMS, gyors hibakódok és korrigált tengelynyomaték kiértékelése |
| Öt próbapadi alapfelvétel közös értékelése: szöghiba, fordulatszámsávok és átváltáspárok (12.7. függelék) | A rövid és a hosszú hibrid, a nagy sebességű, a $\pm2000\ \text{min}^{-1}$-es és a hidegindítási alapfelvétel egyesített, $509{,}8\ \text{s}$-os szenzor nélküli mintaállománya | Mintasúlyozott összesített szöghiba-statisztika, terheletlen fordulatszámsávok és 50 érvényes HFI ↔ SMO átváltási pár elemzése |
| A paraméterazonosító (automatikus hangoló) konvergenciája (12.7. függelék) | Két próbapadi automatikus hangolási futás ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$, összesen 440 $(i_d, i_q)$ rácspont) | Rácspontonkénti kezdeti, legkisebb és végső $d$-$q$ áramhiba-norma, iterációszám és lezárási állapot statisztikai feldolgozása |
| A próbapadi felvételek szoftverállapotának azonosítása (12.7. függelék) | Az alapfelvételek XCP-csatornakészlete, memóriacím-kiosztása, állapotgép-kódolása és időbélyegei | Viselkedési és adatszerkezeti összevetés a szoftverváltozatok memóriatérképével és módosítási történetével |
| A futási idő visszafejtése a processzorterhelés-csatornából (10.4. alfejezet) | Öt dolgozati alapfelvétel és az első méréssorozat összes felvétele $100\ \mu\text{s}$-os terhelésjele | Számlálóalapú futásidő-tartományok, állapotonkénti bontás oksági tartással és a futó csúcsjel növekedéseinek ellenőrzése |
| A hosszú hibrid profil mért visszajátszása a szimulációban (10.6. alfejezet) | A hosszú hibrid profil próbapadi felvétele négy szakaszának mért fordulatszám- és nyomatékkérés-idősorai | Aktív terhelésű MIL-visszajátszás izolált modellmásolaton, azonos időablakú és körszöghelyes próbapadi–szimulációs összevetés |
| Az indulási kezdőszög-sorozat sikertelen eseteinek diagnózisa és a továbbfejlesztett pólus-helyreállítás (9.6.2. alfejezet) | A 7 kritikus kezdőszög ($90^\circ\ldots 240^\circ$) és a kontrollszögek részletes belső állapot-idősorai az alap- és a javított változatban | Az első tengelykorrekció és az ellentétes pólusú költségellenőrzés ($C_\mathrm{o} < 0{,}5\,C_\mathrm{p}$) összehasonlító vizsgálata izolált MIL-másolaton |
| A $100\ \mu\text{s}$-os ellenőrző méréssorozatok (10.2–10.5. alfejezet, 12.7. függelék) | 48 és 35 indításos kezdőszög-sorozat, 46 lépéses hibrid validáció, 12 jelenetes hidegindítás, $\pm 4000\ \text{min}^{-1}$-es mérés és 5 próbapadi EPS-kormányzási profil | Automatizált próbapadi tesztszkriptekkel rögzített $10\ \text{kHz}$-es szög-, állapot- és hibakód-telemetria teljes körű statisztikai kiértékelése |

A párosított modellvizsgálatok MATLAB/Simulink R2023b Update 5 környezetben készültek, harmadrendű Bogacki–Shampine fix lépésközű megoldóval és $10\ \mu\text{s}$-os lépésközzel. A szabályozás és a diagnosztika egyaránt $100\ \mu\text{s}$-os periódussal futott, a kezdeti villamos szög $0^\circ$ volt, a hozzáadott fázisáram-zaj pedig nulla. A zajforrások magértékei az első tekercsrendszernél $1101$, $1102$, $1103$, a másodiknál $2101$, $2102$, $2103$. A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

A próbapadi statisztikák véges minták azonos súlyú, populációs mutatói. A szenzor nélküli kiválasztás feltétele a becsült szög szerinti visszacsatolás, az állapotkód ezt nem helyettesíti. A szenzoros minták külön csoportot alkotnak. A CPU állapotonkénti csoportosítása oksági tartást használ, legfeljebb $3\ \text{ms}$ megengedett korú állapotmintával. A lassú és a gyors csatorna rögzítési időablakait a 12-1. táblázat foglalja össze.

**12-1. táblázat: A fő próbapadi felvételek különálló időalapjai és lassú csatornájuk mintaközei.**

| Sorozat | Lassú szögcsatorna időablaka [s] | Gyors hibakódcsatorna időablaka [s] | 3 ms-nál nagyobb lassú mintaközök száma / maximuma |
|---|---|---|---|
| Rövid hibrid | 0,302549–114,696942 | 0,298130–114,694026 | 941 / 10,30 ms |
| Hosszú hibrid | 0,423005–152,638402 | 0,419194–152,636085 | 182 / 4,40 ms |
| Nagy sebességű | 0,276056–60,271793 | 0,274446–60,270279 | 923 / 6,10 ms |
| Hidegindítás | 0,405013–80,357944 | 0,403289–80,354015 | 93 / 4,10 ms |

Az ablakból a legfeljebb $3\ \text{ms}$-os mintaközökhöz tartozó időrész aránya rendre $96{,}83\%$, $99{,}61\%$ és $94{,}86\%$, a hidegindítási felvételnél $99{,}77\%$. Az állapotidő kiértékelése a tényleges időbélyegekre épül, a hézagokat pedig a feldolgozás minták beszúrása nélkül kezeli.

A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. E feltétel miatt a hosszú hibrid profil SMO-áramfüggő paneljén és a nagy sebességű profil összevont áramfüggő paneljén maradnak ki sávok. A háttéranyag sávonként rögzíti a határokat és a hibamutatókat.

**Adat- és kódelérhetőség, szoftverállapot.** A beágyazott forráskód és a nyers mérési adatok a Knorr-Bremse megállapodása alapján zárt kezelésűek, ezért a mellékletben nem szerepelnek, a feldolgozási eljárások a zárt adatokon megismételhetők. Az ECU-szoftver fordítója a HighTec TriCore GCC 4.6.6.1. A MIL-projekt szenzor nélküli ágát a 12 soros indulási pólusteszt egészíti ki (9.6.2. alfejezet). Az első mérési sor a $2\ \text{ms}$-os lassú szögcsatornájú és $100\ \mu\text{s}$-os gyors csatornájú alapfelvételeket, az ellenőrző méréssorozatok pedig a szoftverfinomításokat és a $265\ \text{A}$ / $-195\ \text{A}$, illetve a véglegesített szoftverben $280\ \text{A}$ / $-205\ \text{A}$ helyreállítási áramhatárt (12-2. táblázat) tartalmazó, $100\ \mu\text{s}$-os gyors szögtelemetriájú felvételeket jelölik.

## 12.3. Kiegészítő módszertani és szimulációs ábrák, táblázatok

A 12-1. ábra a két mérési adatút eredetét szemlélteti. A teljes fluxustérképes becslő kilencpontos dinamikus HFI-profiljának idősorait a 12-2. ábra, a terheléses HFI-próbák munkapontjait és minősítését a 12-1a. és 12-1b. táblázat közli. A 12-2–12-4. táblázat a beágyazott becslő kalibrációját, végrehajtási sorrendjét és tervezési döntéseit, a 12-5. táblázat az előzetes próbák eredményeit adja meg. Az átváltási rámpák összevetése a 12-3. ábra alapján követhető. A nyolc üzemi profil hibamutatóit a 9-7. ábra, az idődiagramokat a 12-3a. ábra adja meg.

![A kis- és nagyfrekvenciás mérési adatok eredete](<../abrak/figures/chapter9/fig_9_3_lf_hf_measurement_origins.png>)

**12-1. ábra: A nagyfrekvenciás induktivitásmérés és a kisfrekvenciás fluxusraszter adatútja. Saját ábra.**

![A kilencpontos dinamikus HFI-profil teljes idősorai](<../abrak/figures/chapter9/fig_9_21_nine_point_hfi_time_series.png>){width=88%}

**12-2. ábra: A kilencpontos dinamikus HFI-profil fordulatszáma, nyomatéka és villamos szöghibája az első tekercsrendszeren.**

**A terheléses HFI-próbák munkapontsorrendje.** Minden munkapont $0{,}6\ \text{s}$-ig tartott, így a $k$-adik pont kezdete a futás kezdetétől $(k-1)\cdot0{,}6\ \text{s}$. A pont elején a rámpa az előző kérésről a táblázatban megadott fordulatszám- és nyomatékértékre vezet. A megfelelési oszlopokban az első érték a felharmonikusok nélküli, a második a három felharmonikussal végzett futás (9.8) szerinti helyzetbecslői minősítése. A kért jelek és a pontonkénti szöghibák a 9-10a. ábrán szerepelnek, a három felharmonikusos rámpasorozat két $-20\ \text{N}\,\text{m}$-es állóhelyzeti pontján megfigyelt nyomatékmodell-eltérést a 9.6.2. alfejezet külön tárgyalja.

**12-1a. táblázat: A zajos állóhelyzeti és a kilencpontos irányváltási HFI-próba munkapontjai. Mindkét próba rámpaideje $0{,}2\ \text{s}$.**

| Próba | Pont | Fordulatszám-kérés [min⁻¹] | Nyomatékkérés [N m] | Megfelelt, 0 / 3 felh. |
|:---|:---:|---:|---:|:---:|
| Zajos állóhelyzeti | 1 | 0 | 0 | nem / igen |
|  | 2 | 0 | +5 | igen / igen |
|  | 3 | 0 | +20 | nem / igen |
| Irányváltási | 1 | 0 | 0 | igen / igen |
|  | 2 | 0 | +5 | igen / igen |
|  | 3 | 0 | +20 | igen / igen |
|  | 4 | +400 | +20 | igen / igen |
|  | 5 | −400 | +20 | nem / igen |
|  | 6 | 0 | −20 | igen / igen |
|  | 7 | +400 | −20 | igen / igen |
|  | 8 | −400 | −20 | igen / igen |
|  | 9 | 0 | 0 | igen / igen |

**12-1b. táblázat: A 34 pontos HFI-rámpasorozat munkapontjai és minősítése. Az első két, állóhelyzeti pont után ugyanaz a 16 célértékpár szerepel mindkét rámpaidővel.**

| Pont, 0,1 s | Pont, 0,2 s | Fordulatszám-kérés [min⁻¹] | Nyomatékkérés [N m] | Megfelelt 0,1 s-nál, 0 / 3 felh. | Megfelelt 0,2 s-nál, 0 / 3 felh. |
|:---:|:---:|---:|---:|:---:|:---:|
| — | 1 | 0 | 0 | — | igen / igen |
| — | 2 | 0 | +5 | — | igen / igen |
| 3 | 19 | +400 | 0 | igen / igen | igen / igen |
| 4 | 20 | 0 | 0 | igen / igen | igen / igen |
| 5 | 21 | −400 | 0 | nem / igen | igen / igen |
| 6 | 22 | 0 | 0 | igen / igen | igen / igen |
| 7 | 23 | 0 | +20 | igen / igen | igen / igen |
| 8 | 24 | 0 | 0 | igen / igen | igen / igen |
| 9 | 25 | 0 | −20 | igen / igen | igen / igen |
| 10 | 26 | 0 | 0 | igen / igen | igen / igen |
| 11 | 27 | +400 | +20 | igen / igen | igen / igen |
| 12 | 28 | 0 | 0 | igen / igen | igen / igen |
| 13 | 29 | −400 | −20 | igen / igen | igen / igen |
| 14 | 30 | 0 | 0 | igen / igen | igen / igen |
| 15 | 31 | +400 | −20 | igen / igen | igen / igen |
| 16 | 32 | 0 | 0 | igen / igen | igen / igen |
| 17 | 33 | −400 | +20 | igen / igen | igen / igen |
| 18 | 34 | 0 | 0 | igen / igen | igen / igen |

**12-2. táblázat: A továbbfejlesztett helyzetbecslő fő kalibrációs paraméterei.**

| Modul | Paraméter | Jelölés | Érték | Fizikai szerep és méretezési alap |
|:---|:---|:---:|:---:|:---|
| **Koordinátor** | Feszültség-időablak súlya | $w_u$ | $0{,}568$ | Az újabb PWM-feszültség súlya az $51{,}8\ \mu\text{s}$-os GTM–ADC mintavételhez |
| **Koordinátor** | Alsó / felső váltási küszöb | $\omega_{\mathrm{low}}$, $\omega_{\mathrm{high}}$ | $300$ / $400\ \text{min}^{-1}$ | SMO $\leftrightarrow$ HFI váltási hiszterézis ($125{,}66 / 167{,}55\ \text{rad/s}$) |
| **Koordinátor** | Átváltási előtöltés | $N_{\mathrm{warm}}$ | $8$ ciklus ($0{,}8\ \text{ms}$) | Visszaváltáskori HFI-pufferfeltöltés $\omega_{\mathrm{low}}$ alatt |
| **Koordinátor** | SMO-szögugrás határa | $\Delta\theta_{\max}$ | $30{,}0^\circ$ | Egyciklusos SMO szögugrás-korlát a HFI-újrazáráshoz vagy SMO-előtöltéshez |
| **HFI** | Vivőamplitúdó | $U_{\mathrm{inj}}$ | $5{,}0\ \text{V}$ | A $-2{,}5\ \text{kHz}$-es forgó vivő amplitúdója (első 2 ciklusban $2{,}5\ \text{V}$) |
| **HFI** | Jelölttávolság | $\delta$ | $5{,}0^\circ$ | A két keresőtáblás szögjelölt ($\theta_0\pm\delta$) félátfogása ($0{,}0873\ \text{rad}$) |
| **HFI** | Érzékenységi kapu és normálás | $S_{\min}$, $S_{\mathrm{lim}}$, $S_{\mathrm{ref}}$ | $0{,}12$, $0{,}70$, $0{,}45\ \text{rad}^{-1}$ | Minimális irány-érzékenységi kapu ($\mathcal C$) és hibajel-normálási határok |
| **HFI** | Arányos / integrális / gyorsulási erősítés | $K_P$, $K_I$, $K_A$ | $220$, $15\,000$, $10\,000$ | Ütemezett harmadrendű PLL-erősítések (befogáskor $400$, $35\,000$, $10\,000$) |
| **HFI** | Befogási / újrakeresési hibaküszöb | $e_{\mathrm{lock}}$, $e_{\mathrm{unlock}}$ | $0{,}015$ / $0{,}105\ \text{rad}^{-1}$ | Behúzás $\leftrightarrow$ követés normált hibaküszöbei |
| **HFI** | Modellköltség küszöbe | $J_{\mathrm{lock}}$ | $0{,}028$ | Belépési modellköltség-küszöb (kilépési határ: $4 J_{\mathrm{lock}}=0{,}112$) |
| **HFI** | Pólusfordítás küszöbe | $\eta_{\mathrm{pol,flip}}$ | $0{,}004$ | A 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ pólusteszt fordítási küszöbe |
| **SMO** | Áramderivált-csillapítás | $\gamma_{\mathrm{SMO}}$ | $0{,}25$ | Forgórendszerbeli áramderivált súlyozása a (8.27)–(8.28) feszültségmodellben |
| **SMO** | Áramhiba-határréteg | $\varepsilon$ | $8{,}3\ \text{A}$ | Az implicit Super-Twisting simított határréteg-szélessége |
| **SMO** | Super-Twisting erősítések | $K_1$, $K_2$ | $4{,}4\ \text{V}/\sqrt{\text{A}}$, $41\,441\ \text{V/s}$ | Super-Twisting gyökös és integrális erősítések |
| **SMO** | Detektorlépés | $\delta_s$ | $0{,}33^\circ$ | Véges differenciás keresőtáblás feszültségérzékenység lépésköze ($\|\mathbf s\|>0{,}1\ \text{V/rad}$) |
| **SMO** | Arányos és integrális PLL-erősítés | $K_{P,\mathrm{S}}$, $K_{I,\mathrm{S}}$ | $209\ \text{s}^{-1}$, $55\,674\ \text{s}^{-2}$ | Nagy sebességű PI-PLL erősítések ($\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$, mechanikai fordulatszámban $6000\ \text{min}^{-1}$) |
| **Koordinátor** | Helyreállítási áramhatár | $I_{\mathrm{rec,max}}$, $i_{d,\mathrm{rec,min}}$ | $280$ / $-205\ \text{A}$ | A véglegesített mérés áramvédelmi küszöbei (korábbi: $250 / -185\ \text{A}$, illetve $265 / -195\ \text{A}$) |

**12-3. táblázat: A $100\ \mu\text{s}$-os gyors megszakítási ciklus végrehajtási sorrendje.**

| # | Eljárás | Tekercs | Művelet és adatkapcsolat |
|:---:|:---|:---:|:---|
| **1.** | Mérési adatok beolvasása | Közös | Ciklusfrissítési jelző törlése, fázisáramok és 1 referencia-szögminta beolvasása ($>500\ \text{min}^{-1}$ felett a második szinkron soros szögolvasás elmarad) |
| **2.** | Cikluskezdeti pillanatkép | Első | Belépéskor alaphelyzetbe állítás $(0\ \text{rad}, 0\ \text{rad/s})$-ra, majd a szög, a sebesség és a nyomatékengedély rögzítése mindkét tekercsrendszer számára |
| **3.** | Szögadatok előállítása | Első | Az előző ciklus végén előállított $\theta_{H1}$ és a hozzá tartozó $\sin/\cos$ értékek átvétele a mezőorientált szabályozáshoz |
| **4.** | Megfigyelőfrissítés | Első | Áramtár léptetése, az aktív becslő számítása és az inaktív ág előtöltése, majd az állapotgép és a $\Delta\theta_{\mathrm{diag}}$ frissítése |
| **5.** | Áramszűrés és áramszabályozás | Első | Kétpontos FIR vivőkioltás ($\mathbf i_{\mathrm{clean}}$), $dq$ PI-szabályozás és előrecsatolás. A pólusmegerősítés lezárásáig $\mathbf i_{\mathrm{ref}}=\mathbf 0,\ \omega_{\mathrm{ctrl}}=0$ |
| **6.** | Közvetlen $\alpha\beta$ injektálás és moduláció | Első | Inverz Park-transzformáció után a vivő és a $\pm\hat d$ pólusimpulzus közvetlen hozzáadása az $\alpha\beta$ feszültséghez, mentés az $\mathbf u_0$ tárba, majd SVPWM holtidő-kompenzációval |
| **7.** | Követő tekercsrendszer szabályozása | Második | A közös pillanatképből képzett $\theta_{H2}$, saját áramtár és szinkronizált, elforgatott $\alpha\beta$ vivőlépés használata, külön megfigyelőhívás nélkül |

**12-4. táblázat: Tervezési válaszok a kiinduló helyzetbecslő korlátaira.**

| # | Ág | A kiinduló eljárás korlátja | A továbbfejlesztett teljes fluxustérképes architektúra megoldása | Egyenlet / Alfejezet |
|:---:|:---:|:---|:---|:---:|
| **1.** | HFI | $k_H=1-L_{dd}/L_{qq}$ eltűnik vagy előjelet vált nagy terhelésen | Teljes $2\times 2$-es $\mathbf L_{dq,\mathrm{obs}}(\mathbf i_{dq})$ mátrixos 3-intervallumos áramválasz-predikció két szögjelöltre ($\theta_0\pm 5^\circ$) és skálafüggetlen LS-illesztés | (8.18)–(8.21), 8.3.2–8.3.3. |
| **2.** | HFI | Téves zárás izotróp tartományban ($\rho_L\to 0$) | Explicit irány-érzékenységi mérték ($S$), kapuzás ($S > S_{\min}=0{,}12\ \text{rad}^{-1}$) és szűrt érzékenységi hiszterézis | (8.21)–(8.23), 8.3.3. |
| **3.** | HFI | Maradó szöghiba kereszttelítődés és horony-felharmonikusok miatt | Súlyozott kereszttag-korrekcióval és nagyfrekvenciás elforgatással kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ + közös középponti áramú és középszögű 6. felharmonikus közvetlenül a prediktorban | (8.4)–(8.8), 8.1.2–8.1.3. |
| **4.** | HFI | $\hat\theta_H$ és $\hat\theta_H+\pi$ felcserélődése, $52\ \text{ms}$-os zavarérzékeny impulzusteszt | Kezdeti $\pm 45^\circ$-os $q$-tengelyi nyeregpont-kiléptetés, behúzás végi integrátor-nullázás, szinkronizált 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ impulzus, nyomatékzár és fésűszűrt energia-aszimmetria ($\eta_{\mathrm{pol}}$) | (8.15), (8.24)–(8.26), 8.3.1, 8.3.4–8.3.5. |
| **5.** | SMO | A differenciális $L_{dd},L_{qq}$ értékek behelyettesítése konstans induktivitású EEMF-egyenletbe | Középponti, teljes fluxustérképes nem-ohmos feszültségmodell $\mathbf v(\theta_c)$ ($0{,}25$-ös forgórendszerbeli $\dot{\mathbf i}_{dq}$ csillapítással) és a $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}=\mathbf P\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf P^T$ álló rendszerű induktivitásmátrix | (8.27)–(8.28), 8.4.1. |
| **6.** | SMO | Az $\mathbf e$ és az aktív fluxus iránya eltér, külön $\vartheta_{\mathrm{flux}}$ táblakorrekció | A megfigyelt $\mathbf v_{\mathrm{obs}}$ közvetlen összevetése a $\mathbf v(\theta_c\pm 0{,}33^\circ)$ véges differenciás keresőtáblás fázisdetektorral | (8.34), 8.4.3. |
| **7.** | SMO | Állandó $R_s^r=3{,}75\ \text{m}\Omega$ miatti hőmérsékletfüggő feszültséghiba | A 6. fejezetben azonosított, hőmérséklet-kompenzált $R_\Sigma(T)$ ellenállásmodell közvetlen használata mindkét megfigyelőben | (8.18), (8.31), 8.3–8.4. |
| **8.** | SMO | SVPWM előtti feszültségparancs bemenet és mintavételi fázishiba | Közvetlen $\alpha\beta$ feszültséginjektálás és tárolás (MIL-ben SVPWM utáni kitöltésvisszaszámítás) és $w_u=0{,}568$ időbeli feszültség-súlyozás | (8.11)–(8.12), 8.2.3. |
| **9.** | SMO | Az $1/k_s=1000\ \text{A}$ simítási sáv és az explicit Euler-integrátor fázis-/amplitúdóhibája | LPF nélküli implicit trapéz-megfigyelő (0. lépés + $1\times$ Newton), normatartó Cayley-forgatású $\mathbf z_r$ integrátorral | (8.29)–(8.33), 8.4.2. |
| **10.** | Váltás | Minőségkapu nélküli, pusztán időzítőre épülő $5\ \text{ms}$-os áttűnés | 8-állapotú koordinátor, vivőmentes Cayley-előforgatású SMO-előtöltés, HFI→SMO átadási vivőkioltás, 8 ciklusos szűrő-inicializált előtöltés és $>30^\circ$ ugrásvédelem | (8.31), (8.36)–(8.38), 8.5.1–8.5.2. |
| **11.** | Váltás | Kevert szögből képzett sebességlökés és PI-szabályozó tranziens | Korlátozott PI-sebesség, kétpontos FIR vivőkioltás, dinamikus irányváltási PLL-erősítés és szabályozói koordinátakeret-váltás | (8.10), (8.24), (8.35), 8.2.2, 8.3.4. |
| **12.** | Ütem | A két tekercsrendszer és a kétszeres SMO-hívás időzítési kétértelműsége | Cikluskonzisztens cikluskezdeti pillanatkép. Az első tekercsrendszerben számított, a második által követett szög és ágválasztás | (8.9), 12-3. táblázat, 8.2.1. |

**12-5. táblázat: A kiinduló helyzetbecslő előzetes MIL-próbáinak eredményei (9.5. alfejezet).** A HFI- és SMO-munkapontok értékelési ablaka $0{,}4\ldots0{,}5\ \text{s}$, az átváltási rámpáé $0\ldots2{,}2\ \text{s}$. A gondolatjel a nem közölt értékeket jelöli.

| Eset és hurok | Szöghiba RMS [°] | Tengelyhiba RMS [°] | Sebességhiba RMS [min⁻¹] | Nyomatékkövetési hiba RMS [N m] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|---|---:|---:|---:|---:|---:|---:|
| HFI, állóhelyzet, nyílt | 3,336 | — | 6,420 | 0,014 | — | — |
| HFI, 100 min⁻¹, +5 N m, nyílt | 179,205 | 0,995 | 6,339 | 0,532 | 100,929 | 5,532 |
| HFI, 100 min⁻¹, +5 N m, zárt | 152,941 | 27,079 | — | — | 99,234 | −4,643 |
| SMO, 1000 min⁻¹, +5 N m, nyílt | 0,383 | — | 1,510 | 0,505 | 1000,884 | 5,505 |
| SMO, 1000 min⁻¹, +5 N m, zárt | 0,472 | — | — | — | 1000,881 | 5,485 |
| Terheletlen átváltási rámpa, nyílt | 10,791 | — | 13,553 | 1,129 | — | — |
| Terheletlen átváltási rámpa, zárt | 10,838 | — | 13,731 | 1,047 | — | — |

![A HFI–SMO rámpapróbák villamos szöghibája forgásirány, terhelés és rámpameredekség szerint](<../abrak/figures/chapter9/fig_9_hybrid_ramp_matrix.png>)

**12-3. ábra: Az átváltási rámpák teljes profilra számított villamos RMS-szöghibája a rámpameredekség és a visszacsatolás módja szerint. A szürke cella numerikus leállást jelöl.**


![A nyolc üzemi profil fordulatszám-, nyomaték- és szöghibagörbéi nyílt és zárt hurokban](<../abrak/figures/chapter9/fig_9_operating_profile_timeseries.png>){width=100%}

**12-3a. ábra: A kiinduló becslő nyolc üzemi profiljának tényleges fordulatszáma, össznyomatéka és villamos szöghibája. Egy sor három paneljén az időskála közös, a függőleges skálák próbánként eltérnek. A szöghiba a $[-180^\circ,180^\circ)$ tartományban látható. A görbék az archivált szimulációs ábrákból származnak. A terhelt átváltás zárt hurkú futása $7{,}13\ \text{s}$-nál leállt, erről nincs mentett idődiagram.**

## 12.4. A próbapadi referenciajelek értelmezési korlátai

A rendelkezésre álló felvételekben a szögreferencia és a feszültség–áram mintapárok fizikai mintavételi időpontja külön nem azonosítható. Az első gyors ellenőrző hibrid felvételen a $+4000$ és $-4000\ \text{min}^{-1}$ körüli átlagos SMO-szöghiba félösszege $-0{,}29^\circ$, félkülönbsége $-0{,}21^\circ$. Az utóbbi nagysága mintegy $2{,}2\ \mu\text{s}$ időeltolásnak felel meg (10.2. alfejezet). Ez a szöghiba előjel szerinti felbontása. A referencia és a becslő időzítési hozzájárulásának elkülönítéséhez szinkronizált szög-, áram- és PWM-adatok, valamint egymástól függetlenül változtatott fordulatszám és terhelés szükséges.

A nyomatékkövetés értékelése a korrigált terhelőgép-nyomaték állandósult ablakaira vonatkozik (12.5. függelék). A két tekercsrendszer között közel fele-fele arányú megosztás adódott ($\lvert I_{q1}-I_{q2}\rvert<0{,}3\ \text{A}$). A nyomatékmérő lánc független hitelesítéséhez a két tekercsrendszert külön és együttesen terhelő, közös időalapú vizsgálat szükséges.

## 12.5. A hidegindítási felvétel részletes eredményei

A 10.5. alfejezet összesítése a tizenkét jelenetes hidegindítási és üzemmódváltási alapfelvételen alapul. A jeleneteket az automatizált tesztszkript rögzíti, amelynek a felvétel utáni változata újabb a felvételkor futónál: a munkaponttáblák azonosak, az engedélyezési jelzők kezelése eltérhet. Az engedélyezési él a fő állapotgép kikapcsolt állapotból való kilépése, a szenzor nélküli visszacsatolás kezdete a szenzoros szöget kiválasztó jelzőbit nullára váltása, mindkettő $2\ \text{ms}$ felbontású. A hibajelzéseket a gyors, $100\ \mu\text{s}$-os csoport adja: az ugrásindítási és a helyreállítási hibajelzés külön értékkel szerepel (12-4. ábra). A lassú csoportban a $3\ \text{ms}$-nál nagyobb mintaközök időaránya $0{,}23\%$. A gyors csoportban nincs hézag.

![A hidegindítási felvétel három jelenetének kezdeti szakasza](<../abrak/figures/chapter10/fig_10_8_coldstart_polarity_and_recovery.png>){width=88%}

**12-4. ábra: Villamos szöghiba és koordinátorállapot a hidegindítási felvétel 1., 2. és 10. jelenetének első $120\ \text{ms}$-ában. Narancssárga a szenzoros, kék a szenzor nélküli visszacsatolás. A szaggatott vonal a hibakód megjelenését jelzi.**

Az 1. jelenetben (a) a becsült szög a szenzor nélküli visszacsatolás bekapcsolása után mintegy $10\ \text{ms}$-ig közel $180^\circ$-kal eltért, majd a zárolás pillanatában $-15^\circ$ környékére ugrott, és hozzávetőleg $50\ \text{ms}$ alatt a $\pm5^\circ$-os sávba simult. A 2. jelenetben (b) a hiba kezdetben szintén közel $180^\circ$ volt, mintegy $38\ \text{ms}$ után haladt át a nulla körüli értéken, és $-55^\circ$-os átlendülés után, az SMO-követési állapot $68\ \text{ms}$-os zárolását követően állt be. A hibakód $41\ \text{ms}$-nál jelent meg. A 10. jelenetben (c) a $+94^\circ$ kezdeti hiba $10\ \text{ms}$ alatt nulla közelébe csökkent, majd a HFI-állapot $46\ \text{ms}$-os zárolásáig $-25^\circ$ és $+5^\circ$ között maradt (12-5. ábra és 12-6. táblázat).

![Első zárolási idő és RMS-szöghiba a hidegindítás tizenkét jelenetében](<../abrak/figures/chapter10/fig_10_cold_start_scene_comparison.png>)

**12-5. ábra: A hidegindítási alapfelvétel jelenetenkénti első zárolási ideje, valamint a B és C szakasz zárolás utáni RMS-szöghibája. A csillag az SMO és a HFI közötti előtöltést jelöli.**

Az 1. jelenetben öt szenzor nélküli minta szöghibája lépte át a $90^\circ$-ot. A 11. jelenet kikapcsolt harmonikus korrekcióval futott.

**12-6. táblázat: A hidegindítási felvétel jelenetenkénti kiegészítő mutatói. A kezdeti hiba az engedélyezés utáni első naplózott mintához tartozik, amikor a szenzoros visszacsatolás még aktív. A C szakasz mutatói a teljes szakaszra, a $\Delta M$ (a javított terhelőgép-nyomaték és a kért nyomaték különbsége) és az $I_q$ a második munkapont állandósult ablakára vonatkoznak.**

| Sz. | $M_1\to M_2$ [N m] | Kezdeti hiba [°] | Hiba-kód | C átlag / max. [°] | $\Delta M$ [N m] | $I_q$ [A] |
| --- | --- | ---: | --- | --- | ---: | ---: |
| 0 | 0 → 10 | −7,2 | – | 0,42 / 4,57 | −0,18 | 71,8 |
| 1 | 5 → 15 | −166,0 | – | 0,77 / 5,78 | −0,11 | 105,6 |
| 2 | 5 → 5 | −91,3 | ugrásindítási, helyreállítási | 2,74 / 3,94 | −0,13 | 35,5 |
| 3 | 0 → 10 | 1,8 | – | 3,47 / 5,99 | −0,11 | 70,2 |
| 4 | 5 → 20 | 130,8 | – | 3,94 / 5,88 | −0,24 | 145,5 |
| 5 | −5 → −15 | −99,4 | – | −3,89 / 5,63 | +0,14 | −106,4 |
| 6 | 15 → 20 | −172,3 | – | 3,74 / 5,49 | −0,23 | 146,9 |
| 7 | −15 → −15 | 31,6 | – | −4,51 / 12,29 | +0,13 | −105,9 |
| 8 | 10 → 10 | 3,3 | – | 1,98 / 7,76 | −0,07 | 69,7 |
| 9 | 10 → 10 | 3,6 | – | 3,72 / 5,37 | −0,10 | 71,2 |
| 10 | 10 → 20 | 94,3 | ugrásindítási, helyreállítási | 5,67 / 16,11 | −0,41 | 144,8 |
| 11 | 10 → 10 | 3,2 | – | 3,80 / 5,03 | −0,15 | 70,4 |

A 12-6. táblázatban a 4–6. jelenet nagy kezdeti hibája nem polaritáshibás indulást jelent: ezekben a jelenetekben a szenzor nélküli visszacsatolású szakaszban egyetlen minta sem haladta meg a $90^\circ$-ot. A terhelőgép nyomatékjelének CANape-beli konverziós tényezője a felvételen a valós érték fele volt. A táblázat a kétszeres tényezővel javított jelet használja. A javított nyomaték a második munkapontban a kért érték $97{,}5\ldots 99{,}3\%$-a, vagyis nagysága jelenetenként $0{,}07\ldots 0{,}41\ \text{N}\,\text{m}$-rel ($0{,}7\ldots 2{,}5\%$-kal) marad el a kérttől. Az ECU-kéréssel való egyezés a javított tényezőt támasztja alá, de független kalibrációt nem helyettesít, és a $6\ \text{ms}$-os CAN-mintavétel miatt csak az állandósult ablak átlagára érvényes.

## 12.6. Az állóhelyzeti indulás részletes eredményei a kezdeti rotorszög függvényében

Az alapváltozatot $16$ kezdeti villamos szögön vizsgáltam: $0^\circ\ldots330^\circ$ között $30^\circ$-onként, továbbá $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$ szögnél. A becslő kezdőszöge minden futásban $0^\circ$ volt. A szimulátor a rotor beállított kezdőszögét $0{,}1^\circ$ tűréssel ellenőrizte. A motor felharmonikus fluxustagokat, a becslő átlagos fluxustáblákat használt, hozzáadott áramzaj nélkül. A terheletlen indulás az alapváltozattal $9/16$ szögön sikerült (9-10. ábra).

A rövid javított profil a hét sikertelen szögön, négy kontrollszögön ($0^\circ$, $45^\circ$, $270^\circ$, $300^\circ$) és egy kiegészítő szögön ($135^\circ$) futott. Mind a $12$ indulás sikerült. A teljes, $1{,}6\ \text{s}$-os javított profil a hét sikertelen szöget és a $0^\circ$, $45^\circ$, $270^\circ$ kontrollt vizsgálta. Mind a tíz esetben sikerült az indulás és pozitív volt a fizikai átlagnyomaték a terhelt lépcsőn. A $20\ \text{N}\,\text{m}$-es kéréshez képest négy szögön ($45^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) és a $60^\circ$-os alapfutásban $21{,}52\ldots 21{,}92\ \text{N}\,\text{m}$-es átlagnyomaték adódott $<0{,}7^\circ$-os szöghiba mellett, ami a nemlineáris, szögfüggő fluxustérkép és a referenciagenerátor eltéréséből ered. A 12-6. ábra ezt a tíz teljes futást a hat további kezdőszög alapfutásával együtt mutatja.

![A pólusmegerősítés ideje, a szöghiba és az átlagnyomaték a kezdeti rotorszög függvényében](<../abrak/figures/chapter9/fig_9_initial_angle_diagnostics.png>)

**12-6. ábra: Az alapfutások és a javított teljes profil HFI-indulási mutatói az első tekercsrendszeren.**

**Az ellentétes pólusú költségellenőrzés nélküli ablációs vizsgálat.** A 9.6.2. alfejezet MIL-jelöltjének $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ költségellenőrzését külön ablációs sorozat vizsgálta (12-7. ábra, 12-8. ábra és 12-7. táblázat). Költségellenőrzés nélkül hét kezdőszögön a becslés a fordított pólus közelében maradt ($162{,}3^\circ\ldots 180{,}0^\circ$ legnagyobb hiba). Hat esetben a $\pm90^\circ$-ra visszahajtott újrairányítás a fordított pólusra állította a becslőt. A $180^\circ$-os esetben nem történt újrairányítás. A szűrt költség ($0{,}0059\ldots 0{,}53$) egyik esetben sem csökkent a $0{,}005$-ös zárolási küszöb alá. Kiegészítő diagnosztikai futások a három kritikus szögön ($90^\circ$, $150^\circ$, $180^\circ$) azt mutatták, hogy a hiba a szimulált motor átlagos fluxustábláival (felharmonikusok nélkül, $161{,}0^\circ\ldots 175{,}8^\circ$ legnagyobb hibával) és $0{,}1\ \text{A}$ effektív értékű fázisáram-zajjal ($164{,}5^\circ\ldots 179{,}9^\circ$) is fennáll, a becslőt a valós szögről indítva viszont a $90^\circ$-os és $180^\circ$-os eset hibátlanul beáll ($3{,}09^\circ$ és $1{,}42^\circ$ csúcshiba, $22{,}3$ és $22{,}7\ \text{ms}$ póluszárolás). A költségellenőrzéssel az első újrairányítás ($3\ \text{ms}$-nál) közvetlenül a valós északi pólusra fordít, így az alapváltozat mind a hét sikertelen kezdőszögén teljesül a szögkövetési és pólusmegerősítési feltétel.

![Állóhelyzeti indulás jelei](<../abrak/figures/chapter9/fig_9_21b_startup_failure_signals.png>){width=95%}

**12-7. ábra: Az állóhelyzeti HFI-indulás első $60\ \text{ms}$-a pólus-helyreállítás és hozzáadott áramzaj nélkül. A $270^\circ$-os indulás sikeres. $90^\circ$-nál a fordított pólus fennmarad, $105^\circ$-nál ismétlődő újrairányítás következik be. A zárolási küszöb $0{,}005$.**

![Pólus-helyreállítás hatása](<../abrak/figures/chapter9/fig_9_21c_startup_fix_candidate.png>){width=90%}

**12-8. ábra: Az állóhelyzeti HFI-indulás $0{,}6\ \text{s}$-os idősorai négy kezdőszögnél, pólus-helyreállítással és nélküle, hozzáadott áramzaj nélkül. A pontozott vonal a $0{,}005$-os zárolási küszöböt jelöli. Főállapotok: $0$ indulás, $1$ normál üzem, $4$ hiba.**

**12-7. táblázat: A hét kritikus kezdőszög és a $270^\circ$-os kontroll az alapváltozatban és a továbbfejlesztett indulási pólus-helyreállítással (névleges táblák, hozzáadott áramzaj nélkül). Az újrairányítás előtti és utáni szög a $3\ \text{ms}$-nál rögzített HFI-becslés. A javított változat szöghibája a $0{,}6\ \text{s}$-os indulási profil, az átlagnyomaték a teljes $1{,}6\ \text{s}$-os profil $20\ \text{N}\,\text{m}$-es szakaszának értéke.**

| Kezdőszög [°] | Alapváltozat: újrairányítás előtte → utána [°] | Alapváltozat: átlagnyomaték [N m] | Javított változat: újrairányítás előtte → utána [°] | Javított változat: legnagyobb szöghiba [°] | Javított változat: átlagnyomaték [N m] |
|---|---|---|---|---|---|
| 90 | 340,5 → 270,0 | 0,00 | 340,5 → 90,0 | 3,19 | 21,52 |
| 105 | 329,8 → 285,0 | 0,00 | 329,8 → 105,0 | 3,35 | 21,46 |
| 120 | 329,7 → 300,0 | 0,00 | 329,7 → 120,0 | 1,06 | 20,61 |
| 150 | 342,7 → 330,0 | 0,00 | 342,7 → 150,0 | 1,00 | 20,01 |
| 180 | nincs újrairányítás | 0,00 | 359,7 → 179,7 | 1,81 | 20,13 |
| 210 | 11,5 → 30,0 | 0,00 | 11,5 → 210,0 | 0,93 | 21,02 |
| 240 | 23,7 → 60,0 | 0,00 | 23,7 → 240,0 | 2,30 | 21,68 |
| 270 (kontroll) | 344,7 → 270,0 | 21,52 | 344,7 → 270,0 | 3,06 | 21,52 |

## 12.7. Kiegészítő próbapadi statisztikák és az automatikus hangolás konvergenciája

Az alfejezet a 10. fejezetben nem részletezett próbapadi adatokat összesíti: a próbapad áttekintő fényképét (12-9. ábra), öt alapfelvétel közös szöghiba- és átváltási statisztikáját, a fordulatszám- és terhelésfüggő szöghibát, az alapfelvételekből adódó szoftverfinomításokat és a $100\ \mu\text{s}$-os ellenőrző méréssorozatok eredményeit, valamint a paraméterazonosító (automatikus hangoló) futások konvergenciáját. A szöghiba a 10.1.2. alfejezet szerinti TLE5014 referenciához viszonyított, körszöghelyesen számított diagnosztikai érték. Kizárólag olyan minták szerepelnek benne, amelyeknél a szenzoros szögvisszacsatolás ki volt kapcsolva. Az első méréssorozat 38 alapfelvételében a szögcsatornát tartalmazó lassú csoport mintavételi ideje $2\ \text{ms}$, a gyors csoporté $100\ \mu\text{s}$ volt, ezért az alapfelvételeken az átváltások vizsgálata $2\ \text{ms}$-os mintapárokra korlátozódik.

**A mérőeszközök.** A nyomatékot Kistler 4503B sorozatú nyomatékmérő szolgáltatta, a szögreferencia az Infineon TLE5014SP16D mágneses szögadó (jellemzőiket a 10.1.2. alfejezet adja).

![A próbapad fényképe](<../abrak/figures/chapter10/fig_10_1b_test_bench_overview_photographs.png>)

**12-9. ábra: A próbapad nyitott védőburkolattal. Középen az EPS-motor és vezérlőegysége, kétoldalt a terhelőgépek és a nyomatékmérők.**

### 12.7.1. Az öt alapfelvétel közös szöghiba- és átváltási statisztikája

Az öt alapfelvétel a teljes üzemi tartományú rövid hibrid profil, a kibővített csatornakészletű hosszú hibrid profil, a nagy sebességű ($\pm 4000\ \text{min}^{-1}$-es) profil, a tizenkét jelenetes hidegindítási alapfelvétel és a $\pm2000\ \text{min}^{-1}$ tartományú profil. A felvételek együtt $509{,}8\ \text{s}$ szenzor nélküli visszacsatolású időt tartalmaznak. Mintasúlyozottan a HFI-ág szöghibájának RMS-értéke $4{,}31^\circ$, az SMO-ágé $3{,}77^\circ$. A HFI- és SMO-állapotú mintákban a hiba egyetlen mintában sem haladta meg a $30^\circ$-ot (a zárolás előtti indulási minták nem szerepelnek benne). A rövid hibrid, a $\pm2000\ \text{min}^{-1}$-es és a hosszú hibrid profil felvételén a hibakódcsatorna végig nulla volt ($414{,}8\ \text{s}$, ebből $409{,}8\ \text{s}$ szenzor nélküli visszacsatolással). A nagy sebességű profil felvételének két hibaepizódja a $t=56{,}1251\ \text{s}$-nál, a szenzoros visszacsatolásra váltáskor jelent meg. A hidegindítási felvétel hibaepizódjait a 10.5. alfejezet, az öt felvétel ágankénti RMS-szöghibáját a 12-10. ábra mutatja.

**12-8. táblázat: Az öt felvétel szenzor nélküli visszacsatolású mintáinak diagnosztikai villamos szöghibája. A cellák értékei sorrendben az RMS, a 95. percentilis és az abszolút maximum.**

| Felvétel | Szenzor nélküli idő [s] | HFI: RMS / p95 / max [°] | SMO: RMS / p95 / max [°] | Átváltási pár |
| --- | ---: | ---: | ---: | ---: |
| Rövid hibrid | 113,2 | 5,17 / 10,59 / 18,3 | 2,66 / 4,92 / 10,2 | 13 |
| ±2000 min⁻¹ | 146,2 | 3,53 / 7,41 / 21,3 | 2,94 / 4,77 / 9,3 | 12 |
| Hosszú hibrid | 150,4 | 3,70 / 7,95 / 21,2 | 3,91 / 6,67 / 27,4 | 17 |
| Nagy sebességű | 57,9 | 6,22 / 12,91 / 19,5 | 5,79 / 10,08 / 24,6 | 7 |
| Hidegindítás | 42,1 | 3,65 / 7,35 / 25,8 | 3,58 / 4,73 / 13,7 | 1 |
| Együtt | 509,8 | 4,31 / 9,20 / 25,8 | 3,77 / 6,76 / 27,4 | 50 |

![A HFI- és SMO-ág diagnosztikai szöghibája az öt alapfelvételben és együttesen](<../abrak/figures/chapter10/fig_10_base_records_branch_rms.png>)

**12-10. ábra: Az öt alapfelvétel szenzor nélküli HFI- és SMO-üzemének RMS-szöghibája. Az alsó sor mintaszámmal súlyozott összesítés.**

Átváltási párnak a közvetlenül szomszédos, HFI- és SMO-követési állapotú, szenzor nélküli visszacsatolású mintapár számít, ha a mintaköz legfeljebb $3\ \text{ms}$. Az $55$ jelölt párból $5$ (a nagy sebességű profilban egy, a hidegindítási felvételen négy) a mintaköz vagy a visszacsatolási mód miatt kizárásra került. A hibaváltozás a két minta szöghibájának körszöghelyes különbsége. Ez a rotor mozgását, a becslő dinamikáját és a referencia időzítését is tartalmazza, a belső szöglökést a $2\ \text{ms}$-os telemetria nem oldja fel (12-9. táblázat).

**12-9. táblázat: Az átváltási párok szomszédos mintái közötti diagnosztikai hibaváltozás irányonként. A medián, a 95. percentilis (p95) és a maximum az abszolút értékre vonatkozik, az átlag előjeles.**

| Irány | Pár | Medián [°] | p95 [°] | Max. [°] | Átlag [°] | Fordulatszám [min⁻¹] |
|---|---:|---:|---:|---:|---:|---|
| HFI → SMO | 29 | 0,56 | 1,23 | 1,51 | +0,08 | −415 … 414 |
| SMO → HFI | 21 | 1,41 | 3,53 | 3,58 | −0,65 | −302 … 300 |

A HFI → SMO párok $i_q=-185{,}7\ldots+188{,}0\ \text{A}$, az SMO → HFI párok $i_q=-107{,}9\ldots+177{,}7\ \text{A}$ között keletkeztek. A mintaközök mediánja $1{,}8\ \text{ms}$, illetve $2{,}3\ \text{ms}$, legnagyobb értékük $2{,}7\ \text{ms}$. A $2^\circ$-ot meghaladó hibaváltozások mind az SMO → HFI irányban fordultak elő, összesen öt párnál.

![12-11. ábra: A rövid hibrid felvétel mérési idősorai](<../abrak/figures/chapter10/fig_10_5_full_validation_test2_and_handover.png>){width=88%}

**12-11. ábra: A rövid hibrid felvétel mérési idősorai. A szöghiba értékelése a visszacsatolási módtól és az üzemi állapottól függ.**

### 12.7.2. Fordulatszámfüggő szöghiba

![Szöghiba a fordulatszám függvényében](<../abrak/figures/chapter10/fig_10_9_bench_speed_and_handover.png>)

**12-12. ábra: (a) A hosszú hibrid felvétel HFI- és SMO-szöghibájának átlaga és szórása $500\ \text{min}^{-1}$-es sávokban ($\lvert i_q\rvert<6\ \text{A}$, legalább 200 minta). (b) Hibaváltozás az öt felvétel átváltási párjain. A vízszintes vonal az abszolút változás mediánja.**

**12-10. táblázat: A hosszú hibrid felvétel terheletlen szakaszának ($\lvert i_q\rvert<6\ \text{A}$) diagnosztikai szöghibája fordulatszámsávonként.**

| Ág | Fordulatszámsáv [min⁻¹] | Átlag [°] | Szórás [°] | RMS [°] | Abszolút maximum [°] |
|---|---|---:|---:|---:|---:|
| HFI | −250 … 250 | 1,87 | 1,87 | 2,64 | 10,69 |
| HFI | 250 … 750 | 0,59 | 1,50 | 1,61 | 7,25 |
| SMO | −4250 … −3750 | 5,10 | 0,84 | 5,17 | 7,49 |
| SMO | −3750 … −3250 | 3,96 | 1,12 | 4,11 | 6,40 |
| SMO | −3250 … −2750 | 2,25 | 1,14 | 2,52 | 4,95 |
| SMO | −2750 … −2250 | 0,33 | 1,04 | 1,09 | 3,02 |
| SMO | −2250 … −1750 | −0,34 | 0,84 | 0,91 | 2,33 |
| SMO | −1750 … −1250 | −0,23 | 0,56 | 0,60 | 1,96 |
| SMO | −1250 … −750 | −0,24 | 0,70 | 0,74 | 1,96 |
| SMO | −750 … −250 | 0,26 | 1,12 | 1,15 | 5,47 |
| SMO | 250 … 750 | −0,54 | 1,22 | 1,33 | 5,96 |
| SMO | 750 … 1250 | 0,04 | 0,73 | 0,73 | 2,66 |
| SMO | 1250 … 1750 | 0,04 | 0,62 | 0,62 | 2,20 |
| SMO | 1750 … 2250 | 0,12 | 0,85 | 0,86 | 2,06 |
| SMO | 2250 … 2750 | −0,47 | 1,02 | 1,12 | 3,07 |
| SMO | 2750 … 3250 | −2,42 | 1,15 | 2,67 | 5,07 |
| SMO | 3250 … 3750 | −4,09 | 1,12 | 4,24 | 6,98 |
| SMO | 3750 … 4250 | −5,19 | 0,85 | 5,25 | 7,43 |

A 12-12. ábra és a 12-10. táblázat alapján az SMO-ág RMS-hibája a $\pm750\ldots\pm2250\ \text{min}^{-1}$ sávokban $0{,}60\ldots0{,}91^\circ$, az átlag $-0{,}34\ldots+0{,}12^\circ$ között marad. A HFI-ág RMS-hibája a $\pm250\ \text{min}^{-1}$ sávban $2{,}64^\circ$, a $250\ldots750\ \text{min}^{-1}$ sávban $1{,}61^\circ$. A $\pm2500\ \text{min}^{-1}$ feletti sebességeknél az SMO-ág átlagos hibája a forgásiránnyal ellentétes előjelű és növekszik: $-5{,}19^\circ$ a $+4000\ \text{min}^{-1}$, $+5{,}10^\circ$ a $-4000\ \text{min}^{-1}$ körüli sávban. A jelenség késleltetés jellegű hibára utal, mivel négy póluspárnál az $5{,}2^\circ$ villamos szögeltérés $4000\ \text{min}^{-1}$-en mintegy $54\ \mu\text{s}$-nak felel meg. A rögzítés utáni elemzés ezt a megfigyelő álló keretbeli integrátorának mezőgyengítés közbeni utánfutásával magyarázza (12.7.4. alfejezet), amely $\pm4000\ \text{min}^{-1}$-en $\pm5{,}14^\circ$ szöghibát és $10{,}12\ \text{A}$ belső áramhibát okozott. A mért $5{,}1\ldots5{,}2^\circ$ ezzel egyezik. A szenzor időzítésének hozzájárulása ezért e felvételből nem választható szét (12.4. függelék).

### 12.7.3. A terhelésfüggő eltolás

A 12-11. táblázat az SMO-ág szöghibáját az $500\ldots2500\ \text{min}^{-1}$ fordulatszám-tartományban az $\lvert i_q\rvert$ szerinti sávokban mutatja a hosszú hibrid profil felvételén. Az utolsó két oszlop a rövid hibrid és a $\pm2000\ \text{min}^{-1}$-es profil felvételének azonos eljárással számított átlaga.

**12-11. táblázat: Az SMO-ág diagnosztikai szöghibája a hosszú hibrid felvételen $500\ldots2500\ \text{min}^{-1}$ között, az $\lvert i_q\rvert$ szerinti sávokban.**

| Áramsáv [A] | Átlag [°] | Szórás [°] | RMS [°] | p95 [°] | Rövid hibrid [°] | ±2000 min⁻¹ [°] |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 … 20 | −0,11 | 0,85 | 0,86 | 1,70 | −0,16 | −0,10 |
| 20 … 60 | +3,25 | 0,65 | 3,31 | 4,36 | +3,02 | +3,13 |
| 60 … 120 | +4,14 | 0,67 | 4,19 | 5,25 | +3,40 | +3,89 |
| 120 … 230 | +7,16 | 1,18 | 7,26 | 9,51 | +4,85 | +4,18 |

![Az SMO előjeles átlagos szöghibája áramsávonként három felvételben](<../abrak/figures/chapter10/fig_10_smo_signed_error_by_current.png>)

**12-13. ábra: Az SMO előjeles átlagos szöghibája $\lvert i_q\rvert$ szerint, $500\ldots2500\ \text{min}^{-1}$ között.**

Pozitív $i_q$ mellett az átlag mindkét forgásirányban pozitív. Negatív $i_q$ mellett a hosszú hibrid profil ebben a fordulatszám-tartományban nem tartalmaz mintát. A sávon belüli szórás $0{,}65\ldots1{,}2^\circ$, vagyis a hiba nagy része sima, a munkaponttal együtt változó eltolás. Az utolsó sáv a hosszú hibrid profilban csak a $25\ \text{N}\,\text{m}$-es, $500\ldots1016\ \text{min}^{-1}$ sebességű munkapontokból ($i_q=168\ldots197\ \text{A}$) áll, a rövid hibrid és a $\pm2000\ \text{min}^{-1}$-es profil legfeljebb $164\ \text{A}$-es árammal érte el ezt a sávot, ezért az áram és a sebesség hatása itt nem választható szét. A terheletlen szakaszon ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le2500\ \text{min}^{-1}$) az SMO-ág szöghibájának átlaga és szórása a hosszú hibrid profilban $-0{,}13^\circ$ és $0{,}94^\circ$ (RMS $0{,}95^\circ$, p95 $1{,}95^\circ$, maximum $5{,}96^\circ$), a $\pm2000\ \text{min}^{-1}$-es profilban $-0{,}11^\circ$ és $0{,}81^\circ$, a rövid hibrid profilban $-0{,}17^\circ$ és $0{,}81^\circ$. Az eltolás három felvételen ismétlődik, a rövid hibrid profil azonban korábbi kódállapotban készült. A mágneses modell, a mérőlánc és a referencia hozzájárulását az adatok nem különítik el.

### 12.7.4. Az alapfelvételek szoftverállapota és a feltárt szoftverfinomítási irányok

A $\pm2000\ \text{min}^{-1}$-es, a hosszú hibrid, a nagy sebességű és a hidegindítási alapfelvétel kiértékeléséből négy szoftveres továbbfejlesztési irány adódott, amelyeket az első méréssorozat alapfelvételei még nem tartalmaztak. Az első finomítás a szenzoros visszacsatolásra történő visszaváltáskor előtölti a sebességszűrőket: a nagy sebességű profil alapfelvételén a $t=56{,}1251\ \text{s}$ pillanatban a szűrt sebesség $900\ \mu\text{s}$-ra nullára esett, ez okozta a két hibaepizódot (helyreállítási hibajelzés). A második finomítás a forgó hajtásból induló szenzor nélküli üzem bekapcsolásakor előtölti mindkét megfigyelőt, és megőrzi az ismert pólust, megszüntetve a forgó indulások nyomatékvesztését és helyreállítási hibajelzését. A harmadik finomítás a megfigyelő integrátorát normamegőrző (Cayley) forgatással vezeti: a rögzítés utáni elemzés szerint az explicit integrátor $\pm4000\ \text{min}^{-1}$-en okozott $\pm5{,}14^\circ$ szöghibát (12.7.2. alfejezet), amelyet a Cayley-forgatás elméletileg $0{,}00^\circ$-ra csökkent. A negyedik vizsgált irány az SMO-beli felharmonikus fluxuskorrekció elhagyását és az áramderivált csillapítását elemezte, mivel a nagy sebességű profil SMO-mintáiban a $\lvert n\rvert<625\ \text{min}^{-1}$, $\lvert i_q\rvert\ge120\ \text{A}$ munkapontokon a hatodik felharmonikus miatt a szöghiba szórása $9{,}04^\circ$ volt ($600\ \text{min}^{-1}$, $15\ \text{N}\,\text{m}$ mellett $4{,}86^\circ$, $1000\ \text{min}^{-1}$, $25\ \text{N}\,\text{m}$ mellett $8{,}79^\circ$). A négy alapfelvétel nem tartalmaz közvetlen verziószámot, ezért a szoftverállapot közvetett bizonyítékokból (memóriacím-kiosztás, állapotgép-kódolás, skalár szögsebesség-jel) határozható meg: két, csak néhány forrássorban eltérő változat egyeztethető össze vele, a későbbi valószínűbb. A rövid hibrid felvétel korábbi változatban készült, ezért összevetése a többivel két szoftverállapotot hasonlít össze.

### 12.7.5. A szoftverfinomítások, a 48 és 35 indításos kezdőszög-sorozatok, valamint a véglegesített ECU-kód $100\ \mu\text{s}$-os igazolása

Az alapfelvételeket két, $100\ \mu\text{s}$-os szög- és állapottelemetriával rögzített ellenőrző méréssorozat követte. Az első sorozat a november 3-i szoftverállapothoz kapcsolódik. A november 10-i sorozathoz használt ECU-változat irányváltáskor módosítja a fáziszárt hurok erősítését. A statikus veremvizsgálat külön nyilvántartott objektumfájlokon alapult.

A két méréssorozat eredményeit a 12-12. táblázat és a 10-4. ábra veti össze. A behúzási időket a 10-6. ábra mutatja. Az állapotváltások száma a szomszédos gyors minták eltérő állapotértékeinek száma, míg az ágváltás a HFI és az SMO közötti teljes átmenet.

1. **Állóhelyzeti kezdőszög-sorozatok ($48/48$ és $35/35$ indítás).** A beállt szöghibát mindkét sorozatban a HFI-követésbe lépést követő $0{,}25$ és $0{,}75\ \text{s}$ közötti mintákból, $|i_q|<6\ \text{A}$ mellett számítva rendre $2{,}04^\circ$ és $1{,}85^\circ$ RMS adódott. A két sorozat teljes HFI-ablakán, a $+10\ \text{N}\,\text{m}$-es lépcsővel együtt $2{,}61^\circ$, illetve $2{,}29^\circ$ volt az RMS.
2. **Tizenkét jelenetes hidegindítási és átkapcsolási ellenőrző felvétel ($80{,}7\ \text{s}$):** A forgó hajtásból induló előtöltéssel **mind a 12 jelenet ($12/12$) a minták $100\%$-ában hibakódmentesen** futott le, megszüntetve az alapfelvétel 2. és 10. jelenetének helyreállítási hibajelzéses epizódjait. A 0. (állóhelyzeti) jelenet $13{,}91\ \text{ms}$, a 11 forgó jelenet ($100\ldots 1500\ \text{min}^{-1}$) egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ (8 ciklus) alatt zárolt, és a zárolás előtti legnagyobb szöghiba is $\le 6{,}5^\circ$ maradt ($90^\circ$ feletti minta nélkül).
3. **46 lépéses hibrid validációs felvételek ($152{,}0\ \text{s}$, illetve $151{,}6\ \text{s}$) és nagy sebességű ($\pm 4000\ \text{min}^{-1}$-es) felvételek ($63{,}4\ \text{s}$, illetve $62{,}9\ \text{s}$):** A hibrid validáció mindkét méréssorozatban a minták $100\%$-ában hibakód nélkül futott le. A véglegesített ECU-kódon ($0$ újrazárási ciklus, összesen $28$ állapotváltás) a HFI szöghiba-RMS-e **$3{,}56^\circ$** ($+1{,}07^\circ\pm 3{,}40^\circ$), az SMO szöghiba-RMS-e pedig az új ECU-változattal $3{,}73^\circ$-ról **$2{,}96^\circ$-ra** ($+1{,}73^\circ\pm 2{,}41^\circ$, csúcs–csúcs $39{,}13^\circ \to 28{,}36^\circ$) csökkent (teljes RMS: **$3{,}33^\circ$**), a $\pm4000\ \text{min}^{-1}$ körüli terheletlen szakaszokon pedig az SMO-hiba **$-0{,}31^\circ\pm 0{,}91^\circ$ ($\text{RMS}=0{,}96^\circ$)** és **$-0{,}15^\circ\pm 0{,}93^\circ$ ($\text{RMS}=0{,}94^\circ$)** lett (a terheletlen fordulatszámfüggést a 10-4. ábra (b) panelje mutatja). A nagy sebességű ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$) mérés a véglegesített kódon ($14$ állapotváltás) **a minták $100{,}0\%$-ában hibakódmentes** lett (az első méréssorozatban átmeneti hibajelzés jelent meg), HFI $\text{RMS}=5{,}72^\circ$, SMO $\text{RMS}=5{,}44^\circ$ értékkel, $\pm 4000\ \text{min}^{-1}$-en pedig $-0{,}36^\circ\pm 0{,}91^\circ$ ($\text{RMS}=0{,}98^\circ$) és $+0{,}11^\circ\pm 1{,}04^\circ$ ($\text{RMS}=1{,}04^\circ$) terheletlen SMO-hibával.
4. **Vezetésiciklus-felvételek ($126{,}1\ \text{s}$, illetve a véglegesített kódon $122{,}1\ \text{s}$, öt próbapadi EPS-kormányzási profil):** Az új felvételen mind az öt profil ($5/5$, 12-12. táblázat) hibakód és újrazárás nélkül futott le. A felvételen $53$ állapotváltás történt a teljes $122{,}1\ \text{s}$ alatt. Az SMO-követésből SMO-befogásba történő közvetlen visszalépés nem jelent meg. A $15$ HFI → SMO váltás $100\ \mu\text{s}$-os szöglökésének mediánja **$0{,}10^\circ$** (maximuma $0{,}24^\circ$), a $15$ SMO → HFI váltás első lépésének mediánja **$0{,}06^\circ$** (a 8 ciklusos előtöltés végén mediánja $0{,}20^\circ$, maximuma $0{,}75^\circ$), a teljes vezetésiciklus-mérés szöghiba-RMS-e pedig **$4{,}02^\circ$** (HFI: $4{,}39^\circ$, SMO: $3{,}80^\circ$, a felvétel saját aktív profilablakaiban $3{,}88\ldots 4{,}46^\circ$, a szünetekkel együtt $3{,}77\ldots 4{,}45^\circ$, 10-4. ábra (c) panel).

**12-12. táblázat: A $100\ \mu\text{s}$-os ellenőrző méréssorozatok fő felvételei és az öt próbapadi EPS-kormányzási profil szöghiba-statisztikája (zárójelben az első ellenőrző méréssorozat megfelelő profilablakainak értékei, ahol a véglegesített ECU-kód új mérést tartalmaz).**

| Felvétel / Vezetési ciklus | Időtartam [s] | Hibamentes arány [%] | HFI RMS [°] | SMO RMS [°] | Teljes RMS [°] | $100\ \mu\text{s}$ váltási lökés max. (HFI→SMO / SMO→HFI) [°] |
|---|---:|---:|---:|---:|---:|---:|
| Kezdőszög-sorozat — beállt üresj. / teljes $+10\ \text{N}\,\text{m}$-rel (35 / 48 indítás) | 250,2 (226,4) | 100 | 1,85 / 2,29 (2,04 / 2,61) | — | 1,85 / 2,29 (2,04 / 2,61) | — |
| Hibrid validációs felvétel (46 lépés, végleges / első) | 151,6 (152,0) | 100 | 3,56 (3,56) | 2,96 (3,73) | 3,33 (3,63) | 0,20 / 0,12 (0,33 / 0,37) |
| Hidegindítási ellenőrző felvétel (12 jelenet) | 80,7 | 100 | 3,14 | 3,98 | 3,70 | 2,73 / 0,23 |
| Nagy sebességű felvétel ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$, végleges / első) | 62,9 (63,4) | 100 (99,99) | 5,72 (5,74) | 5,44 (5,97) | 5,58 (5,86) | 0,11 / 0,03 (0,21 / 0,64) |
| Vezetésiciklus-felvétel — teljes mérés (végleges / első) | 122,1 (126,1) | 100 | 4,39 (4,67) | 3,80 (4,12) | 4,02 (4,32) | 0,24 / 0,10 (0,39 / 1,09) |
| ↳ 1. Parkolási kormányzás, 120 fok/s (aktív ablak) | 35,1 | 100 | 4,22 (4,32) | 3,83 (3,75) | 3,88 (3,81) | — |
| ↳ 2. Parkolási kormányzás, 250 fok/s (aktív ablak) | 16,8 | 100 | 5,91 (6,28) | 4,04 (4,77) | 4,20 (4,89) | — |
| ↳ 3. Parkolási kormányzás, 350 fok/s (aktív ablak) | 14,5 | 100 | 6,07 (8,36) | 3,86 (4,69) | 4,06 (5,05) | — |
| ↳ 4. Kitérő manőver, 540 fok/s (aktív ablak) | 7,9 | 100 | 10,95 (13,57) | 3,21 (3,53) | 4,40 (5,15) | — |
| ↳ 5. Nyolcas alakú profil (aktív ablak) | 35,2 | 100 | 4,78 (4,96) | 3,62 (3,82) | 4,46 (4,64) | — |

A 10.4. alfejezetben ismertetett statikus veremkeret-allokációt és az állapotonkénti processzorterhelést a 12-14. ábra, a szöghiba munkapontfüggését az alapfelvételeken pedig a 12-15. ábra szemlélteti. A hatodik harmonikus korrekció összevetése a 12-17. táblázatban szerepel.

![A gyors megszakítás statikus veremfelépítése és CPU-terhelése](<../abrak/figures/chapter10/fig_10_2_ecu_stack_and_cpuload.png>){width=88%}

**12-14. ábra: Az ECU HFI- és SMO-hívási részláncainak statikus veremigénye és az alapfelvételeken naplózott processzorterhelés.**

![A diagnosztikai szöghiba munkapontfüggése](<../abrak/figures/chapter10/fig_10_4_lut_calibration_and_center_h6_bench.png>){width=88%}

**12-15. ábra: A diagnosztikai szöghiba átlaga áramsávonként, szórása fordulatszámsávonként és ágankénti összesítése a próbapadi alapfelvételeken.**

### 12.7.6. Az automatikus hangolás konvergenciája

A paraméterazonosító minden $(i_d,i_q)$ rácsponton Gauss–Newton-iterációval hangolja a fluxusértéket. A pontonkénti hiba a pont áramreferenciája és a szög szerint átlagolt mért $d$-$q$ áram különbségvektorának normája. A szoftver a pontot kiváló minősítéssel zárja, ha a hiba mindkét tengelyen legfeljebb $0{,}25\ \text{A}$, és konvergált minősítéssel, ha a hibacsökkenés öt egymást követő iterációban $1{,}0\ \text{A}$ alatt marad. Ez leállási, nem pontossági feltétel. A rosszabbodó lépést a szoftver elveti, és csökkentett lépésközzel újrapróbálja.

A két értékelhető próbapadi futás $1000\ \text{min}^{-1}$, illetve $1500\ \text{min}^{-1}$ névleges fordulatszámon egyaránt $220$ rácspontot járt be mintegy nyolc perc alatt. A felharmonikus fázis nem futott (12-13. táblázat).

**12-13. táblázat: A paraméterazonosító rácspontonkénti konvergenciája két próbapadi futásban ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$). A hiba a $d$-$q$ áramkülönbség-vektor normája, a p90 a 90. percentilis.**

| Mutató | 1000 min⁻¹ | 1500 min⁻¹ | Együtt |
| --- | --- | --- | --- |
| Rácspontok száma | 220 | 220 | 440 |
| Futásidő [s] | 480,6 | 468,5 | 949,1 |
| Hőmérséklet, kezdet → vég [°C] | 39,1 → 50,3 | 41,6 → 50,7 | 39,1 … 50,7 |
| Iterációszám: medián / p90 / max. | 7 / 17 / 43 | 8 / 18 / 46 | 8 / 18 / 46 |
| Első érvényes hiba, medián [A] | 8,72 | 8,14 | 8,23 |
| Utolsó hiba: medián / p90 / max. [A] | 6,50 / 15,59 / 23,92 | 5,17 / 11,24 / 23,09 | 5,87 / 14,21 / 23,92 |
| Pontonkénti legkisebb hiba, medián [A] | 4,39 | 2,32 | 3,12 |
| Utolsó hiba kisebb az elsőnél [pont] | 123 | 142 | 265 |
| Utolsó hiba $<5\ \text{A}$ [pont] | 75 | 103 | 178 |
| Utolsó hiba $<1\ \text{A}$ [pont] | 8 | 7 | 15 |
| Lezárás konvergált / kiváló minősítéssel [pont] | 214 / 6 | 214 / 6 | 428 / 12 |
| Fordulatszám-eltérés jelzőbit [pont] | 5 | 10 | 15 |

![Az áramhiba változása a két teljes fluxusillesztési futás munkapontsorrendjében](<../abrak/figures/chapter6/fig_6_autotune_error_change_by_point.png>)

**12-16. ábra: Az áramhiba változása az átlagfluxus-illesztés első és utolsó érvényes iterációja között. A történeti exportból csak a bejárási sorrend állapítható meg megbízhatóan. A negatív érték javulást jelent. A színskála nulla körül lineáris, azon kívül logaritmikus.**

A két futás statisztikája hasonló, a pontok mindegyike konvergált vagy kiváló minősítéssel zárult, romló vagy iterációkorlátos lezárás nem fordult elő. Az utolsó érvényes hiba a $440$ pont $60\%$-ában kisebb az elsőnél, a medián $8{,}23\ \text{A}$-ről $5{,}87\ \text{A}$-re csökkent. A fordulatszám-eltérés jelzőbit $15$ pontban ($3{,}4\%$) átmenetileg beállt, a futás ezután is végigért a rácson. A pontokon belül a hibasor nem monoton, az eredményjelző szerint javuló és csökkentett lépésközzel megismételt lépések váltakoznak, ezért a pontonkénti legkisebb hiba mediánja ($3{,}12\ \text{A}$) kisebb az utolsó értékénél. A pontok $97\%$-a a leállási feltétellel, nem a $0{,}25\ \text{A}$-es elfogadási küszöbbel zárult.

Az állórész-ellenállás rögzített értéke a futások első és utolsó tizedének mediánja szerint $6{,}84\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($40{,}2\to50{,}4\,{}^\circ\text{C}$), illetve $6{,}89\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($42{,}7\to51{,}0\,{}^\circ\text{C}$) nőtt. Ez egyezik a 6. fejezet $R_s$ modelljével ($6{,}43\ \text{m}\Omega$ $22\,{}^\circ\text{C}$-on, $22{,}4\ \mu\Omega/\text{K}$), amely ezeken a hőmérsékleteken $6{,}84$, $7{,}07$, $6{,}89$, illetve $7{,}08\ \text{m}\Omega$ értéket ad. Az egyezés a rögzített érték modellalapú eredetére utal, nem független ellenállásmérés.

## 12.8. A paraméter-perturbációs vizsgálat szoftverállapotonkénti összevetése

A 9.6.4. alfejezet 18 futása (kilenc forgatókönyv, két profil) az aktuális szoftverállapoton készült, amely a 9.6.1. alfejezet holtidő-modelljét és a C-kódbeli holtidő-kompenzációt is tartalmazza (a részletes hibamutatókat a 12-14a. táblázat közli). A futtatás a projekt elkülönített, módosítatlan másolatán, MATLAB R2023b környezetben történt, a két tekercsrendszer minden mennyisége azonos. Ugyanez a vizsgálat a kompenzációt bevezető módosítás előtti állapoton is lefutott. Az eredményeket a 12-14. táblázat veti össze.

**12-14. táblázat: A beállt szöghiba RMS-értéke [°] az aktuális (akt.) és a holtidő-kompenzáció előtti (kor.) szoftverállapoton. A HFI-profil $0\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$, az SMO-profil $600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$.**

| Eset | HFI akt. | HFI kor. | SMO akt. | SMO kor. |
| --- | --- | --- | --- | --- |
| Névleges | 1,10 | 0,16 | 1,27 | 0,21 |
| $R_s\times 0{,}7$ | 0,81 | 0,28 | 0,98 | 0,24 |
| $R_s\times 1{,}3$ | 1,07 | 0,22 | 1,26 | 0,22 |
| $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ | 1,15 | 39,66 | 2,44 | 73,90 |
| $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ | 1,30 | 0,33 | 1,45 | 1,10 |
| $U_{\mathrm{DC}}=24\ \text{V}$ | 0,82 | 0,26 | 0,99 | 0,27 |
| $U_{\mathrm{DC}}=32\ \text{V}$ | 1,07 | 0,25 | 1,33 | 0,27 |
| Áramzaj $0{,}1\ \text{A}$ | 1,02 | 0,39 | 1,22 | 0,41 |
| $4\times$ ADC-kvantálás | 46,50 | 39,99 | 91,47 | 74,06 |

Az aktuális kódállapoton a $4\times$ ADC-kvantálás kivételével minden esetben $2{,}5^\circ$ alatti a beállt hiba mindkét profilban. A korábbi kódállapoton a $0{,}9$-es fluxus- és induktivitásskálázás, valamint a $4\times$ ADC-kvantálás haladja meg a $2{,}5^\circ$-ot. A névleges beállt hiba az aktuális kódállapoton nagyobb ($1{,}10^\circ$, illetve $1{,}27^\circ$, a korábbi $0{,}16^\circ$ és $0{,}21^\circ$ helyett), ami a (9.7) holtidő-modell és a MIL C-kód kitöltésvisszaszámításos kompenzációjának maradék eltérésével összhangban áll (kikapcsolt holtidővel a hiba $0{,}149^\circ$-ra csökken).

Diagnosztikai futásban (csak a HFI-profil) a holtidő-modell és a C-kódbeli kompenzáció egyaránt ki volt kapcsolva. A névleges beállt hiba $0{,}149^\circ$, a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ eset $34{,}3^\circ$, a $4\times$ ADC-kvantálás $114{,}4^\circ$ RMS lett. A $-10\%$-os fluxuseltérés tehát a becslő határesete: kompenzáció nélkül a vizsgált futások sikertelenek, a modellezett holtidővel és kompenzációval sikeresek. Az egyidejű kikapcsolás miatt a két hatás nem választható szét.

A $0{,}9$-es skálázásról egy azonosítatlan kódállapotú korábbi napló $15{,}11^\circ$ HFI- és $73{,}68^\circ$ SMO-szöghiba-RMS-t közöl. Az azonosított korábbi szoftverállapot újrafuttatása az SMO nagy eltérését megerősítette, a HFI értékétől viszont jelentősen eltért.

A HFI-profil rámpaideje $0{,}15\ \text{s}$, a hibrid profilé $0{,}25\ \text{s}$. A 12-14a. táblázat átlagnyomaték-eltérése a munkapontonként átlagolt össznyomaték és a nyomatékkérés közötti abszolút különbség maximuma. A $30^\circ$-ot meghaladó szöghiba mintaaránya a teljes futásra vonatkozik.

**12-14a. táblázat: A vizsgált MIL-szoftverváltozat 18 paraméter-perturbációs futásának részletes eredményei. A két tekercsrendszer értékei azonosak.**

| Profil | Perturbáció | Beállt RMS [°] | Beállt max. [°] | Tranziens RMS [°] | Max. átlagnyomaték-eltérés [N m] | Max. $\Delta n$ [min⁻¹] | $\lvert\Delta\theta_e\rvert>30^\circ$ [%] |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **HFI (0 min⁻¹, 20 N m)** | Névleges eset | 1,100 | 1,574 | 1,488 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,814 | 1,253 | 1,371 | 0,345 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,066 | 1,508 | 1,561 | 0,356 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ ($-10\%$) | 1,149 | 1,934 | 1,693 | 1,693 | 2,94 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ ($+10\%$) | 1,302 | 1,862 | 1,592 | 2,343 | 3,58 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{DC}}=24\ \text{V}$ | 0,819 | 1,301 | 1,363 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{DC}}=32\ \text{V}$ | 1,067 | 1,532 | 1,551 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,018 | 2,040 | 1,454 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $4\times$ ADC-kvantálás | **46,500** | **111,435** | 81,792 | 20,000 | 0,00 | **45,5** |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Névleges eset | 1,270 | 1,566 | 1,481 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,979 | 1,302 | 1,269 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,260 | 1,506 | 1,497 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ ($-10\%$) | 2,437 | 3,623 | 2,454 | 0,666 | 1,39 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ ($+10\%$) | 1,447 | 1,903 | 1,514 | 1,430 | 1,71 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{DC}}=24\ \text{V}$ | 0,987 | 1,319 | 1,228 | 0,390 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{DC}}=32\ \text{V}$ | 1,331 | 1,828 | 1,510 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,215 | 2,627 | 1,474 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $4\times$ ADC-kvantálás | **91,468** | **179,998** | 71,815 | 18,712 | 1,22 | **53,5** |

## 12.9. Rövidítés- és jelölésjegyzék

A rövidítések első előfordulásukkor a főszövegben is ki vannak fejtve. A 12-15. táblázat a dolgozatban használt rövidítéseket, a 12-16. táblázat az egyes fejezetekben azonos jelentéssel használt fő jelöléseket foglalja össze.

**12-15. táblázat: A dolgozatban használt rövidítések.**

| Rövidítés | Jelentés |
|:---|:---|
| ADC | analóg–digitális átalakító |
| AUT | Automatizálási és Alkalmazott Informatikai Tanszék |
| AUTOSAR | gépjárműipari szabványos szoftverarchitektúra (automotive open system architecture) |
| CAN | járműipari buszrendszer (controller area network) |
| CANape | mérési és kalibrációs szoftver (Vector CANape) |
| CDD | komplex eszközmeghajtó (complex device driver) |
| CPU | központi feldolgozóegység (central processing unit) |
| DMA | közvetlen memória-hozzáférés (direct memory access) |
| ECU | elektronikus vezérlőegység |
| EEMF | kiterjesztett indukált feszültség (extended electromotive force) |
| EKF | kiterjesztett Kálmán-szűrő (extended Kalman filter) |
| EPS | villamos szervokormány (electric power steering) |
| FIR | véges impulzusválaszú szűrő (finite impulse response) |
| FOC | mezőorientált szabályozás (field-oriented control) |
| FSO | teljes skálaérték (full scale output) |
| FW | mezőgyengítés (field weakening), indexben |
| GTM | generikus időzítőmodul (generic timer module) |
| HF, LF | nagyfrekvenciás, illetve alapharmonikus (low-frequency) összetevő, indexben |
| HFI | nagyfrekvenciás feszültséginjektálás (high-frequency injection) |
| HIL | hardver a hurokban (hardware-in-the-loop) szimuláció |
| IMC | belső modellen alapuló szabályozás (Internal Model Control) |
| INFORM | indirekt fluxusdetektálás online reaktanciaméréssel (Indirect Flux Detection by On-line Reactance Measurement) |
| IPMSM | belső állandómágneses szinkronmotor |
| LPF | aluláteresztő szűrő (low-pass filter) |
| LS | legkisebb négyzetek módszere (least squares) |
| LUT | keresőtábla (look-up table) |
| MDF4 | mérésiadat-formátum (measurement data format, 4. változat) |
| MI | mesterséges intelligencia |
| MIL | modellkörnyezetben végzett (Model-in-the-Loop) szimuláció |
| MOSFET | fém–oxid–félvezető térvezérlésű tranzisztor |
| MPU | memóriavédelmi egység (memory protection unit) |
| MRAS | modellreferenciás adaptív rendszer (model reference adaptive system) |
| MTPA, MTPV | maximális nyomaték/áram, illetve maximális nyomaték/feszültség munkapont |
| p95 | 95. percentilis |
| PI | arányos–integráló szabályozó |
| PLL | fáziszárt hurok (phase-locked loop) |
| PMSM | állandómágneses szinkronmotor (permanent magnet synchronous motor) |
| PWM | impulzusszélesség-moduláció |
| RMS | négyzetes középérték |
| SIL | szoftver a hurokban (software-in-the-loop) szimuláció |
| SMO | csúszómód megfigyelő (sliding mode observer) |
| SPI | soros periféria-illesztő (serial peripheral interface) |
| SVPWM | térvektor-moduláció (space vector PWM) |
| TLE5014 | mágneses szögérzékelő típusjele (Infineon TLE5014), a próbapadi referencia-szögadó |
| WCET | legrosszabb esetű végrehajtási idő (worst-case execution time) |
| XCP | univerzális mérési és kalibrációs protokoll (universal measurement and calibration protocol) |

**12-16. táblázat: A főszövegben használt fő jelölések.**

| Jelölés | Jelentés |
|:---|:---|
| $\mathbf i_{dq}$, $\mathbf u_{dq}$, $\boldsymbol\lambda_{dq}$ | az áram-, a feszültség- és a fluxusvektor a forgórészhez kötött $dq$ rendszerben |
| $\theta_m$, $\omega_m$ | mechanikai szög és szögsebesség |
| $\theta_e$, $\omega_e$ | tényleges villamos szög és szögsebesség, $\theta_e=p\theta_m$ és $\omega_e=p\omega_m$ |
| $\hat\theta_e$, $\hat\omega_e$ | a villamos szög és szögsebesség becslése |
| $\tilde\theta_e$, $\Delta\theta_{\mathrm{diag}}$ | szimulációs szöghiba (tényleges mínusz becsült), illetve ECU-diagnosztikai szöghiba (időben korrigált becslés mínusz szenzor) |
| $R_s$, $R_\Sigma$ | állórész-tekercsellenállás, illetve a csatlakozásokkal és félvezető-híddal vett eredő ellenállás (6-2. táblázat) |
| $U_{\mathrm{DC}}$, $U_{\mathrm{inj}}$ | közbenső köri feszültség, illetve a HFI-vivő feszültségamplitúdója |
| $\mathbf P(\varphi)$, $\mathbf J$ | a $dq\to\alpha\beta$ forgatás mátrixa a $\varphi$ szögön, illetve a pozitív negyedfordulat-mátrix |
| $W$, $W_\pi$ | szög visszahajtása a $[0;2\pi)$, illetve a $[-\pi;\pi)$ tartományba |
| $\boldsymbol\lambda^\perp$, $\mathbf w_{dq}$ | a forgási fluxusvektor $\mathbf J\boldsymbol\lambda_{dq}$, illetve az állórészi feszültségegyenlet (5.48) szerinti sebességi vektora |
| $\Psi_{\mathrm{PM}}$ | permanensmágneses alapfluxus |
| $\mathbf L_{dq}$, $\mathbf L_{\alpha\beta}$ | differenciális induktivitásmátrix a forgó és az álló rendszerben |
| $\mathbf L_{dq,\mathrm{obs}}$, $\bar{\mathbf L}_{dq,\mathrm{obs}}$ | kalibrált megfigyelői mátrix, illetve annak átlagos, harmonikus korrekció előtti alakja |
| $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ | differenciális mátrixelemek. $L_d$ és $L_q$ az állandóparaméterű modell induktivitása, $L_\Sigma=(L_{dd}+L_{qq})/2$ az átlagos, $L_\Delta=(L_{dd}-L_{qq})/2$ a különbségi induktivitás |
| $\mathbf a_h$, $\mathbf b_h$ | a fluxus $h$-adrendű koszinuszos, illetve szinuszos együtthatóvektora |
| $\mathbf U_{c,h}$, $\mathbf U_{s,h}$ | a fluxuskorrekció feszültségalakjának együtthatói (6. fejezet) |
| $T_s$ | az áramhurok mintavételi ideje ($100\ \mu\text{s}$) |
| $h$, $\eta_{\mathrm{pol}}$ | harmonikus rend, illetve a HFI pólusimpulzusának dimenziótlan energia-aszimmetriája |
| $\theta_0$, $\theta_c$ | a HFI válaszablakának, illetve az SMO időlépésének középszöge |
| $\delta$, $\delta_s$ | a HFI- és SMO-szögjelöltek középtől vett távolsága |
| $\dot{\mathbf i}_{\alpha\beta,\mathrm{obs}}$ | az SMO álló rendszerű, súlyozott áramderiváltja (8.28) |
| $\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}$ | az árammegfigyelő álló rendszerű differenciális induktivitásmátrixa (8.28) |
| $e_0$, $e_{\mathrm H}$, $e_{\mathrm S}$ | nyers HFI-költséggradiens, a HFI-hurok skálázott hibajele és a radiánban megadott SMO-fáziskorrekció |
| $\mathbf e_i$ | az SMO áramhibavektora az álló rendszerben |
| $\xi_\omega$, $\omega_{\mathrm{int}}$ | a fáziszárt hurok sebességintegrátorának állapota, illetve az SMO belső szögléptetési sebessége |
| $K_P$, $K_I$, $K_A$ | a HFI harmadrendű fáziszárt hurkának arányos, integráló és gyorsulásbecslő erősítése |

## 12.10. A szenzor nélküli algoritmus szerkezete (pszeudokód) és a HFI-hurok részletes egyenletei

A pszeudokód a koordinátor átmeneteit és a két becslőág ciklusonkénti műveleteit foglalja össze. A megszakítás hívási sorrendjét a 12-3. táblázat, a küszöböket és erősítéseket a 12-2. táblázat adja.

```
KOORDINATOR_LEPES()
  i_0..i_4 tár léptetése
  HFI-ágú állapot: HFI_LEPES(), SMO_ELOTOLTES()
  SMO-ágú állapot: SMO_LEPES(), HFI_ELOTOLTES()
  átmenet:
    Kikapcsolt → Inicializálás → HFI-befogás
    HFI-befogás:
      ha pólus kész és konvergált → HFI-követés
    HFI-követés, Átváltási előtöltés, Újrazárás:
      nem megerősített polaritás vagy nem konvergált → Újrazárás
      |ω| ≥ ω_high (400 min⁻¹)
        és konvergált HFI → SMO-befogás / SMO-követés
    SMO-ágú állapot: |ω| < ω_low (300 min⁻¹)
      → Átváltási előtöltés (8 ciklus) → HFI-követés
    SMO-ugrás |Δθ| > 30°:
      elvetés, θ_pred visszaállítása:
      ha |ω| ≤ 1200 min⁻¹ → Újrazárás (7 ciklus HFI-előtöltés)
      ha |ω| > 1200 min⁻¹ → SMO_ELOTOLTES(), SMO-befogás

HFI_LEPES()
  // A_eff = 2,5 V, majd 5,0 V
  u_vivő = A_eff · s[k mod 4]
  ha a polaritás nem megerősített és a PLL behúzott:
    u_d = +1,75 V (k_pol = 0..3, 12..15)
    u_d = −1,75 V (k_pol = 4..11)           // 16 ciklus
  m = (i_0 − 3·i_1 + 3·i_2 − i_3) / 4
  θ_0 = W(θ_pred − 1,5·ω·T_s), θ± = θ_0 ± 5°
  p± = előrejelzés: átlagos LUT(i_dq,±) + közös H6(i_dq,0, 6θ_0)
  s±, J± = legkisebb négyzetes illesztés (m, p±)
  ha S ≤ S_min = 0,12 rad⁻¹: e = 0
  ha kezdeti behúzás és 0,5·(J− + J+) > 3,5·J_lock:
    θ ← W(θ ± 45°), v = 0, a = 0            // q-tengelyi kiléptetés
  (θ, ω) = harmadrendű PLL (w_dyn irányváltási erősítéssel, 20 ciklus kapu)

SMO_LEPES()
  θ_c = W(θ + 0,5·ω·T_s), i_dq és 0,25-tel csillapított di_dq/dt
  χ = ω · T_s / 2
  z_r = (I − χJ)⁻¹ (I + χJ) z               // Cayley
  átadási cikluson: i_bar = 0,5·(i_0 + i_2), u_bar = 0,5·(u_1,2 + u_3,4)
  Δu = u_bar − (L/T_s)(i_bar − i_hat) − 0,5·R_s(i_bar + i_hat) − z_r
  (L/T_s + 0,5·R_s·I + K_2·T_s/ε·I) e_i^(0) = Δu            // kezdőlépés
  [L/T_s + 0,5·R_s·I + diag(f')] (e_i − e_i^(0)) = maradék  // 1× Newton
  z, v_obs frissítése, (θ, ω) = fázisdetektor (θ_c ± 0,33°) + PI-PLL
```

A pszeudokód nem tartalmazza a hibakezelést, azt a 8.5.2. alfejezet írja le.

**A HFI hibajel normálása és a minőségi mutatók.** A 8.3.3. alfejezet ($S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$) $e_{\mathrm H}$ hibajelét az $\alpha_q=0{,}05$ együtthatójú (kb. $2\ \text{ms}$ időállandójú) szűrők egészítik ki. Az $S_f$ az $S$ szűrt értéke, az $S_*=\max(S,S_f^+)$ csúcskövető érték gyorsan követi a növekedést és lassan engedi vissza az érzékenységet. Az $e_p$ a publikált sebességet csillapító hibajel, a $q$ az érzékenységi normálótényező, az $m_{\mathrm H}$ pedig a módváltást vezérlő normált négyzetes hibamutató. A $b=\operatorname{sat}_{[0{,}25;\,1{,}0]}(0{,}1\,U_{\mathrm{inj}})$ amplitúdótényező $U_{\mathrm{inj}}=5\ \text{V}$ mellett $0{,}5$. A befogási küszöbnél a célhardver az $m_{\mathrm H}$ hibamutatót még $(qb)^2$-tel súlyozza, így a hibamutatóra vonatkozó befogási feltétel $m_{\mathrm H}(qb)^2<e_{\mathrm{lock}}^2$.

$$
\begin{aligned}
S_f^+&=S_f+\alpha_q(S-S_f),
\qquad
S_*=\max(S,S_f^+),
\qquad
e_{\mathrm{H}}=e_0\min\!\left(1,\frac{S_{\mathrm{lim}}}{S}\right),
\qquad
e_p=e_{\mathrm{H}}\min\!\left(1,\frac{S_{\mathrm{ref}}}{S_*}\right),\\
\overline{e_{\mathrm{H}}^2}^{\,+}&=\overline{e_{\mathrm{H}}^2}+\alpha_q\bigl(e_{\mathrm{H}}^2-\overline{e_{\mathrm{H}}^2}\bigr),
\qquad
\bar J^+=\bar J+\alpha_q\!\left(\frac{J_-+J_+}{2}-\bar J\right),
\qquad
q=\min\!\left(1,\frac{S_{\mathrm{ref}}}{\min(S_*,S_{\mathrm{lim}})}\right),
\qquad
m_{\mathrm H}=\overline{e_{\mathrm{H}}^2}^{\,+}q^2.
\end{aligned}
\tag{12.1}
$$

Közel állandó érzékenységnél $S_*\approx S$. Az $S_{\mathrm{ref}}<S<S_{\mathrm{lim}}$ tartományban ezért $q\approx S_{\mathrm{ref}}/S$, a kisjelű hibajel pedig $e_{\mathrm H}\approx S^2\tilde\theta_e$. Ha a szöghiba a szűrő időállandójához képest lassan változik, a befogásnál összehasonlított hibajel közelítőleg $qb\sqrt{m_{\mathrm H}}\approx bS_{\mathrm{ref}}^2|\tilde\theta_e|$. Ebben a tartományban a két $q$ tényező így kompenzálja a hibajel meredekségének érzékenységfüggését.

**A fáziszárt hurok erősítésütemezése és telítésgátlása.** A $\xi_\omega$ sebességintegrátor korlátja $\pm\omega_{\mathrm{H,max}}=\pm 3\omega_{\mathrm{high}}=\pm 502{,}65\ \text{rad/s}$, az $a$ gyorsulásállapoté $a_{\mathrm{lim,eff}}=a_{\max}(1+3w_{\mathrm{dyn}})$ ($a_{\max}=2000\ \text{rad/s}^2$). A $w\in[0;1]$ súly $10\ \text{ms}$ alatt vált a befogó ($w=1$) és a követő ($w=0$) alapértékek között. A $w_{\mathrm{dyn}}\in[0;1]$ súly megerősített polaritás mellett, gyors irányváltáskor, az érzékenységgel normált pillanatnyi vagy szűrt négyzetes hibának a $[2{,}5;\,8{,}0]\,e_{\mathrm{lock}}^2$ sávba lépésekor emeli meg az erősítéseket, az effektív súly $w_{\mathrm{eff}}=\max(w,w_{\mathrm{dyn}})$. Az integrátorokat közös telítésgátlás ($\mathcal A$) védi: csak akkor lépnek tovább, ha a $c^*$ sebesség nincs telítésben, vagy a hibajel visszafelé hozza a telítésből. A koordinátorhoz továbbított $\hat\omega_e^+$ sebességjel a teljes $K_P e_{\mathrm H}$ tag helyett csak a kis zajú $22{,}0\,e_p b$ arányos csillapítást adja a $\xi_\omega^+$ állapothoz.

$$
\begin{aligned}
g&=\operatorname{sat}_{[1{,}0;\,2{,}0]}\!\left(\frac{S_{\mathrm{lim}}}{S_*}\right)^2,
\qquad
K_P=g\bigl[220+w_{\mathrm{eff}}(400-220)+80\,w_{\mathrm{dyn}}\bigr],\\
K_I&=g\bigl[15\,000+w_{\mathrm{eff}}(35\,000-15\,000)+30\,000\,w_{\mathrm{dyn}}\bigr],
\qquad
K_A=10\,000\,g(1+7w_{\mathrm{dyn}}),\\
a^*&=\operatorname{sat}_{a_{\mathrm{lim,eff}}}(a+K_A e_{\mathrm{H}} T_s),
\qquad
\xi_\omega^*=\operatorname{sat}_{\omega_{\mathrm{H,max}}}\bigl[\xi_\omega+(K_I e_{\mathrm{H}}+a)T_s\bigr],\\
c^*&=\xi_\omega^*+K_P e_{\mathrm{H}},\qquad
\mathcal A=(c^*\le\omega_{\mathrm{H,max}}\ \lor\ e_{\mathrm{H}}\le0)\land(c^*\ge-\omega_{\mathrm{H,max}}\ \lor\ e_{\mathrm{H}}\ge0),\\
(a^+,\xi_\omega^+)&=\begin{cases}(a^*,\xi_\omega^*),&\mathcal A,\\(a,\xi_\omega),&\text{különben},\end{cases}\\
\hat\theta_e^+&=W\!\left[\hat\theta_e+\operatorname{sat}_{\omega_{\mathrm{H,max}}}(\xi_\omega^++K_P e_{\mathrm{H}})T_s\right],
\qquad
\hat\omega_e^+=\operatorname{sat}_{\omega_{\mathrm{H,max}}}\bigl(\xi_\omega^++22{,}0\,e_p b\bigr).
\end{aligned}
\tag{12.2}
$$


## 12.11. A hatodik harmonikus amplitúdóösszesítésének ellenőrzése

A próbapadi amplitúdóösszesítésben hat munkaponton a hatodik rend volt a legnagyobb a közölt második, negyedik és hatodik rend közül. A hatodik rend amplitúdója $2{,}17\ldots9{,}00^\circ$ volt, a másodiké legfeljebb $1{,}46^\circ$, a negyediké legfeljebb $0{,}43^\circ$. Az összesítés az egyéb rendeket és a zajt nem tartalmazza.

A korábbi próbapadi összevetés azonos névleges fordulatszámú és terhelésű szakaszokon hasonlította össze az átlagos induktivitástáblát használó HFI-t a közös középszögű hatodik harmonikus korrekcióval kiegészített változattal. A 12-17. táblázat a próbapadi fejlesztési naplóban megőrzött amplitúdókat közli. A százalékos csökkenés alapja a korrekció nélküli amplitúdó.

**12-17. táblázat: A diagnosztikai villamos szöghiba hatodik harmonikusának amplitúdója három névleges munkaponton, $50\ \text{min}^{-1}$ fordulatszámon.**

| Nyomaték [N m] | Korrekció nélkül [°] | Korrekcióval [°] | Csökkenés [%] |
|---:|---:|---:|---:|
| 0 | 6,09 | 1,74 | 71 |
| 5 | 7,32 | 3,12 | 57 |
| 15 | 9,00 | 4,13 | 54 |
