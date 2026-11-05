# 2. Összefoglaló

A villamos szervokormány (EPS) hajtásának mezőorientált szabályozásához szükséges a forgórész helyzetének ismerete. A mechanikai helyzetérzékelőtől független becslés megvalósítását kis fordulatszámon a gyenge indukált feszültség, nagy terhelésnél pedig a mágneses telítődés és a kereszttelítődés nehezíti. A dolgozat célja egy két háromfázisú tekercsrendszerrel rendelkező, belső állandómágneses szinkronmotor hibrid szenzor nélküli helyzetbecslőjének fejlesztése és vizsgálata, a motor nemlineáris mágneses viselkedésének figyelembevételével.

A munka a motor modellezésétől és a mezőorientált szabályozás alapjaitól a motorparaméterek és fluxustérképek mérési azonosításán át vezet a becslő kialakításáig. A kiinduló eljárás korlátainak elemzése alapján a fejlesztett megoldás kis fordulatszámon nagyfrekvenciás feszültséginjektálást (HFI) alkalmaz, és a mért áramválaszt a teljes fluxustérképből számított válaszokkal hasonlítja össze. Nagyobb fordulatszámon csúszómód megfigyelő (SMO) becsüli a helyzetet. A két eljárást közös koordinátor kapcsolja össze, amely az indulást, az átváltást és a követés helyreállítását is kezeli.

A becslő vizsgálata beágyazott algoritmust futtató szimulációs környezetben és motorpróbapadon történt. A szimulációban az állóhelyzeti indulás mind a 16 vizsgált kezdőszögön sikeres volt ($16/16$). A $100\ \mu\text{s}$-os gyors telemetriájú próbapadi mérésen a 48 állóhelyzeti HFI hidegindítás mindegyike sikeres volt (48/48, rögzített kezdőszög-rácson), és mind az öt szabványos EPS vezetési ciklus hibajelzés nélkül teljesült, $3{,}81\ldots 5{,}15^\circ$ szöghiba RMS-sel. Az első tekercsrendszer gyors megszakítási hívásának mért futásideje $39\ldots 42\ \mu\text{s}$ volt a $100\ \mu\text{s}$-os periódusból ($\approx 15{,}5\ \mu\text{s}$ HFI és $\approx 9{,}8\ \mu\text{s}$ SMO megfigyelői többletidővel), a két tekercsrendszer együttes motorvezérlő futásideje pedig átlagosan $48\ldots 54\ \mu\text{s}$ (99,9. percentilisben $57\ldots 63\ \mu\text{s}$).

A vizsgálatok az érvényességi határokat is kijelölték. A fluxus- és induktivitástáblák $\pm 10\%$-os eltérítése pólusvesztés nélkül is nyomatékhibát okozott, ezért a helyzetbecslési és a nyomatékképzési pontosságot külön kell értékelni. A mért hosszú hibrid profil szimulációs visszajátszása az átváltások időzítését, a régiók időtartamát és az eltolással korrigált dinamikus szórást ($0{,}56\ldots 0{,}67^\circ$ a próbapadon, $0{,}23\ldots 0{,}41^\circ$ a szimulációban az $5\ \text{N}\,\text{m}$-es szakaszon) visszaadta, a terhelésfüggő statikus eltolást tartalmazó teljes szöghiba-RMS-t viszont nem ($1{,}96^\circ$ HFI és $1{,}33^\circ$ SMO szimulált, $3{,}22^\circ$ és $3{,}11^\circ$ mért RMS a $20\ \text{N}\,\text{m}$-es tartományban). Az eredmények egyetlen motorra és próbapadra, a vizsgált munkapontokra érvényesek, a funkcionális biztonsági megfelelőség és a formális statikus legrosszabb esetű futásidő (WCET) igazolása további feladat. A feladatkiírás mind a nyolc pontja a vizsgált tartományra és mérési keretre vonatkozó korlátokkal teljesült.

---

# 3. Abstract

Field-oriented control of an electric power steering (EPS) drive requires knowledge of the rotor position. Estimation independent of a mechanical position sensor is hampered by the weak induced voltage at low speed and by magnetic saturation and cross-saturation under high load. This thesis aims to develop and evaluate a hybrid sensorless rotor-position observer for a dual three-phase interior permanent-magnet synchronous motor, accounting for its nonlinear magnetic behaviour.

The work proceeds from motor modelling and the principles of field-oriented control through experimental identification of motor parameters and flux maps to observer design. Based on an analysis of the baseline method's limitations, the developed approach uses high-frequency voltage injection (HFI) at low speed and compares the measured current response with responses predicted from full flux maps. At higher speed, a sliding-mode observer (SMO) estimates the rotor position. A shared coordinator manages startup, transitions between the two methods and tracking recovery.

The observer was evaluated in a simulation environment running the embedded algorithm and on a motor test bench. In simulation, standstill startup succeeded at all 16 initial rotor angles tested ($16/16$). In the $100\ \mu\text{s}$ fast-telemetry test-bench campaign, all 48 standstill HFI cold starts succeeded (48/48, on a fixed initial-angle grid), and all five standard EPS driving cycles completed without error flags, with an angle-error root-mean-square (RMS) of $3.81\ldots 5.15^\circ$. The measured fast-call execution time of the first winding system was $39\ldots 42\ \mu\text{s}$ of the $100\ \mu\text{s}$ period ($\approx 15.5\ \mu\text{s}$ HFI and $\approx 9.8\ \mu\text{s}$ SMO observer overhead), while the combined two-winding motor-control runtime was $48\ldots 54\ \mu\text{s}$ on average ($57\ldots 63\ \mu\text{s}$ at the 99.9th percentile).

The evaluation also established the validity boundaries. Scaling the flux and inductance tables by $\pm 10\%$ caused a torque error even without polarity loss, so position-estimation accuracy and torque-generation accuracy must be assessed separately. Replaying the measured long hybrid profile in simulation reproduced the handover instants, region durations, and offset-corrected dynamic standard deviation ($0.56\ldots 0.67^\circ$ on the test bench versus $0.23\ldots 0.41^\circ$ in simulation in the $5\ \text{N}\,\text{m}$ segment), but not the total RMS angle error containing the load-dependent static offset ($1.96^\circ$ HFI and $1.33^\circ$ SMO simulated versus $3.22^\circ$ and $3.11^\circ$ measured RMS in the $20\ \text{N}\,\text{m}$ range). The results hold for a single motor and test bench and for the operating points evaluated, while functional-safety compliance and formal static worst-case execution time (WCET) verification remain future work. All eight items of the task description were fulfilled within the evaluated scope and measurement framework.

---

# 12. Függelék

## 12.1. Nyilatkozat generatív mesterséges intelligencia alkalmazásáról

☐ Nem használtam semmilyen generatív MI segédeszközt.

☒ Használtam generatív MI segédeszközt. Az MI-vel generált tartalmakat ellenőriztem, a generált kimenetek valóságtartalmáról meggyőződtem, az alábbi táblázatban megfelelően jelöltem minden használatot.

| Felhasználási módok | Generatív MI eszköz(ök) neve | Érintett részek (fejezet, oldalszám, hivatkozás) | Használat becsült aránya (felhasználási módonként) |
|---|---|---|---|
| Irodalomkutatás | GitHub Copilot | 4. fejezet (4.1–4.2. alfejezet, 9–10. o.), 7. fejezet (7.1–7.2. alfejezet, 7-1. táblázat, 30–32. o.), irodalomjegyzék (83–87. o., [1]–[63] hivatkozás) | 20% |
| Prompt lényegi része | A források azonosítása, a DOI-k és a bibliográfiai adatok ellenőrzése, a hivatkozott állítások és források egyeztetése. A diplomamunkára vonatkozó formai és terjedelmi követelmények összegyűjtése. | | |
| Programkód generálása | GitHub Copilot | 6., 9. és 10. fejezet (6.2–6.6., 9.4–9.6., 10.1–10.6. alfejezet, 24–29., 59–80. o.) és a 12.2. függelék (12-1. táblázat, 90–92. o.): kiértékelő, szimulációfuttató, ábra- és táblázatgeneráló programok, tesztek | 25% |
| Prompt lényegi része | Mérési és szimulációs adatok feldolgozása, a MIL-futtatások automatizálása, az ábrák és táblázatok előállítása és a regressziós tesztek elkészítése a szerző által megadott módszer szerint. | | |
| Új ötletek, megoldási javaslatok generálása | GitHub Copilot | 9. és 10. fejezet (9.6., 10.5–10.8. alfejezet, 62–69., 77–82. o.) és a 12.4. függelék (12-17. táblázat, 106–108. o.) | 15% |
| Prompt lényegi része | Az elkészült fejezetek átnézése, hiányzó ellenvizsgálatok, kontrollszimulációk és érvényességi korlátok javaslata. | | |
| Vázlat létrehozása (szövegstruktúra, vázlatpontok) | GitHub Copilot | A főszöveg (4–10. fejezet, 9–82. o.) és a 12.1–12.10. függelék (88–127. o.) felosztása a terjedelmi korlát szerint | 20% |
| Prompt lényegi része | A részletes fejezetvázlat tömörítése a megengedett oldalszámra, a tartalom áthelyezése a függelékbe. | | |
| Szövegblokkok létrehozása | GitHub Copilot | Nyelvi és formai átdolgozás az egész dolgozatban (Összefoglaló, Abstract, 7–8. o., 4–10. fejezet, 9–82. o., 12.1–12.10. függelék, 88–127. o.) | 20% |
| Prompt lényegi része | A szerző szakmai tartalmának tömörebb, következetes terminológiájú megfogalmazása, a korlátok és az érvényességi kör pontosítása. | | |
| Képek generálása illusztrációs célból | – | – | – |
| Adatvizualizáció, grafikonok generálása adatpontok alapján | GitHub Copilot | 5–10. fejezet ábrái (11–82. o.) és a 12.3–12.7. függelék (12-1–12-29. ábra, 93–122. o.) | 25% |
| Prompt lényegi része | Mérési és szimulációs adatsorok megjelenítése a szerző által meghatározott jelekkel és időablakokkal. | | |
| Prezentáció készítése | – | – | – |
| Egyéb (nevezze meg) | – | – | – |
| Összesített százalékos érték (a feladat érdemi részére nézve) | | | 20% |
| Összesített érték rövid, szöveges indoklása | A hibrid szenzor nélküli megfigyelő (teljes fluxustérképes HFI, implicit Super-Twisting SMO, koordinátor) elméleti kidolgozását, beágyazott C-nyelvű megvalósítását, Simulink MIL-integrációját és próbapadi méréseit a szerző önállóan végezte. A generatív MI-eszköz a kiértékelő és ábrageneráló szkriptek automatizálásában, a bibliográfiai ellenőrzésben, valamint a szöveg nyelvi és formai egységesítésében nyújtott támogatást, ami a teljes mérnöki munka mintegy 20%-át teszi ki. A 20% az egyes felhasználási területeken becsült arányok súlyozott összesítése, nem önálló mérés. | | |

