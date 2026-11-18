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
| Új ötletek, megoldási javaslatok generálása | GitHub Copilot | 9. és 10. fejezet (9.6., 10.5–10.8. alfejezet) és a 12.4. függelék (12-17. táblázat) | 15% |
| Prompt lényegi része | Az elkészült fejezetek átnézése, hiányzó ellenvizsgálatok, kontrollszimulációk és érvényességi korlátok javaslata. | | |
| Vázlat létrehozása (szövegstruktúra, vázlatpontok) | GitHub Copilot | A főszöveg (4–10. fejezet) és a 12.1–12.11. függelék felosztása a terjedelmi korlát szerint | 20% |
| Prompt lényegi része | A részletes fejezetvázlat tömörítése a megengedett oldalszámra, a tartalom áthelyezése a függelékbe. | | |
| Szövegblokkok létrehozása | GitHub Copilot, OpenAI Codex | Nyelvi és formai átdolgozás az egész dolgozatban (Összefoglaló, Abstract, 4–10. fejezet, 12.1–12.11. függelék) | 20% |
| Prompt lényegi része | A szerző szakmai tartalmának tömörebb, következetes terminológiájú megfogalmazása, a korlátok és az érvényességi kör pontosítása. | | |
| Képek generálása illusztrációs célból | OpenAI képgeneráló (Codex) | Érintett illusztráció: a 6-1. ábra szerinti Kelvin-mérés | 100% (egy ábra) |
| Adatvizualizáció, grafikonok generálása adatpontok alapján | GitHub Copilot | 5–10. fejezet ábrái és a 12.3–12.7. függelék (12-1–12-26. ábra) | 25% |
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
| A paraméter-perturbációs vizsgálat újrafuttatása szoftverállapotonként (9.6.4. alfejezet, 12.8. függelék) | Kilenc paraméter-eltérítési forgatókönyv két munkaponti profilon, három szoftverállapoton (18–18 szimulációs futás). A harmadik, korábbi és nem azonosított kódállapotú futássorozat csak irányjelző ablációs adat | Párosított szimulációfuttatás izolált modellmásolaton és a beállt időablakbeli szöghiba-RMS összehasonlítása |
| Állóhelyzeti indulás $90^\circ$ és $180^\circ$ kezdőszögről: tesztkeret-futás és teljes munkaponti ellenőrzés (12.6. függelék) | 16 kezdőszögű állóhelyzeti sorozat, valamint $90^\circ$, $150^\circ$, $180^\circ$ és $270^\circ$ kontrollfutások felharmonikusokkal és azok nélkül | Kezdőszög-pásztázó szimuláció és háromlépcsős ($0\to 5\to 20\ \text{N}\,\text{m}$) nyomatékrámpa-ellenőrzés $0{,}1\ \text{A}$ áramzaj mellett |
| Párosított fluxuseltérítés, SMO hatodik harmonikus korrekció, prediktor-összehasonlítás és dinamikus referenciakövetés (9.6.6. alfejezet) | Párosított $\pm 10\%$ fluxus- és induktivitásskálázási futások, SMO harmonikus kompenzáció ki/be kapcsolása és parkolási kormányzási profil | Azonos gerjesztésű és zajmagú szimulációs párok különbségi kiértékelése a motor $10\ \mu\text{s}$-os és a szabályozó $100\ \mu\text{s}$-os időalapján |
| Próbapadi szöghiba, időalapok, erőforrásadatok és mintavételi átváltáspárok (10.1–10.4. alfejezet) | Próbapadi alapfelvételek (rövid hibrid, hosszú hibrid, nagy sebességű és $\pm2000\ \text{min}^{-1}$-es profil) különálló lassú ($2\ \text{ms}$) és gyors ($100\ \mu\text{s}$) XCP-időalapjai | Szenzor nélküli visszacsatolású minták szűrése, áram- és fordulatszámsávos bontás, szomszédos átváltáspárok kiválasztása |
| Hidegindítási alapfelvétel: jelenetek, zárolási idők, szöghiba-statisztika és hibakódok (10.5. alfejezet, 12.5. függelék) | Tizenkét jelenetes hidegindítási és üzemmódváltási próbapadi alapfelvétel álló és forgó munkapontokon | Engedélyezési élek, első zárolási idők, B és C szakaszbeli szöghiba-RMS, gyors hibakódok és korrigált tengelynyomaték kiértékelése |
| Öt próbapadi alapfelvétel közös értékelése: szöghiba, fordulatszámsávok és átváltáspárok (12.7. függelék) | A rövid és a hosszú hibrid, a nagy sebességű, a $\pm2000\ \text{min}^{-1}$-es és a hidegindítási alapfelvétel egyesített, $509{,}8\ \text{s}$-os szenzor nélküli mintaállománya | Mintasúlyozott összesített szöghiba-statisztika, terheletlen fordulatszámsávok és 50 érvényes HFI ↔ SMO átváltási pár elemzése |
| A paraméterazonosító (automatikus hangoló) konvergenciája (12.7. függelék) | Két próbapadi automatikus hangolási futás ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$, összesen 440 $(i_d, i_q)$ rácspont) | Rácspontonkénti kezdeti, legkisebb és végső $d$-$q$ áramhiba-norma, iterációszám és lezárási állapot statisztikai feldolgozása |
| A próbapadi felvételek szoftverállapotának azonosítása (12.7. függelék) | Az alapfelvételek XCP-csatornakészlete, memóriacím-kiosztása, állapotgép-kódolása és időbélyegei | Viselkedési és adatszerkezeti összevetés a szoftverváltozatok memóriatérképével és módosítási történetével |
| A futási idő visszafejtése a processzorterhelés-csatornából (10.4. alfejezet) | Öt dolgozati alapfelvétel ($5\,547\,957$ minta) és az első méréssorozat összes felvétele ($6\,562\,403$ minta) $100\ \mu\text{s}$-os terhelésjele | Számlálóalapú futásidő-tartományok, állapotonkénti bontás oksági tartással és a futó csúcsjel növekedéseinek ellenőrzése |
| A hosszú hibrid profil mért visszajátszása a szimulációban (10.6. alfejezet) | A hosszú hibrid profil próbapadi felvétele négy szakaszának mért fordulatszám- és nyomatékkérés-idősorai | Aktív terhelésű MIL-visszajátszás izolált modellmásolaton, azonos időablakú és körszöghelyes próbapadi–szimulációs összevetés |
| Az indulási kezdőszög-sorozat sikertelen eseteinek diagnózisa és a továbbfejlesztett pólus-helyreállítás (9.6.2. alfejezet) | A 7 kritikus kezdőszög ($90^\circ\ldots 240^\circ$) és a kontrollszögek részletes belső állapot-idősorai az alap- és a javított változatban | Az első tengelykorrekció és az ellentétes pólusú költségellenőrzés ($C_\mathrm{o} < 0{,}5\,C_\mathrm{p}$) összehasonlító vizsgálata izolált MIL-másolaton |
| A $100\ \mu\text{s}$-os ellenőrző méréssorozatok (10.2–10.5. alfejezet, 12.7. függelék) | 48 és 35 indításos kezdőszög-sorozat, 46 lépéses hibrid validáció, 12 jelenetes hidegindítás, $\pm 4000\ \text{min}^{-1}$-es mérés és 5 próbapadi EPS-kormányzási profil | Automatizált próbapadi tesztszkriptekkel rögzített $10\ \text{kHz}$-es szög-, állapot- és hibakód-telemetria teljes körű statisztikai kiértékelése |

A párosított modellvizsgálatok MATLAB/Simulink R2023b Update 5 környezetben készültek, harmadrendű Bogacki–Shampine fix lépésközű megoldóval és $10\ \mu\text{s}$-os lépésközzel. A szabályozás és a diagnosztika egyaránt $100\ \mu\text{s}$-os periódussal futott, a kezdeti villamos szög $0^\circ$ volt, a hozzáadott fázisáram-zaj pedig nulla. A zajforrások magértékei az első tekercsrendszernél $1101$, $1102$, $1103$, a másodiknál $2101$, $2102$, $2103$. A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

A próbapadi statisztikák véges minták azonos súlyú, populációs mutatói. A szenzor nélküli kiválasztás feltétele a becsült szög szerinti visszacsatolás, az állapotkód ezt nem helyettesíti. A szenzoros minták külön csoportot alkotnak. A CPU állapotonkénti csoportosítása oksági tartást használ, legfeljebb $3\ \text{ms}$ megengedett korú állapotmintával (12-1. táblázat).

**12-1. táblázat: A fő próbapadi felvételek különálló időalapjai és kizárásai.**

| Sorozat | Lassú szögcsatorna időablaka [s] | Gyors hibakódcsatorna időablaka [s] | 3 ms-nál nagyobb lassú mintaközök száma / maximuma | CPU állapot-hozzárendelésből kizárt minták |
|---|---|---|---|---|
| Rövid hibrid | 0,302549–114,696942 | 0,298130–114,694026 | 941 / 10,30 ms | 8087 |
| Hosszú hibrid | 0,423005–152,638402 | 0,419194–152,636085 | 182 / 4,40 ms | 519 |
| Nagy sebességű | 0,276056–60,271793 | 0,274446–60,270279 | 923 / 6,10 ms | 3175 |
| Hidegindítás | 0,405013–80,357944 | 0,403289–80,354015 | 93 / 4,10 ms | nem értékelt |

Az ablakból a legfeljebb $3\ \text{ms}$-os mintaközökhöz tartozó időrész aránya rendre $96{,}83\%$, $99{,}61\%$ és $94{,}86\%$, a hidegindítási felvételnél $99{,}77\%$. Az állapotidő kiértékelése a tényleges időbélyegekre épül, a hézagokat pedig a feldolgozás minták beszúrása nélkül kezeli.

A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. A hosszú hibrid profil SMO-áramfüggő paneljén emiatt $4$, a nagy sebességű profil összevont áramfüggő paneljén $35$ minta marad ki. A többi sávdiagramnál nincs ritkaság miatti kihagyás. A háttéranyag sávonként külön rögzíti a határokat, mintaszámokat és hibamutatókat.

**Adat- és kódelérhetőség, szoftverállapot.** A beágyazott forráskód és a nyers mérési adatok a Knorr-Bremse megállapodása alapján zárt kezelésűek, ezért a mellékletben nem szerepelnek, a feldolgozási eljárások a zárt adatokon megismételhetők. Az ECU-szoftver fordítója a HighTec TriCore GCC 4.6.6.1. A MIL-projekt szenzor nélküli ágát a 12 soros indulási pólusteszt egészíti ki (9.6.2. alfejezet). Az első mérési sor a $2\ \text{ms}$-os lassú szögcsatornájú és $100\ \mu\text{s}$-os gyors csatornájú alapfelvételeket, az ellenőrző méréssorozatok pedig a szoftverfinomításokat és a $265\ \text{A}$ / $-195\ \text{A}$, illetve a véglegesített szoftverben $280\ \text{A}$ / $-205\ \text{A}$ helyreállítási áramhatárt (12-2. táblázat) tartalmazó, $100\ \mu\text{s}$-os gyors szögtelemetriájú felvételeket jelölik.

## 12.3. Kiegészítő módszertani és szimulációs ábrák, táblázatok

Az alábbi ábrák a 9. fejezetben bemutatott MIL-környezet jelútjait, valamint a korábbi helyzetbecslővel végzett vizsgálatok idődiagramjait és munkaponti térképeit szemléltetik. A módszertani összesítéseket és a részletes munkaponti és profiladatokat a 12-2–12-16. táblázat tartalmazza. Az ábraaláírások jelölik, hogy az adott szimulációs eredmény nyílt vagy zárt hurkú próbából származik.

![A kis- és nagyfrekvenciás mérési adatok eredete](<../abrak/figures/chapter9/fig_9_3_lf_hf_measurement_origins.png>)

**12-1. ábra: A nagyfrekvenciás induktivitásmérés és a kisfrekvenciás fluxusraszter külön adatútja. Saját elvi ábra a mérési és adatfeldolgozási folyamat alapján.**

![A kiinduló MIL-környezet időléptékei](<../abrak/figures/chapter9/fig_9_5_historical_model_time_scales.png>)

