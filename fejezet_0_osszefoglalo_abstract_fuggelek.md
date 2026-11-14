# 2. Összefoglaló

A villamos szervokormány hajtásának mezőorientált szabályozásához szükséges a forgórész helyzetének ismerete. A mechanikai helyzetérzékelőtől független becslés megvalósítását kis fordulatszámon a gyenge indukált feszültség, nagy terhelésnél pedig a mágneses telítődés és a kereszttelítődés nehezíti. A dolgozat célja egy két háromfázisú tekercsrendszerrel rendelkező, belső állandómágneses szinkronmotor hibrid szenzor nélküli helyzetbecslőjének fejlesztése és vizsgálata, a motor nemlineáris mágneses viselkedésének figyelembevételével.

A munka a motor modellezésétől és a mezőorientált szabályozás alapjaitól a motorparaméterek és fluxustérképek mérési azonosításán át vezet a becslő kialakításáig. A kiinduló eljárás korlátainak elemzése alapján a fejlesztett megoldás kis fordulatszámon nagyfrekvenciás feszültséginjektálást alkalmaz, és a mért áramválaszt a teljes fluxustérképből számított válaszokkal hasonlítja össze. Nagyobb fordulatszámon csúszómód megfigyelő becsüli a helyzetet. A két eljárást közös koordinátor kapcsolja össze, amely az indulást, az átváltást és a követés helyreállítását is kezeli.

A becslő vizsgálata beágyazott algoritmust tartalmazó szimulációs környezetben és motorpróbapadon történt. A 34 munkapontos, felharmonikusokat tartalmazó HFI-rámpasorozatban 32 munkapont teljesítette az előírt szimulációs feltételeket. Az M2 próbapadi mérés szenzor nélküli mintáiban a HFI-szöghiba szórása 3,30°, az SMO-é 3,19° volt. A paramétereltérítések ugyanakkor megmutatták a fluxusmodell pontosságának jelentőségét: a fluxus- és induktivitástáblák együttes −10%-os eltérítése sikertelen eseteket is eredményezett. A párosított modellvizsgálatban az eltérítés 1,77 N m átlagos nyomatékhibát okozott megfigyelt pólusvesztés nélkül, ami a helyzetbecslési és nyomatékképzési pontosság külön értékelésének szükségességét mutatja. A dolgozat eredménye egy mérésekre épülő becslési és kiértékelési keretrendszer. Az eredmények érvényességi köre a vizsgált munkapontokra és lefutásokra korlátozódik; a teljes működési tartomány és a funkcionális biztonsági megfelelőség igazolása további vizsgálatot igényel.

---

# 3. Abstract

Field-oriented control of an electric power steering drive requires knowledge of the rotor position. Estimation independent of a mechanical position sensor is challenged by weak induced voltage at low speed and by magnetic saturation and cross-saturation under high load. This thesis aims to develop and evaluate a hybrid sensorless rotor-position observer for a dual three-phase interior permanent-magnet synchronous motor, accounting for its nonlinear magnetic behaviour.

The work proceeds from motor modelling and the principles of field-oriented control through experimental identification of motor parameters and flux maps to observer design. Based on an analysis of the baseline method's limitations, the developed approach uses high-frequency voltage injection at low speed and compares the measured current response with responses predicted from full flux maps. At higher speed, a sliding-mode observer estimates the rotor position. A shared coordinator manages startup, transitions between the two methods and tracking recovery.

The observer was evaluated in a simulation environment incorporating the embedded algorithm and on a motor test bench. In the 34-point HFI ramp series with spatial harmonics, 32 operating points met the simulation acceptance criteria. In the sensorless samples of bench measurement M2, the standard deviation of the angle error was 3.30° for HFI and 3.19° for SMO. Parameter-perturbation tests also highlighted the importance of flux-model accuracy: a simultaneous −10% scaling of the flux and inductance tables produced failed cases. In the paired model study, this caused a 1.77 N m mean torque error without observed polarity loss, demonstrating the need to assess position-estimation and torque-generation accuracy separately. The work provides a measurement-based estimation and evaluation framework. The findings are limited to the evaluated operating points and trajectories; establishing full-envelope robustness and functional-safety compliance requires further assessment.

---

# 12. Függelék

## 12.1. Nyilatkozat generatív mesterséges intelligencia alkalmazásáról