Minden matematikai levezetésért, algoritmikus és szabályozástechnikai tervezési döntésért, szimulációs modellért, beágyazott C-kódért, próbapadi mérésért, valamint a dolgozatban szereplő műszaki állítások és eredmények hitelességéért a szerző teljes körű szakmai felelősséget vállal. Az egyetlen használt generatív MI-eszköz a GitHub Copilot. A szerző a javaslatait a rendelkezésre álló forrásokkal és vizsgálatokkal ellenőrizte. Az eredmények korlátait és a további igazolást igénylő állításokat a megfelelő fejezetekben feltünteti.

## 12.2. Adatforrások és reprodukciós feltételek

Az alábbi összesítés a modellparamétereket, a gerjesztési profilokat, a kezdeti feltételeket, a kiértékelési időablakokat, a feldolgozási eljárásokat és a teljes pontosságú hibamutatókat rendeli a dolgozat vizsgálataihoz. A bemenetek ellenőrzőösszegei az adatváltozatok azonosítását szolgálják. A korábbi mérések és a későbbi modellvizsgálatok közötti kapcsolat csak azonosított program- és kalibrációváltozat esetén tekinthető közvetlen reprodukciónak.

| Vizsgálati terület | Értékelt mérés- és szimulációcsoport | Feldolgozási és ellenőrzési eljárás |
|---|---|---|
| Motorazonosítás és táblaváltozások (6. fejezet) | Állórész-ellenállás hőmérsékletfüggése, nagyfrekvenciás differenciális induktivitástenzor és kétdimenziós fluxusraszter | Gauss–Newton paraméterillesztés, hőmérséklet-korrekció és a táblaváltozatok konzisztencia-ellenőrzése |
| A tárolt induktivitástenzor interpolációja és kvázistatikus jelöltköltsége (8. fejezet) | Bilineárisan interpolált $2\times 2$-es differenciális induktivitástenzor és jelöltszög-költséggörbék a teljes $(i_d, i_q)$ tartományban | Tenzor-szimmetrizálás, sajátérték- és irányérzékenység-vizsgálat, kvázistatikus költségfüggvény-kiértékelés |
| Korábban lefutott MIL-kampányok a teljes fluxustérképes becslőről (9.6. alfejezet) | Zárt hurkú MIL-futások: 34 pontos HFI-rámpa, 9 pontos dinamikus profil, 15 zavarelhárítási pont és 9 zavareset | Körszöghelyes szöghiba-, sebességhiba- és nyomatékkövetés-értékelés az állandósult és tranziens időablakokban |
| A paraméter-perturbációs vizsgálat újrafuttatása szoftverállapotonként (9.6.4. alfejezet, 12.8. függelék) | Kilenc paraméter-eltérítési forgatókönyv két munkaponti profilon, három szoftverállapoton (18–18 szimulációs futás). A harmadik, korábbi és nem azonosított kódállapotú futássorozat csak irányjelző ablációs adat | Párosított szimulációfuttatás izolált modellmásolaton és a beállt időablakbeli szöghiba-RMS összehasonlítása |
| Állóhelyzeti indulás $90^\circ$ és $180^\circ$ kezdőszögről: tesztkeret-futás és teljes munkaponti ellenőrzés (12.6. függelék) | 16 kezdőszögű állóhelyzeti sorozat, valamint $90^\circ$, $150^\circ$, $180^\circ$ és $270^\circ$ kontrollfutások felharmonikusokkal és azok nélkül | Kezdőszög-pásztázó szimuláció és háromlépcsős ($0\to 5\to 20\ \text{N}\,\text{m}$) nyomatékrámpa-ellenőrzés $0{,}1\ \text{A}$ áramzaj mellett |
| Párosított fluxuseltérítés, SMO hatodik harmonikus korrekció, prediktor-összehasonlítás és dinamikus referenciakövetés (9.6.6. alfejezet) | Párosított $\pm 10\%$ fluxus- és induktivitásskálázási futások, SMO harmonikus kompenzáció ki/be kapcsolása és parkolási kormányzási profil | Azonos gerjesztésű és zajmagú szimulációs párok különbségi kiértékelése a motor $10\ \mu\text{s}$-os és a szabályozó $100\ \mu\text{s}$-os időalapján |
| Próbapadi szöghiba, időalapok, erőforrásadatok és mintavételi átváltáspárok (10.1–10.4. alfejezet) | Próbapadi alapfelvételek (rövid hibrid, hosszú hibrid, nagy sebességű és $\pm2000\ \text{min}^{-1}$-es profil) különálló lassú ($2\ \text{ms}$) és gyors ($100\ \mu\text{s}$) XCP-időalapjai | Szenzor nélküli visszacsatolású minták szűrése, áram- és fordulatszámsávos bontás, szomszédos átváltáspárok kiválasztása |
| Hidegindítási alapfelvétel: jelenetek, zárolási idők, szöghiba-statisztika és hibakódok (10.5. alfejezet, 12.5. függelék) | Tizenkét jelenetes hidegindítási és üzemmódváltási próbapadi alapfelvétel álló és forgó munkapontokon | Engedélyezési élek, első zárolási idők, B és C szakaszbeli szöghiba-RMS, gyors hibakódok és korrigált tengelynyomaték kiértékelése |
| Öt próbapadi alapfelvétel közös értékelése: szöghiba, fordulatszámsávok és átváltáspárok (12.7. függelék) | A rövid és a hosszú hibrid, a nagy sebességű, a $\pm2000\ \text{min}^{-1}$-es és a hidegindítási alapfelvétel egyesített, $509{,}8\ \text{s}$-os szenzor nélküli mintaállománya | Mintasúlyozott összesített szöghiba-statisztika, terheletlen fordulatszámsávok és 50 érvényes HFI ↔ SMO átváltási pár elemzése |
| A paraméterazonosító (automatikus hangoló) konvergenciája (12.7. függelék) | Két próbapadi automatikus hangolási futás ($1000\ \text{min}^{-1}$ és $1500\ \text{min}^{-1}$, összesen 440 $(i_d, i_q)$ rácspont) | Rácspontonkénti kezdeti, legkisebb és végső $d$-$q$ áramhiba-norma, iterációszám és lezárási állapot statisztikai feldolgozása |
| A próbapadi felvételek szoftverállapotának azonosítása (12.7. függelék) | Az alapfelvételek XCP-csatornakészlete, memóriacím-kiosztása, állapotgép-kódolása és időbélyegei | Viselkedési és adatszerkezeti összevetés a szoftverváltozatok memóriatérképével és módosítási történetével |
| A futási idő visszafejtése a processzorterhelés-csatornából (10.4. alfejezet) | Öt dolgozati alapfelvétel ($5\,547\,957$ minta) és az első mérési kampány összes felvétele ($6\,562\,403$ minta) $100\ \mu\text{s}$-os terhelésjele | Számlálóalapú futásidő-tartományok, állapotonkénti bontás oksági tartással és a futó csúcsjel növekedéseinek ellenőrzése |
| A hosszú hibrid profil mért visszajátszása a szimulációban (10.6. alfejezet) | A hosszú hibrid profil próbapadi felvétele négy szakaszának mért fordulatszám- és nyomatékkérés-idősorai | Aktív terhelésű MIL-visszajátszás izolált modellmásolaton, azonos időablakú és körszöghelyes próbapadi–szimulációs összevetés |
| Az indulási kezdőszög-sorozat sikertelen eseteinek diagnózisa és a továbbfejlesztett pólus-helyreállítás (9.6.2. alfejezet) | A 7 kritikus kezdőszög ($90^\circ\ldots 240^\circ$) és a kontrollszögek részletes belső állapot-idősorai az alap- és a javított változatban | Az első tengelykorrekció és az ellentétes pólusú költségellenőrzés ($C_\mathrm{o} < 0{,}5\,C_\mathrm{p}$) összehasonlító vizsgálata izolált MIL-másolaton |
| A $100\ \mu\text{s}$-os ellenőrző mérési kampány (10.2–10.5. alfejezet, 12.7. függelék) | 48 indításos kezdőszög-sorozat, 46 lépéses hibrid validáció, 12 jelenetes hidegindítás, $\pm 4000\ \text{min}^{-1}$-es mérés és 5 szabványos EPS vezetési ciklus | Automatizált próbapadi tesztszkriptekkel rögzített $10\ \text{kHz}$-es szög-, állapot- és hibakód-telemetria teljes körű statisztikai kiértékelése |

A párosított modellvizsgálatok MATLAB/Simulink R2023b Update 5 környezetben készültek, harmadrendű Bogacki–Shampine fix lépésközű megoldóval és $10\ \mu\text{s}$-os lépésközzel. A szabályozási és diagnosztikai periódus $100\ \mu\text{s}$. A kezdeti villamos szög $0^\circ$, a hozzáadott fázisáram-zaj nulla. A zajforrások magértékei az első tekercsrendszernél $1101$, $1102$, $1103$, a másodiknál $2101$, $2102$, $2103$. A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