**12-2. ábra: A referencia-generátor, a gyors szabályozás és a motor modelljének időléptékei. Saját arányábra a kiinduló konfiguráció alapján.**

![Álló helyzeti nyílt hurkú HFI-próba](<../abrak/figures/chapter9/pilot/pilot_hfi_standstill.png>)

**12-3. ábra: Állóhelyzeti nyílt hurkú HFI-próba nulla nyomatékkéréssel. A fizikai és becsült sebesség, a villamos szöghiba és az össznyomaték idődiagramja.**

![Terhelt kis sebességű nyílt hurkú HFI-próba](<../abrak/figures/chapter9/pilot/pilot_hfi_100rpm_5nm.png>)

**12-4. ábra: Nyílt hurkú HFI-próba $100\ \text{min}^{-1}$ sebességreferenciával és $+5\ \text{N}\,\text{m}$ össznyomatékkéréssel. A villamos szöghiba visszahajtás nélküli idődiagramja a félfordulatos polaritáshibát mutatja.**

![Zárt hurkú HFI-próba hibás nyomatékiránya](<../abrak/figures/chapter9/closedloop/pilot_closed_hfi_100rpm_5nm.png>)

**12-5. ábra: Ugyanazon HFI-munkapont zárt hurkú próbája. Az aktív terhelés fenntartja a fordulatszámot, miközben a motor nyomatékának előjele helytelen.**

![Terhelt nyílt hurkú SMO-próba](<../abrak/figures/chapter9/pilot/pilot_smo_1000rpm_5nm.png>)

**12-6. ábra: Nyílt hurkú SMO-próba $1000\ \text{min}^{-1}$ sebességreferenciával és $+5\ \text{N}\,\text{m}$ össznyomatékkéréssel.**

![Terhelt zárt hurkú SMO-próba](<../abrak/figures/chapter9/closedloop/pilot_closed_smo_1000rpm_5nm.png>)

**12-7. ábra: Ugyanazon SMO-munkapont zárt hurkú próbája.**

![A hibrid helyzetbecslő nyílt hurkú átváltási próbája](<../abrak/figures/chapter9/pilot/pilot_hybrid_ramp_200_600_200.png>){width=78%}

**12-8. ábra: A hibrid becslő nyílt hurkú próbája nulla nyomatékkérésű sebességrámpával.**

![A hibrid helyzetbecslő zárt hurkú átváltási próbája](<../abrak/figures/chapter9/closedloop/pilot_closed_hybrid_200_600_200.png>){width=78%}

**12-9. ábra: A hibrid becslő zárt hurkú próbája ugyanazon sebességrámpával.**

![Nyílt és zárt hurkú HFI-szöghiba](<../abrak/figures/chapter9/comparison/comparison_hfi_angle_rms.png>){width=62%}

**12-10. ábra: A HFI-munkapontok villamos szöghibájának RMS-értékei a nyílt hurkú (felül) és a zárt hurkú próbában (alul), azonos színskálán. A szürke cellák numerikusan leállt próbát jelölnek.**

![A HFI-rács nyílt hurkú és zárt hurkú mágneses tengelyhibája](<../abrak/figures/chapter9/comparison/comparison_hfi_axis_rms.png>){width=62%}

**12-11. ábra: Ugyanazon HFI-munkapontok mágneses tengelyhibájának RMS-értékei, a (9.6) szerinti, polaritástól független kiértékeléssel. Felül a nyílt hurkú, alul a zárt hurkú próba, azonos színskálával.**

![Nyílt és zárt hurkú SMO-szöghiba](<../abrak/figures/chapter9/comparison/comparison_smo_angle_rms.png>){width=62%}

**12-12. ábra: Az SMO-munkapontok villamos szöghibájának RMS-értékei a $0{,}4\ldots0{,}5\ \text{s}$ értékelési ablakban. Felül a nyílt hurkú, alul a zárt hurkú próba, azonos színskálával.**

![A parkolási profil teljes nyílt hurkú próbája](<../abrak/figures/chapter9/cycles/pilot_original_park_steer_120deg_s.png>){width=78%}

**12-13. ábra: A 120 fok/másodperces parkolási profil nyílt hurkú próbája hibrid becslővel. A hosszú futás az egészértékű túlcsordulást figyelmeztetésként kezelő beállítással készült.**

![Ugyanazon parkolási profil teljes zárt hurkú próbája](<../abrak/figures/chapter9/closed_cycles/pilot_closed_original_park_steer_120deg_s.png>){width=78%}

**12-14. ábra: A 120 fok/másodperces parkolási profil zárt hurkú próbája, a 12-13. ábrával azonos sebesség- és nyomatékprofillal.**

![Nyomatékirányhiba a kísérleti változatban](<../abrak/figures/chapter9/polarity_motion/pilot_diag_hfi_100rpm_5nm.png>)

**12-15. ábra: A próbatengelyt becsült sebességgel továbbvezető kísérleti változat zárt hurkú próbája $100\ \text{min}^{-1}$ sebességreferencia és $+5\ \text{N}\,\text{m}$ kérés mellett.**

![A valódi sebességet használó diagnosztikai kontroll](<../abrak/figures/chapter9/polarity_truth/pilot_diag_hfi_100rpm_5nm.png>)

**12-16. ábra: Ugyanazon munkapont diagnosztikai kontrollja valódi sebességgel továbbvezetett próbatengellyel.**

![Fluxusmodell-eltérés hatása](<../abrak/figures/chapter9/fig_9_24_current_paired_diagnostics.png>)

**12-17. ábra: (a) A névleges és a $0{,}90$-es motorfluxusú hibrid eset teljes szöghiba-idősora az első tekercsrendszeren. (b) A szűrt HFI-költség az első újrazárás környezetében, logaritmikus skálán. (c) A hozzá tartozó állapotváltás. A részlet időbeli felbontása $100\ \mu\text{s}$. Az állapotkódok a vizsgált szimulációs megvalósítást jelölik, nem a 8-1. táblázat ECU-koordinátorának számait.**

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

**12-5. táblázat: A tervezési válaszokhoz kapcsolódó vizsgálatok és korlátaik.** A sorszámok a 12-4. táblázatra utalnak, a hivatkozások a részletes eredményeket és feltételeket adják meg.

| Tervezési válasz | Rendelkezésre álló bizonyíték | Az igazolás határa |
|:---|:---|:---|
| 1–3. HFI-modell, érzékenység és felharmonikusok | 6.6., 8.1., 9.6.2., 9.6.4. és 9.6.6.: mért táblák, interpolált C-mátrix, HFI-pontok és párosított perturbáció | A mátrixellenőrzés véges mintájú. A kvázistatikus jelöltköltség példája nem egyértelmű detektorkarakterisztikát is ad. A szimulációs SMO hatodik harmonikus kontrollja nem az ECU HFI-kompenzációjának független igazolása. |
| 4. Indulási pólus és nyeregpont | 9.6.2. és 10.5.: állóhelyzeti kezdőszög-vizsgálat MIL-ben (16 kezdőszög + $135^\circ$ kontroll) és próbapadon (48 indításos és véglegesített 35 indításos kezdőszög-sorozat) | A MIL-ben **16/16 ($\le 3{,}27^\circ$ csúcshiba, $19{,}5\ldots 30{,}2\ \text{ms}$ zárolás)**, a próbapadon **48/48 ($12{,}51\ \text{ms}$ medián)** és a $\pm 45^\circ$-os nyeregpont-kiléptetéssel **35/35 ($10{,}6\ldots 16{,}9\ \text{ms}$ teljes tartomány, $11{,}71\ \text{ms}$ medián)** indulás sikeres volt. |
| 5–7. SMO és ellenállásmodell | 6.6., 9.6.3–9.6.4. és 10.2–10.4.: feltételes ellenállásdiagnosztika, átváltás és rögzített SMO-lefutások ($2{,}96^\circ$ SMO RMS a hibrid validáción) | A negatív fluxuseltérítés az aktuális kódállapoton pólusvesztés nélkül futott, a korábbi kódállapoton sikertelen volt (12.8. függelék). Az egyes modellösszetevők önálló hatása nincs szétválasztva. |
| 8–9. Feszültségrekonstrukció és numerika | 8.2.3–8.4. és 10.1.2.: implementációs levezetés, $w_u=0{,}568$ súlyozás és Cayley-forgatás ($\pm 4000\ \text{min}^{-1}$-en $0{,}98\ldots 1{,}04^\circ$ terheletlen SMO RMS) | A fizikai mintavételi apertúra és az önálló összehasonlító mérés még nem igazolt. |
| 10–12. Átváltás és végrehajtás | 12-3. táblázat, 9.6.3. és 10.2–10.4.: hívási sorrend, MIL-zavarpróbák és próbapadi trajektóriák ($62/62$ és $56/56$ hibamentes váltás) | A teljes megszakítás legrosszabb futásideje és teljes veremhatára nincs meghatározva. |

**12-6. táblázat: A Simulink MIL C-kód és a célhardveres ECU C-kód fő szerkezeti és futtatókörnyezeti eltérései (9.3.1. és 9.6.1. alfejezet).**

| Vizsgálati szempont | Szimulációs (MIL) C-implementáció | Célhardveres (ECU) C-implementáció |
|---|---|---|
| Tekercselési és megfigyelő-architektúra | Két szimmetrikus, külön példányosított tekercsrendszer, a nagy sebességű megfigyelő ciklusonként kétszer futhat le | Első tekercsrendszerben számított vezető becslő és cikluskezdeti pillanatkép, a második tekercsrendszer követő módban csak a vivőlépést szinkronizálja |
| Indulási szögkeresés és pólusazonosítás | 24 jelöltes ($15^\circ$-os) kezdeti pásztázás, ellentétes pólusú költségellenőrzés ($C_{\mathrm o}<0{,}5\,C_{\mathrm p}$) és passzív másodharmonikus korreláció | Fizikai szenzor nélküli $(0\ \text{rad}, 0\ \text{rad/s})$ indulás, $\pm 45^\circ$-os $q$-tengelyi nyeregpont-kiléptetés, behúzás végi integrátor-nullázás, 16 ciklusos ($\pm 1{,}75\ \text{V}$, $1{,}6\ \text{ms}$) bipoláris $\pm\hat d$ impulzus zárolt nulla áramreferencia mellett és fésűszűrt energiaarány ($h$) |
| Nagyfrekvenciás táblakorrekció és 6. felharmonikus | Nyers referenciatáblák, a 6. térbeli felharmonikus a nagy sebességű ágban is bekapcsolható diagnosztikai kontrollként | Súlyozott kereszttag-korrekcióval és nagyfrekvenciás elforgatással kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$, közös középponti áramú és középszögű 6. felharmonikus kizárólag a HFI-prediktorban |
| Nagy sebességű diszkretizálás és feszültségmodell | Alapváltozatban előrelépő Euler-integrálás, SVPWM utáni kitöltésvisszaszámítás, míg a Cayley-forgatás, a $280\ \text{A}$-es helyreállítási áramkorlát és a forgó előtöltés javítási jelöltként vizsgálva | Közvetlen $\alpha\beta$ feszültséginjektálás és tárolás, $w_u=0{,}568$ időablak-súlyozás, középponti nem-ohmos feszültségmodell $0{,}25$-ös forgórendszerbeli $\dot{\mathbf i}_{dq}$ csillapítással, HFI→SMO átadási vivőkioltás és normatartó Cayley-integrátor |
| Futtatókörnyezet, memória- és időzítési korlátok | Lebegőpontos PC-szimuláció ($100\ \mu\text{s}$ és $1\ \mu\text{s}$ inverteres alidőlépés), verem- és futásidő-korlát nélkül | $100\ \mu\text{s}$-os gyors megszakítás. Az első tekercsrendszer gyorshívásán $26{,}6\ldots29{,}6\ \mu\text{s}$ átlag és $39\ldots42\ \mu\text{s}$ csúcstartomány adódott. $1024\ \text{B}$ MPU-veremkeret ($240\ \text{B}$ HFI / $224\ \text{B}$ SMO részlánc), $51{,}8\ \mu\text{s}$ GTM–ADC eltolás, $500\ \text{min}^{-1}$ felett elhagyott második szenzorolvasás |