Alulírott Révész Marcell (Neptun-kód: C9BUSV) nyilatkozom, hogy az *„IPMSM motor hibrid szenzor nélküli szabályozási algoritmusainak fejlesztése és kísérleti validálása”* című diplomamunka elkészítéséhez generatív mesterséges intelligencián alapuló eszközöket használtam. A felhasználás az alábbi területekre terjedt ki:

| Felhasználás típusa | Eszköz | Érintett munkarész | Becsült arány |
|---|---|---|---|
| Irodalomfeldolgozás | GitHub Copilot | Hivatkozások ellenőrzése és rendszerezése | 20% |
| Kódgenerálás és ellenőrzés | GitHub Copilot | Adatfeldolgozás, kiértékelés, statikus elemzés és regressziós tesztek segédprogramjai | 25% |
| Szövegezés és nyelvi javítás | GitHub Copilot | Magyar és angol szövegjavaslatok, érthetőségi és formai átdolgozás | 20% |
| Adatvizualizáció | GitHub Copilot | Mérési és szimulációs ábrák előállításának segédprogramjai | 25% |
| Összesített arány | GitHub Copilot | A teljes mérnöki munka súlyozott összesítése | 20% |

A hibrid szenzor nélküli megfigyelő elméleti kidolgozását, beágyazott C-nyelvű megvalósítását, Simulink MIL-integrációját és próbapadi méréseit a szerző önállóan végezte. A generatív MI-eszköz a kiértékelő és ábrageneráló segédprogramok automatizálásában, a bibliográfiai ellenőrzésben, valamint a szöveg nyelvi és formai egységesítésében nyújtott támogatást.

Minden matematikai levezetésért, algoritmikus és szabályozástechnikai tervezési döntésért, szimulációs modellért, beágyazott C-kódért, próbapadi mérésért, valamint a dolgozatban szereplő műszaki állítások és eredmények hitelességéért a szerző teljes körű szakmai felelősséget vállal. A szerző a generatív eszközök javaslatait a rendelkezésre álló forrásokkal és vizsgálatokkal ellenőrizte; az eredmények korlátait és a további igazolást igénylő állításokat a megfelelő fejezetekben feltünteti.

## 12.2. Adatforrások és reprodukciós feltételek

A numerikus eredmények reprodukálhatóságához a modellparaméterek, a gerjesztési profilok, a kezdeti feltételek és a kiértékelési időablakok egyértelmű meghatározása szükséges. Az alábbi összesítés ezeket a mérés- és szimulációcsoportokat, a feldolgozási eljárásokat és a teljes pontosságú hibamutatókat rendeli a dolgozat vizsgálataihoz. A bemenetek ellenőrzőösszegei az adatváltozatok azonosítását szolgálják. A korábbi mérések és a későbbi modellvizsgálatok közötti kapcsolat ugyanakkor csak azonosított program- és kalibrációváltozat esetén tekinthető közvetlen reprodukciónak.

| Vizsgálati terület | Értékelt mérés- és szimulációcsoport | Feldolgozási és ellenőrzési eljárás |
|---|---|---|
| Motorazonosítás és táblaváltozások (6. fejezet) | Állórész-ellenállás hőmérsékletfüggése, nagyfrekvenciás differenciális induktivitásmátrix és kétdimenziós fluxusraszter | Gauss–Newton paraméterillesztés, hőmérséklet-korrekció és a táblaváltozatok konzisztencia-ellenőrzése |
| A tárolt induktivitásmátrix interpolációja és kvázistatikus jelöltköltsége (8. fejezet) | Bilineárisan interpolált $2\times 2$-es differenciális induktivitásmátrix és jelöltszög-költséggörbék a teljes $(i_d, i_q)$ tartományban | A mátrix szimmetrizálása, sajátérték- és irányérzékenység-vizsgálat, kvázistatikus költségfüggvény-kiértékelés |
| Archivált teljes fluxustérképes MIL-kampányok (9.6. alfejezet) | Zárt hurkú MIL-futások: 34 pontos HFI-rámpa, 9 pontos dinamikus profil, 15 zavarelhárítási pont és 9 zavareset | Körszöghelyes szöghiba-, sebességhiba- és nyomatékkövetés-értékelés az állandósult és tranziens időablakokban |
| Párosított fluxuseltérítés, SMO hatodik harmonikus korrekció, prediktor-összehasonlítás és dinamikus referenciakövetés (9.6.6. alfejezet) | Párosított $\pm 10\%$ fluxus- és induktivitásskálázási futások, SMO harmonikus kompenzáció ki/be kapcsolása és parkolási kormányzási profil | Azonos gerjesztésű és zajmagú szimulációs párok különbségi kiértékelése a motor $10\ \mu\text{s}$-os és a szabályozó $100\ \mu\text{s}$-os időalapján |
| Próbapadi szöghiba, időalapok, erőforrásadatok és mintavételi átváltáspárok (10.1–10.4. alfejezet) | Próbapadi alapfelvételek (M1, M2, M3, M8) különálló lassú ($2\ \text{ms}$) és gyors ($100\ \mu\text{s}$) XCP-időalapjai | Szenzor nélküli visszacsatolású minták szűrése, áram- és fordulatszámsávos bontás, szomszédos átváltáspárok kiválasztása |