A próbapadi statisztikák véges minták azonos súlyú, populációs mutatói. A szenzor nélküli kiválasztás feltétele a becsült szög szerinti visszacsatolás, az állapotkód ezt nem helyettesíti. A szenzoros minták külön csoportot alkotnak. A CPU állapotonkénti csoportosítása oksági tartást használ, legfeljebb $3\ \text{ms}$ megengedett korú állapotmintával (12-1. táblázat).

**12-1. táblázat: A fő próbapadi felvételek különálló időalapjai és kizárásai.**

| Sorozat | Lassú szögcsatorna időablaka [s] | Gyors hibakódcsatorna időablaka [s] | 3 ms-nál nagyobb lassú mintaközök száma / maximuma | CPU állapot-hozzárendelésből kizárt minták |
|---|---|---|---|---|
| Rövid hibrid | 0,302549–114,696942 | 0,298130–114,694026 | 941 / 10,30 ms | 8087 |
| Hosszú hibrid | 0,423005–152,638402 | 0,419194–152,636085 | 182 / 4,40 ms | 519 |
| Nagy sebességű | 0,276056–60,271793 | 0,274446–60,270279 | 923 / 6,10 ms | 3175 |
| Hidegindítás | 0,405013–80,357944 | 0,403289–80,354015 | 93 / 4,10 ms | nem értékelt |

Az ablakból a legfeljebb $3\ \text{ms}$-os mintaközökhöz tartozó időrész aránya rendre $96{,}83\%$, $99{,}61\%$ és $94{,}86\%$, a hidegindítási felvételnél $99{,}77\%$. A mintaszám és a névleges raszter szorzata nem valódi állapotidő. A hézagokban a feldolgozás nem hoz létre mérési adatot.

A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. A hosszú hibrid profil SMO-áramfüggő paneljén emiatt $4$, a nagy sebességű profil összevont áramfüggő paneljén $35$ minta marad ki. A többi sávdiagramnál nincs ritkaság miatti kihagyás. A háttéranyag sávonként külön rögzíti a határokat, mintaszámokat és hibamutatókat.

**Adat- és kódelérhetőség, szoftverállapot.** A beágyazott forráskód és a nyers mérési adatok a Knorr-Bremse megállapodása alapján zárt kezelésűek, ezért a mellékletben nem szerepelnek, a feldolgozási eljárások a zárt adatokon megismételhetők. Az ECU-szoftver fordítója a HighTec TriCore GCC v4.6.6.1. A MIL-projekt szenzor nélküli ágát a 12 soros indulási pólusteszt egészíti ki (9.6.2. alfejezet). Az első mérési sor a $2\ \text{ms}$-os lassú szögcsatornájú és $100\ \mu\text{s}$-os gyors csatornájú alapfelvételeket, az ellenőrző mérési sor pedig a három szoftverfinomítást és a $265\ \text{A}$ / $-195\ \text{A}$ helyreállítási áramhatárt (12-2. táblázat) tartalmazó, $100\ \mu\text{s}$-os gyors szögtelemetriájú felvételeket jelöli.

## 12.3. Kiegészítő módszertani és szimulációs ábrák, táblázatok

Az alábbi ábrák a 9. fejezetben bemutatott MIL-környezet jelútjait, valamint a korábbi helyzetbecslővel végzett vizsgálatok idődiagramjait és munkaponti térképeit szemléltetik. A módszertani összesítéseket és a részletes munkaponti és profiladatokat a 12-2–12-16. táblázat tartalmazza. A nyílt és zárt hurkú próbák az ábraaláírások szerint különböztethetők meg. A szimulációs eredmények nem fizikai próbapadi mérések.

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

**12-10. ábra: A HFI-munkapontok villamos szöghibájának RMS-értékei. Felül a nyílt hurkú, alul a zárt hurkú próba, azonos színskálával. A szürke cellák numerikusan leállt próbát jelölnek.**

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
| **Koordinátor** | Alsó / felső váltási küszöb | $\omega_{\mathrm{low}}/\omega_{\mathrm{high}}$ | $300 / 400\ \text{min}^{-1}$ | SMO $\leftrightarrow$ HFI váltási hiszterézis ($125{,}66 / 167{,}55\ \text{rad/s}$) |
| **Koordinátor** | SMO-szögugrás határa | $\Delta\theta_{\max}$ | $30{,}0^\circ$ | Egyciklusos SMO szögugrás-korlát a 8 ciklusos visszaváltáshoz |
| **HFI** | Vivőamplitúdó | $A$ | $5{,}0\ \text{V}$ | A $-2{,}5\ \text{kHz}$-es forgó vivő amplitúdója (első 2 ciklusban $2{,}5\ \text{V}$) |
| **HFI** | Jelölttávolság | $\delta$ | $5{,}0^\circ$ | A két keresőtáblás szögjelölt ($\theta_0\pm\delta$) félátfogása ($0{,}0873\ \text{rad}$) |
| **HFI** | Érzékenységi küszöb | $S_{\min}$ | $0{,}12\ \text{rad}^{-1}$ | Minimális irány-érzékenységi kapu ($\mathcal C$) |
| **HFI** | Arányos / integrális / gyorsulási erősítés | $K_P,K_I,K_A$ | $220,\ 15\,000,\ 10\,000$ | Ütemezett harmadrendű PLL-erősítések |
| **HFI** | Befogási / újrakeresési hibaküszöb | $e_{\mathrm{lock}},e_{\mathrm{unlock}}$ | $0{,}015 / 0{,}105\ \text{rad}^{-1}$ | Behúzás $\leftrightarrow$ követés normált hibaküszöbei |
| **HFI** | Modellköltség küszöbe | $J_{\mathrm{lock}}$ | $0{,}028$ | Belépési modellköltség-küszöb (kilépési határ: $4 J_{\mathrm{lock}}=0{,}112$) |
| **HFI** | Pólusfordítás küszöbe | $h_{\mathrm{flip}}$ | $0{,}004$ | A 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ pólusteszt fordítási küszöbe |
| **SMO** | Áramhiba-határréteg | $\varepsilon$ | $8{,}3\ \text{A}$ | Az implicit Super-Twisting simított határréteg-szélessége |
| **SMO** | Super-Twisting erősítések | $K_1, K_2$ | $4{,}4,\ 41\,441$ | Super-Twisting gyökös és integrális erősítések |
| **SMO** | Detektorlépés | $\delta_s$ | $0{,}33^\circ$ | Véges differenciás keresőtáblás feszültségérzékenység lépésköze |
| **SMO** | Arányos és integrális PLL-erősítés | $K_{P,\mathrm{S}},K_{I,\mathrm{S}}$ | $209,\ 55\,674$ | Nagy sebességű PI-PLL erősítések ($\omega_{\max}=6000\ \text{min}^{-1}$) |
| **Koordinátor** | Helyreállítási áramhatár | $I_{\max}/I_{d,\min}$ | $265 / -195\ \text{A}$ | Az ellenőrző mérés áramvédelmi küszöbei (alapérték: $250 / -185\ \text{A}$, 12.2. alfejezet) |

**12-3. táblázat: A $100\ \mu\text{s}$-os gyors megszakítási ciklus végrehajtási sorrendje.**

| Lépés | Eljárás | Tekercs | Művelet és adatkapcsolat |
|:---:|:---|:---:|:---|
| **1.** | Mérési adatok beolvasása | Közös | Fázisáramok és 1 referencia-szögminta beolvasása, de $>500\ \text{min}^{-1}$ felett a második szinkron soros szögolvasás elmarad |
| **2.** | Cikluskezdeti pillanatkép | Első | A szög, a sebesség és az indulási engedély rögzítése mindkét tekercsrendszer számára |
| **3.** | Szögadatok előállítása | Első | Az előző ciklus végén előállított $\theta_{H1}$ és a hozzá tartozó $\sin/\cos$ értékek átvétele a mezőorientált szabályozáshoz |
| **4.** | Megfigyelőfrissítés | Első | Áramtár léptetése, az aktív becslő számítása és az inaktív ág előtöltése, majd az állapotgép és a $\Delta\theta_{\mathrm{diag}}$ frissítése |
| **5.** | Áramszűrés és áramszabályozás | Első | Kétpontos FIR vivőkioltás ($\mathbf i_{\mathrm{clean}}$), $dq$ PI-szabályozás és előrecsatolás. Az indulás lezárásáig $\mathbf i_{\mathrm{ref}}=\mathbf 0,\ \omega_{\mathrm{ctrl}}=0$ |
| **6.** | Injektálás és feszültségrekonstrukció | Első | Feszültségtár léptetése, vivő és $\pm\hat d$ pólusimpulzus hozzáadása, majd a holtidő-kompenzált $\mathbf u_0$ visszaszámítása |
| **7.** | Követő tekercsrendszer szabályozása | Második | A közös pillanatképből képzett $\theta_{H2}$ és szinkronizált vivőlépés használata, külön megfigyelőhívás nélkül |

**12-4. táblázat: Tervezési válaszok a kiinduló helyzetbecslő korlátaira.**

