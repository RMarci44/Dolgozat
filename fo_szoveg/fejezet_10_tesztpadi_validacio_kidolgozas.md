# 10. Kísérleti validáció és következtetések

## 10.1. A próbapad és a mérési módszer

A kísérleti vizsgálatok célja a nagyfrekvenciás feszültséginjektálásos (HFI) és csúszómód megfigyelős (SMO) hibrid helyzetbecslő beágyazott végrehajtásának és zárt hurkú működésének értékelése. A próbapad egységeit és a mérőláncot a 10-1. ábra, a főbb jellemzőket a 10-1. táblázat foglalja össze. A hajtáslánc fényképét a 10-2. ábra, a próbapad áttekintő képét a 12-21. ábra (12.7. függelék) mutatja.

![10-1. ábra: A kéttekercselésű kísérleti hajtás és mérőlánc](<../abrak/figures/chapter10/fig_10_1_bench_setup_and_timing.png>)

*10-1. ábra: A próbapad felépítése és a mérések állapotmintái. Az állapotmintaszám és a névleges raszter szorzata nem valódi eltelt állapotidő. A két visszacsatolási mód az alsó panelen összevontan szerepel.*

### 10.1.1. A kísérleti hajtás és a terhelőgép

A vizsgált hajtás a villamos szervokormány (EPS) négy póluspárú, 12 állórészhornyú (24 tekercsoldalas), két háromfázisú tekercsrendszerű, beágyazott állandó mágneses szinkronmotorja (IPMSM). A két tekercsrendszert külön háromfázisú MOSFET-híd táplálja. A motor nyomatékkérést kap, a mechanikai fordulatszámot a közös tengelyhez kapcsolódó aktív terhelőgép (dinamométer) szabályozza. A két gép között tengelykapcsoló és nyomatékmérő perem található, ezért a mért tengelynyomaték a hajtáslánc mechanikai tulajdonságait is tartalmazza. A hajtáslánc első torziós sajátfrekvenciája körülbelül $240\ \text{Hz}$. A $600\ \text{min}^{-1}$ fordulatszámon a hatodik villamos felharmonikus ($6f_e=24f_\text{mech}$) erre a frekvenciára esik, ezért a nyomatékmérő jele itt rezonáns erősítést mutat.

Az ellenőrző kampány szenzoros rámpaszakaszain $\pm 550\ldots 600\ \text{min}^{-1}$ körül ($15\ldots 20\ \text{N}\,\text{m}$ terhelésen) a tengelynyomaték-hullámzás $4{,}65\ldots 8{,}23\ \text{N}\,\text{m}$ csúcs-csúcs, szenzor nélküli SMO üzemben $5{,}30\ldots 8{,}92\ \text{N}\,\text{m}$ (12.7. függelék), ezért a lengés nem kizárólag becslői eredetű.

A vezérlőhálózati (CAN) jel $5{,}93\ \text{ms}$-os mintaköz-mediánja a $240\ \text{Hz}$-es lengést nem oldja fel (átlapolódás), így a $8\ldots 14\%$-os különbség nem értékelhető.

A terhelőgép-nyomaték a CANape lineáris konverziójával ($a=2{,}0$) kapott érték, a nyers érték ennek fele, ezért a $\times 2$ korrekció a konverzióból ered. Az algoritmus Infineon AURIX TriCore TC36x mikrovezérlőn, AUTOSAR komplex eszközmeghajtóban (CDD) fut, a gyors motorvezérlő megszakítás periódusa $100\ \mu\text{s}$.

![10-2. ábra: A próbapad fényképe](<../abrak/figures/chapter10/fig_10_1a_test_bench_photographs.png>)

*10-2. ábra: A próbapad fényképe. a) A terhelő motor, a két tengelykapcsoló, a nyomatékérzékelő és a vizsgált motor a közös tengelyen. b) A vizsgált EPS-motor és a vezérlőegység (ECU).*

**10-1. táblázat: A próbapad és a mérőlánc főbb jellemzői.**

| Egység | Jellemző | Szerepe a vizsgálatban |
|---|---|---|
| Vizsgált motor | IPMSM, $p=4$, 12 horony (24 tekercsoldal), két háromfázisú tekercsrendszer | A szög és a fordulatszám becslésének tárgya |
| Inverter | Két háromfázisú MOSFET-híd, közös hűtőtest, $100\ \mu\text{s}$-os impulzusszélesség-modulációs (PWM) periódus | Feszültségelőállítás, HFI-vivő és szabályozó feszültség |
| Vezérlő | AURIX TC36x, $300\ \text{MHz}$, AUTOSAR CDD, gyors megszakítás $100\ \mu\text{s}$ | A becslők, a koordinátor és az áramszabályozás futtatása |
| Áramméréshez használt analóg–digitális (ADC) átalakító | 12 bit, körülbelül $0{,}125\ \text{A/LSB}$, időzítőmodul-indítás a PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál | Fázisáram-visszacsatolás és a HFI áramválasza |
| Szögreferencia | Infineon TLE5014SP16D, soros periféria interfész (SPI), 15 bites regiszterfelbontás | Diagnosztikai referencia, $1{,}5\,T_s$ késleltetés-kompenzációval és gyári nullpontkalibrációval |
| Terhelőgép | Aktív dinamométer, tengelykapcsoló és nyomatékmérő perem | Fordulatszám-szabályozás és tengelynyomaték mérése, CAN-buszon, $5{,}93\ \text{ms}$ mediánú mintaközzel |
| Adatgyűjtés | CANape, univerzális mérő- és kalibrációs protokoll (XCP), $100\ \mu\text{s}$-os és $2\ \text{ms}$-os raszter, MDF4 mérésiadat-formátum | Belső változók naplózása közös időbélyeggel |
| Munkapont-határok | Nyomatékkorlát $25\ \text{N}\,\text{m}$. A felvételek fordulatszám-tartománya legfeljebb közel $\pm4008\ \text{min}^{-1}$ | A bemutatott felvételek tartománya |

### 10.1.2. Mérőlánc, időalapok és szögreferencia