**12-7. táblázat: A MIL-vizsgálatok numerikus és villamos beállításai (9.4.1. alfejezet).**

| Mennyiség | Érték |
|:---|:---|
| Referencia-generátor hívási periódusa | $1\ \text{ms}$ |
| Gyors szabályozási és diagnosztikai mintavételi periódus | $100\ \mu\text{s}$ |
| A motormodell fizikai lépésköze | $10\ \mu\text{s}$ |
| Numerikus megoldó | harmadrendű, rögzített lépésközű |
| PWM-frekvencia | $10\ \text{kHz}$ |
| Inverter-holtidő kitöltési aránya | $D_{\mathrm{dead}}=0{,}02425$ (9.6.1. alfejezet) |
| Közbenső köri feszültség | $28\ \text{V}$ alapállapot, $24\ \text{V}$ és $32\ \text{V}$ az érzékenységi vizsgálatban |
| Állórész-ellenállás a motormodellben | $8{,}0\ \text{m}\Omega$, állandó |
| Motormodell | keresőtáblás fluxus- és induktivitásmodell, változó induktivitással |
| HFI-injektálás | $5\ \text{V}$ amplitúdó, $2{,}5\ \text{kHz}$ vivőfrekvencia |
| Áramzaj | nulla az alapfutásokban, $\sigma_i=0{,}1\ \text{A}$ a perturbációs vizsgálatban |
| Futási hossz | $0{,}5\ \text{s}$ állandó alapjelnél, $2{,}2\ \text{s}$ átváltási rámpánál |
| Kiértékelési ablak | $0{,}4\ldots0{,}5\ \text{s}$, rámpánál a teljes futás |
| Nyomatékkorlát | a teljes hajtásra $24\ \text{N}\,\text{m}$ |

**12-8. táblázat: A négy nyílt hurkú előzetes próba hibamutatói (9.4.4. alfejezet).**

| Előzetes eset | Villamos szöghiba RMS | Sebességbecslési hiba RMS | Össznyomaték-követési hiba RMS |
|:---|:---|:---|:---|
| HFI, álló helyzet, nulla nyomatékkérés | $3{,}336^\circ$ | $6{,}420\ \text{min}^{-1}$ | $0{,}014\ \text{N}\,\text{m}$ |
| HFI, $100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ kérés | $179{,}205^\circ$ | $6{,}339\ \text{min}^{-1}$ | $0{,}532\ \text{N}\,\text{m}$ |
| SMO, $1000\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ kérés | $0{,}383^\circ$ | $1{,}510\ \text{min}^{-1}$ | $0{,}505\ \text{N}\,\text{m}$ |
| Hibrid rámpa, nulla nyomatékkérés | azonos a 12-12. táblázat nyílt hurkú sorával | azonos | azonos |

**12-9. táblázat: A kiinduló becslő egyeztetett vizsgálati tartománya (9.5. alfejezet).**

| Vizsgálat | Mechanikai fordulatszám | Teljes EPS-nyomatékkérés | Vizsgált hatás |
|:---|:---|:---|:---|
| HFI-munkapontok | $0$, $\pm100$, $\pm300\ \text{min}^{-1}$ | $0$, $\pm5$, $\pm10$, $\pm15$, $\pm20\ \text{N}\,\text{m}$ | Terhelés, sebesség és forgásirány hatása |
| SMO-munkapontok | $\pm500$, $\pm1000$, $\pm2000\ \text{min}^{-1}$ | Ugyanazon nyomatékpontok | Nagyobb sebességű követés és munkapontfüggés |
| Hibrid átváltás | $200\to600\to200\ \text{min}^{-1}$, mindkét forgásirányban | Állandó $0$, $+20$ vagy $-20\ \text{N}\,\text{m}$ | Átadás gyorsítás és lassítás alatt |
| Vezetési ciklusok | Az eredeti profilvektor szerint | Az eredeti profilvektor szerint | Teljes hajtás változó üzemi feltételek mellett |

**12-10. táblázat: A nyílt hurkú és zárt hurkú HFI-próba összehasonlítása a közös $0{,}4\ldots0{,}5\ \text{s}$ ablakban (9.5.1. alfejezet).**

| Próba | Teljes szöghiba RMS [°] | Tengelyhiba RMS [°] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|:---|:---|:---|:---|:---|
| Nyílt hurkú | 179,205 | 0,995 | 100,929 | 5,532 |
| Zárt hurkú | 152,941 | 27,079 | 99,234 | −4,643 |

**12-11. táblázat: A nyílt hurkú és zárt hurkú SMO-próba összehasonlítása a közös $0{,}4\ldots0{,}5\ \text{s}$ ablakban (9.5.2. alfejezet).**

| Próba | Teljes szöghiba RMS [°] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|:---|:---|:---|:---|
| Nyílt hurkú | 0,383 | 1000,884 | 5,505 |
| Zárt hurkú | 0,472 | 1000,881 | 5,485 |

**12-12. táblázat: A nyílt hurkú és zárt hurkú próba összehasonlítása a teljes $0\ldots2{,}2\ \text{s}$ átváltási profilra (9.5.3. alfejezet).**

| Próba | Teljes szöghiba RMS [°] | Sebességbecslési hiba RMS [min⁻¹] | Nyomatékkövetési hiba RMS [N m] |
|:---|:---|:---|:---|
| Nyílt hurkú | 10,791 | 13,553 | 1,129 |
| Zárt hurkú | 10,838 | 13,731 | 1,047 |

**12-13. táblázat: Az átváltási próbák teljes profilra számított villamos szöghibájának RMS-értékei. A cellák első értéke a nyílt hurkú, második értéke a zárt hurkú próbához tartozik.**

| Forgásirány | Össznyomatékkérés [N m] | RMS, 50 min⁻¹/s rámpa [°] | RMS, 500 min⁻¹/s rámpa [°] |
|:---|:---|:---|:---|
| Pozitív | 0 | 4,130 / 4,157 | 10,791 / 10,838 |
| Pozitív | +20 | 176,267 / Leállt | 175,407 / 63,073 |
| Pozitív | −20 | 7,035 / 101,849 | 14,681 / 102,531 |
| Negatív | 0 | 5,259 / 5,224 | 11,592 / 11,397 |
| Negatív | +20 | 6,663 / 101,394 | 13,757 / 101,674 |
| Negatív | −20 | 4,301 / Leállt | 4,936 / 73,530 |

**12-14. táblázat: Az eredeti profilok teljes időablakú villamos szöghibájának és össznyomaték-követési hibájának RMS-értékei. A cellákban a nyílt hurkú / zárt hurkú próba értékei szerepelnek.**

| Profil jellege | Időtartam [s] | Villamos szöghiba RMS [°] | Össznyomaték-követési hiba RMS [N m] |
|:---|:---|:---|:---|
| Parkolási kormányzás, 120 fok/másodperc | 34,20 | 2,738 / 4,561 | 0,972 / 1,439 |
| Parkolási kormányzás, 250 fok/másodperc | 17,20 | 6,172 / 5,398 | 1,147 / 1,016 |
| Parkolási kormányzás, 350 fok/másodperc | 13,20 | 7,016 / 6,736 | 1,115 / 1,635 |
| Kitérő manőver, 540 fok/másodperc | 8,20 | 3,539 / 4,132 | 0,644 / 1,257 |
| Nyolcas alakú profil | 39,20 | 2,407 / 2,699 | 0,607 / 1,430 |
| Kis sebességű, kézzel kialakított terhelési próba | 9,01 | 2,786 / 113,623 | 0,632 / 16,136 |
| Nagy sebességű, kézzel kialakított terhelési próba | 2,50 | 175,152 / 103,909 | 1,153 / 18,275 |
| Átváltási terhelési próba | 10,00 | 3,207 / Leállt | 0,704 / Leállt |

**12-15. táblázat: A polaritásdiagnosztika összehasonlító eredményei a $0{,}4\ldots0{,}5\ \text{s}$ ablakban (9.5.6. alfejezet). A munkapont az előírt sebességet és nyomatékot, az utolsó oszlop a tényleges átlagnyomatékot adja meg. A kísérleti változat becsült sebességgel vezeti tovább a próbatengelyt. Az eredeti változat $100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ munkapontja a 12-10. táblázat zárt hurkú sorában szerepel.**

| Vizsgálati kérés | Változat | Szöghiba RMS [°] | Átlagnyomaték [N m] |
|:---|:---|:---|:---|
| 100 min⁻¹, +5 N m | Kísérleti | 152,759 | −4,637 |
| 0 min⁻¹, +5 N m | Eredeti | 1,147 | 5,540 |
| 0 min⁻¹, +5 N m | Kísérleti | 1,052 | 5,538 |
| 100 min⁻¹, 0 N m | Eredeti | 178,496 | −0,000100 |
| 100 min⁻¹, 0 N m | Kísérleti | 178,491 | −0,000261 |
| 100 min⁻¹, +5 N m | Valódi sebességgel segített kontroll | 0,602 | 5,533 |
| 100 min⁻¹, +5 N m | Kísérleti, 100 ms előzetes várakozással | 152,945 | −4,643 |

**12-16. táblázat: A 9.6. alfejezet vizsgálatainak áttekintése (9.6. alfejezet).**

| Pont | Vizsgálat | Minta | Fő eredmény |
|---|---|---|---|
| 9.6.1 | Szimulációs illesztés, diagnosztika, inverter-holtidő | Három C-függvényillesztő blokk, 58 diagnosztikai mennyiség | A beágyazott C-modulok és a kéttekercselésű hajtásmodell azonos időalapú összekapcsolása |
| 9.6.2 | Állóhelyzeti indulás 270°-os kezdőszögről, dinamikus HFI-rámpák, kezdőszög-sorozat | 3 zajos pont, 34 rámpapont, 9 dinamikus pont, 16 kezdőszög | Harmonikusokkal $3/3$, $32/34$ és $9/9$. Harmonikusok nélkül $1/3$, $33/34$ és $8/9$. A kezdőszög-sorozatban az ellentétes pólusú költségellenőrzéssel mind a $16$ kezdőszögön (a $135^\circ$-os ponttal $17/17$) sikeres indulás ($\le 3{,}27^\circ$, illetve $\le 3{,}35^\circ$ csúcshiba, $19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás) |
| 9.6.3 | HFI–SMO átváltás és helyreállás nagy szöglökésből | 15 zavarelhárítási pont, 9 zavaresemény | Mindkét tekercsrendszeren teljesült. Az első tekercsrendszer újrazárási ideje $15{,}6\ldots127{,}4\ \text{ms}$ |
| 9.6.4 | Paraméter-érzékenység | 18 futás, holtidő-kompenzált modell | 16 futás $2{,}5^\circ$ alatt. A $\pm10\%$-os fluxus- és induktivitáseltérésnél legfeljebb $1{,}30^\circ$ (HFI) és $2{,}44^\circ$ (SMO), pólusvesztés nélkül. A $4\times$ ADC-kvantálás követésvesztést okozott |
| 9.6.5 | Összevetés a kiinduló becslővel | Eltérő vizsgálati mátrixok | Tendenciák szemléltetése, rangsor nélkül |
| 9.6.6 | Párosított kontrollok | Fluxustábla-eltérítés, hatodik harmonikus korrekciója, áramválasz-prediktor, dinamikus referencia | $0{,}90$-es fluxusskálán $1{,}769\ \text{N}\,\text{m}$ nyomatékhiba pólusvesztés nélkül. A hatodik harmonikus korrekciója a szöghiba hatodik harmonikusát $79{,}26\%$-kal, illetve $83{,}03\%$-kal csökkentette. A prediktor hatása munkapontfüggő |

## 12.4. Lezárt és nyitott validációs kérdések

A 12-17. táblázat a validációs kérdéseket és állapotukat foglalja össze. Az első három kérdés lezárt, mert mért eredmény zárja, a másik három részben lezárt, nyitott maradékukat az utolsó oszlop jelöli. A további kísérletek célja az összefüggő hibaforrások elkülönítése a próbapad jóváhagyott üzemi korlátain belül.