| # | Ág | A kiinduló eljárás korlátja | A továbbfejlesztett teljes fluxustérképes architektúra megoldása | Egyenlet / Alfejezet |
|:---:|:---:|:---|:---|:---:|
| **1.** | HFI | $k_{\mathrm{diag}}=1-L_{dd}/L_{qq}$ eltűnik vagy előjelet vált nagy terhelésen | Teljes $2\times 2$-es $\mathbf L(\mathbf i_{dq})$ tenzoros 3-intervallumos áramválasz-predikció két szögjelöltre ($\theta_0\pm 5^\circ$) és skálafüggetlen LS-illesztés | (8.18)–(8.21), 8.3.2–8.3.3. |
| **2.** | HFI | Téves zárás izotróp tartományban ($\rho_L\to 0$) | Explicit irány-érzékenységi mérték ($S$) és kapuzás ($S > S_{\min}=0{,}12\ \text{rad}^{-1}$), amely alatt $e=0$ és $a=0$ | (8.21)–(8.22), 8.3.3. |
| **3.** | HFI | Maradó szöghiba kereszttelítődés és horony-felharmonikusok miatt | Kereszttag-szimmetrizált, $2{,}5\ \text{kHz}$-re forgatott $\mathbf L_{\mathrm{mean}}$ + közös középszögű 6. felharmonikus közvetlenül a prediktorban | (8.4)–(8.8), 8.1.2–8.1.3. |
| **4.** | HFI | $\hat\theta_H$ és $\hat\theta_H+\pi$ felcserélődése, $52\ \text{ms}$-os zavarérzékeny impulzusteszt | Szinkronizált 16 ciklusos ($1{,}6\ \text{ms}$, $\pm 1{,}75\ \text{V}$) nulla középértékű $\pm\hat d$ impulzus, indulási nyomatékzár és fésűszűrt energiaarány ($h$) | (8.15), (8.25)–(8.26), 8.3.1, 8.3.4. |
| **5.** | SMO | Differenciális $L_d,L_q$ behelyettesítése konstans induktivitású EEMF-egyenletbe | Középponti, teljes fluxustérképes nem-ohmos feszültségmodell $\mathbf v(\theta_c)$ és $\mathbf B=\mathbf R\mathbf L\mathbf R^T/T_s$ tenzor | (8.27)–(8.28), 8.4.1. |
| **6.** | SMO | Az $\mathbf e$ és az aktív fluxus iránya eltér, külön $\vartheta_{\mathrm{flux}}$ táblakorrekció | A megfigyelt $\mathbf v_{\mathrm{obs}}$ közvetlen összevetése a $\mathbf v(\theta_c\pm 0{,}33^\circ)$ véges differenciás keresőtáblás fázisdetektorral | (8.34), 8.4.3. |
| **7.** | SMO | Állandó $R_s^r=3{,}75\ \text{m}\Omega$ miatti hőmérsékletfüggő feszültséghiba | A 6. fejezetben azonosított, hőmérséklet-kompenzált $R_\Sigma(T)$ ellenállásmodell közvetlen használata mindkét megfigyelőben | (8.18), (8.31), 8.3–8.4. |
| **8.** | SMO | SVPWM előtti feszültségparancs bemenet és mintavételi fázishiba | SVPWM utáni, simított holtidő-kompenzációval végzett kapocsfeszültség-rekonstrukció és $w_u=0{,}568$ időbeli feszültség-súlyozás | (8.11)–(8.12), 8.2.3. |
| **9.** | SMO | $\alpha_E=0{,}5$ LPF fáziskésés és explicit Euler-integrátor amplitúdóhiba | LPF nélküli implicit trapéz-megfigyelő (0. lépés + $1\times$ Newton), normatartó Cayley-forgatású $\mathbf z_r$ integrátorral | (8.29)–(8.33), 8.4.2. |
| **10.** | Átváltás | Minőségkapu nélküli, pusztán időzítőre épülő $5\ \text{ms}$-os áttűnés | 8-állapotú koordinátor, követéskészség-kapuk, vivőmentes SMO-előtöltés, pólusmegőrző HFI-előtöltés, 8 ciklusos átváltási előtöltés és $>30^\circ$ ugrásvédelem | (8.36)–(8.38), 8.5.1–8.5.2. |
| **11.** | Átváltás | Kevert szögből képzett sebességlökés és PI-szabályozó tranziens | Korlátozott PI-sebesség, kétpontos FIR vivőkioltás és szabályozói koordinátakeret-váltás | (8.10), (8.35), 8.2.2, 8.5.2. |
| **12.** | Végrehajtás | A két tekercsrendszer és a kétszeres SMO-hívás időzítési kétértelműsége | Cikluskonzisztens cikluskezdeti pillanatkép. Az első tekercsrendszerben számított, a második által követett szög és ágválasztás | (8.9), 12-3. táblázat, 8.2.1. |

**12-5. táblázat: A tervezési válaszokhoz kapcsolódó vizsgálatok és korlátaik.** A sorszámok a 12-4. táblázatra utalnak, a hivatkozások a részletes eredményeket és feltételeket adják meg.

| Tervezési válasz | Rendelkezésre álló bizonyíték | Az igazolás határa |
|:---|:---|:---|
| 1–3. HFI-modell, érzékenység és felharmonikusok | 6.6., 8.1., 9.6.2., 9.6.4. és 9.6.6.: mért táblák, interpolált C-tenzor, HFI-pontok és párosított perturbáció | A tenzorellenőrzés véges mintájú. A kvázistatikus jelöltköltség példája nem egyértelmű detektorkarakterisztikát is ad. A szimulációs SMO hatodik harmonikus kontrollja nem az ECU HFI-kompenzációjának független igazolása. |
| 4. Indulási pólus | 9.6.2. és 10.5.: állóhelyzeti kezdőszög-vizsgálat MIL-ben (16 kezdőszög + $135^\circ$ kontroll az ellentétes pólusú költségellenőrzéssel) és próbapadon (48 indításos kezdőszög-sorozat $0^\circ\ldots 345^\circ$ között) | A MIL-ben **16/16 ($\le 3{,}27^\circ$ csúcshiba, a $135^\circ$-os ponttal $17/17$, $\le 3{,}35^\circ$, $19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás)**, a próbapadon **48/48 ($12{,}51\ \text{ms}$ medián zárolás)** indulás sikeres volt. |
| 5–7. SMO és ellenállásmodell | 6.6., 9.6.3–9.6.4. és 10.4.: feltételes ellenállásdiagnosztika, átváltás és rögzített SMO-lefutások | A negatív fluxuseltérítés az aktuális kódállapoton pólusvesztés nélkül futott, a korábbi kódállapoton sikertelen volt (12.8. függelék). Az egyes modellösszetevők önálló hatása nincs szétválasztva. |
| 8–9. Feszültségrekonstrukció és numerika | 8.2.3–8.4. és 10.1.2.: implementációs levezetés és előzetes időzítési megfigyelés | A fizikai mintavételi apertúra és az önálló összehasonlító mérés még nem igazolt. |
| 10–12. Átváltás és végrehajtás | 12-3. táblázat, 9.6.3. és 10.2–10.4.: hívási sorrend, MIL-zavarpróbák és próbapadi trajektóriák | A teljes megszakítás legrosszabb futásideje és teljes veremhatára nincs meghatározva. A mérés és az objektumfájlok verzióazonossága nem bizonyított. |

**12-6. táblázat: A Simulink MIL C-kód és a célhardveres ECU C-kód fő szerkezeti és futtatókörnyezeti eltérései (9.3.1. és 9.6.1. alfejezet).**

| Vizsgálati szempont | Szimulációs (MIL) C-implementáció | Célhardveres (ECU) C-implementáció |
|---|---|---|
| Tekercselési és megfigyelő-architektúra | Két szimmetrikus, külön példányosított tekercsrendszer, a nagy sebességű megfigyelő ciklusonként kétszer futhat le | Első tekercsrendszerben számított vezető becslő és cikluskezdeti pillanatkép, a második tekercsrendszer követő módban csak a vivőlépést szinkronizálja |
| Indulási szögkeresés és pólusazonosítás | 24 jelöltes ($15^\circ$-os) kezdeti pásztázás, ellentétes pólusú költségellenőrzés ($C_{\mathrm o}<0{,}5\,C_{\mathrm p}$) és passzív másodharmonikus korreláció | Aktív, 16 ciklusos ($\pm 1{,}75\ \text{V}$, $1{,}6\ \text{ms}$) bipoláris $\pm\hat d$ feszültségimpulzus zárolt nulla áramreferencia mellett és fésűszűrt energiaarány ($h$) |
| Nagyfrekvenciás táblakorrekció és 6. felharmonikus | Nyers referenciatáblák, a 6. térbeli felharmonikus a nagy sebességű ágban is bekapcsolható diagnosztikai kontrollként | Kereszttag-szimmetrizált, $2{,}5\ \text{kHz}$-re forgatott $\mathbf L_{\mathrm{mean}}$, közös középszögű 6. felharmonikus kizárólag a HFI-prediktorban |
| Nagy sebességű diszkretizálás és feszültségmodell | Alapváltozatban előrelépő Euler-integrálás, a Cayley-forgatás, a $280\ \text{A}$-es helyreállítási áramkorlát és a forgó előtöltés javítási jelöltként vizsgálva | Középponti nem-ohmos keresőtáblás feszültségmodell, $w_u=0{,}568$ időablak-súlyozás, simított holtidő-kompenzáció és normatartó Cayley-integrátor |
| Futtatókörnyezet, memória- és időzítési korlátok | Lebegőpontos PC-szimuláció ($100\ \mu\text{s}$ és $1\ \mu\text{s}$ inverteres alidőlépés), verem- és futásidő-korlát nélkül | $100\ \mu\text{s}$-os gyors megszakítás ($<42\ \mu\text{s}$ becslői időkeret), $1024\ \text{B}$ MPU-veremkeret, $51{,}8\ \mu\text{s}$ GTM–ADC eltolás, $500\ \text{min}^{-1}$ felett elhagyott második szenzorolvasás |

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