A párosított modellvizsgálatok MATLAB R2023b Update 5 környezetben, a 7.350 modellváltozattal készültek. A motor numerikus lépésköze $10\ \mu\text{s}$, a szabályozási és diagnosztikai periódus $100\ \mu\text{s}$. A kezdeti villamos szög $0^\circ$, a hozzáadott fázisáram-zaj nulla; a zajforrások magértékei az első tekercsrendszernél $1101$, $1102$, $1103$, a másodiknál $2101$, $2102$, $2103$. A szöghiba körszöghelyes visszahajtással, a nyomatékeltérés a két tekercsrendszer összegzett fizikai nyomatékából számítandó. Az átlagos nyomaték hibáját a motor eredeti időalapján kell értékelni, mert a diagnosztikai időrácsra történő átmintavételezés a vivőösszetevők miatt eltérő átlagot eredményezhet. A mozgó profil követési hibáihoz az indulást kizáró dinamikus időablak tartozik, nem állandósult munkaponti minősítés.

A próbapadi statisztikák véges minták azonos súlyú, populációs mutatói. A szenzor nélküli kiválasztás feltétele a becsült szög szerinti visszacsatolás; a szenzoros minták külön csoportot alkotnak. Az állapotkód nem helyettesíti a visszacsatolási mód azonosítását. A CPU állapotonkénti csoportosítása oksági tartást használ, legfeljebb $3\ \text{ms}$ megengedett korú állapotmintával.

**12-1. táblázat: A fő próbapadi felvételek különálló időalapjai és kizárásai.**

| Sorozat | Lassú szögcsatorna időablaka [s] | Gyors hibakódcsatorna időablaka [s] | 3 ms-nál nagyobb lassú mintaközök száma / maximuma | CPU állapot-hozzárendelésből kizárt minták |
|---|---|---|---|---|
| M1 | 0,302549–114,696942 | 0,298130–114,694026 | 941 / 10,30 ms | 8087 |
| M2 | 0,423005–152,638402 | 0,419194–152,636085 | 182 / 4,40 ms | 519 |
| M3 | 0,276056–60,271793 | 0,274446–60,270279 | 923 / 6,10 ms | 3175 |

Az ablakból a legfeljebb $3\ \text{ms}$-os mintaközökhöz tartozó időrész aránya rendre $96{,}83\%$, $99{,}61\%$ és $94{,}86\%$. A mintaszám és a névleges raszter szorzata nem valódi állapotidő; a hézagokban a feldolgozás nem hoz létre mérési adatot.

A sávdiagramok a teljes rögzített koordinátatartományt lefedik, de csak legalább $50$ mintás sávot jelenítenek meg. Az M2 SMO-áramfüggő paneljén emiatt $4$, az M3 összevont áramfüggő paneljén $35$ minta marad ki; a többi sávdiagramnál nincs ritkaság miatti kihagyás. A háttéranyag sávonként külön rögzíti a határokat, mintaszámokat és hibamutatókat.

## 12.3. A kísérleti validáció kiterjesztésének terve