**12-17. táblázat: A validációs kérdések célja, értékelési módszere és állapota (lezárt vagy nyitott).**

| Vizsgálati cél | Összehasonlítási feltételek | Értékelendő mennyiségek | Állapot (lezárt / nyitott) és mérési eredmény |
|---|---|---|---|
| Indulási polaritásazonosítás megbízhatósága | Független indítások a teljes villamos periódust lefedő kezdőszögekről | Sikerarány, behúzási idő, hibás pólus és nyomatékirány | **Elvégezve (48 indításos kezdőszög-sorozat, 10.5. alfejezet, 12.7. függelék):** 24 villamos kezdőszög kétszeri bejárásával **sikerarány: $48 / 48$**, hibakódmentes, behúzási idő mediánja **$12{,}51\ \text{ms}$** ($12{,}01\ldots 42{,}81\ \text{ms}$, p95 = $14{,}27\ \text{ms}$), beállt szöghiba $\text{RMS}=2{,}04^\circ$. A kezdőszögek rögzített rácsot alkotnak, ezért csak a darabszám közölhető. |
| A HFI–SMO átváltás tranziens minősége | Azonos profil mindkét váltási irányban, közös időbélyegű gyors adatgyűjtés | A két becslő szöge és sebessége, pólusállapot, áram- és nyomatékcsúcs | **Elvégezve $100\ \mu\text{s}$-os telemetriával (ellenőrző méréssorozatok, 10.3. alfejezet, 12.7. függelék):** $32$ HFI → SMO és $30$ előtöltésen keresztüli SMO → HFI váltáson (illetve a véglegesített kódon $28+28$ váltáson) a tényleges $100\ \mu\text{s}$-os szöglökés HFI → SMO irányban **medián $0{,}04\ldots 0{,}11^\circ$, max. $0{,}24^\circ$** (az első méréssorozatban $0{,}17\ldots 0{,}20^\circ$, max. $0{,}39^\circ$), SMO → HFI irányban az első lépésen **medián $0{,}02\ldots 0{,}07^\circ$**, a $0{,}8\ \text{ms}$-os átmeneti előtöltés végén **medián $0{,}11\ldots 0{,}21^\circ$, max. $0{,}75^\circ$**. |
| A referencia és a feszültség–áram mintapárok időzítése | Szinkronizált szög-, áram- és PWM-adatok, a fordulatszám és a terhelés külön változtatásával | A statikus szögeltolódás és a sebességarányos késleltetés elkülönítése | **Elvégezve normamegőrző Cayley-integrátorral (hibrid validációs és $\pm 4000\ \text{min}^{-1}$-es ellenőrző felvétel, 12.7. függelék):** $\pm 4000\ \text{min}^{-1}$-en a terheletlen SMO-szöghiba átlaga a hosszú hibrid profilbeli $-5{,}19^\circ / +5{,}10^\circ$ értékről **$-0{,}31^\circ / -0{,}15^\circ$** ($\text{RMS}=0{,}96^\circ / 0{,}94^\circ$, az első ellenőrző mérésen $-0{,}50^\circ / -0{,}09^\circ$) értékre csökkent. A maradó **statikus eltolódás $-0{,}29^\circ$**, a sebességarányos maradó tag **$-0{,}21^\circ$ ($\approx 2{,}2\ \mu\text{s}$)** $\pm 4000\ \text{min}^{-1}$-en. |
| Nyomatékkövetés a próbapadon | A terhelőgép nyomatékjele a javított CANape-konverzióval, azonos időalapú adatok, a két tekercsrendszer külön és együttes terhelése | A mért és a kért nyomaték hányadosa és különbsége, lineáris illesztés meredeksége és eltolása | **Részben lezárt (nyitott: független kalibráció).** A hidegindítási felvételen és az ellenőrző méréssorozat felvételein a kétszeres konverziós tényezővel ($k_{\text{Tq}}=2{,}0$) javított tengelynyomaték a kért össznyomaték $97{,}5\ldots 99{,}3\%$-a (12.5. függelék), a két tekercsrendszer áram- és nyomatékmegosztása szimmetrikus ($50\% / 50\%$, $\lvert I_{q1}-I_{q2}\rvert < 0{,}3\ \text{A}$). |
| A paraméterazonosítás konvergenciája | Az optimalizáló célfüggvénye és kiértékelési ablaka az iteráció kezdetén és végén | Kezdeti és végső áramhiba, iterációszám, ismételhetőség | **Részben lezárt (nyitott: maradék áramhiba).** Két futás ($440$ rácspont) értékelhető: a pontonkénti áramhiba mediánja $8{,}23\ \text{A}$-ről $5{,}87\ \text{A}$-re csökkent, a pontonkénti legkisebb hiba mediánja $3{,}12\ \text{A}$, az iterációszám mediánja $8$ (12.7. függelék). A lépésköz és a leállási feltétel finomhangolása melletti maradék áramhiba mérése további feladat. |
| A beágyazott végrehajtás teljes erőforrásigénye | A teljes gyors megszakítás mindkét tekercsrendszerrel, az alkalmazás megszakítási kölcsönhatásaival | Futásidő és legnagyobb megfigyelt érték, veremhasználat, a statikus korlátokkal való összevetés | **Részben lezárt (nyitott: WCET és veremhatár).** A gyors motorvezérlő hívás mért futásidejének maximuma az öt alapfelvételen és a $100\ \mu\text{s}$-os ellenőrző méréssorozatokban $39\ldots 42\ \mu\text{s}$, az első méréssorozat összes (epizódokat is tartalmazó) felvételén $45\ldots 48\ \mu\text{s}$ a $100\ \mu\text{s}$-os periódusból, a megfigyelő statikus rész-veremkerete $240\ \text{B}$ (HFI) és $224\ \text{B}$ (SMO, 10.4. alfejezet). A teljes megszakítási lánc WCET- és veremhatár-igazolása további feladat. |

Az indulási sikerarány az egymástól független indítások számához viszonyítja a sikeres eseteket, és véletlen mintavétel esetén $95\%$-os Wilson-konfidenciaintervallum rendelhető hozzá. A sikertelen esetek teljes idősora is szükséges, mert a pólusazonosítás, az érzékenységi feltétel és a nyomatékképzés eltérő hibamechanizmust jelenthet.

A MIL és a próbapad összevetéséhez azonos referencia-idősor és kiértékelési ablak kell. A hosszú hibrid profil visszajátszása (10.6. alfejezet) nem reprodukálta a szöghiba nagyságát, ezért a gépmodell, az inverter- és mérőlánc-modell és a harmonikus korrekció hatását külön kísérletek különítik el. A fizikai nyomatékmérő értékét külön kell kezelni a becsült nyomatéktól.

## 12.5. A hidegindítási felvétel részletes eredményei

A 10.5. alfejezet összesítése a tizenkét jelenetes hidegindítási és üzemmódváltási alapfelvételen alapul. A jeleneteket az automatizált tesztszkript rögzíti, amelynek a felvétel utáni változata újabb a felvételkor futónál: a munkaponttáblák azonosak, az engedélyezési jelzők kezelése eltérhet. Az engedélyezési él a fő állapotgép kikapcsolt állapotból való kilépése, a szenzor nélküli visszacsatolás kezdete a szenzoros szöget kiválasztó jelzőbit nullára váltása, mindkettő $2\ \text{ms}$ felbontású. A hibajelzéseket a gyors, $100\ \mu\text{s}$-os csoport adja: az ugrásindítási és a helyreállítási hibajelzés külön értékkel szerepel (12-18. ábra). A lassú csoport $39\,968$ mintát tartalmaz, ebből a $3\ \text{ms}$-nál nagyobb mintaközök időaránya $0{,}23\%$. A gyors csoportban nincs hézag.

![A hidegindítási felvétel három jelenetének kezdeti szakasza](<../abrak/figures/chapter10/fig_10_8_coldstart_polarity_and_recovery.png>){width=88%}

**12-18. ábra: A villamos szöghiba és a koordinátor állapota az engedélyezés utáni első $120\ \text{ms}$-ban a hidegindítási felvétel 1., 2. és 10. jelenetében. A narancssárga pontok szenzoros, a kék pontok szenzor nélküli visszacsatolású mintákat jelölnek. A szaggatott függőleges vonal a hibakód megjelenését mutatja.**

Az 1. jelenetben (a) a becsült szög a szenzor nélküli visszacsatolás bekapcsolása után mintegy $10\ \text{ms}$-ig közel $180^\circ$-kal eltért, majd a zárolás pillanatában $-15^\circ$ környékére ugrott, és hozzávetőleg $50\ \text{ms}$ alatt a $\pm5^\circ$-os sávba simult. A 2. jelenetben (b) a hiba kezdetben szintén közel $180^\circ$ volt, mintegy $38\ \text{ms}$ után haladt át a nulla körüli értéken, és $-55^\circ$-os átlendülés után, az SMO-követési állapot $68\ \text{ms}$-os zárolását követően állt be. A hibakód $41\ \text{ms}$-nál jelent meg. A 10. jelenetben (c) a $+94^\circ$ kezdeti hiba $10\ \text{ms}$ alatt nulla közelébe csökkent, majd a HFI-állapot $46\ \text{ms}$-os zárolásáig $-25^\circ$ és $+5^\circ$ között maradt (12-18. és 12-19. táblázat).

**12-18. táblázat: A hidegindítási alapfelvétel jelenetei. A zárolt állapotok időrendben szerepelnek, az RMS-érték a zárolás utáni B, illetve a C szakaszra vonatkozik.**

| Sz. | $n_1\to n_2$ [min⁻¹] | Zárolt állapotok | Első zárolás [ms] | RMS: B / C [°] | Megjegyzés |
|---|---|---|---:|---:|---|
| 0 | 0 | HFI | 13,9 | 3,30 / 1,41 | |
| 1 | 150 | HFI | 11,9 | 2,56 / 2,05 | 5 minta $90^\circ$ felett |
| 2 | 350 → 600 | SMO | 68,0 | 3,02 / 2,79 | hibakód |
| 3 | 500 | SMO | 0 | 0,70 / 3,59 | |
| 4 | 800 | SMO | 2,0 | 2,86 / 4,01 | |
| 5 | −800 | SMO | 1,8 | 3,07 / 3,94 | |
| 6 | 1500 | SMO | 2,0 | 3,64 / 3,79 | |
| 7 | −1500 → −150 | SMO → HFI | 1,8 | 3,90 / 4,84 | C maximum $12{,}3^\circ$ |
| 8 | 1000 → 100 | SMO → előtöltés → HFI | 0 | 3,83 / 2,95 | nincs kétlépéses árnyék |
| 9 | 1000 → 2000 | SMO | 0 | 3,84 / 3,76 | csak SMO |
| 10 | 100 | HFI | 46,0 | 1,84 / 6,72 | csak HFI, hibakód |
| 11 | 800 | SMO | 0 | 3,86 / 3,83 | harmonikus korrekció ki |

**12-19. táblázat: A hidegindítási felvétel jelenetenkénti kiegészítő mutatói. A kezdeti hiba az engedélyezés utáni első naplózott mintához tartozik, amikor a szenzoros visszacsatolás még aktív. A C szakasz mutatói a teljes szakaszra, a $\Delta M$ (a javított terhelőgép-nyomaték és a kért nyomaték különbsége) és az $I_q$ a második munkapont állandósult ablakára vonatkoznak.**