| Alfejezet | Vizsgálat | Minta | Fő eredmény |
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
| Indulási polaritásazonosítás megbízhatósága | Független indítások a teljes villamos periódust lefedő kezdőszögekről | Sikerarány, behúzási idő, hibás pólus és nyomatékirány | **Elvégezve (48 indításos kezdőszög-sorozat, 10.5. alfejezet, 12.7. függelék):** 24 villamos kezdőszög kétszeri bejárásával **sikerarány: $48 / 48$**, hibakódmentes, behúzási idő mediánja **$12{,}51\ \text{ms}$** ($12{,}01\ldots 42{,}81\ \text{ms}$, p95 = $14{,}27\ \text{ms}$), beállt szöghiba $\text{RMS}=2{,}03^\circ$. A kezdőszögek rögzített rácsot alkotnak, ezért csak a darabszám közölhető. |
| A HFI–SMO átváltás tranziens minősége | Azonos profil mindkét váltási irányban, közös időbélyegű gyors adatgyűjtés | A két becslő szöge és sebessége, pólusállapot, áram- és nyomatékcsúcs | **Elvégezve $100\ \mu\text{s}$-os telemetriával (ellenőrző kampány, 10.3. alfejezet, 12.7. függelék):** $32$ HFI → SMO és $30$ előtöltésen keresztüli SMO → HFI váltáson a tényleges $100\ \mu\text{s}$-os szöglökés a validációs és vezetési ciklusokon HFI → SMO irányban **medián $0{,}17\ldots 0{,}20^\circ$, max. $0{,}39^\circ$** (a hidegindítási felvétellel együtt max. $2{,}73^\circ$), SMO → HFI irányban ($0{,}8\ \text{ms}$-os átmeneti előtöltés alatt) **medián $0{,}19\ldots 0{,}31^\circ$, max. $1{,}09^\circ$**. |
| A referencia és a feszültség–áram mintapárok időzítése | Szinkronizált szög-, áram- és PWM-adatok, a fordulatszám és a terhelés külön változtatásával | A statikus szögeltolódás és a sebességarányos késleltetés elkülönítése | **Elvégezve normamegőrző Cayley-integrátorral (hibrid validációs és $\pm 4000\ \text{min}^{-1}$-es ellenőrző felvétel, 12.7. függelék):** $\pm 4000\ \text{min}^{-1}$-en a terheletlen SMO-szöghiba átlaga a hosszú hibrid profilbeli $-5{,}19^\circ / +5{,}10^\circ$ értékről **$-0{,}50^\circ / -0{,}09^\circ$** ($\text{RMS}=1{,}05^\circ / 0{,}87^\circ$) értékre csökkent. A maradó **statikus eltolódás $-0{,}29^\circ$**, a sebességarányos maradó tag **$-0{,}21^\circ$ ($\approx 2{,}2\ \mu\text{s}$)** $\pm 4000\ \text{min}^{-1}$-en. |
| Nyomatékkövetés a próbapadon | A terhelőgép nyomatékjele a javított CANape-konverzióval, azonos időalapú adatok, a két tekercsrendszer külön és együttes terhelése | A mért és a kért nyomaték hányadosa és különbsége, lineáris illesztés meredeksége és eltolása | **Részben lezárt (nyitott: független kalibráció).** A hidegindítási felvételen és az ellenőrző kampány mérésein a kétszeres konverziós tényezővel ($k_{\text{Tq}}=2{,}0$) javított tengelynyomaték a kért össznyomaték $97{,}5\ldots 99{,}3\%$-a (12.5. függelék), a két tekercsrendszer áram- és nyomatékmegosztása szimmetrikus ($50\% / 50\%$, $\lvert I_{q1}-I_{q2}\rvert < 0{,}3\ \text{A}$). |
| A paraméterazonosítás konvergenciája | Az optimalizáló célfüggvénye és kiértékelési ablaka az iteráció kezdetén és végén | Kezdeti és végső áramhiba, iterációszám, ismételhetőség | **Részben lezárt (nyitott: maradék áramhiba).** Két futás ($440$ rácspont) értékelhető: a pontonkénti áramhiba mediánja $8{,}23\ \text{A}$-ről $5{,}87\ \text{A}$-re csökkent, a pontonkénti legkisebb hiba mediánja $3{,}12\ \text{A}$, az iterációszám mediánja $8$ (12.7. függelék). A lépésköz és a leállási feltétel finomhangolása melletti maradék áramhiba mérése további feladat. |
| A beágyazott végrehajtás teljes erőforrásigénye | A teljes gyors megszakítás mindkét tekercsrendszerrel, az alkalmazás megszakítási kölcsönhatásaival | Futásidő és legnagyobb megfigyelt érték, veremhasználat, a statikus korlátokkal való összevetés | **Részben lezárt (nyitott: WCET és veremhatár).** A gyors motorvezérlő hívás mért futásidejének maximuma az öt alapfelvételen $39\ldots 42\ \mu\text{s}$, az első mérési kampány összes felvételén $45\ldots 48\ \mu\text{s}$ a $100\ \mu\text{s}$-os periódusból, a megfigyelő statikus rész-veremkerete $248\ \text{B}$ (HFI) és $224\ \text{B}$ (SMO, 10.4. alfejezet). A teljes megszakítási lánc WCET- és veremhatár-igazolása további feladat. |

Az indulási sikerarány nevezője az egymástól független indítások száma. Véletlen mintavételnél $95\%$-os Wilson-konfidenciaintervallum rendelhető hozzá. A sikertelen esetek teljes idősora is szükséges, mert a pólusazonosítás, az érzékenységi feltétel és a nyomatékképzés eltérő hibamechanizmust jelenthet.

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

A 9.6.2. alfejezet 9-5. ábrája az állóhelyzeti indulási sorozat összegzése. A sorozat 16 kezdeti villamos szöget tartalmaz: a $0^\circ\ldots330^\circ$ tartományt $30^\circ$-onként, valamint a $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$ szöget (kiegészítve a $135^\circ$-os ellenőrző ponttal). A szimulátor a rotor kezdeti szögét az indulás pillanatában $0{,}1^\circ$ tűréssel ellenőrizte, a becslő kezdeti szöge minden esetben $0^\circ$ volt. A vizsgálat nulla hozzáadott áramzajjal, névleges táblákkal, a szimulált motor felharmonikus fluxustagjaival és a becslő átlagos fluxustábláival futott. Az eredmények ezért a modellfeltételekre és az állóhelyzeti indulásra érvényesek. A 12-20. táblázat a továbbfejlesztett teljes fluxustérképes HFI (a 8.3.4. alfejezet szerinti $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ ellentétes pólusú költségellenőrzéssel ellátott) első tekercsrendszerbeli mutatóit tartalmazza: mind a 16 kezdőszögön (és a $135^\circ$-os kiegészítő ponton is, $17/17 = 100\%$) megfelelő az indulás és a $20\ \text{N}\,\text{m}$-es nyomatéklépcső is. A második tekercsrendszer minden esetben azonos verdiktet adott.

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

**Az ellentétes pólusú költségellenőrzés nélküli ablációs vizsgálat.** A 8.3.4. alfejezet $C_{\mathrm{o}}<0{,}5\,C_{\mathrm{p}}$ ellentétes pólusú költségellenőrzésének szükségességét külön ablációs sorozat vizsgálta (12-19. ábra, 12-20. ábra és 12-21. táblázat). Költségellenőrzés nélkül a $90^\circ\ldots 240^\circ$ közötti hét kezdőszögön az első, $\pm 90^\circ$-ra visszahajtott újrairányítás a becslőt a fordított pólusra állította ($162{,}3^\circ\ldots 180{,}0^\circ$ legnagyobb hiba), ahol a szűrt költség ($0{,}0059\ldots 0{,}53$) nem érte el a $0{,}005$-ös zárolási küszöböt. Kiegészítő diagnosztikai futások a három kritikus szögön ($90^\circ$, $150^\circ$, $180^\circ$) azt mutatták, hogy a hiba a szimulált motor átlagos fluxustábláival (felharmonikusok nélkül, $161{,}0^\circ\ldots 175{,}8^\circ$ legnagyobb hibával) és $0{,}1\ \text{A}$ effektív értékű fázisáram-zajjal ($164{,}5^\circ\ldots 179{,}9^\circ$) is fennáll, a becslőt a valós szögről indítva viszont a $90^\circ$-os és $180^\circ$-os eset hibátlanul beáll ($3{,}09^\circ$ és $1{,}42^\circ$ csúcshiba, $22{,}3$ és $22{,}7\ \text{ms}$ póluszárolás). A költségellenőrzéssel az első újrairányítás ($3\ \text{ms}$-nál) közvetlenül a valós északi pólusra fordít, így a teljes $[0^\circ;\,360^\circ)$ villamos perióduson helyreáll a $100\%$-os indulási sikerarány.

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

Az alfejezet a 10. fejezetben nem részletezett próbapadi adatokat összesíti: a próbapad áttekintő fényképét (12-21. ábra), öt alapfelvétel közös szöghiba- és átváltási statisztikáját, a fordulatszám- és terhelésfüggő szöghibát, az alapfelvételekből adódó szoftverfinomításokat és a $100\ \mu\text{s}$-os ellenőrző kampány eredményeit, valamint a paraméterazonosító (automatikus hangoló) futások konvergenciáját. A szöghiba a 10.1.2. alfejezet szerinti TLE5014 referenciához viszonyított, körszöghelyesen számított diagnosztikai érték. Kizárólag olyan minták szerepelnek benne, amelyeknél a szenzoros szögvisszacsatolás ki volt kapcsolva. Az első mérési kampány 38 alapfelvételében a szögcsatornát tartalmazó lassú csoport mintavételi ideje $2\ \text{ms}$, a gyors csoporté $100\ \mu\text{s}$ volt, ezért az alapfelvételeken az átváltások vizsgálata $2\ \text{ms}$-os mintapárokra korlátozódik.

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

A HFI → SMO párok $i_q=-185{,}7\ldots+188{,}0\ \text{A}$, az SMO → HFI párok $i_q=-107{,}9\ldots+177{,}7\ \text{A}$ között keletkeztek. A mintaközök mediánja $1{,}8\ \text{ms}$, illetve $2{,}3\ \text{ms}$, legnagyobb értékük $2{,}7\ \text{ms}$. Az SMO → HFI irányban öt pár hibaváltozása haladta meg a $2^\circ$-ot. A HFI → SMO irányban egyik sem. A rövid hibrid profil felvételének irányonként legnagyobb szomszédos hibaváltozású átváltáspárját a 12-24. táblázat, nagyított időbeli környezetüket a 12-22. ábra mutatja.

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

