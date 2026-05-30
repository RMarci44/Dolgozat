# Diplomamunka fejlesztési anyag

Ez a dokumentum a `C9BUSV_diplomamunka.docx` fejlesztéséhez készült másolható forrásanyag. Nem végleges beadási szöveg, hanem a jelenlegi projektállapot alapján összeállított, magyar nyelvű szakmai próza, amely a dolgozat még hiányos vagy csak címszinten meglévő fejezeteihez ad beilleszthető bekezdéseket. A szöveg közvetlenül nem módosítja az eredeti Word dokumentumot.

Ahol a projektanyagok alapján egy állítás még nem tekinthető véglegesnek, ott óvatos megfogalmazást vagy külön TODO jelölést használok. Ezeket a dolgozat véglegesítésekor a konkrét ábrákkal, mérési jegyzőkönyvekkel, irodalmi hivatkozásokkal és friss validációs eredményekkel érdemes pontosítani.

## Bevezetés és célkitűzés

A villamos hajtású kormányművekben alkalmazott IPMSM motorok szabályozása a járműipari környezet miatt egyszerre igényel nagy dinamikát, jó nyomatékpontosságot, kedvező hatásfokot és megbízható működést széles fordulatszám- és nyomatéktartományban. A mezőorientált szabályozás a kívánt nyomatékot közvetlenül a d- és q-tengelyű áramkomponenseken keresztül állítja elő, ehhez azonban pontos rotorpozíció-ismeret szükséges. A szenzoros pozíciómérés növeli a rendszer költségét és komplexitását, valamint további hibaforrást jelenthet, ezért a szenzor nélküli rotorpozíció-becslés fejlesztése gyakorlati szempontból is fontos feladat.

A diplomamunka célja egy IPMSM motor hibrid, szenzor nélküli szabályozási struktúrájának fejlesztése és kísérleti validálása. A feladat lényege, hogy alacsony fordulatszámon a motor szalienciahatását kihasználó nagyfrekvenciás injektálás, nagyobb fordulatszámon pedig a motor indukált feszültségére épülő megfigyelő biztosítsa a rotorpozíció becslését. A két módszer külön-külön eltérő tartományban hatékony: a nagyfrekvenciás injektálás állóhelyzetben és kis sebességen is használható, míg a visszaható elektromotoros erőn alapuló megfigyelő a fordulatszám növekedésével válik kedvezőbbé. Emiatt a dolgozat egyik központi kérdése a két algoritmus közötti stabil és kis tranzienssel járó átváltás.

A jelenlegi projektállapot alapján a munka nemcsak algoritmikus fejlesztést, hanem jelentős mérési és modellezési feladatot is tartalmazott. A hardver és a meglévő beágyazott szoftverkörnyezet megismerése után elkészült egy Matlab/Simulink alapú vizsgálati környezet, amely tartalmazza az áramreferencia-generálást, a FOC szabályozási láncot, a motor- és invertermodell fő elemeit, valamint a szenzor nélküli szabályozáshoz szükséges HFI és SMO jellegű blokkokat. A motorparaméterek meghatározásához több mérési és utófeldolgozási eljárás készült, különös tekintettel a fluxustérképre, az inkrementális induktivitásokra, az állórész-ellenállásra és a térbeli felharmonikusokra.