| Sz. | $M_1\to M_2$ [N m] | Kezdeti hiba [°] | Hiba-kód | C átlag [°] | C maximum [°] | $\Delta M$ [N m] | $I_q$ [A] |
|---|---|---:|---|---:|---:|---:|---:|
| 0 | 0 → 10 | −7,2 | – | 0,42 | 4,57 | −0,18 | 71,8 |
| 1 | 5 → 15 | −166,0 | – | 0,77 | 5,78 | −0,11 | 105,6 |
| 2 | 5 → 5 | −91,3 | ugrásindítási, helyreállítási | 2,74 | 3,94 | −0,13 | 35,5 |
| 3 | 0 → 10 | 1,8 | – | 3,47 | 5,99 | −0,11 | 70,2 |
| 4 | 5 → 20 | 130,8 | – | 3,94 | 5,88 | −0,24 | 145,5 |
| 5 | −5 → −15 | −99,4 | – | −3,89 | 5,63 | +0,14 | −106,4 |
| 6 | 15 → 20 | −172,3 | – | 3,74 | 5,49 | −0,23 | 146,9 |
| 7 | −15 → −15 | 31,6 | – | −4,51 | 12,29 | +0,13 | −105,9 |
| 8 | 10 → 10 | 3,3 | – | 1,98 | 7,76 | −0,07 | 69,7 |
| 9 | 10 → 10 | 3,6 | – | 3,72 | 5,37 | −0,10 | 71,2 |
| 10 | 10 → 20 | 94,3 | ugrásindítási, helyreállítási | 5,67 | 16,11 | −0,41 | 144,8 |
| 11 | 10 → 10 | 3,2 | – | 3,80 | 5,03 | −0,15 | 70,4 |

A 12-19. táblázatban a 4–6. jelenet nagy kezdeti hibája nem polaritáshibás indulást jelent: ezekben a jelenetekben a szenzor nélküli visszacsatolású szakaszban egyetlen minta sem haladta meg a $90^\circ$-ot. A terhelőgép nyomatékjelének CANape-beli konverziós tényezője a felvételen a valós érték fele volt. A táblázat a kétszeres tényezővel javított jelet használja. A javított nyomaték a második munkapontban a kért érték $97{,}5\ldots 99{,}3\%$-a, vagyis nagysága jelenetenként $0{,}07\ldots 0{,}41\ \text{N}\,\text{m}$-rel ($0{,}7\ldots 2{,}5\%$-kal) marad el a kérttől. Az ECU-kéréssel való egyezés a javított tényezőt támasztja alá, de független kalibrációt nem helyettesít, és a $6\ \text{ms}$-os CAN-mintavétel miatt csak az állandósult ablak átlagára érvényes.

## 12.6. Az állóhelyzeti indulás részletes eredményei a kezdeti rotorszög függvényében

A 9.6.2. alfejezet 9-5. ábrája az állóhelyzeti indulási sorozat összegzése. A sorozat 16 kezdeti villamos szöget tartalmaz: a $0^\circ\ldots330^\circ$ tartományt $30^\circ$-onként, valamint a $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$ szöget (kiegészítve a $135^\circ$-os ellenőrző ponttal). A szimulátor a rotor kezdeti szögét az indulás pillanatában $0{,}1^\circ$ tűréssel ellenőrizte, a becslő kezdeti szöge minden esetben $0^\circ$ volt. A vizsgálat nulla hozzáadott áramzajjal, névleges táblákkal, a szimulált motor felharmonikus fluxustagjaival és a becslő átlagos fluxustábláival futott. Az eredmények ezért a modellfeltételekre és az állóhelyzeti indulásra érvényesek. A 12-20. táblázat a továbbfejlesztett teljes fluxustérképes HFI (a 8.3.5. alfejezet szerinti $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ ellentétes pólusú költségellenőrzéssel ellátott) első tekercsrendszerbeli mutatóit tartalmazza: mind a 16 kezdőszögön (és a $135^\circ$-os kiegészítő ponton is, $17/17 = 100\%$) megfelelő az indulás és a $20\ \text{N}\,\text{m}$-es nyomatéklépcső is. A második tekercsrendszer minden esetben azonos verdiktet adott.

**12-20. táblázat: Az állóhelyzeti indulás eredményei a rotor kezdeti villamos szöge szerint a továbbfejlesztett teljes fluxustérképes HFI-algoritmussal (16/16 sikeres szög). A verdikt a beállt ablak körkörös szöghibájából következik: megfelelő, ha a hiba legfeljebb $30^\circ$ és a pólus megerősített.**

| Kezdőszög [°] | Verdikt | Pólus megerősítve [ms] | Beállt RMS / medián [°] | Beállt maximum [°] | Átlagnyomaték $20\ \text{N}\,\text{m}$ kérésnél [N m] |
|---:|---|---:|---:|---:|---:|
| 0 | megfelelő | 22,9 | 1,55 | 1,57 | 20,13 |
| 15 | megfelelő | 30,2 | 1,78 | 2,19 | 20,12 |
| 30 | megfelelő | 22,3 | 0,92 | 0,96 | 21,01 |
| 45 | megfelelő | 27,0 | 1,12 | 1,53 | 21,92 |
| 60 | megfelelő | 23,9 | 1,97 | 2,49 | 21,68 |
| 75 | megfelelő | 19,7 | 0,34 | 0,69 | 21,30 |
| 90 | megfelelő | 24,8 | 2,74 | 3,17 | 21,52 |
| 105 | megfelelő | 22,4 | 2,90 | 3,27 | 21,46 |
| 120 | megfelelő | 24,5 | 0,75 | 1,07 | 20,61 |
| 150 | megfelelő | 19,6 | 0,93 | 0,96 | 20,01 |
| 180 | megfelelő | 29,1 | 1,68 | 1,78 | 20,13 |
| 210 | megfelelő | 19,5 | 0,90 | 1,10 | 21,02 |
| 240 | megfelelő | 24,1 | 1,98 | 2,27 | 21,68 |
| 270 | megfelelő | 24,5 | 2,80 | 3,09 | 21,52 |
| 300 | megfelelő | 23,8 | 0,83 | 1,19 | 20,61 |
| 330 | megfelelő | 22,2 | 0,83 | 0,94 | 20,01 |

**Az ellentétes pólusú költségellenőrzés nélküli ablációs vizsgálat.** A 8.3.5. alfejezet $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ ellentétes pólusú költségellenőrzésének szükségességét külön ablációs sorozat vizsgálta (12-19. ábra, 12-20. ábra és 12-21. táblázat). Költségellenőrzés nélkül a $90^\circ\ldots 240^\circ$ közötti hét kezdőszögön az első, $\pm 90^\circ$-ra visszahajtott újrairányítás a becslőt a fordított pólusra állította ($162{,}3^\circ\ldots 180{,}0^\circ$ legnagyobb hiba), ahol a szűrt költség ($0{,}0059\ldots 0{,}53$) nem érte el a $0{,}005$-ös zárolási küszöböt. Kiegészítő diagnosztikai futások a három kritikus szögön ($90^\circ$, $150^\circ$, $180^\circ$) azt mutatták, hogy a hiba a szimulált motor átlagos fluxustábláival (felharmonikusok nélkül, $161{,}0^\circ\ldots 175{,}8^\circ$ legnagyobb hibával) és $0{,}1\ \text{A}$ effektív értékű fázisáram-zajjal ($164{,}5^\circ\ldots 179{,}9^\circ$) is fennáll, a becslőt a valós szögről indítva viszont a $90^\circ$-os és $180^\circ$-os eset hibátlanul beáll ($3{,}09^\circ$ és $1{,}42^\circ$ csúcshiba, $22{,}3$ és $22{,}7\ \text{ms}$ póluszárolás). A költségellenőrzéssel az első újrairányítás ($3\ \text{ms}$-nál) közvetlenül a valós északi pólusra fordít, így a teljes $[0^\circ;\,360^\circ)$ villamos perióduson helyreáll a $100\%$-os indulási sikerarány.

![Állóhelyzeti indulás jelei](<../abrak/figures/chapter9/fig_9_21b_startup_failure_signals.png>){width=95%}

**12-19. ábra: Az állóhelyzeti HFI-indulás első $60\ \text{ms}$-a a $270^\circ$-os (sikeres), a $90^\circ$-os (tartott fordított pólus) és a $105^\circ$-os (ismétlődő újrairányítás) kezdőszögnél, a pólus-helyreállítás nélküli alapváltozattal (12.2. függelék), hozzáadott áramzaj nélkül. Soronként: a valós és a becsült szög, a szögbecslési hiba, a szűrt illesztési költség a $0{,}005$-os zárási küszöbbel, a gyűjtési mód, a szűrt pólusbizonyíték és a pásztázás legjobb jelöltje. A sikertelen oszlopokban a költség nem csökken a küszöb alá.**

![Pólus-helyreállítás hatása](<../abrak/figures/chapter9/fig_9_21c_startup_fix_candidate.png>){width=90%}

**12-20. ábra: A pólus-helyreállítás nélküli alapváltozat és a továbbfejlesztett indulási pólus-helyreállítás összevetése a $90^\circ$, $105^\circ$, $180^\circ$ és $240^\circ$ kezdőszögnél a $0{,}6\ \text{s}$-os indulási profilon, hozzáadott áramzaj nélkül. Soronként: a szögbecslési hiba, a szűrt illesztési költség (a pontozott vonal a $0{,}005$-os zárási küszöb) és a főállapot ($0$ indulás, $1$ normál, $4$ hiba).**

**12-21. táblázat: A hét kritikus kezdőszög és a $270^\circ$-os kontroll az alapváltozatban és a továbbfejlesztett indulási pólus-helyreállítással (névleges táblák, hozzáadott áramzaj nélkül). Az újrairányítás előtti és utáni szög a $3\ \text{ms}$-nál rögzített HFI-becslés. A javított változat szöghibája a $0{,}6\ \text{s}$-os indulási profil, az átlagnyomaték a teljes $1{,}6\ \text{s}$-os profil $20\ \text{N}\,\text{m}$-es szakaszának értéke.**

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

Az alfejezet a 10. fejezetben nem részletezett próbapadi adatokat összesíti: a próbapad áttekintő fényképét (12-21. ábra), öt alapfelvétel közös szöghiba- és átváltási statisztikáját, a fordulatszám- és terhelésfüggő szöghibát, az alapfelvételekből adódó szoftverfinomításokat és a $100\ \mu\text{s}$-os ellenőrző méréssorozatok eredményeit, valamint a paraméterazonosító (automatikus hangoló) futások konvergenciáját. A szöghiba a 10.1.2. alfejezet szerinti TLE5014 referenciához viszonyított, körszöghelyesen számított diagnosztikai érték. Kizárólag olyan minták szerepelnek benne, amelyeknél a szenzoros szögvisszacsatolás ki volt kapcsolva. Az első méréssorozat 38 alapfelvételében a szögcsatornát tartalmazó lassú csoport mintavételi ideje $2\ \text{ms}$, a gyors csoporté $100\ \mu\text{s}$ volt, ezért az alapfelvételeken az átváltások vizsgálata $2\ \text{ms}$-os mintapárokra korlátozódik.

**A mérőeszközök.** A nyomatékot Kistler 4503B sorozatú nyomatékmérő szolgáltatta, a szögreferencia az Infineon TLE5014SP16D mágneses szögadó (jellemzőiket a 10.1.2. alfejezet adja).

![A próbapad fényképe](<../abrak/figures/chapter10/fig_10_1b_test_bench_overview_photographs.png>)

**12-21. ábra: A próbapad áttekintő fényképe a védőburkolat nyitott állapotában. A vizsgált EPS-motor a vezérlőegységével a próbapad közepén, a terhelőgépek és a nyomatékmérők a két oldalán helyezkednek el.**

### 12.7.1. Az öt alapfelvétel közös szöghiba- és átváltási statisztikája

Az öt alapfelvétel a teljes üzemi tartományú rövid hibrid profil, a kibővített csatornakészletű hosszú hibrid profil, a nagy sebességű ($\pm 4000\ \text{min}^{-1}$-es) profil, a tizenkét jelenetes hidegindítási alapfelvétel és a $\pm2000\ \text{min}^{-1}$ tartományú profil. A felvételek együtt $509{,}8\ \text{s}$ szenzor nélküli visszacsatolású időt tartalmaznak, ebből a HFI-ág $140\,424$, az SMO-ág $114\,381$ mintát ad. Mintasúlyozottan a HFI-ág szöghibájának RMS-értéke $4{,}31^\circ$, az SMO-ágé $3{,}77^\circ$. A HFI- és SMO-állapotú mintákban a hiba egyetlen mintában sem haladta meg a $30^\circ$-ot (a zárolás előtti indulási minták nem szerepelnek benne). A rövid hibrid, a $\pm2000\ \text{min}^{-1}$-es és a hosszú hibrid profil felvételén a hibakódcsatorna végig nulla volt ($414{,}8\ \text{s}$, ebből $409{,}8\ \text{s}$ szenzor nélküli visszacsatolással). A nagy sebességű profil felvételének két hibaepizódja a $t=56{,}1251\ \text{s}$-nál, a szenzoros visszacsatolásra váltáskor jelent meg. A hidegindítási felvétel hibaepizódjait a 10.5. alfejezet, az öt felvétel összesített szöghibáját a 12-22. táblázat ismerteti.