A 12-23. ábra és a 12-25. táblázat alapján az SMO-ág RMS-hibája a $\pm750\ldots\pm2250\ \text{min}^{-1}$ sávokban $0{,}60\ldots0{,}91^\circ$, az átlag $-0{,}34\ldots+0{,}12^\circ$ között marad. A HFI-ág RMS-hibája a $\pm250\ \text{min}^{-1}$ sávban $2{,}64^\circ$, a $250\ldots750\ \text{min}^{-1}$ sávban $1{,}61^\circ$. A $\pm2500\ \text{min}^{-1}$ feletti sebességeknél az SMO-ág átlagos hibája a forgásiránnyal ellentétes előjelű és növekszik: $-5{,}19^\circ$ a $+4000\ \text{min}^{-1}$, $+5{,}10^\circ$ a $-4000\ \text{min}^{-1}$ körüli sávban. Ez késleltetés jellegű hibára utal. Négy póluspárnál az $5{,}2^\circ$ a $4000\ \text{min}^{-1}$-en mintegy $54\ \mu\text{s}$-nak felel meg. A rögzítés utáni elemzés ezt a megfigyelő álló keretbeli integrátorának mezőgyengítés közbeni utánfutásával magyarázza (12.7.4. alfejezet), amely $\pm4000\ \text{min}^{-1}$-en $\pm5{,}14^\circ$ szöghibát és $10{,}12\ \text{A}$ belső áramhibát okozott. A mért $5{,}1\ldots5{,}2^\circ$ ezzel egyezik. A szenzor időzítésének hozzájárulása ezért e felvételből nem választható szét (12.4. függelék).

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

A $\pm2000\ \text{min}^{-1}$-es, a hosszú hibrid, a nagy sebességű és a hidegindítási alapfelvétel kiértékeléséből négy szoftveres továbbfejlesztési irány adódott, amelyeket az első mérési kampány alapfelvételei még nem tartalmaztak. Az első finomítás a szenzoros visszacsatolásra történő visszaváltáskor előtölti a sebességszűrőket: a nagy sebességű profil alapfelvételén a $t=56{,}1251\ \text{s}$ pillanatban a szűrt sebesség $900\ \mu\text{s}$-ra nullára esett, ez okozta a két hibaepizódot (helyreállítási hibajelzés). A második finomítás a forgó hajtásból induló szenzor nélküli üzem bekapcsolásakor előtölti mindkét megfigyelőt, és megőrzi az ismert pólust, megszüntetve a forgó indulások nyomatékvesztését és helyreállítási hibajelzését. A harmadik finomítás a megfigyelő integrátorát normamegőrző (Cayley) forgatással vezeti: a rögzítés utáni elemzés szerint az explicit integrátor $\pm4000\ \text{min}^{-1}$-en okozott $\pm5{,}14^\circ$ szöghibát (12.7.2. alfejezet), amelyet a Cayley-forgatás elméletileg $0{,}00^\circ$-ra csökkent. A negyedik vizsgált irány az SMO-beli felharmonikus fluxuskorrekció elhagyását és az áramderivált csillapítását elemezte, mivel a nagy sebességű profil SMO-mintáiban a $\lvert n\rvert<625\ \text{min}^{-1}$, $\lvert i_q\rvert\ge120\ \text{A}$ munkapontokon ($3940$ minta) a hatodik felharmonikus miatt a szöghiba szórása $9{,}04^\circ$ volt ($600\ \text{min}^{-1}$, $15\ \text{N}\,\text{m}$ mellett $4{,}86^\circ$, $1000\ \text{min}^{-1}$, $25\ \text{N}\,\text{m}$ mellett $8{,}79^\circ$). A négy alapfelvétel nem tartalmaz közvetlen verziószámot, ezért a szoftverállapot közvetett bizonyítékokból (memóriacím-kiosztás, állapotgép-kódolás, skalár szögsebesség-jel) határozható meg: két, csak néhány forrássorban eltérő változat egyeztethető össze vele, a későbbi valószínűbb. A rövid hibrid felvétel korábbi változatban készült, ezért összevetése a többivel két szoftverállapotot hasonlít össze.

### 12.7.5. A szoftverfinomítások és a 48 indításos kezdőszög-sorozat $100\ \mu\text{s}$-os igazolása

Az alapfelvételek után megvalósított három szoftverfinomítást – a visszaváltáskori sebességszűrő-előtöltést, a forgó megfigyelő-előtöltést 8 ciklusos átmeneti előtöltéssel, valamint a normamegőrző Cayley-forgatású SMO-integrátort, az SMO-ban csillapítatlanul megtartott $\alpha$-irányú áramkülönbség-képzéssel és $265\ldots 280\ \text{A}$-re emelt helyreállítási áramkorláttal – öt, $100\ \mu\text{s}$-os gyors szög- és állapottelemetriájú ellenőrző felvétel igazolta (12-27. táblázat és 12-24. ábra):

1. **48 indításos kezdőszög-sorozat ($226{,}4\ \text{s}$, 48 állóhelyzeti HFI hidegindítás $0^\circ\ldots 345^\circ$ között, $15^\circ$-os lépésekben):** Mind a 48 indítás ($100{,}0\%$) hibakód nélkül a helyes északi póluson zárolt. A kezdőszögek rögzített rács pontjai, nem véletlen minta, ezért a $95\%$-os Wilson-intervallum ($[92{,}6\%,\,100{,}0\%]$) kizárólag tájékoztató jellegű, a populációs sikerarányt nem becsüli. A behúzási idő mediánja $12{,}51\ \text{ms}$ ($47/48$ indításnál $12{,}01\ldots 14{,}40\ \text{ms}$, a 45. indításnál $42{,}81\ \text{ms}$), az állandósult szöghiba összesített RMS-értéke $2{,}03^\circ$ (12-24. ábra a panel).
2. **Tizenkét jelenetes hidegindítási és átkapcsolási ellenőrző felvétel ($80{,}7\ \text{s}$, $807\,132$ gyors minta):** A forgó hajtásból induló előtöltéssel **mind a 12 jelenet ($12/12$) a minták $100\%$-ában hibakódmentesen** futott le, megszüntetve az alapfelvétel 2. és 10. jelenetének helyreállítási hibajelzéses epizódjait. A 0. (állóhelyzeti) jelenet $13{,}91\ \text{ms}$, a 11 forgó jelenet ($100\ldots 1500\ \text{min}^{-1}$) egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ (8 ciklus) alatt zárolt, és a zárolás előtti legnagyobb szöghiba is $\le 6{,}5^\circ$ maradt ($90^\circ$ feletti minta nélkül, 12-24. ábra b panel, a szenzoros és szenzor nélküli nyomatékhullámzás összevetését a 10.1.1. alfejezet adja).
3. **46 lépéses hibrid validációs felvétel ($152{,}0\ \text{s}$, $1\,519\,806$ gyors minta) és nagy sebességű ($\pm 4000\ \text{min}^{-1}$-es) ellenőrző felvétel ($63{,}4\ \text{s}$, $634\,307$ gyors minta):** A 46 lépéses validáció a minták $100\%$-ában hibakód nélkül futott le (HFI $\text{RMS}=3{,}56^\circ$, SMO $\text{RMS}=3{,}73^\circ$). A normamegőrző Cayley-forgatással $\pm 4000\ \text{min}^{-1}$-en a terheletlen SMO-szöghiba átlaga a hosszú hibrid profilbeli $-5{,}19^\circ / +5{,}10^\circ$ értékről **$-0{,}50^\circ\pm 0{,}93^\circ$ ($\text{RMS}=1{,}05^\circ$)**, illetve **$-0{,}09^\circ\pm 0{,}87^\circ$ ($\text{RMS}=0{,}87^\circ$)** értékre csökkent (a nagy sebességű ellenőrző mérésen $-0{,}42^\circ\pm 0{,}91^\circ$ és $-0{,}16^\circ\pm 0{,}86^\circ$, 12-24. ábra c panel). A nagy sebességű mérésen a $\pm 25\ \text{N}\,\text{m}$-es terheléslépcsőn $91$ minta ($9{,}1\ \text{ms}$, az idő $0{,}01\%$-a) tartalmazott átmeneti hibajelzést újraindítás nélkül ($99{,}99\%$ hibamentes arány), míg a sebességszűrők előtöltésével a nagy sebességű, szenzor nélküli üzemről szenzoros visszacsatolásra történő visszakapcsolás hibakód nélkül zajlott le.
4. **Vezetésiciklus-felvétel ($126{,}1\ \text{s}$, $1\,261\,204$ gyors minta, öt szabványos EPS vezetési ciklus):** Mind az öt vezetési ciklus ($5/5$, 12-27. táblázat) a minták $100\%$-ában hibakód nélkül, végig stabil motorállapotban futott le. Az összesen $15$ HFI → SMO ($100\ \mu\text{s}$-os lökés mediánja $0{,}20^\circ$, maximuma $0{,}39^\circ$) és $15$ előtöltésen keresztüli SMO → HFI (medián $0{,}21^\circ$, maximum $1{,}09^\circ$) átváltás ($30/30$, a négy ellenőrző felvétel összesen $62$ váltására $62/62$) egyaránt hibajelzés nélkül zajlott le (12-24. ábra d panel).

**12-27. táblázat: A $100\ \mu\text{s}$-os ellenőrző kampány fő felvételei és az öt szabványos EPS vezetési ciklus szöghiba-statisztikája.**