A fejlesztés eddigi eredményei szerint a hibrid szenzor nélküli struktúra kis nyomaték mellett széles sebességtartományban működőképesnek bizonyult. Nagyobb nyomatékoknál ugyanakkor a HFI és az SMO algoritmus is mutat olyan korlátokat, amelyek további fejlesztést igényelnek. A HFI esetén a harmonikus torzulások, a keresztszaturáció és a nagyfrekvenciás jel szűrése okoz nehézséget, míg az SMO esetén a chattering, a paraméterérzékenység és a nagy nyomaték melletti modellhiba jelent meg korlátozó tényezőként. A dolgozat célkitűzése ezért nem pusztán egy elméleti sensorless algoritmus bemutatása, hanem annak vizsgálata, hogy a konkrét EPS hajtásban milyen modell-, paraméter- és implementációs feltételek mellett tehető a módszer kísérletileg is használhatóvá.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx`, `tools/create_simulink_presentation_figures.py`, `outputs/parameter_identification/*.json`, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`.

**TODO:** A bevezetés végleges változatában érdemes pontosan megnevezni a vizsgált EPS hardvert, a motor fő névleges adatait, valamint azt, hogy a validáció mely tesztpadi konfigurációban történt.

## Sensorless control elmélet

### Alacsony fordulatszámú becslés nagyfrekvenciás injektálással

Kis fordulatszámon a visszaható elektromotoros erő amplitúdója kicsi, ezért a rotorpozíció becslése pusztán a feszültség- és áramjelek alapfrekvenciás komponenseiből nehéz. Ilyenkor az IPMSM motor mágneses szalienciája használható ki. A d- és q-tengelyű inkrementális induktivitások eltérőek, továbbá telítés és keresztszaturáció miatt az induktivitás a munkaponttól is függ. Ha a motorra ismert irányú nagyfrekvenciás feszültségjelet injektálunk, az erre adott nagyfrekvenciás áramválasz információt hordoz arról, hogy a becsült forgórész-koordinátarendszer mennyire tér el a valódi rotorpozíciótól.

A vizsgált struktúrában az alacsony sebességű szenzor nélküli működést d-tengelyű nagyfrekvenciás injektálás támogatja. A bejuttatott nagyfrekvenciás jel hatására létrejövő áramválasz q-tengelyű komponense hibaindikátorként használható: ideális esetben, helyes rotorpozíció-becslés mellett ez a komponens eltűnik vagy minimálisra csökken. A jel demodulálása után egy PLL jellegű zárt szabályozási kör állítja a becsült szöget úgy, hogy a q-tengelyű nagyfrekvenciás hiba zérushoz tartson.

A gyakorlati megvalósításban a módszer érzékeny a szűrésre, a mintavételi időzítésre, az inverter nemidealitásaira és a motor telítési állapotára. A projektanyagok alapján több injektálási és demodulációs megoldás is szerepel a fejlesztésben, köztük négylépéses és hatlépéses jelalakok, kompenzációs táblák, valamint a munkapontfüggő HFI-erősítés és szöghiba-korrekció. A magasabb nyomatéktartományban megjelenő harmonikus tartalom különösen fontos, mert a nagyfrekvenciás impedancia nemcsak a rotor fő szalienciáját, hanem a térbeli felharmonikusokat és a telítési hatásokat is tükrözi.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 8. dia, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`, `outputs/parameter_identification/hf_rs_fluxpm_summary.json`.

**TODO:** A végleges szövegbe célszerű beilleszteni a HFI jelfeldolgozási lánc ábráját: injektálás, árammérés, demoduláció, hiba, PLL, szögbecslés.

### Nagyobb fordulatszámú becslés SMO jellegű megfigyelővel

Nagyobb fordulatszámokon a motor indukált feszültsége már elegendő információt adhat a rotorpozíció becsléséhez. A visszaható elektromotoros erő a forgórész mágneses fluxusához és a szögsebességhez kapcsolódik, ezért megfelelő motorparaméterek és mért áramok mellett megfigyelő alapú eljárással rekonstruálható a rotorpozíció. A dolgozatban vizsgált nagysebességű ág SMO, illetve super-twisting observer jellegű megközelítésre épül.

Az SMO alapgondolata, hogy a valós motorral párhuzamosan fut egy modell, amely a mért feszültségek, áramok és paraméterek alapján becsli az állapotokat. A mért és becsült áram közötti eltérésből kapcsoló vagy folytonosított kapcsolófüggvény állít elő korrekciós jelet. A korrekció hatására a modelláram a mért áramhoz húzódik, a megfigyelő belső állapotaiból pedig becsülhető az indukált feszültség és a rotorpozíció. A projektben a chattering csökkentése érdekében folytonosított nemlinearitás és PLL jellegű szögkövetés is szerepel.

A módszer gyakorlati korlátja, hogy erősen függ a motorparaméterektől. A nagy áramok miatti telítés és keresztszaturáció miatt az induktivitások és a fluxuskapcsolatok nem tekinthetők állandónak. A projektben ezért külön hangsúlyt kapott annak vizsgálata, hogy az SMO milyen paraméterkészlettel működik stabilan, és hol szükséges fluxustérkép, differenciális induktivitástábla vagy sebesség- és nyomatékfüggő megfigyelőerősítés. A validáció eddigi eredményei szerint kis nyomatékon az SMO széles sebességtartományban használható, nagy nyomaték mellett viszont a chattering és a modellhiba jelentős szöghibát okozhat.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 9. és 12. dia, `Céges gépről/smo_inductance_analysis.md`, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`.

**TODO:** A végleges dolgozatban külön kell jelölni, hogy az implementált nagysebességű megfigyelő pontosan melyik változatot használja az adott mérési eredményeknél: klasszikus SMO, super-twisting observer, vagy ezek projektbeli módosított formája.

### Hibrid HFI-SMO stratégia

A hibrid sensorless stratégia célja, hogy a HFI és az SMO előnyeit a megfelelő fordulatszám-tartományban használja ki. Alacsony fordulatszámon a HFI képes pozícióinformációt szolgáltatni akkor is, amikor a back-EMF alapú módszer jel-zaj viszonya kedvezőtlen. Nagyobb fordulatszámon ezzel szemben a HFI nagyfrekvenciás veszteséget, zajt és akusztikai problémát okozhat, miközben az SMO jelminősége javul. Emiatt a rendszerben előre definiált sebességküszöbök és hiszterézis alapján történik a váltás.

A projektanyagok szerint az átváltás nemcsak egy kapcsolólogika, hanem állapot-előkészítési probléma is. Az SMO belső állapotait célszerű már a váltás előtt futtatni és a HFI által adott szöginformációhoz igazítani, hogy az átvételkor ne alakuljon ki nagy szöglökés. Hasonlóan, a HFI ág kikapcsolása előtt figyelembe kell venni a PLL állapotát és a becsült szög hibáját. A jelenlegi fejlesztésben a sebességalapú átváltás hiszterézissel és előkészített belső állapotokkal szerepel, a finomabb súlyozott blending pedig további fejlesztési és validációs pont.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 10. dia, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`.

**TODO:** A végleges mérési fejezetben konkrét sebességküszöbökkel, hiszterézissel és egy váltási tranzienst bemutató ábrával kell alátámasztani az átváltási stratégia működését.

## Irodalomkutatás és algoritmusválasztás

A sensorless IPMSM szabályozás irodalmában általánosan elkülönülnek az alacsony sebességre alkalmas szalienciaalapú módszerek és a nagyobb sebességen használható back-EMF alapú megfigyelők. Az alacsony sebességű módszerek közé tartoznak a nagyfrekvenciás feszültséginjektálás különböző változatai, amelyek a motor anisotrop impedanciájából nyernek rotorpozíció-információt. A nagyobb sebességű eljárások ezzel szemben az állórészfeszültség-egyenletekből, a fluxusmodellből vagy a visszaható elektromotoros erőből indulnak ki, és gyakran megfigyelő, PLL vagy adaptív paraméterbecslő struktúrával egészülnek ki.

A dolgozatban választott hibrid megközelítés indoka, hogy az EPS alkalmazás széles működési tartományt fed le. Állóhelyzet közeli és kis sebességű kormányzási manővereknél a HFI adja a legközvetlenebb pozícióinformációt, míg nagyobb fordulatszámnál az SMO jellegű megfigyelő csökkentheti a nagyfrekvenciás injektálással járó veszteségeket, zajt és harmonikus terhelést. Az algoritmusválasztás ezért nem egyetlen módszer abszolút teljesítményére épül, hanem arra, hogy a két módszer kombinációja lefedje a teljes jellemző üzemi tartományt.

A projekt jelenlegi állapotában az irodalomkutatás mellett erős gyakorlati szűrés is megjelent. A kiválasztott algoritmusoknak illeszkedniük kell a meglévő beágyazott szoftverarchitektúrához, a 10 kHz körüli gyors szabályozási ciklushoz, a fix interfészekhez, a mérhető jelekhez és az ECU erőforrás-korlátaihoz. Emiatt előnyt élveznek azok a megoldások, amelyek táblázatos paraméterezéssel, korlátozott számítási költséggel és jól definiált diagnosztikai jelekkel megvalósíthatók.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx`, `tools/create_simulink_presentation_figures.py`, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`.

**TODO:** Ide szükséges beilleszteni a konkrét irodalmi hivatkozásokat HFI, SMO, super-twisting observer, PLL és hibrid sensorless váltás témában. A jelen szakasz csak a projektből levezethető algoritmusválasztási indoklást tartalmazza.

## Tervezett rendszer és szoftverarchitektúra

A fejlesztett rendszer több rétegből épül fel. A felsőbb szintű hajtásigény nyomaték- és fordulatszám-információként jelenik meg, amelyből az áramreferencia-generátor állít elő d- és q-tengelyű áramparancsokat. A referencia-generálás figyelembe veszi a motor működési tartományát, a MTPA jellegű üzemet, a mezőgyengítést, az áram- és feszültségkorlátokat, valamint a rendelkezésre álló egyenfeszültségű közbenső kört. Ezt követi a FOC szabályozási lánc, amely az áramhibákból feszültségreferenciákat számít, majd az SVPWM és az invertermodell vagy a valós inverter hajtja meg a motort.

A sensorless rész a FOC lánchoz szorosan kapcsolódik, mivel a koordinátatranszformációkhoz és az áramreferenciák értelmezéséhez szükséges a rotorpozíció. A hibrid struktúrában a HFI és az SMO ág párhuzamosan vagy részben átfedő tartományban futtatható, majd a váltási logika választja ki a felhasznált szögbecslést. A HFI ág nagyfrekvenciás injektálást, demodulációt, kompenzációt és PLL-t tartalmaz. Az SMO ág motorparaméterekkel, áram- és feszültségjelekkel dolgozó megfigyelőből, kapcsoló vagy folytonosított korrekcióból és szögkövető PLL-ből áll.

A beágyazott szoftverben külön figyelmet igényel a paraméterezés. A motor fluxuskapcsolatai, inkrementális induktivitásai, felharmonikus komponensei és ellenállása munkapont- és hőmérsékletfüggők. A projektben ezért a táblázatos paraméterezés és a mérési eredményekből előállított LUT-ok központi szerepet kapnak. Az áramrács a jelenlegi azonosítási eredmények szerint körülbelül `id = -200...20 A` és `iq = -200...200 A` tartományt fed le, a fluxustérképek és induktivitástáblák pedig ezt a munkapontfüggést adják vissza a szabályozási és szimulációs környezet számára.

**Projektalap / forrás:** `tools/create_simulink_presentation_figures.py`, `tools/inspect_simulink_models.m`, `outputs/parameter_identification/summary.json`, `Céges gépről/src/fluxusmap_megvalositasi_dosszie_v1.md`.

**TODO:** A végleges dolgozatban célszerű egy architektúraábrát szerepeltetni, amely külön mutatja a referencia-generátort, a FOC magot, az invertert, a motormodellt, a HFI ágat, az SMO ágat és a váltási logikát.

## Matlab/Simulink implementáció

A Matlab/Simulink környezet célja, hogy a beágyazott algoritmusok fejlesztése és tesztelése a valós hardver előtt reprodukálható módon történjen. A projektben létrehozott modellstruktúra bemenetei között szerepel a kívánt nyomaték, a fordulatszám, a hőmérséklet és a tápfeszültség. A referencia-generátor ezekből számítja az áramreferenciákat és a korlátozási információkat. A C wrapper réteg lehetővé teszi, hogy a kézzel fejlesztett vagy beágyazott környezetből származó FSW C kód a Simulink szimulációban is futtatható legyen.

A modellben a FOC szabályozás mellett helyet kapott az SVPWM, az inverter hatásának közelítése, a motor elektromos és mechanikai modellje, valamint a sensorless algoritmusok vizsgálatához szükséges megfigyelő- és injektálóblokkok. A jelenlegi modell alkalmas arra, hogy az áramreferencia-generálás, a fluxusmodell, a HFI jelválasz és az SMO működése egymással összekapcsolva vizsgálható legyen. A modell fejlesztésének fontos iránya az inverter nemidealitásainak pontosítása, például a dead-time, a feszültségesések és a PWM késleltetés figyelembevétele.

A Simulink környezetben külön szerepet kapnak a mérésekből származó paramétertáblák. A bemért PM fluxus nagyságrendje körülbelül `0.0125 Wb`, az állórész-ellenállás jellemzően `8-10 mOhm` tartományban adódott, míg az inkrementális induktivitások a munkaponttól függően nagyjából `0.04-0.16 mH` tartományban változnak. Ezek az értékek nem egyszerű konstansként, hanem munkapontfüggő paraméterként fontosak, mert a sensorless algoritmusok szöghibája erősen függ a modell és a valós motor eltérésétől.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 7. dia, `tools/inspect_simulink_models.m`, `tools/create_simulink_presentation_figures.py`, `outputs/parameter_identification/matlab_parameter_summary.json`.

**TODO:** A Simulink fejezetbe érdemes képernyőképet vagy blokkvázlatot tenni a fő modellről, valamint külön jelölni, hogy mely részek kézzel írt C wrapperből, melyek Simulink blokkokból, és melyek generált vagy cache jellegű állományokból származnak.

## Szimulációs vizsgálatok

A szimulációs vizsgálatok elsődleges célja az algoritmusok összehasonlítható és ismételhető tesztelése. A szimulációban külön vizsgálható a referencia-generálás viselkedése, az áramkörök stabilitása, a HFI-ből származó szöghiba, az SMO beállási folyamata, valamint a két sensorless módszer közötti átváltás. A szimuláció emellett lehetőséget ad olyan tranziens esetek vizsgálatára, amelyek a valós tesztpadon csak fokozatosan és biztonsági korlátok mellett próbálhatók ki.

A jelenlegi projektállapot alapján a szimulációs modell már tartalmazza a fő szabályozási láncot, de nem minden nemidealitás teljes részletességgel validált. Különösen fontos fejlesztési pont az invertermodell pontossága, mert a sensorless algoritmusok a feszültségmodell hibáira érzékenyek. A dead-time, a félvezető feszültségesése, a PWM késleltetés és a tényleges DC link feszültség hatása közvetlenül befolyásolja az SMO által használt feszültséginformációt, és közvetve a HFI demodulációt is.

A szimulációs eredmények értékelésekor nem elegendő csak a becsült és valós szög eltérését vizsgálni. Fontos metrika az áramkövetési hiba, a nyomatékhiba, a nagyfrekvenciás áramkomponens nagysága, a megfigyelő chatteringje, a HFI akusztikai és veszteségi hatása, valamint a HFI-SMO váltás közbeni szög- és nyomatéktranziens. A dolgozatban ezért a szimulációs ábrákat célszerű úgy rendezni, hogy a szögbecslés mellett a hajtás szempontjából releváns következmények is láthatók legyenek.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 11. dia, `tools/create_simulink_presentation_figures.py`.

**TODO:** Be kell illeszteni a konkrét szimulációs ábrákat: sebesség- és nyomatékprofil, becsült és referencia szög, szöghiba, áramok, valamint HFI-SMO váltási tranziens.

## Motorparaméter- és fluxusazonosítás

A sensorless szabályozás pontossága erősen függ a motorparaméterek ismeretétől. A projektben ezért önálló fejlesztési területként jelent meg a motorparaméterek és a fluxustérkép meghatározása. A mérési eredmények szerint a fluxus, az inkrementális induktivitás és az állórész-ellenállás nem kezelhető minden munkapontban állandóként. A telítés és keresztszaturáció hatására a d- és q-tengelyű mennyiségek az árammunkaponttól függően változnak, ez pedig közvetlenül hat a HFI jelválaszára és az SMO modellhibájára.

A fluxusmap mérési és kiértékelési folyamat több fordulatszámon készült, a jelenlegi összefoglalók alapján `800`, `1000`, `1400`, `1600` és `1800 rpm` pontokon. Az áramrács a negatív d-tengelyű mezőgyengítési tartományt és a pozitív-negatív q-tengelyű nyomatéktartományt is lefedi. A PM fluxus az eddigi adatok alapján körülbelül `0.0125 Wb`, az állórész-ellenállás nagyságrendje körülbelül `8-10 mOhm`, az inkrementális induktivitások pedig a választott módszertől és munkaponttól függően nagyjából `0.04-0.16 mH` közötti tartományban vannak.

A projektben két fő azonosítási irány különíthető el. A zárt hurkú dqtheta mérés célja, hogy kontrollált árammunkapontokban és ismert sebességen határozza meg az átlagos fluxuskomponenseket és a térbeli felharmonikusokat. A nyílt hurkú feedforward azonosítás ezzel szemben a beágyazott ECU-n futtatható mérési eljárásként jelenik meg, ahol a feszültségparancsok és a mért áram-, pozíció- és sebességjelek alapján offline utófeldolgozás becsli a fluxusparamétereket. A két megközelítés egymást kiegészítheti: a zárt hurkú mérés adhat stabil referenciaadatot, a nyílt hurkú eljárás pedig validációs és ECU-közeli önhangolási irányt.

A beágyazott fluxusazonosítás megvalósítása külön állapotgépet és biztonsági ellenőrzéseket igényel. A forrásanyagok alapján a mérési ciklus a munkapont előkészítéséből, stabilizálásból, mérési ablakból, következő pontra lépésből és hibakezelésből áll. A mért adatok XCP vagy hasonló mérési csatornán keresztül kerülhetnek utófeldolgozásra. A végleges szabályozáshoz ezekből olyan LUT-ok készülhetnek, amelyek a fluxus-, induktivitás- és harmonikus információkat a HFI és SMO algoritmusok számára is elérhetővé teszik.

**Projektalap / forrás:** `EPS_CurrentRefGen/EPS_CurrentRefGen/nyilt_hurku_fluxusazonositas.md`, `EPS_CurrentRefGen/EPS_CurrentRefGen/fluxusmap_meres_rovid_v2.md`, `EPS_CurrentRefGen/EPS_CurrentRefGen/fluxusmap_meresi_dokumentacio_zart_hurku_dqtheta_v2.md`, `Céges gépről/src/fluxusmap_megvalositasi_dosszie_v1.md`, `outputs/parameter_identification/*.json`, `EPS_CurrentRefGen/EPS_CurrentRefGen/2_components/fsw_c_code/emotor_fluxid.c`.

**TODO:** A dolgozatban külön táblázatban érdemes összefoglalni az azonosított paramétereket, a mérési sebességeket, az áramrácsot, a hőmérsékleti tartományt és a feldolgozási módszert.

## Kísérleti platform és beágyazott megvalósítás

A kísérleti validáció beágyazott EPS hajtáskörnyezetben történik, ahol a sensorless algoritmusnak illeszkednie kell a meglévő motorvezérlő szoftverhez. A gyors szabályozási ciklusban futó FOC, a PWM kimenet, az árammérés, a diagnosztikai jelek és a védelmi logikák adott keretet szabnak az algoritmusoknak. Emiatt a fejlesztés során nem elegendő az elméleti működőképesség igazolása; azt is vizsgálni kell, hogy a HFI és SMO számítási költsége, mintavételi időzítése és paraméterkezelése beilleszthető-e a meglévő ECU-s környezetbe.

A HFI megvalósításánál a nagyfrekvenciás jel bejuttatása és visszamérése az inverter és az árammérő lánc valós viselkedésétől függ. A tesztpadi tapasztalatok szerint a magas nyomatékú munkapontokban a harmonikus torzulások és a szaturáció erősebben jelennek meg, ezért a HFI hibajel nem minden tartományban értelmezhető egyszerű lineáris szalienciamodell alapján. A beágyazott megvalósításban ezért szükségesek munkapontfüggő kompenzációs táblák, korlátozások és diagnosztikai jelzések.

Az SMO megvalósításánál a legfontosabb gyakorlati kérdés a stabilitás és a chattering csökkentése. A megfigyelőnek elég gyorsnak kell lennie ahhoz, hogy a rotorpozíciót dinamikus kormánymozgásoknál is kövesse, ugyanakkor nem erősítheti túl a mérési zajt és a modellhibákat. A projektanyagok alapján a sebesség- és munkapontfüggő erősítésütemezés, a folytonosított kapcsolófüggvény és a pontosabb fluxusmodell mind olyan irány, amely a nagy nyomatékú tartomány javításához szükséges.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 3., 8., 9. és 12. dia, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`, `Céges gépről/src/fluxusmap_megvalositasi_dosszie_v1.md`.

**TODO:** A hardverfejezetbe be kell illeszteni a tesztpad fényképét vagy blokkvázlatát, a mérőrendszer fő elemeit, a mintavételi frekvenciát, a használt kommunikációs és adatgyűjtési csatornákat.

## Eredmények és összehasonlítás

Az eddigi eredmények alapján a hibrid sensorless szabályozási irány működőképesnek tekinthető, de teljes üzemi tartományban még további finomítást igényel. A tesztpadi tapasztalatok szerint kis nyomaték mellett a rendszer széles fordulatszám-tartományban képes volt stabil működésre, vagyis a HFI és SMO ágak alapvető pozícióbecslési funkciója igazolható. Ez fontos eredmény, mert azt mutatja, hogy a Simulinkben és beágyazott környezetben kialakított algoritmuslánc a valós hajtással is összekapcsolható.

Nagyobb nyomatékoknál ugyanakkor a két sensorless módszer eltérő hibaképet mutatott. Az SMO esetén a chattering és a modellhiba nagy szöghibához vezethet, különösen ott, ahol a fluxus- és induktivitásparaméterek munkapontfüggése jelentős. A HFI esetén magas nyomatékon a harmonikus komponensek és a telítési hatások torzítják a demodulált hibajelet, ezért a becsült szög nagyobb eltérést mutathat. A prezentációban szereplő tesztpadi eredmények szerint például kis fordulatszámú, több newtonméteres terhelési ponton a HFI hibája már jól látható, ami a harmonikus korrekció szükségességét támasztja alá.

A szimuláció és mérés összehasonlításának fő tanulsága, hogy a sensorless algoritmusok validációja csak megfelelően pontos motor- és invertermodellel értelmezhető. Ha a szimuláció ideális invertert, konstans induktivitást vagy elhanyagolt térbeli harmonikusokat használ, akkor a becsült szöghiba a valós hajtásban kedvezőtlenebb lehet. A mérési eredményekből előállított fluxustérképek, inkrementális induktivitástáblák és harmonikus komponensek ezért nem mellékes kiegészítők, hanem a sensorless szabályozás pontosságának alapfeltételei.

A belső projektanyagok néhány külön validációs eredményt is említenek, például kis sebességű, nagy nyomatékhoz közeli működést, nyomatéklépések alatti stabilitást és EPS jellegű kormányzási ciklusokat. Ezeket a dolgozatban csak akkor érdemes számszerű végleges eredményként szerepeltetni, ha a hozzájuk tartozó mérési fájl, ábra és tesztfeltétel is rendelkezésre áll. A jelen szövegben ezért ezek a pontok a validáció eddigi eredményeiként, további pontosítással kezelendők.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 11-12. dia, `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`, `outputs/parameter_identification/*.json`.

**TODO:** A végleges eredményfejezetben legyen külön ábra kis nyomatékú teljes sebességtartományú működésről, nagy nyomatékú SMO chatteringről, nagy nyomatékú HFI harmonikus hibáról és HFI-SMO váltási tranziensről.

## Következtetések és jövőbeli munka

A munka jelenlegi állása alapján a hibrid sensorless IPMSM szabályozás fejlesztése több egymásra épülő eredményt hozott. Elkészült a hardver és a meglévő szoftverarchitektúra feltérképezése, a Simulink alapú vizsgálati környezet, a HFI és SMO algoritmusok integrációjának alapja, valamint több motorparaméter- és fluxusazonosítási eljárás. A mérési eredmények alapján a motor erősen munkapontfüggő viselkedést mutat, ezért a pontos fluxus- és induktivitásmodell kulcsszerepet játszik a sensorless szabályozás továbbfejlesztésében.

A legfontosabb következtetés, hogy a kis sebességű és nagy sebességű szenzor nélküli működés eltérő fizikai jelenségekre épül, ezért egyetlen algoritmus helyett hibrid stratégia ad reális megoldást. A HFI alacsony fordulatszámon biztosít pozícióinformációt, de érzékeny a harmonikusokra és akusztikai szempontból is kompromisszumos. Az SMO nagyobb fordulatszámon kedvezőbb, de nagy nyomaték és pontatlan paraméterek mellett chattering és szöghiba jelenhet meg. A két módszer megbízható összekapcsolása ezért csak pontos paraméterezéssel, állapot-előkészített váltással és megfelelő diagnosztikával valósítható meg.

A további munka fő irányai a Simulink modell pontosítása, az invertermodell nemidealitásainak beépítése, a térbeli fluxusharmonikusok kezelése, az ECU-n futtatható fluxusmap önhangoló eljárás továbbfejlesztése, valamint az SMO chattering csökkentése sebesség- és munkapontfüggő paraméterezéssel. A HFI esetén külön fejlesztési irány a harmonikus korrekció és a munkapontfüggő demodulációs erősítések pontosítása. A validáció következő lépése a szimulációs, tesztpadi és beágyazott mérési eredmények egységes összevetése lesz.

**Projektalap / forrás:** `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx` 13. dia, `tools/create_simulink_presentation_figures.py`, `Céges gépről/src/fluxusmap_megvalositasi_dosszie_v1.md`.

**TODO:** A végleges következtetésben külön kell választani a már elért eredményeket, a folyamatban lévő fejlesztéseket és a dolgozat beadásáig még elvégzendő validációt.

## Beillesztési javaslat

Az `Bevezetés és célkitűzés` szakasz elsődlegesen a dolgozat bevezető fejezetébe illeszthető. A meglévő IPMSM és FOC elméleti részeket nem szükséges lecserélni; ezek elé vagy után rövid motivációs és célkitűzési bekezdésként használható.

A `Sensorless control elmélet` három alszakasza a dolgozat jelenlegi `Sensorless control elmélet` fejezete alá illeszthető. A HFI, SMO és hibrid stratégia részek külön-külön bemásolhatók az ott már létrehozott alcímek alá. A végleges változatban ide kerüljenek a megfelelő irodalmi hivatkozások és az algoritmusvázlatok.

Az `Irodalomkutatás és algoritmusválasztás` fejezet a dolgozat azonos című, jelenleg rövid vagy üres szakaszához ad projektalapú indoklást. Ezt a szöveget később ki kell egészíteni konkrét publikációkkal és hivatkozási formátummal.

A `Tervezett rendszer és szoftverarchitektúra`, `Matlab/Simulink implementáció` és `Szimulációs vizsgálatok` szakaszok egymás után illeszthetők a dolgozat fejlesztési és implementációs fejezeteibe. A Simulink részhez célszerű a prezentációból vagy a modellből generált architektúraábrákat társítani.

A `Motorparaméter- és fluxusazonosítás` szakasz akkor is hasznos külön alfejezetként, ha a dolgozat eredeti váza ezt nem tartalmazza önálló címként. Javasolt helye a `Kísérleti platform és beágyazott megvalósítás` előtt vagy azon belül egy külön alfejezetként, mert a HFI és SMO eredmények értelmezéséhez alapvető háttér.

A `Kísérleti platform és beágyazott megvalósítás`, valamint az `Eredmények és összehasonlítás` részek a tesztpadi fejezetekbe illeszthetők. Ezekben a véglegesítéskor a konkrét mérési ábrák, jelnevek, sebesség- és nyomatékpontok, valamint a hibametrikák megadása szükséges.

A `Következtetések és jövőbeli munka` szakasz a dolgozat lezárásának első változataként használható, de a beadás előtt frissíteni kell a legutolsó validációs eredmények alapján.

## Bekezdés-szintű megfeleltetés a C9BUSV_diplomamunka.docx vázához

Az alábbi lista azt mutatja, hogy a fejlesztési anyag copy-ready bekezdései a `Dolgozat/C9BUSV_diplomamunka.docx` jelenlegi bekezdésszámozása szerint hova illeszthetők. A `C9BUSV ¶...` jelölés a Word dokumentumból kiolvasott bekezdésszámot jelenti. A `Projektalap / forrás` és `TODO` megjegyzéseket nem érdemes változtatás nélkül bemásolni a dolgozat főszövegébe; ezek szerkesztési segédletek.

### Bevezetés és célkitűzés

- FA-BEV-01: „A villamos hajtású kormányművekben alkalmazott...” → `C9BUSV ¶087` `Bevezetés` fejezet alá, nyitó motivációs bekezdésként.
- FA-BEV-02: „A diplomamunka célja egy IPMSM motor hibrid...” → `C9BUSV ¶087` `Bevezetés` fejezet alá, célkitűzésként.
- FA-BEV-03: „A jelenlegi projektállapot alapján a munka...” → `C9BUSV ¶087` `Bevezetés` fejezet alá, saját munka áttekintéseként.
- FA-BEV-04: „A fejlesztés eddigi eredményei szerint...” → `C9BUSV ¶087` `Bevezetés` fejezet végére, jelenlegi eredmény és korlát összefoglalóként.

### Sensorless control elmélet

- FA-HFI-01: „Kis fordulatszámon a visszaható elektromotoros erő...” → `C9BUSV ¶337-339`, főleg a `Miért nem működik jól bEMF alacsony...` és `Jelbefecskendezés elve...` alcímek alá.
- FA-HFI-02: „A vizsgált struktúrában az alacsony sebességű...” → `C9BUSV ¶339` és `C9BUSV ¶344`, a HFI injektálás és demoduláció/PLL magyarázatához.
- FA-HFI-03: „A gyakorlati megvalósításban a módszer érzékeny...” → `C9BUSV ¶340`, `C9BUSV ¶345` és `C9BUSV ¶346`, a hullámformák, nemidealitások és akusztikai/EMC kompromisszumok alá.
- FA-SMO-01: „Nagyobb fordulatszámokon a motor indukált feszültsége...” → `C9BUSV ¶347-348`, a bEMF alapú nagysebességű becslés bevezetéséhez.
- FA-SMO-02: „Az SMO alapgondolata, hogy a valós motorral...” → `C9BUSV ¶349`, `C9BUSV ¶354` és `C9BUSV ¶356`, a megfigyelő működéséhez és diszkrét/PLL jellegű implementációhoz.
- FA-SMO-03: „A módszer gyakorlati korlátja, hogy erősen függ...” → `C9BUSV ¶355`, a paraméterérzékenység alá.
- FA-HYB-01: „A hibrid sensorless stratégia célja...” → `C9BUSV ¶357-358`, a váltási kritériumok elméleti bevezetéséhez.
- FA-HYB-02: „A projektanyagok szerint az átváltás nemcsak...” → `C9BUSV ¶359-362`, az átmenet, blending, stabilitás és hibakezelés alá.

### Irodalomkutatás és algoritmusválasztás

- FA-IROD-01: „A sensorless IPMSM szabályozás irodalmában...” → `C9BUSV ¶363-365`, a kapcsolódó munkák és összehasonlítási keretrendszer nyitásához.
- FA-IROD-02: „A dolgozatban választott hibrid megközelítés indoka...” → `C9BUSV ¶366-367`, az alacsony és magas sebességű módszer választásának indoklásához.
- FA-IROD-03: „A projekt jelenlegi állapotában az irodalomkutatás mellett...” → `C9BUSV ¶368`, a tervezési döntések összefoglalásához.

### Tervezett rendszer és szoftverarchitektúra

- FA-ARCH-01: „A fejlesztett rendszer több rétegből épül fel...” → `C9BUSV ¶370-371`, a rendszeráttekintés és jelutak/blokkvázlat alá.
- FA-ARCH-02: „A sensorless rész a FOC lánchoz szorosan kapcsolódik...” → `C9BUSV ¶371`, a FOC, megfigyelő és váltólogika kapcsolatának leírásához.
- FA-ARCH-03: „A beágyazott szoftverben külön figyelmet igényel...” → `C9BUSV ¶373-374`, a jelkezelés, numerikus reprezentáció és paramétermenedzsment alá.

### Matlab/Simulink implementáció

- FA-SIM-01: „A Matlab/Simulink környezet célja...” → `C9BUSV ¶376`, a szimulációs modell felépítése alá.
- FA-SIM-02: „A modellben a FOC szabályozás mellett...” → `C9BUSV ¶377-389`, az IPMSM, inverter, FOC és sensorless blokkok összefoglaló átvezetőjeként.
- FA-SIM-03: „A Simulink környezetben külön szerepet kapnak...” → `C9BUSV ¶377`, `C9BUSV ¶384` és `C9BUSV ¶386-388`, a paramétertáblák és sensorless modellezés összekötéséhez.

### Szimulációs vizsgálatok

- FA-SZIMV-01: „A szimulációs vizsgálatok elsődleges célja...” → `C9BUSV ¶392-393`, a tesztmátrix és teljesítménymutatók alá.
- FA-SZIMV-02: „A jelenlegi projektállapot alapján a szimulációs modell...” → `C9BUSV ¶394-395`, a paramétereltérés, robusztusság, zaj és inverterhatások alá.
- FA-SZIMV-03: „A szimulációs eredmények értékelésekor nem elegendő...” → `C9BUSV ¶396-397`, a váltási átmenetek és eredményösszegzés alá.

### Motorparaméter- és fluxusazonosítás

- FA-FLUX-01: „A sensorless szabályozás pontossága erősen függ...” → `C9BUSV ¶254` `Paraméterek és hőfüggések...` részhez átvezetőként, vagy új alfejezetként `C9BUSV ¶399` előtt.
- FA-FLUX-02: „A fluxusmap mérési és kiértékelési folyamat...” → új `Motorparaméter- és fluxusazonosítás` alfejezetbe javasolt `C9BUSV ¶399` előtt; másodlagosan `C9BUSV ¶401` adatgyűjtési részéhez kapcsolható.
- FA-FLUX-03: „A projektben két fő azonosítási irány különíthető el...” → új alfejezetbe javasolt `C9BUSV ¶399` előtt, vagy `C9BUSV ¶406` kísérleti eljárások alá.
- FA-FLUX-04: „A beágyazott fluxusazonosítás megvalósítása külön állapotgépet...” → `C9BUSV ¶402-405`, a beágyazott implementáció, kódstruktúra és hibakezelés alá.

### Kísérleti platform és beágyazott megvalósítás

- FA-KIS-01: „A kísérleti validáció beágyazott EPS hajtáskörnyezetben...” → `C9BUSV ¶399-402`, a tesztpad, mérésrendszer és beágyazott implementáció bevezetéséhez.
- FA-KIS-02: „A HFI megvalósításánál a nagyfrekvenciás jel...” → `C9BUSV ¶407-408`, az indítási, alacsony/magas sebességű és váltási tesztek HFI oldalához.
- FA-KIS-03: „Az SMO megvalósításánál a legfontosabb gyakorlati...” → `C9BUSV ¶408-409`, a nagysebességű és terheléslépcsős tesztek értelmezéséhez.

### Eredmények és összehasonlítás

- FA-ERED-01: „Az eddigi eredmények alapján a hibrid sensorless...” → `C9BUSV ¶412-414`, az eredményfejezet nyitásához és kulcsgörbék bevezetéséhez.
- FA-ERED-02: „Nagyobb nyomatékoknál ugyanakkor a két sensorless...” → `C9BUSV ¶414-416`, a HFI/SMO hibaképek és váltási stratégia értékeléséhez.
- FA-ERED-03: „A szimuláció és mérés összehasonlításának fő tanulsága...” → `C9BUSV ¶415`, a modell és valóság eltérései alá.
- FA-ERED-04: „A belső projektanyagok néhány külön validációs eredményt...” → `C9BUSV ¶417`, a tanulságok és javasolt fejlesztések alá.

### Következtetések és jövőbeli munka

- FA-KOV-01: „A munka jelenlegi állása alapján...” → `C9BUSV ¶420`, a fő eredmények rövid összefoglalásához.
- FA-KOV-02: „A legfontosabb következtetés, hogy...” → `C9BUSV ¶421`, a korlátok és tartományfüggés megfogalmazásához.
- FA-KOV-03: „A további munka fő irányai...” → `C9BUSV ¶422`, a továbbfejlesztési irányok alá.

### Szerkesztési segédletek

- A `Projektalap / forrás` sorok az adott fejezethez tartozó helyi projektforrásokat jelölik; ezek a dolgozat végleges főszövegében vagy lábjegyzetként, vagy saját munkát alátámasztó belső megjegyzésként kezelhetők.
- A `TODO` sorok nem kész dolgozatszövegek, hanem azt jelzik, hogy a végleges Word dokumentumban hova kell ábra, mérési azonosító, irodalmi hivatkozás vagy pontosított numerikus adat.
- A `Beillesztési javaslat`, a jelen `Bekezdés-szintű megfeleltetés` és a `Projektforrások rövid listája` fejezetek nem a diplomamunka főszövegébe szánt részek, hanem szerkesztési segédletek.

## Projektforrások rövid listája

- `Dolgozat/Diplomamunka_Feleves_Beszamolo.pptx`: fő tartalmi áttekintés, 13 diában összefoglalva a hardverismeretet, motorparaméterezést, Simulink modellt, HFI-t, SMO-t, HFI-SMO váltást, tesztpadi eredményeket és további fejlesztési irányokat.
- `Dolgozat/C9BUSV_diplomamunka.docx`: meglévő dolgozatváz; az IPMSM és FOC elméleti részek már részletesebbek, a sensorless és implementációs fejezetek több helyen még fejlesztendők.
- `Céges gépről/Research/03_Sensorless/.../thesis_sajat_reszek_eps_sensorless_copy_paste.md`: saját sensorless fejlesztési részek összefoglalója, HFI, SMO, átmenet, architektúra és validációs megjegyzések.
- `EPS_CurrentRefGen/EPS_CurrentRefGen/nyilt_hurku_fluxusazonositas.md`: nyílt hurkú feedforward fluxusazonosítási koncepció.
- `EPS_CurrentRefGen/EPS_CurrentRefGen/fluxusmap_meres_rovid_v2.md` és `EPS_CurrentRefGen/EPS_CurrentRefGen/fluxusmap_meresi_dokumentacio_zart_hurku_dqtheta_v2.md`: zárt hurkú fluxusmap és dqtheta harmonikus mérési dokumentáció.
- `Céges gépről/src/fluxusmap_megvalositasi_dosszie_v1.md`: beágyazott fluxusazonosítási megvalósítási dosszié.
- `outputs/parameter_identification/*.json`: számszerű paraméter-összefoglalók, fluxus, induktivitás, ellenállás, harmonikus és nyomatékadatok.
- `tools/inspect_simulink_models.m` és `tools/create_simulink_presentation_figures.py`: Simulink modellek és prezentációs ábrák áttekintéséhez használt eszközök.