**12-22. táblázat: Az öt felvétel szenzor nélküli visszacsatolású mintáinak diagnosztikai villamos szöghibája. A cellák értékei sorrendben az RMS, a 95. percentilis és az abszolút maximum.**

| Felvétel | Szenzor nélküli idő [s] | HFI: RMS / p95 / max [°] | SMO: RMS / p95 / max [°] | Átváltási pár |
|---|---:|---|---|---:|
| Rövid hibrid | 113,2 | 5,17 / 10,59 / 18,3 | 2,66 / 4,92 / 10,2 | 13 |
| ±2000 min⁻¹ | 146,2 | 3,53 / 7,41 / 21,3 | 2,94 / 4,77 / 9,3 | 12 |
| Hosszú hibrid | 150,4 | 3,70 / 7,95 / 21,2 | 3,91 / 6,67 / 27,4 | 17 |
| Nagy sebességű | 57,9 | 6,22 / 12,91 / 19,5 | 5,79 / 10,08 / 24,6 | 7 |
| Hidegindítás | 42,1 | 3,65 / 7,35 / 25,8 | 3,58 / 4,73 / 13,7 | 1 |
| Együtt | 509,8 | 4,31 / 9,20 / 25,8 | 3,77 / 6,76 / 27,4 | 50 |

Átváltási párnak a közvetlenül szomszédos, HFI- és SMO-követési állapotú, szenzor nélküli visszacsatolású mintapár számít, ha a mintaköz legfeljebb $3\ \text{ms}$. Az $55$ jelölt párból $5$ (a nagy sebességű profilban egy, a hidegindítási felvételen négy) a mintaköz vagy a visszacsatolási mód miatt kizárásra került. A hibaváltozás a két minta szöghibájának körszöghelyes különbsége. Ez a rotor mozgását, a becslő dinamikáját és a referencia időzítését is tartalmazza, a belső szöglökést a $2\ \text{ms}$-os telemetria nem oldja fel (12-23. táblázat).

**12-23. táblázat: Az átváltási párok szomszédos mintái közötti diagnosztikai hibaváltozás irányonként. A medián, a 95. percentilis (p95) és a maximum az abszolút értékre vonatkozik, az átlag előjeles.**

| Irány | Pár | Medián [°] | p95 [°] | Max. [°] | Átlag [°] | Fordulatszám [min⁻¹] |
|---|---:|---:|---:|---:|---:|---|
| HFI → SMO | 29 | 0,56 | 1,23 | 1,51 | +0,08 | −415 … 414 |
| SMO → HFI | 21 | 1,41 | 3,53 | 3,58 | −0,65 | −302 … 300 |

A HFI → SMO párok $i_q=-185{,}7\ldots+188{,}0\ \text{A}$, az SMO → HFI párok $i_q=-107{,}9\ldots+177{,}7\ \text{A}$ között keletkeztek. A mintaközök mediánja $1{,}8\ \text{ms}$, illetve $2{,}3\ \text{ms}$, legnagyobb értékük $2{,}7\ \text{ms}$. A $2^\circ$-ot meghaladó hibaváltozások mind az SMO → HFI irányban fordultak elő, összesen öt párnál. A rövid hibrid profil felvételének irányonként legnagyobb szomszédos hibaváltozású átváltáspárját a 12-24. táblázat, nagyított időbeli környezetüket a 12-22. ábra mutatja.

**12-24. táblázat: A rövid hibrid felvétel irányonként legnagyobb szomszédos diagnosztikai hibaváltozású átváltáspárja.**

| Irány | Mintaköz [ms] | Diagnosztikai hibaváltozás [°] |
|---|---:|---:|
| HFI → SMO | 1,490 | −1,188 |
| SMO → HFI | 2,403 | −3,154 |

![Átváltási részletek](<../abrak/figures/chapter10/fig_10_7_sampled_handover_windows.png>){width=80%}

**12-22. ábra: A 12-24. táblázat két eseményének részlete. A pontok naplózott minták. A szürke sáv az utolsó régi és az első új állapotú minta közti, belső részleteiben nem feloldott időköz. Az időtengely nullája az első újállapot-minta.**

### 12.7.2. Fordulatszámfüggő szöghiba

![Szöghiba a fordulatszám függvényében](<../abrak/figures/chapter10/fig_10_9_bench_speed_and_handover.png>)

**12-23. ábra: (a) A hosszú hibrid felvétel HFI- és SMO-ágának átlagos diagnosztikai szöghibája és szórása a fordulatszám függvényében, $\lvert i_q\rvert<6\ \text{A}$ mellett, $500\ \text{min}^{-1}$ széles sávokban (legalább $200$ minta). (b) Az öt felvétel átváltási párjai közötti hibaváltozás. A vízszintes vonalak az abszolút érték mediánját jelölik.**

**12-25. táblázat: A hosszú hibrid felvétel terheletlen szakaszának ($\lvert i_q\rvert<6\ \text{A}$) diagnosztikai szöghibája fordulatszámsávonként.**

| Ág | Fordulatszámsáv [min⁻¹] | Mintaszám | Átlag [°] | Szórás [°] | RMS [°] | Abszolút maximum [°] |
|---|---|---:|---:|---:|---:|---:|
| HFI | −250 … 250 | 13 743 | 1,87 | 1,87 | 2,64 | 10,69 |
| HFI | 250 … 750 | 1 027 | 0,59 | 1,50 | 1,61 | 7,25 |
| SMO | −4250 … −3750 | 1 733 | 5,10 | 0,84 | 5,17 | 7,49 |
| SMO | −3750 … −3250 | 333 | 3,96 | 1,12 | 4,11 | 6,40 |
| SMO | −3250 … −2750 | 333 | 2,25 | 1,14 | 2,52 | 4,95 |
| SMO | −2750 … −2250 | 333 | 0,33 | 1,04 | 1,09 | 3,02 |
| SMO | −2250 … −1750 | 333 | −0,34 | 0,84 | 0,91 | 2,33 |
| SMO | −1750 … −1250 | 1 895 | −0,23 | 0,56 | 0,60 | 1,96 |
| SMO | −1250 … −750 | 417 | −0,24 | 0,70 | 0,74 | 1,96 |
| SMO | −750 … −250 | 1 583 | 0,26 | 1,12 | 1,15 | 5,47 |
| SMO | 250 … 750 | 1 931 | −0,54 | 1,22 | 1,33 | 5,96 |
| SMO | 750 … 1250 | 417 | 0,04 | 0,73 | 0,73 | 2,66 |
| SMO | 1250 … 1750 | 1 896 | 0,04 | 0,62 | 0,62 | 2,20 |
| SMO | 1750 … 2250 | 333 | 0,12 | 0,85 | 0,86 | 2,06 |
| SMO | 2250 … 2750 | 332 | −0,47 | 1,02 | 1,12 | 3,07 |
| SMO | 2750 … 3250 | 334 | −2,42 | 1,15 | 2,67 | 5,07 |
| SMO | 3250 … 3750 | 332 | −4,09 | 1,12 | 4,24 | 6,98 |
| SMO | 3750 … 4250 | 1 746 | −5,19 | 0,85 | 5,25 | 7,43 |

A 12-23. ábra és a 12-25. táblázat alapján az SMO-ág RMS-hibája a $\pm750\ldots\pm2250\ \text{min}^{-1}$ sávokban $0{,}60\ldots0{,}91^\circ$, az átlag $-0{,}34\ldots+0{,}12^\circ$ között marad. A HFI-ág RMS-hibája a $\pm250\ \text{min}^{-1}$ sávban $2{,}64^\circ$, a $250\ldots750\ \text{min}^{-1}$ sávban $1{,}61^\circ$. A $\pm2500\ \text{min}^{-1}$ feletti sebességeknél az SMO-ág átlagos hibája a forgásiránnyal ellentétes előjelű és növekszik: $-5{,}19^\circ$ a $+4000\ \text{min}^{-1}$, $+5{,}10^\circ$ a $-4000\ \text{min}^{-1}$ körüli sávban. A jelenség késleltetés jellegű hibára utal, mivel négy póluspárnál az $5{,}2^\circ$ villamos szögeltérés $4000\ \text{min}^{-1}$-en mintegy $54\ \mu\text{s}$-nak felel meg. A rögzítés utáni elemzés ezt a megfigyelő álló keretbeli integrátorának mezőgyengítés közbeni utánfutásával magyarázza (12.7.4. alfejezet), amely $\pm4000\ \text{min}^{-1}$-en $\pm5{,}14^\circ$ szöghibát és $10{,}12\ \text{A}$ belső áramhibát okozott. A mért $5{,}1\ldots5{,}2^\circ$ ezzel egyezik. A szenzor időzítésének hozzájárulása ezért e felvételből nem választható szét (12.4. függelék).

### 12.7.3. A terhelésfüggő eltolás

A 12-26. táblázat az SMO-ág szöghibáját az $500\ldots2500\ \text{min}^{-1}$ fordulatszám-tartományban az $\lvert i_q\rvert$ szerinti sávokban mutatja a hosszú hibrid profil felvételén. Az utolsó két oszlop a rövid hibrid és a $\pm2000\ \text{min}^{-1}$-es profil felvételének azonos eljárással számított átlaga.

**12-26. táblázat: Az SMO-ág diagnosztikai szöghibája a hosszú hibrid felvételen $500\ldots2500\ \text{min}^{-1}$ között, az $\lvert i_q\rvert$ szerinti sávokban.**

| Áramsáv [A] | Minta | Átlag [°] | Szórás [°] | RMS [°] | p95 [°] | Rövid hibrid [°] | ±2000 min⁻¹ [°] |
|---|---:|---:|---:|---:|---:|---:|---:|
| 0 … 20 | 7 789 | −0,11 | 0,85 | 0,86 | 1,70 | −0,16 | −0,10 |
| 20 … 60 | 4 810 | +3,25 | 0,65 | 3,31 | 4,36 | +3,02 | +3,13 |
| 60 … 120 | 8 941 | +4,14 | 0,67 | 4,19 | 5,25 | +3,40 | +3,89 |
| 120 … 230 | 2 025 | +7,16 | 1,18 | 7,26 | 9,51 | +4,85 | +4,18 |

Pozitív $i_q$ mellett az átlag mindkét forgásirányban pozitív. Negatív $i_q$ mellett a hosszú hibrid profil ebben a fordulatszám-tartományban nem tartalmaz mintát. A sávon belüli szórás $0{,}65\ldots1{,}2^\circ$, vagyis a hiba nagy része sima, a munkaponttal együtt változó eltolás. Az utolsó sáv a hosszú hibrid profilban csak a $25\ \text{N}\,\text{m}$-es, $500\ldots1016\ \text{min}^{-1}$ sebességű munkapontokból ($i_q=168\ldots197\ \text{A}$) áll, a rövid hibrid és a $\pm2000\ \text{min}^{-1}$-es profil legfeljebb $164\ \text{A}$-es árammal érte el ezt a sávot, ezért az áram és a sebesség hatása itt nem választható szét. A terheletlen szakaszon ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le2500\ \text{min}^{-1}$) az SMO-ág szöghibájának átlaga és szórása a hosszú hibrid profilban $-0{,}13^\circ$ és $0{,}94^\circ$ ($9138$ minta, RMS $0{,}95^\circ$, p95 $1{,}95^\circ$, maximum $5{,}96^\circ$), a $\pm2000\ \text{min}^{-1}$-es profilban $-0{,}11^\circ$ és $0{,}81^\circ$ ($12\,278$ minta), a rövid hibrid profilban $-0{,}17^\circ$ és $0{,}81^\circ$ ($11\,924$ minta). Az eltolás három felvételen ismétlődik, a rövid hibrid profil azonban korábbi kódállapotban készült. A mágneses modell, a mérőlánc és a referencia hozzájárulását az adatok nem különítik el.