| Felvétel / Vezetési ciklus | Időtartam [s] | Hibamentes arány [%] | HFI RMS [°] | SMO RMS [°] | Teljes RMS [°] | $100\ \mu\text{s}$ váltási lökés max. (HFI→SMO / SMO→HFI) [°] |
|---|---:|---:|---:|---:|---:|---:|
| Kezdőszög-sorozat (48 állóhelyzeti indítás) | 226,4 | 100 | 2,03 | — | 2,03 | — |
| Hibrid validációs felvétel (46 lépés) | 152,0 | 100 | 3,56 | 3,73 | 3,63 | 0,33 / 0,37 |
| Hidegindítási ellenőrző felvétel (12 jelenet) | 80,7 | 100 | 3,14 | 3,98 | 3,70 | 2,73 / 0,23 |
| Nagy sebességű felvétel ($\pm 4000\ \text{min}^{-1}$, $\pm 25\ \text{N}\,\text{m}$) | 63,4 | 99,99 | 5,74 | 5,97 | 5,86 | 0,21 / 0,64 |
| Vezetésiciklus-felvétel — teljes mérés | 126,1 | 100 | 4,67 | 4,12 | 4,32 | 0,39 / 1,09 |
| ↳ 1. Parkolási kormányzás, 120 fok/s | 38,6 | 100 | 4,32 | 3,75 | 3,81 | — |
| ↳ 2. Parkolási kormányzás, 250 fok/s | 16,8 | 100 | 6,28 | 4,77 | 4,89 | — |
| ↳ 3. Parkolási kormányzás, 350 fok/s | 14,5 | 100 | 8,36 | 4,69 | 5,05 | — |
| ↳ 4. Kitérő manőver, 540 fok/s | 7,9 | 100 | 13,57 | 3,53 | 5,15 | — |
| ↳ 5. Nyolcas alakú profil | 35,2 | 100 | 4,96 | 3,82 | 4,64 | — |

![A 100 us-os ellenőrző mérési kampány eredményei](<../abrak/figures/chapter10/fig_10_11_final_v2_verification.png>)

**12-24. ábra: A $100\ \mu\text{s}$-os ellenőrző mérési kampány fő eredményei: (a) a 48 állóhelyzeti HFI hidegindítás behúzási ideje és beállt szöghibája $0^\circ\ldots 345^\circ$ között, (b) a 12 hidegindítási jelenet B szakaszbeli szöghibája a forgó megfigyelő-előtöltés előtt és után, (c) a terheletlen SMO-szöghiba fordulatszámfüggése $\pm 4000\ \text{min}^{-1}$-ig a normamegőrző Cayley-integrátor előtt és után, (d) az öt szabványos EPS vezetési ciklus próbapadi és MIL szöghiba-RMS összevetése.**

A 10.4. alfejezetben ismertetett statikus veremkeret-allokációt és az állapotonkénti processzorterhelést a 12-25. ábra, a próbapadi keresőtábla-kalibráció és a közös középszögű hatodik felharmonikus korrekció kísérleti hatását pedig a 12-26. ábra szemlélteti.

![A gyors megszakítás statikus veremfelépítése és CPU-terhelése](<../abrak/figures/chapter10/fig_10_2_ecu_stack_and_cpuload.png>){width=88%}

**12-25. ábra: A gyors motorvezérlő megszakítás statikus veremkerete ($248\ \text{B}$ HFI és $224\ \text{B}$ SMO az $1024\ \text{B}$-os MPU-határon belül) és az állapotonként naplózott processzorterhelés a próbapadi alapfelvételeken.**

![A próbapadi keresőtábla-kalibráció és a 6. felharmonikus korrekció hatása](<../abrak/figures/chapter10/fig_10_4_lut_calibration_and_center_h6_bench.png>){width=88%}

**12-26. ábra: A próbapadi keresőtábla-kalibráció és a közös középszögű hatodik térbeli felharmonikus kompenzáció kísérleti hatása a kis sebességű HFI-szöghibára.**

### 12.7.6. Az automatikus hangolás konvergenciája

A paraméterazonosító minden $(i_d,i_q)$ rácsponton Gauss–Newton-iterációval hangolja a fluxusértéket. A pontonkénti hiba a pont áramreferenciája és a szög szerint átlagolt mért $d$-$q$ áram különbségvektorának normája. A szoftver a pontot kiváló minősítéssel zárja, ha a hiba mindkét tengelyen legfeljebb $0{,}25\ \text{A}$, és konvergált minősítéssel, ha a hibacsökkenés öt egymást követő iterációban $1{,}0\ \text{A}$ alatt marad. Ez leállási, nem pontossági feltétel. A rosszabbodó lépést a szoftver elveti, és csökkentett lépésközzel újrapróbálja.

Két futás értékelhető: az $1000\ \text{min}^{-1}$ és az $1500\ \text{min}^{-1}$ névleges fordulatszámú próbapadi felvétel. Mindkettő $220$ rácspontot járt be mintegy nyolc perc alatt. A felharmonikus fázis nem futott (12-28. táblázat).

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

Az állórész-ellenállás rögzített értéke a futások első és utolsó tizedének mediánja szerint $6{,}84\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($40{,}2\to50{,}4\,{}^\circ\text{C}$), illetve $6{,}89\ \text{m}\Omega$-ról $7{,}07\ \text{m}\Omega$-ra ($42{,}7\to51{,}0\,{}^\circ\text{C}$) nőtt. Ez egyezik a 6. fejezet $R_s$ modelljével ($6{,}43\ \text{m}\Omega$ $22\,{}^\circ\text{C}$-on, $22{,}4\ \mu\Omega/\text{K}$), amely ezeken a hőmérsékleteken $6{,}84$, $7{,}07$, $6{,}89$, illetve $7{,}08\ \text{m}\Omega$ értéket ad. Az egyezés a rögzített érték modellalapú eredetére utal, nem független ellenállásmérés. A 6.6. alfejezet referencia-bejárásának szögátlagolt $\bar\lambda_d(i_d,i_q)$ és $\bar\lambda_q(i_d,i_q)$ fluxusfelületeit a 12-27. ábra, a $q$ tengelyű 2., 4. és 6. rendű térbeli fluxus-felharmonikus amplitúdókat a 12-28. ábra, a 7.3. alfejezetben ismertetett kiinduló hibrid helyzetbecslő blokkvázlatát és hívási sorrendjét pedig a 12-29. ábra mutatja.

![Az azonosított szögátlagolt fluxusfelületek](<../abrak/figures/chapter6/fig_6_mean_flux.png>){width=88%}

**12-27. ábra: A referencia-bejárás szögátlagolt hossz- ($\bar\lambda_d$) és keresztirányú ($\bar\lambda_q$) fluxuskapcsolódási felületei az $(i_d,i_q)$ áramsíkon (6.6. alfejezet).**

![A keresztirányú fluxuskapcsolódás térbeli felharmonikus amplitúdói](<../abrak/figures/chapter6/fig_6_harmonic_amplitudes_q.png>){width=88%}

**12-28. ábra: A keresztirányú fluxuskapcsolódás ($\lambda_q$) azonosított 2., 4. és 6. villamos szögrendű térbeli felharmonikus amplitúdói az $(i_d,i_q)$ áramsíkon (6.6. alfejezet).**

![A kiinduló hibrid helyzetbecslő szerkezete és végrehajtási sorrendje](<../abrak/figures/chapter7/fig_7_1_old_sensorless_structure.png>){width=88%}

**12-29. ábra: A kiinduló skalár HFI és redukált SMO hibrid helyzetbecslő blokkvázlata és végrehajtási sorrendje (7.3. alfejezet).**

## 12.8. A paraméter-perturbációs vizsgálat szoftverállapotonkénti összevetése

A 9.6.4. alfejezet 18 futása (kilenc forgatókönyv, két profil) az aktuális szoftverállapoton készült, amely a 9.6.1. alfejezet holtidő-modelljét és a C-kódbeli holtidő-kompenzációt is tartalmazza (12-29. táblázat). A futtatás a projekt elkülönített, módosítatlan másolatán, MATLAB R2023b környezetben történt, a két tekercsrendszer minden mennyisége azonos. Ugyanez a vizsgálat a kompenzációt bevezető módosítás előtti állapoton is lefutott. Az „arch.” oszlop korábbi, nem azonosított kódállapotú futásokból származik, ezért csak irányjelző ablációs adat (12-30. táblázat).

**12-29. táblázat: A kilenc forgatókönyvből álló paraméter-perturbációs vizsgálat részletes eredményei az aktuális MIL-kódállapoton. A két tekercsrendszer értékei azonosak.**

| Profil | Perturbáció | Beállt RMS [°] | Beállt max. [°] | Tranziens RMS [°] | Max. $\Delta M$ [N m] | Max. $\Delta n$ [min⁻¹] | $\lvert\Delta\theta_e\rvert>30^\circ$ [%] |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **HFI (0 min⁻¹, 20 N m)** | Névleges eset | 1,100 | 1,574 | 1,488 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,814 | 1,253 | 1,371 | 0,345 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,066 | 1,508 | 1,561 | 0,356 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $\boldsymbol\lambda,\mathbf L\times 0{,}9$ ($-10\%$) | 1,149 | 1,934 | 1,693 | 1,693 | 2,94 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $\boldsymbol\lambda,\mathbf L\times 1{,}1$ ($+10\%$) | 1,302 | 1,862 | 1,592 | 2,343 | 3,58 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{dc}}=24\ \text{V}$ | 0,819 | 1,301 | 1,363 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{dc}}=32\ \text{V}$ | 1,067 | 1,532 | 1,551 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,018 | 2,040 | 1,454 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $4\times$ ADC-kvantálás | **46,500** | **111,435** | 81,792 | 20,000 | 0,00 | **45,5** |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Névleges eset | 1,270 | 1,566 | 1,481 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,979 | 1,302 | 1,269 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,260 | 1,506 | 1,497 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $\boldsymbol\lambda,\mathbf L\times 0{,}9$ ($-10\%$) | 2,437 | 3,623 | 2,454 | 0,666 | 1,39 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $\boldsymbol\lambda,\mathbf L\times 1{,}1$ ($+10\%$) | 1,447 | 1,903 | 1,514 | 1,430 | 1,71 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{dc}}=24\ \text{V}$ | 0,987 | 1,319 | 1,228 | 0,390 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{dc}}=32\ \text{V}$ | 1,331 | 1,828 | 1,510 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,215 | 2,627 | 1,474 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $4\times$ ADC-kvantálás | **91,468** | **179,998** | 71,815 | 18,712 | 1,22 | **53,5** |

**12-30. táblázat: A beállt szöghiba RMS-értéke [°] három szoftverállapoton (akt.: holtidő-kompenzációval ellátott aktuális állapot, kor.: holtidő-kompenzáció előtti állapot, arch.: korábbi, nem azonosított kódállapotú futás, csak irányjelző ablációs oszlop). A HFI-profil $0\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$, az SMO-profil $600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$.**