A szimulációs és mérési eredmények alapján a további kísérletek elsődleges célja nem pusztán a vizsgált tartomány bővítése, hanem az egymással összefüggő hibaforrások elkülönítése. Ehhez a motor, a szoftver, a kalibráció, a mintavétel és a terhelési profil azonosítására épülő, párosított mérési elrendezés szükséges. A vizsgálatok a próbapad jóváhagyott üzemviteli, áram-, feszültség-, fordulatszám- és hőmérsékleti korlátain belül értelmezhetők.

**12-2. táblázat: A további kísérleti vizsgálatok célja és értékelési módszere.**

| Vizsgálati cél | Összehasonlítási feltételek | Értékelendő mennyiségek |
|---|---|---|
| Indulási polaritásazonosítás megbízhatósága | Független újrainicializálások, a teljes villamos periódust lefedő kezdeti rotorhelyzetek, azonosított terhelés és hőállapot | Indulási sikerarány és konfidenciaintervalluma, behúzási idő, hibás pólus és hibás nyomatékirány előfordulása |
| A HFI–SMO átváltás tranziens minősége | Azonos sebesség- és nyomatékprofil mindkét váltási irányban, közös időbélyegű gyors adatgyűjtés | A két becslő szöge és sebessége, kiválasztott visszacsatolás, illesztési költség, érzékenység, pólusállapot, áram- és nyomatékcsúcs |
| Az ECU-HFI harmonikus korrekciójának önálló hatása | Párosított mérések változatlan motorral, profillal és egyéb kalibrációval, az összehasonlításra engedélyezett ki- és bekapcsolt korrekció mellett | Hatodik szögharmonikus amplitúdója, teljes szög-RMS és átlagos eltolódás, követésvesztés és nyomatékhullámzás |
| A referencia és a feszültség–áram mintapárok időzítése | Szinkronizált szög-, áram-, PWM- és szenzoridőzítési adatok, a fordulatszám és terhelés külön változtatásával | A statikus szögeltolódás és a sebességgel arányos késleltetési tag elkülönítése, az effektív mintavételi időpont független ellenőrzése |
| A paraméterazonosítás konvergenciája | Az optimalizáló célfüggvényének és tényleges kiértékelési ablakának rögzítése az iteráció kezdetén és végén | Kezdeti és végső áramhiba, iterációszám, beállás, kizárt minták és ismételhetőség |
| A beágyazott végrehajtás teljes erőforrásigénye | A teljes gyors megszakítás vizsgálata mindkét tekercsrendszerrel, az alkalmazásban megengedett megszakítási kölcsönhatásokkal | A teljes megszakítás futásideje és legnagyobb megfigyelt értéke, teljes veremhasználat, a statikus korlátokkal való összevetés |

Az indulási sikerarány nevezőjét az egymástól független indítások száma adja, nem az egyetlen indulás után bejárt munkapontoké. Az ismétlésszámot és a siker feltételeit a mérés előtt kell rögzíteni; a becsült arányhoz például $95\%$-os Wilson-konfidenciaintervallum rendelhető. A sikeres indulások mellett a sikertelen esetek teljes idősora is szükséges, mert a pólusazonosítás, az érzékenységi feltétel és a nyomatékképzés eltérő hibamechanizmust jelenthet.

Az átváltás közvetlen értékeléséhez a $100\ \mu\text{s}$-os szabályozási ütemhez illeszkedő diagnosztikai mintavétel indokolt. A lassabb telemetriából csak az utolsó régi és az első új állapotú minta közötti különbség határozható meg; ez nem azonos a belső váltás pillanatnyi szöglökésével. A statikus szögillesztést és a késleltetés becslését külön adathalmazon célszerű elvégezni, hogy a referencia korrekciója ne ugyanazon hibák utólagos illesztésén alapuljon, amelyekkel a pontosságot minősítik.

A MIL és a próbapad közvetlen összevetéséhez ugyanaz a referencia-idősor és kiértékelési ablak alkalmazandó. A fizikai nyomatékmérőből származó értéket külön kell kezelni az áramokból és a fluxustáblákból becsült nyomatéktól. Hasonlóképpen az optimalizáló teljes ablakra számított célfüggvényét nem helyettesíti egyetlen pillanatnyi referencia–mért áramkülönbség. E megkülönböztetések teszik lehetővé, hogy a következő kísérleti sorozat a modell pontosságát és a szabályozás működését ne ugyanazzal a modellalapú referenciával értékelje.