### 12.7.4. Az alapfelvételek szoftverállapota és a feltárt szoftverfinomítási irányok

A $\pm2000\ \text{min}^{-1}$-es, a hosszú hibrid, a nagy sebességű és a hidegindítási alapfelvétel kiértékeléséből négy szoftveres továbbfejlesztési irány adódott, amelyeket az első méréssorozat alapfelvételei még nem tartalmaztak. Az első finomítás a szenzoros visszacsatolásra történő visszaváltáskor előtölti a sebességszűrőket: a nagy sebességű profil alapfelvételén a $t=56{,}1251\ \text{s}$ pillanatban a szűrt sebesség $900\ \mu\text{s}$-ra nullára esett, ez okozta a két hibaepizódot (helyreállítási hibajelzés). A második finomítás a forgó hajtásból induló szenzor nélküli üzem bekapcsolásakor előtölti mindkét megfigyelőt, és megőrzi az ismert pólust, megszüntetve a forgó indulások nyomatékvesztését és helyreállítási hibajelzését. A harmadik finomítás a megfigyelő integrátorát normamegőrző (Cayley) forgatással vezeti: a rögzítés utáni elemzés szerint az explicit integrátor $\pm4000\ \text{min}^{-1}$-en okozott $\pm5{,}14^\circ$ szöghibát (12.7.2. alfejezet), amelyet a Cayley-forgatás elméletileg $0{,}00^\circ$-ra csökkent. A negyedik vizsgált irány az SMO-beli felharmonikus fluxuskorrekció elhagyását és az áramderivált csillapítását elemezte, mivel a nagy sebességű profil SMO-mintáiban a $\lvert n\rvert<625\ \text{min}^{-1}$, $\lvert i_q\rvert\ge120\ \text{A}$ munkapontokon ($3940$ minta) a hatodik felharmonikus miatt a szöghiba szórása $9{,}04^\circ$ volt ($600\ \text{min}^{-1}$, $15\ \text{N}\,\text{m}$ mellett $4{,}86^\circ$, $1000\ \text{min}^{-1}$, $25\ \text{N}\,\text{m}$ mellett $8{,}79^\circ$). A négy alapfelvétel nem tartalmaz közvetlen verziószámot, ezért a szoftverállapot közvetett bizonyítékokból (memóriacím-kiosztás, állapotgép-kódolás, skalár szögsebesség-jel) határozható meg: két, csak néhány forrássorban eltérő változat egyeztethető össze vele, a későbbi valószínűbb. A rövid hibrid felvétel korábbi változatban készült, ezért összevetése a többivel két szoftverállapotot hasonlít össze.

### 12.7.5. A szoftverfinomítások, a 48 és 35 indításos kezdőszög-sorozatok, valamint a véglegesített ECU-kód $100\ \mu\text{s}$-os igazolása

Az alapfelvételeket két, $100\ \mu\text{s}$-os szög- és állapottelemetriával rögzített ellenőrző méréssorozat követte. Az első sorozat a november 3-i szoftverállapothoz kapcsolódik. A november 10-i sorozathoz használt ECU-változat irányváltáskor módosítja a fáziszárt hurok erősítését. A statikus veremvizsgálat külön nyilvántartott objektumfájlokon alapult.

A két méréssorozat eredményeit a 12-27. táblázat és a 12-24. ábra veti össze. A behúzási időket a 10-5. ábra mutatja. Az állapotváltások száma a szomszédos gyors minták eltérő állapotértékeinek száma, míg az ágváltás a HFI és az SMO közötti teljes átmenet.

1. **Állóhelyzeti kezdőszög-sorozatok ($48/48$ és $35/35$ indítás).** A beállt szöghibát mindkét sorozatban a HFI-követésbe lépést követő $0{,}25$ és $0{,}75\ \text{s}$ közötti mintákból, $|i_q|<6\ \text{A}$ mellett számítva rendre $2{,}04^\circ$ és $1{,}85^\circ$ RMS adódott. A két sorozat teljes HFI-ablakán, a $+10\ \text{N}\,\text{m}$-es lépcsővel együtt $2{,}61^\circ$, illetve $2{,}29^\circ$ volt az RMS.
2. **Tizenkét jelenetes hidegindítási és átkapcsolási ellenőrző felvétel ($80{,}7\ \text{s}$, $807\,132$ gyors minta):** A forgó hajtásból induló előtöltéssel **mind a 12 jelenet ($12/12$) a minták $100\%$-ában hibakódmentesen** futott le, megszüntetve az alapfelvétel 2. és 10. jelenetének helyreállítási hibajelzéses epizódjait. A 0. (állóhelyzeti) jelenet $13{,}91\ \text{ms}$, a 11 forgó jelenet ($100\ldots 1500\ \text{min}^{-1}$) egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ (8 ciklus) alatt zárolt, és a zárolás előtti legnagyobb szöghiba is $\le 6{,}5^\circ$ maradt ($90^\circ$ feletti minta nélkül).
3. **46 lépéses hibrid validációs felvételek ($152{,}0\ \text{s}$, illetve $151{,}6\ \text{s}$) és nagy sebességű ($\pm 4000\ \text{min}^{-1}$-es) felvételek ($63{,}4\ \text{s}$, illetve $62{,}9\ \text{s}$):** A hibrid validáció mindkét méréssorozatban a minták $100\%$-ában hibakód nélkül futott le. A véglegesített ECU-kódon ($1\,516\,231$ minta, $0$ újrazárási ciklus, összesen $28$ állapotváltás) a HFI szöghiba-RMS-e **$3{,}56^\circ$** ($+1{,}07^\circ\pm 3{,}40^\circ$), az SMO szöghiba-RMS-e pedig az új ECU-változattal $3{,}73^\circ$-ról **$2{,}96^\circ$-ra** ($+1{,}73^\circ\pm 2{,}41^\circ$, csúcs–csúcs $39{,}13^\circ \to 28{,}36^\circ$) csökkent (teljes RMS: **$3{,}33^\circ$**), a $\pm4000\ \text{min}^{-1}$ körüli terheletlen szakaszokon pedig az SMO-hiba **$-0{,}31^\circ\pm 0{,}91^\circ$ ($\text{RMS}=0{,}96^\circ$)** és **$-0{,}15^\circ\pm 0{,}93^\circ$ ($\text{RMS}=0{,}94^\circ$)** lett (a terheletlen fordulatszámfüggést a 12-24. ábra (b) panelje mutatja). A nagy sebességű ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$) mérés a véglegesített kódon ($629\,142$ minta, $14$ állapotváltás) **a minták $100{,}0\%$-ában hibakódmentes** lett (az első méréssorozatban $91$ mintán volt átmeneti hibajelzés), HFI $\text{RMS}=5{,}72^\circ$, SMO $\text{RMS}=5{,}44^\circ$ értékkel, $\pm 4000\ \text{min}^{-1}$-en pedig $-0{,}36^\circ\pm 0{,}91^\circ$ ($\text{RMS}=0{,}98^\circ$) és $+0{,}11^\circ\pm 1{,}04^\circ$ ($\text{RMS}=1{,}04^\circ$) terheletlen SMO-hibával.
4. **Vezetésiciklus-felvételek ($126{,}1\ \text{s}$, illetve a véglegesített kódon $122{,}1\ \text{s}$, $1\,221\,105$ gyors minta, öt próbapadi EPS-kormányzási profil):** Az új felvételen mind az öt profil ($5/5$, 12-27. táblázat) hibakód és újrazárás nélkül futott le. A felvételen $53$ állapotváltás történt a teljes $122{,}1\ \text{s}$ alatt. Az SMO-követésből SMO-befogásba történő közvetlen visszalépés nem jelent meg. A $15$ HFI → SMO váltás $100\ \mu\text{s}$-os szöglökésének mediánja **$0{,}10^\circ$** (maximuma $0{,}24^\circ$), a $15$ SMO → HFI váltás első lépésének mediánja **$0{,}06^\circ$** (a 8 ciklusos előtöltés végén mediánja $0{,}20^\circ$, maximuma $0{,}75^\circ$), a teljes vezetésiciklus-mérés szöghiba-RMS-e pedig **$4{,}02^\circ$** (HFI: $4{,}39^\circ$, SMO: $3{,}80^\circ$, a felvétel saját aktív profilablakaiban $3{,}88\ldots 4{,}46^\circ$, a szünetekkel együtt $3{,}77\ldots 4{,}45^\circ$, 12-24. ábra (c) panel).

**12-27. táblázat: A $100\ \mu\text{s}$-os ellenőrző méréssorozatok fő felvételei és az öt próbapadi EPS-kormányzási profil szöghiba-statisztikája (zárójelben az első ellenőrző méréssorozat megfelelő profilablakainak értékei, ahol a véglegesített ECU-kód új mérést tartalmaz).**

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

![A 100 us-os ellenőrző méréssorozatok eredményei](<../abrak/figures/chapter10/fig_10_11_final_v2_verification.png>)

**12-24. ábra: A két $100\ \mu\text{s}$-os próbapadi méréssorozat szöghibája.** (a) Beállt HFI-szöghiba-RMS indításonként a követésbe lépés utáni $0{,}25\ldots0{,}75\ \text{s}$-os terheletlen ablakban. (b) SMO-szöghiba átlaga és szórása $250\ \text{min}^{-1}$ széles, legalább 50 mintát tartalmazó fordulatszámsávokban, $|i_q|<6\ \text{A}$ mellett. (c) A követési minták szöghiba-RMS-e az aktív kormányzási ablakokban és a teljes felvételen.

A 10.4. alfejezetben ismertetett statikus veremkeret-allokációt és az állapotonkénti processzorterhelést a 12-25. ábra, a szöghiba munkapontfüggését az alapfelvételeken pedig a 12-26. ábra szemlélteti. A hatodik harmonikus korrekció összevetése a 12-34. táblázatban szerepel.

![A gyors megszakítás statikus veremfelépítése és CPU-terhelése](<../abrak/figures/chapter10/fig_10_2_ecu_stack_and_cpuload.png>){width=88%}

**12-25. ábra: Az elemzett ECU-fordítás statikus hívási részláncai ($240\ \text{B}$ HFI és $224\ \text{B}$ SMO), valamint az alapfelvételeken naplózott CPU-mérőszám. A részlánc mellett a félbeszakított feladat és a megszakítási környezet is használja az $1024\ \text{B}$-os veremterületet.**

![A diagnosztikai szöghiba munkapontfüggése](<../abrak/figures/chapter10/fig_10_4_lut_calibration_and_center_h6_bench.png>){width=88%}

**12-26. ábra: A diagnosztikai szöghiba átlaga áramsávonként, szórása fordulatszámsávonként és ágankénti összesítése a próbapadi alapfelvételeken.**

A 12-27. ábra hét korábbi próbapadi felvétel HFI- és SMO-követési mintáit összegzi. A három hosszabb üzemi felvétel mellett négy fejlesztési próba szerepel rajta.

![HFI- és SMO-követési minták a korábbi próbapadi felvételeken](<../abrak/figures/chapter10/fig_10_14_record_coverage.png>){width=90%}

**12-27. ábra: A HFI- és SMO-követési minták mennyisége a korábbi felvételeken, $2\ \text{ms}$ névleges raszterrel időegységre átszámítva. Az összesítés mindkét visszacsatolási mód mintáit tartalmazza. A tényleges állapotidő a minták időbélyegéből számítható.**

### 12.7.6. Az automatikus hangolás konvergenciája

A paraméterazonosító minden $(i_d,i_q)$ rácsponton Gauss–Newton-iterációval hangolja a fluxusértéket. A pontonkénti hiba a pont áramreferenciája és a szög szerint átlagolt mért $d$-$q$ áram különbségvektorának normája. A szoftver a pontot kiváló minősítéssel zárja, ha a hiba mindkét tengelyen legfeljebb $0{,}25\ \text{A}$, és konvergált minősítéssel, ha a hibacsökkenés öt egymást követő iterációban $1{,}0\ \text{A}$ alatt marad. Ez leállási, nem pontossági feltétel. A rosszabbodó lépést a szoftver elveti, és csökkentett lépésközzel újrapróbálja.