| Eset | HFI akt. | HFI kor. | HFI arch. | SMO akt. | SMO kor. | SMO arch. |
|---|---|---|---|---|---|---|
| Névleges | 1,10 | 0,16 | 0,13 | 1,27 | 0,21 | 0,15 |
| $R_s\times 0{,}7$ | 0,81 | 0,28 | 0,25 | 0,98 | 0,24 | 0,14 |
| $R_s\times 1{,}3$ | 1,07 | 0,22 | 0,16 | 1,26 | 0,22 | 0,17 |
| $\boldsymbol\lambda,\mathbf L\times 0{,}9$ | 1,15 | 39,66 | 15,11 | 2,44 | 73,90 | 73,68 |
| $\boldsymbol\lambda,\mathbf L\times 1{,}1$ | 1,30 | 0,33 | 0,27 | 1,45 | 1,10 | 1,08 |
| $U_{\mathrm{dc}}=24\ \text{V}$ | 0,82 | 0,26 | 0,11 | 0,99 | 0,27 | 0,15 |
| $U_{\mathrm{dc}}=32\ \text{V}$ | 1,07 | 0,25 | 0,13 | 1,33 | 0,27 | 0,14 |
| Áramzaj $0{,}1\ \text{A}$ | 1,02 | 0,39 | 0,26 | 1,22 | 0,41 | 0,27 |
| $4\times$ ADC-kvantálás | 46,50 | 39,99 | 0,66 | 91,47 | 74,06 | 0,49 |

Az aktuális kódállapoton a $4\times$ ADC-kvantálás kivételével minden esetben $2{,}5^\circ$ alatti a beállt hiba mindkét profilban. A korábbi kódállapoton a $\boldsymbol\lambda,\mathbf L\times 0{,}9$ és a $4\times$ ADC-kvantálás, a nem azonosított futásokban csak a $\boldsymbol\lambda,\mathbf L\times 0{,}9$ eset haladja meg a $2{,}5^\circ$-ot. A névleges beállt hiba az aktuális kódállapoton nagyobb ($1{,}10^\circ$, illetve $1{,}27^\circ$, a korábbi $0{,}16^\circ$ és $0{,}21^\circ$ helyett), ennek okát külön vizsgálat nem választotta szét.

A korábbi kódállapot újrafuttatása az „arch.” oszlop SMO-eredményét a $\boldsymbol\lambda,\mathbf L\times 0{,}9$ esetben megismételte ($73{,}9^\circ$ a $73{,}7^\circ$ helyett), az állóhelyzeti HFI-eredményt ($39{,}7^\circ$ a $15{,}1^\circ$ helyett) és a $4\times$ ADC-kvantálás értékeit nem. A főszöveg ezért a 9.6.4. alfejezet aktuális kódállapotú eredményeire támaszkodik.

Diagnosztikai futásban (csak a HFI-profil) a holtidő-modell és a C-kódbeli kompenzáció egyaránt ki volt kapcsolva. A névleges beállt hiba $0{,}149^\circ$, a $\boldsymbol\lambda,\mathbf L\times 0{,}9$ eset $34{,}3^\circ$, a $4\times$ ADC-kvantálás $114{,}4^\circ$ RMS lett. A $-10\%$-os fluxuseltérés tehát a becslő határesete: kompenzáció nélkül a vizsgált futások sikertelenek, a modellezett holtidővel és kompenzációval sikeresek. Az egyidejű kikapcsolás miatt a két hatás nem választható szét.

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
| EPS | villamos szervokormány (electric power steering) |
| FIR | véges impulzusválaszú szűrő (finite impulse response) |
| FOC | mezőorientált szabályozás (field-oriented control) |
| FSO | teljes skálaérték (full scale output) |
| FW | mezőgyengítés (field weakening), indexben |
| GTM | generikus időzítőmodul (generic timer module) |
| HF, LF | nagyfrekvenciás, illetve alapharmonikus (low-frequency) összetevő, indexben |
| HFI | nagyfrekvenciás feszültséginjektálás (high-frequency injection) |
| HIL | hardver a hurokban (hardware-in-the-loop) szimuláció |
| IPMSM | belső állandómágneses szinkronmotor |
| LPF | aluláteresztő szűrő (low-pass filter) |
| LS | legkisebb négyzetek módszere (least squares) |
| LUT | keresőtábla (look-up table) |
| MDF4 | mérésiadat-formátum (measurement data format, 4. változat) |
| MI | mesterséges intelligencia |
| MIL | modell a hurokban (model-in-the-loop) szimuláció |
| MOSFET | fém–oxid–félvezető térvezérlésű tranzisztor |
| MPU | memóriavédelmi egység (memory protection unit) |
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
| $\theta_e$, $\omega_e$ | villamos szög és villamos körfrekvencia ($\theta_e=p\theta_m$) |
| $R_s$ | fázisellenállás (értékei a 6-2. táblázatban) |
| $\mathbf P(\theta_e)$, $\mathbf J$ | a $dq\to\alpha\beta$ forgatás mátrixa, illetve a negyedfordulat-mátrix |
| $\mathbf L_{dq}$ | differenciális induktivitás tenzor, elemei $L_{dd}$, $L_{dq}$, $L_{qd}$, $L_{qq}$ |
| $\mathbf a_h$, $\mathbf b_h$ | a fluxus $h$-adrendű koszinuszos, illetve szinuszos együtthatóvektora |
| $\mathbf U_{c,h}$, $\mathbf U_{s,h}$ | a fluxuskorrekció feszültségalakjának együtthatói (6. fejezet) |
| $\mathbf w_{dq}$ | az állórészi áramdinamikában szereplő sebességi vektor |
| $T_s$ | az áramhurok mintavételi ideje ($100\ \mu\text{s}$) |
| $h$ | harmonikus rendje (az $\mathbf a_h$, $\mathbf b_h$ jelölésben), a megfigyelő fejezetében pólusmutató index |
| $\delta$ | a jelölttávolság, illetve a perturbációs korlát (a környezetből derül ki) |
| $\theta_0$, $L_{dd,0}$, $\mathbf L_{mean}$ | a munkaponti szög, a munkaponti $L_{dd}$ és az átlagos induktivitás tenzor |
| $K_P$, $K_I$, $K_A$ | a megfigyelő hangolási erősítései ($\text{rad}^2/\text{s}$, $\text{rad}^2/\text{s}^2$, $\text{rad}^2/\text{s}^3$) |

## 12.10. A szenzor nélküli algoritmus szerkezete (pszeudokód)

Az alábbi pszeudokód a gyors megszakítás lépéseit, a HFI-ciklust, az SMO-lépést és a koordinátor átmeneteit vázolja a 8. fejezet és a 12-3. táblázat alapján, nem a forráskód. A küszöbök és erősítések a 12-2. táblázatban találhatók.

```
GYORS_MEGSZAKITAS()                          // T_s = 100 µs, első tekercsrendszer
  1. i_abc és referencia szög beolvasása, pillanatkép = (θ, ω, indulási engedély)
  2. θ_H1, sin/cos átvétele az előző ciklus végéről, θ_H2 = W(θ_H1 + Δθ_tekercs)
  3. KOORDINATOR_LEPES()
  4. i_clean = kétpontos FIR(i), dq PI + előrecsatolás (indulás lezárásáig i_ref = 0, ω_ctrl = 0)
  5. u = szabályozó + HFI-vivő (+ pólusimpulzus), u_0 visszaszámítása holtidő-kompenzációval
  6. második tekercsrendszer: θ_H2, szinkronizált vivőlépés, megfigyelő nélkül

KOORDINATOR_LEPES()
  i_0..i_4 és u_0..u_4 tárak léptetése
  HFI-ágú állapot: HFI_LEPES(), SMO_ELOTOLTES()
  SMO-ágú állapot: SMO_LEPES(), HFI_ELOTOLTES()
  átmenet:
    Kikapcsolt → Inicializálás → HFI-befogás
    HFI-befogás: polaritás megerősítve és követésképes → HFI-követés
    HFI-követés, Átváltási előtöltés, Újrazárás:
      nem megerősített polaritás → Újrazárás
      |ω| ≥ ω_high (400 min⁻¹) és követésképes HFI → SMO-befogás → SMO-követés
    SMO-ágú állapot: |ω| < ω_low (300 min⁻¹) → Átváltási előtöltés (8 ciklus) → HFI-követés
    SMO-ugrás |Δθ| > 30°: elvetés, θ_pred visszaállítása, Újrazárás (8 ciklus)

HFI_LEPES()
  u_vivő = A_eff · s[k mod 4]                // négyciklusos ablak, A_eff = 2,5 V (k < 2), majd 5,0 V
  ha a polaritás nem megerősített és a PLL behúzott:
    u_d = +1,75 V (k_pol = 0..3, 12..15), −1,75 V (k_pol = 4..11)   // 16 ciklus
  m = (i_0 − 3 i_1 + 3 i_2 − i_3) / 4
  θ_0 = W(θ_pred − 1,5 ω T_s), θ± = θ_0 ± 5°
  p± = előrejelzés a teljes fluxustérképből (keresőtábla)
  s±, J± = legkisebb négyzetes illesztés (m, p±)
  ha S ≤ S_min = 0,12 rad⁻¹: e = 0
  (θ, ω) = harmadrendű PLL, hiszterézises minőségi kapu (20 ciklus)

SMO_LEPES()
  z_r = (I − χJ)⁻¹ (I + χJ) z, χ = ω T_s / 2   // Cayley-forgatás
  e_0 = (A_o + K_2 T_s/ε · I)⁻¹ b            // linearizált kezdőmegoldás
  e = e_0 − H⁻¹ [A_o e_0 + f(e_0) − b]       // egy Newton–Raphson lépés
  z, v_obs frissítése, (θ, ω) = fázisdetektor + PLL
```

A pszeudokód nem tartalmazza a hibakezelést, azt a 8.5.2. alfejezet írja le.