A célhardveres megvalósításban a PWM-ütemezés, az ADC-mintavétel és a szögreferencia késleltetése befolyásolja a becslő pontosságát, a számítási és mintavételi késleltetés kompenzálása ismert módszer [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[33]](https://doi.org/10.1109/TIA.2005.844411). A szimuláció ideális, szinkron mintavételével szemben a mikrovezérlő időzítőmodulja (GTM) a $100\ \mu\text{s}$-os PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja a 12 bites ADC-átalakítást, amit a (8.12) szerinti $w_u=0{,}568$ effektív feszültségsúly kompenzál (8.2.3. alfejezet). A TLE5014SP16D SPI-kiolvasási késleltetése sebességfüggő diagnosztikai szögeltolást okoz, amelyet a (8.13) diagnosztikai szöghiba $1{,}5\,T_s=150\ \mu\text{s}$-mal kompenzál ($0{,}5\,T_s=50\ \mu\text{s}$ predikciós előretolás és $T_s=100\ \mu\text{s}$ szenzorkésés). A kompenzálatlan felvételen mért $0{,}25^\circ/(100\ \text{min}^{-1})$ szöghiba-meredekség körülbelül $104\ \mu\text{s}$-os szenzorkomponensnek felel meg, ami a $100\ \mu\text{s}$-os taggal egyezik. Négy póluspárnál $\pm4000\ \text{min}^{-1}$-en $10\ \mu\text{s}$ késleltetési eltérés $0{,}96^\circ$ villamos szögkülönbséget jelent. A statisztikai értékelés kizárólag a szenzor nélküli visszacsatolású mintákat használja saját időbélyegeikkel, interpoláció nélkül (12.2. függelék).

A beépített, két mérőlapkás Infineon TLE5014SP16D szögadó SSC/SPI-kimenetű, 15 bites abszolút szögértéket szolgáltat (Rev. 1.0, 2019. május 9., 1. oldal) [[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212). A regiszterfelbontás $360^\circ/32\,768=0{,}011^\circ$ mechanikai ($0{,}044^\circ$ villamos), ami nem azonos a szögpontossággal. A villamos nullpontot a végsori mechanikai eltolás és a tekercsrendszeri fáziseltolás kalibrációja állítja be. A kettős kivitel adatlapja a nem módosított paraméterekre az SP-alapadatlapot rendeli érvényesnek. A TLE5014SP16 E0002 Rev. 1.1 adatlapjának 3-11. táblázata (2019. április 4., 15. oldal) gyári állapotban, külön linearizáló keresőtábla nélkül legfeljebb $0{,}8^\circ$ mechanikai hibát ad meg statikus mágneses térre ($-40\ldots85\,{}^\circ\text{C}$, $33\ldots50\ \text{mT}$) [[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf). Forgó térben késleltetési hiba is fellép. Négy póluspárnál a mechanikai hiba négyszeres villamos hibaként jelenik meg, ezért a diagnosztikai szöghiba a referencia saját maradó hibáját is tartalmazza.

A nyomatékmérő Kistler 4503B sorozatú, $50\ \text{N}\,\text{m}$ méréshatárú, $12\,000\ \text{min}^{-1}$ névleges fordulatszámú, $2\times8192$ imp./ford. szög- és fordulatszám-jeladóval. A 4503B\_000-767e-12.22 adatlap 3. oldali, méréshatár-specifikus táblázata szerint az 1:1 tartományban $0{,}05$ pontossági osztályú: a linearitási hiba és az ismételhetőség a teljes méréshatár $\pm0{,}05\%$-án belül van. A 2. oldali általános specifikáció $10\ \text{kHz}$-en $220\ \mu\text{s}$ alatti csoportkésleltetést ad meg [[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf). Ezek a mérőperem adatai, a CAN-os konverziót és az $5{,}93\ \text{ms}$-os mintaközt tartalmazó teljes lánc bizonytalanságát nem jellemzik.

### 10.1.3. A mérések vezérlése és a vizsgált felvételek

A próbapadi munkapontsorozatok CANape-szkriptekkel automatizáltak, így a fordulatszám- és nyomatéklépcsők, a becslőágak és a visszacsatolási mód kapcsolása ismételhető. A hosszú, többlépcsős sorozat nulla és $25\ \text{N}\,\text{m}$ közötti nyomatékot, valamint negatív és pozitív fordulatszámot fed le a harmonikus korrekció és a szenzoros visszacsatolás kapcsolásával. Külön, tizenkét jelenetes hidegindítási szkript vizsgálja a szenzor nélküli üzem bekapcsolását álló és forgó hajtásnál. A dolgozat először a $2\ \text{ms}$-os szögtelemetriával rögzített alapfelvételeket (rövid hibrid, hosszú hibrid, nagy sebességű és $\pm2000\ \text{min}^{-1}$-es profil, hidegindítási alapfelvétel) értékeli. Ezekből adódott három szoftverfinomítás, amelyeket egy második, $100\ \mu\text{s}$-os gyors telemetriájú ellenőrző kampány vizsgál. Felvételeit a 12.7. függelék sorolja fel.

## 10.2. Szöghiba és terhelésfüggés

A hosszú hibrid profil teljes felvétele közel $\pm4008\ \text{min}^{-1}$ fordulatszámot és $i_q=-113{,}6\ldots+214{,}3\ \text{A}$ tartományt fed le. A mérésben a közös középszögű harmonikus korrekció aktív volt (kísérleti hatását a 12-26. ábra mutatja a 12.7. függelékben). A $45\,139$ HFI-állapotú minta a $2\ \text{ms}$-os alapfelvételek hosszú hibrid felvételéből származik, másik felvételsorozatból, mint a $100\ \mu\text{s}$-os ellenőrző kampány felvételei ($154\,676\ldots901\,465$ HFI-állapotú minta). Ebből $874$ szenzoros visszacsatolás mellett keletkezett, ezeket a kiértékelés kizárja. A megmaradó minták eredményét a 10-2. táblázat foglalja össze.

**10-2. táblázat: A hosszú hibrid felvétel szenzor nélküli visszacsatolású mintáinak diagnosztikai villamos szöghibája.**

| Becslőág | Mintaszám | Átlag [°] | Szórás [°] | Négyzetes középérték (RMS) [°] | Abszolút maximum [°] |
|---|---:|---:|---:|---:|---:|
| HFI | 44 265 | +1,67 | 3,30 | 3,70 | 21,24 |
| SMO | 30 933 | +2,27 | 3,19 | 3,91 | 27,39 |

A hiba eloszlását és sávstatisztikáit a 10-3. ábra mutatja.

![10-3. ábra: A szöghiba eloszlása és áramfüggése szenzor nélküli üzemben](<../abrak/figures/chapter10/fig_10_3_startup_polarity_and_high_torque_hfi.png>)

*10-3. ábra: A hosszú hibrid felvétel szenzor nélküli HFI- és SMO-mintáinak eloszlása, valamint az áramintervallumonkénti átlag és szórás. A sávok szélessége $25\ \text{A}$. Csak legalább $50$ mintás csoport jelenik meg.*

A terheletlen szakaszon ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le2500\ \text{min}^{-1}$) az SMO-ág szöghibája $9138$ mintán $-0{,}13^\circ$ átlag, $0{,}94^\circ$ szórás és $1{,}95^\circ$ 95. percentilis mellett $0{,}95^\circ$ RMS-értékű. A 10-5. táblázat terheletlen SMO-értéke ($2{,}95^\circ$) a visszajátszott második szakasz teljes, kalibrált nyomatéktartományba eső mintáira vonatkozik, ezért a két érték eltérő mintaablak miatt nem közvetlenül összevethető.

A hosszú hibrid profil $3{,}91^\circ$-os teljes SMO-RMS-értéke ezért nagyrészt sima, terhelésfüggő eltolásból áll: $500\ldots2500\ \text{min}^{-1}$ között az SMO-ág átlaga $\lvert i_q\rvert<20\ \text{A}$ mellett $-0{,}11^\circ$, $20\ldots60\ \text{A}$ mellett $+3{,}25^\circ$, $60\ldots120\ \text{A}$ mellett $+4{,}14^\circ$, a sávokon belüli szórás viszont $0{,}65\ldots1{,}2^\circ$, és ugyanez az ismétlődő sávátlag jelenik meg a rövid hibrid és a $\pm2000\ \text{min}^{-1}$-es profil felvételén is (12-26. táblázat). Lehetséges forrásai a mágneses modell, a mérőlánc és a szögreferencia terhelésfüggő eltérései, hozzájárulásuk nincs külön azonosítva. A sávátlag nem pillanatnyi hibakorlát, a két ág eltérő munkaponti eloszlása pedig nem teszi lehetővé a közvetlen rangsorolást.

A rövid hibrid, a $\pm2000\ \text{min}^{-1}$-es és a hosszú hibrid profil felvételén együtt $414{,}8\ \text{s}$ alatt, ebből $409{,}8\ \text{s}$ szenzor nélküli visszacsatolással egyetlen gyors hibakódmintában sem szerepelt nullától eltérő érték. A nagy sebességű profil felvételén két rövid hibaepizód a szenzoros visszacsatolásra váltás pillanatában ($t=56{,}13\ \text{s}$) jelent meg, mert a szűrt sebesség ekkor $900\ \mu\text{s}$ időtartamra nullára esett (12.7. függelék).

A $100\ \mu\text{s}$-os ellenőrző kampányban a hibrid validációs ($152{,}0\ \text{s}$), a vezetésiciklus- és a hidegindítási felvételen a hibakód a minták $100\%$-ában nulla maradt. A hibrid validációs mérésen a teljes szöghiba HFI-ágon $+0{,}66^\circ\pm 3{,}50^\circ$ ($\text{RMS}=3{,}56^\circ$), SMO-ágon $+2{,}17^\circ\pm 3{,}03^\circ$ ($\text{RMS}=3{,}73^\circ$) lett. A normamegőrző Cayley-forgatással a $\pm 4000\ \text{min}^{-1}$-es terheletlen SMO-szöghiba átlaga $-0{,}50^\circ\pm 0{,}93^\circ$ ($\text{RMS}=1{,}05^\circ$), illetve $-0{,}09^\circ\pm 0{,}87^\circ$ ($\text{RMS}=0{,}87^\circ$), a hosszú hibrid profil $-5{,}19^\circ$, illetve $+5{,}10^\circ$ átlagával szemben.

A két érték különböző profilból és kódállapotból származik, ezért nem javulásmérés (12-24. ábra c panel). A 7. fejezet szerinti kiinduló (skalár HFI és részleges feszültségmodellű SMO) eljárással teljes terhelési tartományú próbapadi összehasonlító mérés biztonsági és gépvédelmi okból nem készült. A 9. fejezet modell a hurokban (MIL) vizsgálataiban a kiinduló becslő a nyílt hurkú HFI-pontok $40{,}0\%$-ában ($18/45$) polaritástévesztést, a terhelt zárt hurkú pontok $34{,}5\%$-ában ($29/84$) ellentétes előjelű nyomatékot adott (9-2. táblázat), ami nagy fékező nyomatéklökés kockázatát jelentené a tengelykapcsolón. Az összevetés ezért részleges és eltérő mintákon alapul (10-7. táblázat), mert a 84 pontos mátrix az új eljárásra nem futott.

## 10.3. Hibrid üzem és átváltási tranziensek

A rövid hibrid profil felvételét a 10-4. ábra mutatja.

![10-4. ábra: A rövid hibrid felvétel mérési idősorai](<../abrak/figures/chapter10/fig_10_5_full_validation_test2_and_handover.png>){width=88%}

*10-4. ábra: A rövid hibrid felvétel hibrid működésének mérési idősorai. A szögdiagnosztika csak a visszacsatolási mód és az üzemi állapot figyelembevételével értékelhető.*

A közvetlenül szomszédos HFI–SMO állapotpárok közül a rövid hibrid profil alapfelvételén $13$, öt azonos feltételekkel értékelt alapfelvételen együtt $29$ HFI → SMO és $21$ SMO → HFI pár felelt meg a szenzor nélküli visszacsatolás, a véges szöghiba és a legfeljebb $3\ \text{ms}$ mintaköz feltételének. Az $1{,}5\ldots 2{,}7\ \text{ms}$-os mintaközű alapfelvételek szomszédos mintái közötti látszólagos hibaváltozás, amely a rotor mozgását is tartalmazza, irányonként $0{,}56^\circ$, illetve $1{,}41^\circ$ mediánú, $1{,}23^\circ$, illetve $3{,}53^\circ$ 95. percentilisű és legfeljebb $1{,}51^\circ$, illetve $3{,}58^\circ$ volt (12.7. függelék).

A $100\ \mu\text{s}$-os ellenőrző kampány feloldotta a szubmilliszekundumos átváltást: a négy ellenőrző felvétel mind a $62$ átváltása ($32$ HFI → SMO és $30$ előtöltésen keresztüli SMO → HFI váltás) hibakód nélkül zajlott le. Az $50$ ($29+21$) és a $62$ különböző felvételcsoportok darabszáma, nem összevonhatók. Az átváltások négy felvételből származnak és nem függetlenek, ezért konfidenciaintervallum nem adható meg. A $100\ \mu\text{s}$-os szöglökés mediánja a hibrid validációs és a vezetésiciklus-mérésen HFI → SMO irányban $0{,}17\ldots 0{,}20^\circ$ (maximuma $0{,}39^\circ$), a $0{,}8\ \text{ms}$-os előtöltés alatt a szögváltozás mediánja $0{,}19\ldots 0{,}21^\circ$ (maximuma $1{,}09^\circ$).

Az öt szabványos EPS vezetési ciklust (*Parkolási kormányzás 120, 250, 350 fok/s, Kitérő manőver 540 fok/s, Nyolcas profil*) egybefüggően futtató felvétel ($126{,}1\ \text{s}$, $1\,261\,204$ gyors minta, $5/5$ ciklus, $30/30$ HFI ↔ SMO váltás) a minták $100\%$-ában hibakódmentes volt, ciklusonként $3{,}81^\circ$, $4{,}89^\circ$, $5{,}05^\circ$, $5{,}15^\circ$ és $4{,}64^\circ$ teljes szöghiba-RMS-sel (SMO-ágon $3{,}53\ldots 4{,}77^\circ$, 12.7. függelék).

## 10.4. Beágyazott erőforrásigény

A $300\ \text{MHz}$-es AURIX TriCore TC36x mikrovezérlőn a gyors motorvezérlő megszakítás a félbeszakított operációsrendszer-taszk $1024\ \text{B}$ méretű, hardveres memóriavédelmi egységgel (MPU) őrzött vermét használja (12-6. táblázat a 12.3. függelékben, 12-25. ábra a 12.7. függelékben). A veremtúlcsordulás és a futásidő-túllépés elkerülésére a megfigyelő egyszeres pontosságú, dinamikus memóriafoglalás nélküli, lapos függvényhívási lánccal és irányító–követő tekercsrendszeri megosztással fut. A lefordított objektumokból számított statikus hívási láncok $96\ \text{B}$ gyorshívás-, $128\ \text{B}$ HFI- és $24\ \text{B}$ jelöltintegrálási keretből összesen $248\ \text{B}$ HFI-veremkeretet, illetve $96\ \text{B}$ gyorshívás-, $88\ \text{B}$ SMO- és $40\ \text{B}$ középponti modellkeretből $224\ \text{B}$ SMO-veremkeretet adtak (a félbeszakított taszk saját igénye nélkül).

A naplózott processzorterhelés-jel az első tekercsrendszer gyors motorvezérlő hívásának futásidejét méri a $30\,000$ számlálóegységes ($300\ \mu\text{s}$-os, a periódus háromszorosának megfelelő) referenciaablak százalékában, lefelé egészre kerekítve ($100\ \text{MHz}$-es időalapon $1\%$ $3\ \mu\text{s}$-nak, a $k\%$ pedig a $[3k,\,3k+3)\ \mu\text{s}$ tartománynak felel meg). Az ablakméret rögzített kiértékelési paraméter. A $100\ \mu\text{s}$-os periódus ezen $33{,}3\%$-nak felel meg. A csúcsterhelés-jel az utolsó újraindítás óta mért futó maximum, amelynek mind a 143 növekedéséhez tartozik azonos értékű $100\ \mu\text{s}$-os minta (10-3. táblázat).

**10-3. táblázat: A gyors motorvezérlő hívás naplózott futásideje. Az értékek a $3\ \mu\text{s}$-os kerekítés miatt tartományként szerepelnek.**

| Felvétel | Minták száma | Időtartam | Átlag | 99,9. percentilis | Legnagyobb |
|---|---|---|---|---|---|
| Rövid hibrid | $1\,143\,950$ | $114{,}4\ \text{s}$ | $30{,}5\ldots33{,}5\ \mu\text{s}$ | $36\ldots39\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Hosszú hibrid | $1\,522\,155$ | $152{,}2\ \text{s}$ | $31{,}0\ldots34{,}0\ \mu\text{s}$ | $36\ldots39\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Nagy sebességű ($4000\ \text{min}^{-1}$) | $599\,953$ | $60{,}0\ \text{s}$ | $30{,}1\ldots33{,}1\ \mu\text{s}$ | $36\ldots39\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |
| $\pm2000\ \text{min}^{-1}$-es | $1\,482\,396$ | $148{,}2\ \text{s}$ | $31{,}0\ldots34{,}0\ \mu\text{s}$ | $36\ldots39\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Hidegindítás | $799\,503$ | $80{,}0\ \text{s}$ | $24{,}5\ldots27{,}5\ \mu\text{s}$ | $36\ldots39\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Az öt felvétel együtt | $5\,547\,957$ | $554{,}8\ \text{s}$ | $29{,}9\ldots32{,}9\ \mu\text{s}$ | $36\ldots39\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Az összes alapfelvétel, epizódokkal | $6\,562\,403$ | $656{,}2\ \text{s}$ | $29{,}4\ldots32{,}4\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ | $45\ldots48\ \mu\text{s}$ |
| Ellenőrző kampány, négy felvétel | $4\,222\,449$ | $422{,}3\ \text{s}$ | $28{,}3\ldots31{,}3\ \mu\text{s}$ | $36\ldots42\ \mu\text{s}$ | $39\ldots42\ \mu\text{s}$ |

A négy felvétel (hibrid validációs, vezetésiciklus-, hidegindítási és nagy sebességű) $1\,519\,806$, $1\,261\,204$, $807\,132$, illetve $634\,307$ mintát ($152{,}0$, $126{,}1$, $80{,}7$, illetve $63{,}4\ \text{s}$) tartalmaz, körülbelül $100\ \mu\text{s}$ mintavételi idővel. Az ellenőrző kampány átlaga a felvételek átlagainak mintaszámmal súlyozott értéke. A kampány a három szoftverfinomítást tartalmazó kódot futtatta, és egyetlen minta sem érte el a $14\%$-ot.

Az öt dolgozati felvételen a legnagyobb naplózott érték $13\%$, vagyis $39\ldots42\ \mu\text{s}$, ami a $100\ \mu\text{s}$-os megszakítási periódushoz képest az első tekercsrendszer hívása után $58\ldots61\ \mu\text{s}$ ($58\ldots61\%$) időtartalékot hagy. Az összes alapfelvételen, az indítási, hibaági és újraindítási epizódokkal együtt a csúcsérték $15\%$, vagyis $45\ldots48\ \mu\text{s}$. Állapotonként bontva az öt felvételen a HFI-állapot átlaga $33{,}1\ldots 36{,}1\ \mu\text{s}$ ($11{,}05\%$, $2\,876\,262$ minta), az SMO-állapoté $27{,}5\ldots 30{,}5\ \mu\text{s}$ ($9{,}16\%$, $2\,330\,402$ minta), míg a kikapcsolt megfigyelőjű állapoté $17{,}7\ldots 20{,}7\ \mu\text{s}$ ($5{,}89\%$, 99,9. percentilise $21\ldots 24\ \mu\text{s}$, $324\,490$ minta). A kikapcsolt állapottal való különbségből a megfigyelő többlet-futásideje HFI-ágon átlagosan $\approx 15{,}5\ \mu\text{s}$, SMO-ágon $\approx 9{,}8\ \mu\text{s}$.

Mivel a második tekercsrendszer futásideje nem naplózott, a követő hívás pedig ugyanezt a megfigyelő nélküli gyorshívási ágat hajtja végre (második SPI-olvasás nélkül $500\ \text{min}^{-1}$ felett), a két tekercsrendszer együttes motorvezérlő futásideje csak becsülhető: átlagosan $47{,}6\ldots 53{,}6\ \mu\text{s}$, a 99,9. percentilis értékek összegeként $57\ldots 63\ \mu\text{s}$ a $100\ \mu\text{s}$-os periódusból ($\approx 37\ldots 43\ \mu\text{s}$ tartalékkal). A megszakítás belépési és kilépési ideje nem mért.

A becslő a próbapadi kampány alatt futásidő-túllépés nélkül működött. A formális statikus legrosszabb esetű futásidő- (WCET) és veremhatár-igazolás a sorozatgyártású minősítés feladata (10.8. alfejezet).

## 10.5. Hidegindítási felvétel és a szimulációs előrejelzések

A hidegindítási szkript tizenkét munkaponton hajtja végre a szenzor nélküli üzem bekapcsolását: a hajtás szenzoros visszacsatolással éri el a kezdő fordulatszámot és nyomatékot, majd az engedélyezés után a becsült szög veszi át a szabályozást (12.5. függelék). Az értékelés az engedélyezést követő első $1{,}5\ \text{s}$-os B szakaszt és a visszacsatolás kikapcsolásáig tartó, rámpákat és második munkapontot tartalmazó C szakaszt különbözteti meg, a késleltetéssel kompenzált TLE5014 referenciához képest (10.1.2. alfejezet).

A hidegindítási alapfelvételen a tizenkét jelenetből tízben a naplózott hibakód végig nulla maradt (HFI $\text{RMS}=3{,}66^\circ$, SMO $\text{RMS}=3{,}58^\circ$). A $400\ \text{min}^{-1}$ feletti indulásoknál (3–9. és 11. jelenet) az első zárolás legfeljebb $2{,}0\ \text{ms}$ alatt, az álló és $150\ \text{min}^{-1}$-es HFI-indítású 0. és 1. jelenetben $13{,}9$, illetve $11{,}9\ \text{ms}$ alatt megtörtént. A forgó hajtásból induló 2. és 10. jelenetben a megfigyelő-előtöltés hiánya miatt $9{,}2\ \text{ms}$-os átmeneti hibakód jelent meg, amelyből a szabályozás önállóan helyreállt (12.5. függelék). A szimulációs előrejelzések és a hidegindítási mérés összevetését a 10-4. táblázat foglalja össze.

**10-4. táblázat: A szimulációs előrejelzések és a hidegindítási felvétel összevetése.**

| Vizsgálat | Szimulációs előrejelzés | Hidegindítási felvétel | Állapot |
|---|---|---|---|
| Induláskori polaritás (9.6.2. alfejezet) | A továbbfejlesztett teljes fluxustérképes HFI-eljárás (ellentétes pólusú költségellenőrzéssel) mind a 16 kezdőszögön ($16/16$) sikeres ($\le 3{,}27^\circ$ csúcshiba, $19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás) | Alapfelvétel 0–1. jelenet: zárolás $13{,}9$ és $11{,}9\ \text{ms}$ alatt. A 48 indításos kezdőszög-sorozaton $48/48$ sikeres, hibakódmentes, medián zárolás $12{,}51\ \text{ms}$, beállt RMS $2{,}03^\circ$ | Külön-külön teljesült, eltérő mechanizmussal: MIL-ben ($16/16$, költségellenőrzéssel) és próbapadon ($48/48$, pólusimpulzussal) |
| HFI–SMO átváltás (9.6.3. alfejezet) | Átváltás és helyreállás mindkét tekercsrendszeren | Alapfelvétel 7–8. jelenet és a forgó előtöltéssel rögzített tizenkét jelenetes ellenőrző felvétel: 12 jelenet hibakódmentes (11 forgó és 1 állóhelyzeti), forgó zárolás $0{,}80\ \text{ms}$, $100\ \mu\text{s}$-os váltási lökés mediánja $0{,}17\ldots 0{,}21^\circ$ | Teljesült a vizsgált 12 jelenetben $100\ \mu\text{s}$-os felbontással is (12.7. függelék) |
| Harmonikus korrekció (9.6.6. alfejezet) | A szimulációs SMO-korrekció a hatodik harmonikust $79{,}26\%$-kal, illetve $83{,}03\%$-kal csökkentette | Hosszú hibrid felvétel és az ellenőrző kampány: a közös középszögű HFI-korrekció a szöghiba hatodik harmonikusát $54\ldots71\%$-kal csökkentette (12-26. ábra), a HFI-ág RMS-hibája $3{,}70^\circ$, illetve $3{,}56^\circ$ | Teljesült: a HFI-ág közös középszögű korrekciójának hatását a 12-26. ábra, az SMO-ágét a MIL-párosítás igazolja |
| Nyomaték és szöghiba (9.6.6. alfejezet) | Kis szöghiba mellett is keletkezhet nyomatékhiba ($1{,}769\ \text{N}\,\text{m}$ a $0{,}90$-es fluxusskálán) | A második munkapontban a terhelőgép-nyomaték (CANape-skálázással) a kért érték $97{,}5\ldots99{,}3\%$-a. A C szakasz átlagos szöghibája $-4{,}5\ldots+5{,}7^\circ$ | Nem mond ellent: a nyomaték a vizsgált munkapontokon $2{,}5\%$-on belül követi a kérést. Fluxushiba-kísérlet a próbapadon nem készült |

A forgó indulások előtöltését és az állóhelyzeti indulás kezdőszög-függő megbízhatóságát a $100\ \mu\text{s}$-os ellenőrző kampány két célzott mérése vizsgálta (12-24. ábra a–b panel). A forgó hajtásból induló megfigyelő-előtöltéssel rögzített tizenkét jelenetes felvételen ($80{,}7\ \text{s}$, $807\,132$ gyors minta) mind a 12 jelenet hibakód nélkül futott le: az állóhelyzeti 0. jelenet $13{,}91\ \text{ms}$ alatt, a 11 forgó jelenet ($100\ldots 1500\ \text{min}^{-1}$) pedig egységesen $0{,}79\ldots 0{,}81\ \text{ms}$ (8 ciklus) alatt zárolt, a zárolás előtti legnagyobb szöghiba $0{,}5\ldots 6{,}5^\circ$ maradt.

Az automatizált kezdőszög-pásztázó szkripttel rögzített 48 indításos felvétel ($226{,}4\ \text{s}$) a teljes villamos periódust $15^\circ$-os lépésekben kétszer végigjárva 48 állóhelyzeti hidegindításból 48-at hibakód nélkül teljesített (rögzített kezdőszög-rácson). A behúzási idő mediánja $12{,}51\ \text{ms}$ ($47/48$ indításnál $12{,}01\ldots 14{,}40\ \text{ms}$, a 45. indításnál $42{,}81\ \text{ms}$), az összesített beállt szöghiba-RMS pedig $2{,}03^\circ$ volt (12.5. és 12.7. függelék). A MIL ($16/16$, költségellenőrzéssel) és a próbapad ($48/48$, $16$ ciklusos bipoláris pólusimpulzussal) egyaránt hibátlan póluszárolást adott a teljes villamos perióduson, eltérő indulási mechanizmussal (10-4. táblázat).

## 10.6. A mért profil visszajátszása a szimulációban

A hosszú hibrid profil négy szakaszának mért fordulatszám- és nyomatékkérés-profilját az aktív terhelésű MIL-modell visszajátszotta (12.2. függelék). Az első szakasz a kis sebességű, terhelt HFI-üzemet, a második a terheletlen sebességfutást, a harmadik az $5\ \text{N}\,\text{m}$ terheléssel végzett $\pm1500\ \text{min}^{-1}$-es fordulást, a negyedik a nagy nyomatékkérésű szakaszt fedi le. Az átváltást a koordinátor önállóan hajtja végre. A próbapadi szöghibát a diagnosztikai csatorna adja szenzor nélküli visszacsatolás mellett, a szimulációban az első tekercsrendszer egyesített szöghibajele, azonos időablakban (a szakaszok első $0{,}5\ \text{s}$-a kihagyva), körszöghelyes statisztikával.

A MIL-modell kalibrált, $20\ \text{N}\,\text{m}$-ig terjedő nyomatéktartományába eső mintákat a 10-5. táblázat foglalja össze, a második és a harmadik szakasz idősorait a 10-5. ábra mutatja.

**10-5. táblázat: A hosszú hibrid felvétel visszajátszása. A szöghiba RMS-értéke és szórása a próbapadon és a szimulációban, a kalibrált $20\ \text{N}\,\text{m}$-ig terjedő nyomatéktartományban.**

| Szakasz | Ág | Próbapad RMS [°] | Szimuláció RMS [°] | Próbapad szórás [°] | Szimuláció szórás [°] |
|:---|:---|:---|:---|:---|:---|
| Kis sebességű, terhelt | HFI | 3,89 | 1,66 | 3,33 | 1,46 |
| Terheletlen futás | HFI | 1,59 | 1,78 | 1,44 | 1,13 |
| Terheletlen futás | SMO | 2,95 | 1,60 | 2,41 | 1,23 |
| $5\ \text{N}\,\text{m}$-es fordulás | HFI | 2,53 | 2,73 | 2,33 | 2,40 |
| $5\ \text{N}\,\text{m}$-es fordulás | SMO | 3,32 | 0,81 | 0,67 | 0,41 |
| Nagy nyomaték | HFI | 3,53 | 0,62 | 3,46 | 0,58 |
| Összes | HFI | 3,22 | 1,96 | 2,90 | 1,70 |
| Összes | SMO | 3,11 | 1,33 | 3,09 | 0,99 |

![10-5. ábra: A hosszú hibrid felvétel terheletlen és 5 N·m-es szakaszának visszajátszása](<../abrak/figures/chapter10/fig_10_10_m2_mil_replay_s2_s3.png>){width=100%}

*10-5. ábra: A hosszú hibrid felvétel terheletlen futás (bal) és $5\ \text{N}\,\text{m}$-es fordulás (jobb) szakaszának visszajátszása. A felső panel a mért fordulatszámot és nyomatékkérést (bemenet), az alsó két panel a próbapadi, illetve a szimulált szöghibát mutatja. A pontozott függőleges vonalak a HFI és SMO közötti átváltások, a szürke sáv a statisztikából kizárt kezdeti szakasz.*

A visszajátszás a hibrid állapotgép működési logikájának és átváltási dinamikájának nem mond ellent: a HFI- és SMO-régiók időtartama a terheletlen és az $5\ \text{N}\,\text{m}$-es szakaszban $1\ \%$-on belül, a hat átváltás időpontja $20\ \text{ms}$-on belül, a nyomatékszintenkénti medián $i_q$ áram pedig $1\ \%$-on belül megegyezik a próbapadi méréssel. Az átváltáskori hibaváltozás szomszédos minták között mindkét oldalon legfeljebb körülbelül $1{,}3^\circ$, és ezen a két szakaszon a HFI-ág RMS-hibája is szorosan egyezik ($1{,}59^\circ$ és $2{,}53^\circ$ a próbapadon, $1{,}78^\circ$ és $2{,}73^\circ$ a szimulációban). A kis sebességű, terhelt szakaszon ($3{,}89^\circ$ a próbapadon, $1{,}66^\circ$ a szimulációban) és a nagy nyomatékú szakaszon ($3{,}53^\circ$, illetve $0{,}62^\circ$) viszont a próbapadi HFI-hiba $2{,}3$-, illetve $5{,}7$-szeres.

A teljes $20\ \text{N}\,\text{m}$-ig terjedő tartományban a szimuláció kisebb szöghibát ad: HFI-ágon $1{,}96^\circ$ szemben a $3{,}22^\circ$-os próbapadi RMS-sel, SMO-ágon $1{,}33^\circ$ szemben a $3{,}11^\circ$-os próbapadi RMS-sel (szórásuk $0{,}99^\circ$, illetve $3{,}09^\circ$).

A statikus eltolás ($\bar{\Delta\theta}$) és az eltolással korrigált dinamikus ingadozás ($\sigma_{\Delta\theta}$) szétválasztása megmutatja az eltérés szerkezetét. Az $5\ \text{N}\,\text{m}$-es szakaszon a próbapadi SMO-ág $3{,}32^\circ$-os RMS-hibájának négyzetesen $95{,}8\%$-át a $+3{,}25^\circ$-os statikus, terhelésfüggő eltolás adja (a szimulációban $-0{,}69^\circ$). Az eltolással korrigált dinamikus hiba a próbapadon mindössze $0{,}67^\circ$ (állandósult ablakban $0{,}56^\circ$), ami összemérhető a szimuláció $0{,}41^\circ$-os (állandósult ablakban $0{,}23^\circ$-os) szórásával.

A maradó különbség lehetséges forrásai a MIL- és az ECU-megvalósítás eltérése (12-6. táblázat), a TLE5014 maradék késleltetése, az $51{,}8\ \mu\text{s}$-os mintavételi eltolás, az inverter holtidő-aszimmetriái és a $240\ \text{Hz}$-es torziós lengés. A $25\ \text{N}\,\text{m}$-es próbapadi lépcső a MIL-modell $200\ \text{A}$-es kalibrált áramkorlátján kívül esik (12.7. függelék). A teljes szöghibát a próbapadi mérések (10.2–10.5. alfejezet) jellemzik.

## 10.7. Összevetés és következtetések

A MIL és a próbapad közös alapja a motor felépítése és a $100\ \mu\text{s}$-os szabályozási ütem, a referencia és a zavarok viszont eltérnek. A modellben a fizikai szög ismert, az inverter hatásai ideálisan kompenzáltak, a próbapadon a késleltetett szögszenzor a referencia, és a tényleges inverter-, mintavételi és termikus hatások együtt jelentkeznek. A különböző táblaváltozatokkal és trajektóriákkal kapott hibák ezért nem alakíthatók javulási százalékká. A visszajátszás (10.6. alfejezet) az átváltások időzítését a próbapaddal egyezően adta, a szöghiba nagyságát és terhelésfüggését viszont nem, ezért a szimulációs hibaértékek nem a próbapadi hiba előrejelzései.

A teljes fluxustérképes megközelítés a munkapontfüggő mágneses viselkedést mindkét becslőágban felhasználja (a HFI kalibrált, szimmetrizált induktivitásmátrixot és hatodik harmonikus korrekciót, az ECU-SMO átlagos táblás feszültségmodellt alkalmaz), a táblák integrálhatósága és független validációja azonban a zárt hurkú működésből nem következik.

A feladatkiírás teljesülését a 10-6. táblázat, a kiinduló és az új eljárás részleges összevetését a 10-7. táblázat, a követelmények és a mért eredmények összevetését a 10-8. táblázat adja. A feladatpontok feldolgozása és a választott műszaki kritériumok teljesülése két külön értékelési szempont.

**10-6. táblázat: A feladatpontok és a bemutatott munka kapcsolata.**

| Feladatpont | Bemutatott eredmény és bizonyíték | Állapot |
|---|---|---|
| 1. IPMSM-elmélet | Mágneses modell, differenciális induktivitásmátrix ($\mathbf L_{dq}$), kereszttelítődés és két háromfázisú tekercsrendszerű mezőorientált szabályozás (5.1–5.2. alfejezet, 5-1. ábra, 5-2. ábra, 5-1. és 5-2. táblázat) | Teljesült |
| 2. Szakirodalmi áttekintés | A szaliencia- és indukáltfeszültség-alapú becslőelvek, hibrid átváltási módszerek és 2020 utáni szakirodalmi módszercsalád-összevetés (7.1. alfejezet, 7-1. táblázat) | Teljesült |
| 3. Algoritmusválasztás | A kiinduló skalár HFI/SMO fizikai korlátainak ($40{,}0\%$ polaritáshiba, $34{,}5\%$ ellentétes nyomatékirány) elemzése és a teljes fluxustérképes hibrid HFI–SMO architektúra levezetése (7.2–7.8., 8.1. alfejezet) | Teljesült |
| 4. A két becslő megvalósítása és szimulációja | Háromintervallumos, teljes fluxustérképes HFI, Cayley-forgatású Super-Twisting SMO, 6. harmonikus korrekció, $16/16$ állóhelyzeti indulás, $32/34$ HFI-rámpa és $16/18$ perturbációs futás $<2{,}5^\circ$ RMS-sel, a $4\times$ ADC-kvantálási stresszhatár feltárásával (8.2–8.4., 9.6. alfejezet) | Teljesült |
| 5. Váltóalgoritmus | Nyolcállapotú koordinátor, ági előtöltés, $>30^\circ$ ugrásvédelem ($18/18$ MIL-zavareset), $62/62$ hibamentes $100\ \mu\text{s}$-os próbapadi váltás, $48/48$ állóhelyzeti indulás és a 12 jelenetes hidegindítás (11 forgó + 1 állóhelyzeti jelenet) (8.5., 9.6.3., 10.3., 10.5. alfejezet) | Teljesült |
| 6. A próbapad megismerése | Kéttekercselésű EPS-hajtás, aktív dinamométer, torziós sajátfrekvencia-analízis, TLE5014SP16D referencia és két időalapú XCP–CANape mérőlánc (10.1. alfejezet, 10-1. táblázat) | Teljesült |
| 7. Beágyazott implementáció és tesztelés | AUTOSAR CDD megvalósítás AURIX TC36x vezérlőn, $39\ldots 42\ \mu\text{s}$ (epizódokkal $45\ldots 48\ \mu\text{s}$) első tekercsrendszeri gyorshívás, $\approx 15{,}5\ \mu\text{s}$ (HFI) és $\approx 9{,}8\ \mu\text{s}$ (SMO) többletidő, $248\ \text{B}$ / $224\ \text{B}$ statikus veremkeret, $>1000\ \text{s}$ zárt hurkú próbapadi teszt (10.2–10.5. alfejezet, 10-3. táblázat) | Teljesült (a sorozatgyártási statikus WCET-igazolás további feladat, 10.8. alfejezet) |
| 8. Összevetés és következtetések | A MIL és a próbapad módszertani összevetése, a hosszú hibrid profil visszajátszása a statikus eltolás és a dinamikus szórás szétválasztásával, az állóhelyzeti indulás ($16/16$ MIL és $48/48$ próbapad) és a nyomaték–szöghiba szétválasztás értékelése (9.6.5–9.6.6., 10.5–10.8. alfejezet, 10-4., 10-5. és 10-8. táblázat) | Teljesült |

**10-7. táblázat: A kiinduló és a továbbfejlesztett eljárás részleges összevetése eltérő mintákon.**

| Mutató | Kiinduló eljárás (MIL, 9.5. alfejezet) | Továbbfejlesztett eljárás (MIL és próbapad, más minták) |
|---|---|---|
| Polaritástévesztés | $18/45$ nyílt hurkú HFI-pont ($40{,}0\%$, MIL, 9.5. alfejezet) | $0/16$ MIL kezdőszögön (9.6.2. alfejezet), $0/48$ próbapadi indításban (10.5. alfejezet) |
| Ellentétes előjelű nyomaték | $29/84$ terhelt zárt hurkú pont ($34{,}5\%$, MIL, 9.5. alfejezet) | A 84 pontos mátrix nem futott, a vizsgált terhelt MIL-futásokon ($0/16$ kezdőszög, $0/34$ rámpa, $0/9$ dinamikus pont, $0/16$ nem ADC-kvantálási perturbáció, 9.6.2–9.6.5. alfejezet) és a próbapadi felvételeken $0$ esetben fordult elő |
| Közvetlen próbapadi összevetés | nem készült, mert a polaritáshiba nagy fékező nyomatéklökés kockázatát jelentené a tengelykapcsolón (10.2. alfejezet) | – |

A feladatkiírás számszerű elfogadási határt nem ad, ezért a 10-8. táblázat a dolgozatban kimondott elvárásokat veti össze a mért eredménnyel.

**10-8. táblázat: Követelmények és mért eredmények.**

| Követelmény (forrás) | Mért eredmény | Minősítés |
|---|---|---|
| Szenzor nélküli szöghiba: nincs előírt határ | RMS: hibrid validációs felvételeken HFI $3{,}56\ldots 3{,}70^\circ$, SMO $3{,}73\ldots 3{,}91^\circ$, vezetési ciklusokon $3{,}81\ldots 5{,}15^\circ$, hidegindításnál $3{,}58\ldots 3{,}66^\circ$, terheletlenül SMO $0{,}95^\circ$ (10.2–10.5. alfejezet) | Nincs előírt határ |
| MIL beállt szöghiba: $\text{RMS}<2{,}5^\circ$ (9. fejezet mércéje) | $32/34$ HFI-rámpa és $16/18$ perturbációs futás, a $4\times$ durvább ADC-kvantálás követésvesztést okozott (9.6. alfejezet) | Részben |
| Nincs $30^\circ$ feletti hibájú minta (9. fejezet verdiktküszöbe) | Abszolút maximum $21{,}24^\circ$ (HFI) és $27{,}39^\circ$ (SMO) a hosszú hibrid profilon (10-2. táblázat) | Teljesült (a küszöb a MIL-re szól, a próbapadon tájékoztató) |
| Indulás polaritástévesztés és hibás nyomatékirány nélkül (százalékos előírás nincs) | MIL $16/16$, próbapad $48/48$, medián zárolás $12{,}51\ \text{ms}$ (10.5. alfejezet) | Teljesült a vizsgált rácson |
| Átváltás hibakód és $30^\circ$ feletti ugrás nélkül (8.5. és 9.6.3. alfejezet) | $62/62$ átváltás hibakód nélkül, szöglökés mediánja $0{,}17\ldots 0{,}21^\circ$ (10.3. alfejezet) | Teljesült (négy felvétel, nem független) |
| Szabályozási ciklusidő $100\ \mu\text{s}$ (10.1.1. alfejezet), futásidő-tartalékra nincs előírt határ | Gyorshívás legnagyobb futásideje $39\ldots 42\ \mu\text{s}$, epizódokkal $45\ldots 48\ \mu\text{s}$, kéttekercselésű 99,9. percentilis $57\ldots 63\ \mu\text{s}$ (becslés, a második tekercsrendszer nem naplózott, 10.4. alfejezet) | Részben (a megszakítás belépési és kilépési ideje nem mért) |
| Becslői többletidő és $1024\ \text{B}$ MPU-veremkeret (9.3.1. és 10.4. alfejezet) | Becslői többletidő $\approx 15{,}5\ \mu\text{s}$ (HFI) és $\approx 9{,}8\ \mu\text{s}$ (SMO), első tekercsrendszeri gyorshívás $39\ldots 42\ \mu\text{s}$ (epizódokkal $45\ldots 48\ \mu\text{s}$). Statikus rész-veremkeret: $248\ \text{B}$ (HFI) és $224\ \text{B}$ (SMO) | Részben (a statikus részkeret $<25\%$, a félbeszakított taszk futásidejű veremvízjele nem mért) |
| TLE5014SP16D-referencia hibakerete: nincs számszerűsített hibakeret | Kompenzált késleltetés $1{,}5\,T_s=150\ \mu\text{s}$, 15 bites SPI-felbontás ($0{,}044^\circ$ villamos), adatlapi szöghiba legfeljebb $0{,}8^\circ$ mechanikai (10.1.2. alfejezet) | A mért szöghiba a referencia saját maradó hibáját is tartalmazza |
| Szimuláció–mérés egyezés: nincs előírt határ | Átváltások időpontja $20\ \text{ms}$-on belül. Szöghiba-RMS (HFI / SMO) $1{,}96^\circ$ / $1{,}33^\circ$ szimulált, $3{,}22^\circ$ / $3{,}11^\circ$ mért (10-5. táblázat) | Részben (az időzítés és a dinamikus szórás egyezik, a statikus terhelésfüggő eltolás nem) |

## 10.8. Összegzés és továbbfejlesztési irányok

Az eredmény egy mérésekre és nemlineáris mágneses modellre épülő hibrid becslési keretrendszer, amelynek működését szimulációs és próbapadi vizsgálatok támasztják alá. A szenzor nélküli szöghiba (10.2. alfejezet, 10-8. táblázat) nagyrészt ismétlődő, terhelésfüggő eltolás. A feladatkiírás mind a nyolc pontja a vizsgált tartományra és mérési keretre vonatkozó korlátokkal teljesült (10-6. és 10-8. táblázat).

A kiinduló ECU-környezet a szerző korábbi vállalati munkája. A dolgozat önálló eredményei a 4. fejezetben felsorolt (1)–(5) hozzájárulások: a teljes fluxustérképre épülő HFI pólusmegerősítéssel (8.1., 8.3. alfejezet), az implicit fluxustáblás Super-Twisting SMO és a nyolcállapotú hibrid koordinátor (8.2., 8.4., 8.5. alfejezet), a párosított kontrollokra épülő MIL-keret (9.4–9.6. alfejezet), valamint a körszöghelyes próbapadi kiértékelés és az ellenőrző kampány (10.1–10.6. alfejezet).

**Korlátok.** Az eredmények egyetlen motorpéldányra és próbapadra vonatkoznak, a tekercshőmérséklet külön mérése nélkül. A szögreferencia és a nyomatékmérő lánc teljes bizonytalansága (10.1.2. alfejezet), valamint a terhelésfüggő statikus szögeltolás szétválasztása nyitott, a futásidő-mérés az első tekercsrendszer gyorshívását naplózza, a kéttekercselésű összeg pedig becslés (10.4. alfejezet).

**Továbbfejlesztés.** Javasolt a terhelésfüggő szögeltolás eredetének feltárása, a szögreferencia és a nyomatékmérő lánc független hitelesítése, az online ellenállás- és fluxusadaptáció, több motorpéldány és a hőmérséklet-tartomány vizsgálata, a formális WCET- és veremhatár-igazolás, valamint a szoftver a hurokban (SIL) és hardver a hurokban (HIL) tesztelés (12.4. és 12.7. függelék).

## Irodalomjegyzék

* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarron és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).

* **[[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf)** Infineon Technologies AG: *TLE5014SP16 E0002 GMR-based Angle Sensor*. Rev. 1.1, 2019. április 4.. Elérés: 2026. november 8.
* **[[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212)** Infineon Technologies AG: *TLE5014SP16D E0002 GMR-based Angle Sensor*. Rev. 1.0, 2019. május 9.. Elérés: 2026. november 8.
* **[[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf)** Kistler Group: *Torque sensor with dual-range-option Type 4503B*. 4503B_000-767e-12.22, 2022. december. Elérés: 2026. november 8.