A két értékelhető próbapadi futás $1000\ \text{min}^{-1}$, illetve $1500\ \text{min}^{-1}$ névleges fordulatszámon egyaránt $220$ rácspontot járt be mintegy nyolc perc alatt. A felharmonikus fázis nem futott (12-28. táblázat).

**12-28. táblázat: A paraméterazonosító rácspontonkénti konvergenciája két próbapadi futásban ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$). A hiba a $d$-$q$ áramkülönbség-vektor normája, a p90 a 90. percentilis.**

| Mutató | 1000 min⁻¹ | 1500 min⁻¹ | Együtt |
|---|---|---|---|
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

A két futás statisztikája hasonló, a pontok mindegyike konvergált vagy kiváló minősítéssel zárult, romló vagy iterációkorlátos lezárás nem fordult elő. Az utolsó érvényes hiba a $440$ pont $60\%$-ában kisebb az elsőnél, a medián $8{,}23\ \text{A}$-ről $5{,}87\ \text{A}$-re csökkent. A fordulatszám-eltérés jelzőbit $15$ pontban ($3{,}4\%$) átmenetileg beállt, a futás ezután is végigért a rácson. A pontokon belül a hibasor nem monoton, az eredményjelző szerint javuló és csökkentett lépésközzel megismételt lépések váltakoznak, ezért a pontonkénti legkisebb hiba mediánja ($3{,}12\ \text{A}$) kisebb az utolsó értékénél. A pontok $97\%$-a a leállási feltétellel, nem a $0{,}25\ \text{A}$-es elfogadási küszöbbel zárult.

Az állórész-ellenállás rögzített értéke a futások első és utolsó tizedének mediánja szerint $6{,}84\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($40{,}2\to50{,}4\,{}^\circ\text{C}$), illetve $6{,}89\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($42{,}7\to51{,}0\,{}^\circ\text{C}$) nőtt. Ez egyezik a 6. fejezet $R_s$ modelljével ($6{,}43\ \text{m}\Omega$ $22\,{}^\circ\text{C}$-on, $22{,}4\ \mu\Omega/\text{K}$), amely ezeken a hőmérsékleteken $6{,}84$, $7{,}07$, $6{,}89$, illetve $7{,}08\ \text{m}\Omega$ értéket ad. Az egyezés a rögzített érték modellalapú eredetére utal, nem független ellenállásmérés.

## 12.8. A paraméter-perturbációs vizsgálat szoftverállapotonkénti összevetése

A 9.6.4. alfejezet 18 futása (kilenc forgatókönyv, két profil) az aktuális szoftverállapoton készült, amely a 9.6.1. alfejezet holtidő-modelljét és a C-kódbeli holtidő-kompenzációt is tartalmazza (12-29. táblázat). A futtatás a projekt elkülönített, módosítatlan másolatán, MATLAB R2023b környezetben történt, a két tekercsrendszer minden mennyisége azonos. Ugyanez a vizsgálat a kompenzációt bevezető módosítás előtti állapoton is lefutott. Az „arch.” oszlop korábbi, nem azonosított kódállapotú futásokból származik, ezért csak irányjelző ablációs adat (12-30. táblázat).

**12-29. táblázat: A kilenc forgatókönyvből álló paraméter-perturbációs vizsgálat részletes eredményei az aktuális MIL-kódállapoton. A két tekercsrendszer értékei azonosak.**

| Profil | Perturbáció | Beállt RMS [°] | Beállt max. [°] | Tranziens RMS [°] | Max. $\Delta M$ [N m] | Max. $\Delta n$ [min⁻¹] | $\lvert\Delta\theta_e\rvert>30^\circ$ [%] |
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

**12-30. táblázat: A beállt szöghiba RMS-értéke [°] három szoftverállapoton (akt.: holtidő-kompenzációval ellátott aktuális állapot, kor.: holtidő-kompenzáció előtti állapot, arch.: korábbi, nem azonosított kódállapotú futás, csak irányjelző ablációs oszlop). A HFI-profil $0\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$, az SMO-profil $600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$.**

| Eset | HFI akt. | HFI kor. | HFI arch. | SMO akt. | SMO kor. | SMO arch. |
|---|---|---|---|---|---|---|
| Névleges | 1,10 | 0,16 | 0,13 | 1,27 | 0,21 | 0,15 |
| $R_s\times 0{,}7$ | 0,81 | 0,28 | 0,25 | 0,98 | 0,24 | 0,14 |
| $R_s\times 1{,}3$ | 1,07 | 0,22 | 0,16 | 1,26 | 0,22 | 0,17 |
| $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ | 1,15 | 39,66 | 15,11 | 2,44 | 73,90 | 73,68 |
| $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ | 1,30 | 0,33 | 0,27 | 1,45 | 1,10 | 1,08 |
| $U_{\mathrm{DC}}=24\ \text{V}$ | 0,82 | 0,26 | 0,11 | 0,99 | 0,27 | 0,15 |
| $U_{\mathrm{DC}}=32\ \text{V}$ | 1,07 | 0,25 | 0,13 | 1,33 | 0,27 | 0,14 |
| Áramzaj $0{,}1\ \text{A}$ | 1,02 | 0,39 | 0,26 | 1,22 | 0,41 | 0,27 |
| $4\times$ ADC-kvantálás | 46,50 | 39,99 | 0,66 | 91,47 | 74,06 | 0,49 |

Az aktuális kódállapoton a $4\times$ ADC-kvantálás kivételével minden esetben $2{,}5^\circ$ alatti a beállt hiba mindkét profilban. A korábbi kódállapoton a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ és a $4\times$ ADC-kvantálás, a nem azonosított futásokban csak a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ eset haladja meg a $2{,}5^\circ$-ot. A névleges beállt hiba az aktuális kódállapoton nagyobb ($1{,}10^\circ$, illetve $1{,}27^\circ$, a korábbi $0{,}16^\circ$ és $0{,}21^\circ$ helyett), ami a (9.8) holtidő-modell és a (8.11) racionális rekonstrukció maradék eltérésével összhangban áll (kikapcsolt holtidővel a hiba $0{,}149^\circ$-ra csökken).

A korábbi kódállapot újrafuttatása az „arch.” oszlop SMO-eredményét a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ esetben megismételte ($73{,}9^\circ$ a $73{,}7^\circ$ helyett), az állóhelyzeti HFI-eredményt ($39{,}7^\circ$ a $15{,}1^\circ$ helyett) és a $4\times$ ADC-kvantálás értékeit nem. A főszöveg ezért a 9.6.4. alfejezet aktuális kódállapotú eredményeire támaszkodik.

Diagnosztikai futásban (csak a HFI-profil) a holtidő-modell és a C-kódbeli kompenzáció egyaránt ki volt kapcsolva. A névleges beállt hiba $0{,}149^\circ$, a $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ eset $34{,}3^\circ$, a $4\times$ ADC-kvantálás $114{,}4^\circ$ RMS lett. A $-10\%$-os fluxuseltérés tehát a becslő határesete: kompenzáció nélkül a vizsgált futások sikertelenek, a modellezett holtidővel és kompenzációval sikeresek. Az egyidejű kikapcsolás miatt a két hatás nem választható szét.

## 12.9. Rövidítés- és jelölésjegyzék

A rövidítések első előfordulásukkor a főszövegben is ki vannak fejtve. A 12-31. táblázat a dolgozatban használt rövidítéseket, a 12-32. táblázat az egyes fejezetekben azonos jelentéssel használt fő jelöléseket foglalja össze.

**12-31. táblázat: A dolgozatban használt rövidítések.**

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

**12-32. táblázat: A főszövegben használt fő jelölések.**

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

Az alábbi pszeudokód a gyors megszakítás lépéseit, a HFI-ciklust, az SMO-lépést és a koordinátor átmeneteit vázolja a 8. fejezet és a 12-3. táblázat alapján, nem a forráskód. A küszöbök és erősítések a 12-2. táblázatban találhatók.

```
GYORS_MEGSZAKITAS()            // T_s = 100 µs, 1. tekercs
  1. frissítésjelző törlése, i_abc és ref. szög olvasása
  2. belépéskor (0 rad, 0 rad/s) alaphelyzet, pillanatkép = (θ, ω, engedély)
  3. θ_H1 és sin/cos átvétele az előző ciklus végéről
     θ_H2 = W(θ_H1 + Δθ_tekercs)
  4. KOORDINATOR_LEPES()
  5. i_clean = FIR2(i), dq PI + előrecsatolás
     (pólusmegerősítésig: i_ref = 0, ω_ctrl = 0)
  6. u_αβ = szabályozó + HFI-vivő (+ pólusimpulzus)
     u_0 = u_αβ mentése a feszültségtárba, majd SVPWM
  7. 2. tekercsrendszer: θ_H2, saját áramtár és szinkron αβ vivőlépés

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

A megőrzött próbapadi amplitúdóösszesítés hat munkapontban tartalmazza a diagnosztikai villamos szöghiba második, negyedik és hatodik rendű amplitúdóját ($A_2$, $A_4$, $A_6$, 12-33. táblázat). A közölt értékek fokban megadott harmonikus amplitúdók. A három rendre korlátozott ellenőrző mutató $\eta_{6,\{2,4,6\}}=A_6^2/(A_2^2+A_4^2+A_6^2)$. Egész villamos periódusokon, azonos normalizálású ortogonális harmonikusoknál a $1/2$ középérték-tényező kiesik a hányadosból.

**12-33. táblázat: A közölt harmonikus amplitúdók és a három rendre korlátozott négyzetes részarány. A motor fordulatszáma mechanikai, az amplitúdók villamos szögben értendők.**

| Fordulatszám [min⁻¹] | Nyomaték [N m] | $A_2$ [°] | $A_4$ [°] | $A_6$ [°] | $\eta_{6,\{2,4,6\}}$ [%] |
|---:|---:|---:|---:|---:|---:|
| 50 | 0 | 1,46 | 0,43 | 6,09 | 94,12 |
| 50 | 5 | 0,31 | 0,23 | 7,32 | 99,72 |
| 50 | 15 | 0,84 | 0,12 | 9,00 | 99,12 |
| 50 | 20 | 1,07 | 0,15 | 8,85 | 98,53 |
| 100 | 5 | 0,35 | 0,08 | 3,59 | 99,01 |
| 1500 | 0 | 1,10 | 0,30 | 2,17 | 78,37 |

A hatodik rend mind a hat közölt pontban a három rend közül a legnagyobb amplitúdójú. Ez az ellenőrzés kizárólag az összesített amplitúdók számtani viszonyát adja meg. Az összesítés nem rögzíti az alapul szolgáló időablakokat, a mintaszelekciót és az összes felbontott harmonikus rendet, ezért a mutató nem azonos a teljes, zajt és további rendeket is tartalmazó szöghibajel H6-energiarészarányával. Teljes spektrális részarányhoz ugyanazon munkapont állandósult, egész villamos periódusokat lefedő ablakán, azonos mintaszelekcióval és meghatározott rendhalmazzal kell a Fourier-illesztést újra elvégezni. Az itt közölt táblázat nem helyettesíti ezt a mintaszintű vizsgálatot.

A korábbi próbapadi összevetés azonos névleges fordulatszámú és terhelésű szakaszokon hasonlította össze az átlagos induktivitástáblát használó HFI-t a közös középszögű hatodik harmonikus korrekcióval kiegészített változattal. A 12-34. táblázat a próbapadi fejlesztési naplóban megőrzött amplitúdókat közli. A százalékos csökkenés alapja a korrekció nélküli amplitúdó.

**12-34. táblázat: A diagnosztikai villamos szöghiba hatodik harmonikusának amplitúdója három névleges munkaponton, $50\ \text{min}^{-1}$ fordulatszámon.**

| Nyomaték [N m] | Korrekció nélkül [°] | Korrekcióval [°] | Csökkenés [%] |
|---:|---:|---:|---:|
| 0 | 6,09 | 1,74 | 71 |
| 5 | 7,32 | 3,12 | 57 |
| 15 | 9,00 | 4,13 | 54 |
