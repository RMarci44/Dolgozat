# 10. Kísérleti validáció és következtetések

## 10.1. A próbapad és a mérési módszer

A próbapadi vizsgálat azt ellenőrzi, hogyan működik a hibrid helyzetbecslő a motorvezérlőn, amikor a szabályozás a nagyfrekvenciás feszültséginjektálással (HFI) vagy a csúszómód-megfigyelővel (SMO) becsült szöget használja. A 10-1. ábra a mérőláncot, a 10-2. ábra a hajtásláncot mutatja. A berendezés főbb adatait a 10-1. táblázat közli, a próbapad áttekintő képe a 12-8. ábrán található.

![10-1. ábra: A kéttekercselésű kísérleti hajtás és mérőlánc](<../abrak/figures/chapter10/fig_10_1_bench_setup.png>)

*10-1. ábra: A kéttekercselésű kísérleti hajtás és a próbapadi mérőlánc.*

### 10.1.1. A kísérleti hajtás és a terhelőgép

A próbapadon a villamos szervokormány (EPS) beágyazott állandómágneses szinkronmotorja (IPMSM) nyomatékkérést kap. A közös tengelyhez kapcsolódó aktív terhelőgép (dinamométer) állítja be a fordulatszámot. A motor két független, háromfázisú tekercsrendszerét külön inverterhíd táplálja. A szabályozás és a becslés az autóipari szabványos szoftverarchitektúra (AUTOSAR) komplex eszközmeghajtó (CDD) rétegében, a gyors motorvezérlő megszakításban fut.

A motor és a terhelőgép közötti tengelykapcsolók és a nyomatékmérő perem a hajtáslánc részei. A tengelynyomaték jelében ezért a hajtáslánc lengései is megjelennek. Az első torziós sajátfrekvencia körülbelül $240\ \text{Hz}$. $600\ \text{min}^{-1}$-nél a mechanikai frekvencia $10\ \text{Hz}$, így négy póluspár mellett a hatodik villamos felharmonikus éppen ezen a sajátfrekvencián gerjeszt ($6f_e=240\ \text{Hz}$).

A $\pm550\ldots600\ \text{min}^{-1}$-es tartományban, $15\ldots20\ \text{N}\,\text{m}$ terhelésnél mindkét visszacsatolási móddal megjelent a nyomatékhullámzás. A naplózott csúcs–csúcs érték szögadóval $4{,}65\ldots8{,}23\ \text{N}\,\text{m}$, SMO-val $5{,}30\ldots8{,}92\ \text{N}\,\text{m}$ volt. A vezérlőhálózaton (CAN) naplózott nyomatékjel medián mintaköze körülbelül $169\ \text{Hz}$-es mintavételi frekvenciának felel meg (10.1.2. alfejezet). A $240\ \text{Hz}$-es lengés így átlapolódik, ezért a naplózott amplitúdók $8\ldots14\%$-os eltérése nem ad megbízható mértéket a két üzemmód közötti tényleges különbségre.

![10-2. ábra: A próbapadi hajtáslánc sematikus ábrázolása](<../abrak/figures/chapter10/fig_10_2_test_bench_schematic_single_panel.png>)

*10-2. ábra: A próbapadi hajtáslánc és az EPS-motor vezérlőegysége.*

**10-1. táblázat: A próbapad és a mérőlánc főbb jellemzői.**

| Egység | Jellemző |
|---|---|
| Vizsgált motor | IPMSM, $p=4$, 12 horony (24 tekercsoldal), két háromfázisú tekercsrendszer |
| Inverter | Két háromfázisú MOSFET-híd, közös hűtőtest, $100\ \mu\text{s}$-os impulzusszélesség-modulációs (PWM) periódus |
| Vezérlő | AURIX TC36x, $300\ \text{MHz}$, AUTOSAR CDD, gyors megszakítás $100\ \mu\text{s}$ |
| Áramméréshez használt analóg–digitális (ADC) átalakító | 12 bit, körülbelül $0{,}125\ \text{A/LSB}$, időzítőmodul-indítás a PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál |
| Szögreferencia | Infineon TLE5014SP16D, soros periféria-illesztő (SPI), 15 bites regiszterfelbontás |
| Terhelőgép | Aktív dinamométer, tengelykapcsoló és nyomatékmérő perem |
| Adatgyűjtés | CANape, univerzális mérő- és kalibrációs protokoll (XCP), $100\ \mu\text{s}$-os és $2\ \text{ms}$-os raszter, MDF4 mérésiadat-formátum |
| Munkapont-határok | Nyomatékkorlát $25\ \text{N}\,\text{m}$ (próbapadi ECU-kalibráció; a MIL-ben $24\ \text{N}\,\text{m}$, 5-1. és 9-2. táblázat). A felvételek fordulatszám-tartománya legfeljebb közel $\pm4008\ \text{min}^{-1}$ |

### 10.1.2. Mérőlánc, időalapok és szögreferencia

A becslés pontosságához össze kell hangolni a PWM-et, az árammintavételt és a szögadó kiolvasását [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[33]](https://doi.org/10.1109/TIA.2005.844411). Az általános időzítőmodul (GTM) a PWM-periódus kezdete után $51{,}8\ \mu\text{s}$-mal indítja az analóg–digitális átalakítást. Ezt az időzítést a (8.12) szerinti $w_u=0{,}568$ effektív feszültségsúly veszi figyelembe (8.2.3. alfejezet).

A szögadó jele csak késve válik elérhetővé a vezérlő számára. Ugyanakkora késés nagyobb fordulatszámon nagyobb szögeltolást okoz. A (8.13) összefüggés ezért $150\ \mu\text{s}$-nak megfelelő szögkorrekcióval számol, amelyből $50\ \mu\text{s}$ a predikciós előretolás és $100\ \mu\text{s}$ a szenzorkésés. A kompenzálatlan szöghiba fordulatszám szerinti meredeksége $0{,}25^\circ/(100\ \text{min}^{-1})$ volt. Ez négy póluspár mellett körülbelül $104\ \mu\text{s}$ késésnek felel meg. $\pm4000\ \text{min}^{-1}$-en már $10\ \mu\text{s}$ időeltérés is $0{,}96^\circ$ villamos szöghibát okoz.

A próbapadi szöghiba számításakor az időben korrigált becsült villamos szögből a szögadóval mért villamos szöget vonják ki. A kiértékelés azokra az időpontokra terjed ki, amikor a szabályozás a becsült szöget használta.

A TLE5014SP16D tokjában két azonos érzékelőlapka külön csatornán méri ugyanazt a rotorszöget, így a szögmérés redundáns. Az SPI-n kiolvasható 15 bites érték lépésköze $360^\circ/32\,768=0{,}011^\circ$ mechanikai, illetve $0{,}044^\circ$ villamos szög [[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212). A villamos nullpontot a mechanikai helyzet és a tekercsrendszerek közötti fáziseltolás kalibrációja állítja be.

A szögadó alapadatlapja gyári állapotban, álló mágnes mellett és külön linearizáló keresőtábla nélkül legfeljebb $0{,}8^\circ$ mechanikai hibát ad meg a $-40\ldots85\,{}^\circ\text{C}$ tartományban [[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf). Ez négy póluspárnál $3{,}2^\circ$ villamos szögnek felel meg. Forgáskor ehhez maradék késleltetési hiba is társulhat. A szögbecslés próbapadi hibájába ezért a referencia eltérése is beleszámít.

Az EPS-motor és a terhelőgép között Kistler 4503B mérőperem méri az átadott tengelynyomatékot. A nyúlásmérő bélyegek a mérőtengely rugalmas csavarodását érzékelik. A beépített változat méréshatára $50\ \text{N}\,\text{m}$, névleges fordulatszáma $12\,000\ \text{min}^{-1}$, valamint szög- és fordulatszámjelet is szolgáltat. A linearitási hiba hiszterézissel együtt és az ismételhetőség szórása egyaránt a méréshatár $0{,}05\%$-án belül van. A nyomatékkimenet csoportkésleltetése $10\ \text{kHz}$-en kisebb mint $220\ \mu\text{s}$ [[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf). A kiértékeléshez a terhelőgép CAN-on továbbított nyomatékjelét használták. A naplóban két egymást követő nyomatékadat között jellemzően $5{,}93\ \text{ms}$ telt el (medián). Ez korlátozza, milyen gyors nyomatékváltozás követhető a mérésből.

### 10.1.3. A mérések vezérlése és a vizsgált felvételek

A fordulatszám- és nyomatékprofilokat, valamint a visszacsatolás kapcsolásait CANape-szkriptek ismételhetően futtatják. A kiértékelés külön vizsgálja az indulást, a követést és a becslőágak közötti átmeneteket. A felvételek a fejlesztés három szakaszában készültek.

1. **Fejlesztési felvételek.** A hiba okainak feltárásához és a szimulációs visszajátszáshoz használt korábbi mérések. A szögjelet $2\ \text{ms}$-onként, a futásidőt és a hibakódot $100\ \mu\text{s}$-onként rögzítették. A függelék ezeket alapfelvételeknek nevezi.
2. **Első ellenőrző sorozat.** A köztes ECU-változat már Cayley-forgatással és előtöltéssel működött. A $100\ \mu\text{s}$-os szögnaplózás a kapcsolások gyors részét is követhetővé tette.
3. **Végleges sorozat.** Négy felvétel készült $100\ \mu\text{s}$-os szögnaplózással, összesen $586{,}8\ \text{s}$ időtartamban (10-2. táblázat). A hibakód végig nulla maradt, és nem volt szükség a becslő újrazárására.

**10-2. táblázat: A véglegesített $100\ \mu\text{s}$-os próbapadi méréssorozat felvételei és fő eredményei. A szöghiba villamos szögben értendő.**

| Felvétel | Vizsgálati kérdés | Fő eredmény |
|---|---|---|
| Hibrid validáció ($151{,}6\ \text{s}$) | Mekkora a szöghiba a két becslőágon a teljes munkapontsorozatban? | HFI $3{,}56^\circ$, SMO $2{,}96^\circ$ RMS |
| Nagy sebességű profil ($62{,}9\ \text{s}$) | Követhető-e a $\pm4000\ \text{min}^{-1}$-ig és $\pm25\ \text{N}\,\text{m}$-ig terjedő profil? | Mind a nyolc ágváltás hibakód nélkül zajlott. |
| Öt EPS-kormányzási profil ($122{,}1\ \text{s}$) | Mekkora a szöghiba dinamikus irányváltásokkal? | Aktív ablakonként $3{,}88\ldots4{,}46^\circ$, a teljes felvétel követési mintáin $4{,}02^\circ$ RMS |
| Kezdőszög-sorozat ($250{,}2\ \text{s}$) | Sikerül-e álló helyzetből helyes polaritással indulni? | $35/35$ indítás, $10{,}6\ldots16{,}9\ \text{ms}$ behúzási idő |

A 10-2a. ábra a végleges sorozat három terhelési és kormányzási profilját mutatja. A két ellenőrző sorozat részletes adatai a 12.5.2. alfejezetben és a 12-10. táblázatban találhatók.

![10-2a. ábra: A végleges próbapadi terhelési és kormányzási profilok](<../abrak/figures/chapter10/fig_10_2a_bench_profile_overview.png>)

*10-2a. ábra: A végleges próbapadi terhelési és kormányzási profilok. A (c) panel sorrendje: parkolás ($120$, $250$ és $350^\circ/\text{s}$), kitérés ($540^\circ/\text{s}$), nyolcas profil.*

## 10.2. Szöghiba és terhelésfüggés

A 10-3. ábra azt mutatja, mekkora szöghibák fordultak elő a végleges sorozatban, és hogyan változott az átlagos hiba a nyomatékképző árammal.

![10-3. ábra: A szöghiba eloszlása és áramfüggése szenzor nélküli üzemben](<../abrak/figures/chapter10/fig_10_3_final_bench_angle_error.png>)

*10-3. ábra: Diagnosztikai villamos szöghiba a négy végleges felvétel HFI- és SMO-követési szakaszain. A (b) panel a szöghiba átlagát és szórását mutatja $25\ \text{A}$-es, legalább 50 mintát tartalmazó áramsávonként.*

Egy áramsávba eltérő fordulatszámú állandósult és átmeneti szakaszok is kerülhetnek. A két szélső sávban az SMO átlaghibája $-13{,}8^\circ$, illetve $+10{,}4^\circ$. A $-225\ldots-200\ \text{A}$-es sávot a nagy sebességű profil egyik terhelt, kis fordulatszámú szakasza adja ($-424\ \text{min}^{-1}$ medián).

A terhelés hatása közel azonos fordulatszámon is megfigyelhető. A végleges hibrid felvételen, $600\ \text{min}^{-1}$ közelében az SMO átlaghibája $+0{,}06^\circ$ volt kis áramnál ($\lvert i_q\rvert<6\ \text{A}$, $0{,}50\ \text{s}$), és $+3{,}20^\circ$ terhelés alatt ($i_q=100\ldots125\ \text{A}$, $4{,}34\ \text{s}$).

**Az SMO terhelésfüggő szögeltolása.** A végleges felvételek feszültség- és fluxusmérlege szerint $25\ldots150\ \text{A}$ között a $\pm2{,}2^\circ\ldots\pm4{,}3^\circ$-os eltolás fő forrása az átlagfluxus-keresőtábla. Terhelés alatt a tárolt $\bar\lambda_q$ érték $0{,}5\ldots1{,}0\ \text{mWb}$-vel ($8\ldots21\%$-kal) kisebb a próbapadi motor keresztirányú fluxusánál. A $\delta u_d=-\omega_e\,\delta\lambda_q$ feszültséghiba és a fázisdetektor érzékenysége egyaránt arányos a villamos szögsebességgel. Ez magyarázza, hogy az egyensúlyi szöghiba előjele az $i_q$ előjelével vált, a fordulatszámtól és a forgásiránytól pedig közel független.

A szögadós kontroll $744\ldots3934\ \text{min}^{-1}$ között hasonló, $+0{,}9\ldots+1{,}0\ \text{mWb}$ fluxuskülönbséget adott. A 6. fejezet független, állandósult állapotban azonosított fluxustérképével újraszámítva az SMO egyensúlyát, az $5\ldots20\ \text{N}\,\text{m}$-es munkapontok becsült eltolása $0{,}5^\circ$ alá került.

A szélső áramsávok ($\lvert i_q\rvert=175\ldots225\ \text{A}$) adatai a $\pm25\ \text{N}\,\text{m}$-es profil kis fordulatszámú ($\lvert n\rvert=424\ldots600\ \text{min}^{-1}$), erős mezőgyengítésű ($i_d=-100\ldots-137\ \text{A}$) szakaszaiból származnak. Ott két további hatás erősíti fel a hibát.

- **Ellenálláseltérés.** A vezérlő $8{,}0\ \text{m}\Omega$-mal számol, a terhelt munkapontokra illesztett effektív ellenállás viszont $1{,}16\ \text{m}\Omega$-mal nagyobb ($\approx9{,}2\ \text{m}\Omega$, összhangban a (6.45) szerinti $+1{,}18\ \text{m}\Omega$-mal). Az állóhelyzeti szögadós kontroll $29\,{}^\circ\text{C}$-on $8{,}3\ldots8{,}6\ \text{m}\Omega$-ot adott. Az üzemi többlet a melegedés és a maradék inverter-veszteség hatását is tartalmazhatja. A $\delta R\,i_d$ feszültséghiba mindkét nyomatékirányban negatív, motoros üzemben erősíti a fluxuseltérés hatását. Az ehhez tartozó szöghiba a villamos szögsebesség abszolút értékével közel fordítottan arányos, mert kis fordulatszámon a fázisdetektor kevésbé érzékeny. $9{,}5\ \text{m}\Omega$ modell-ellenállással újraszámítva a $\pm25\ \text{N}\,\text{m}$-es munkapontok egyensúlyi hibája $-0{,}6^\circ$, illetve $-1{,}8^\circ$.
- **A fázisdetektor telítése.** Erős mezőgyengítésben az SMO érzékenysége $600\ \text{min}^{-1}$-en $3{,}1$-ről $1{,}7\ \text{V/rad}$-ra csökken. A hatodik térbeli felharmonikus és a hajtáslánc $240\ \text{Hz}$-es rezonanciája mellett a fázisdetektor a vizsgált szakaszok mintáinak $66\ldots68\%$-ában eléri a $\pm10^\circ$-os korlátot. Ez további mintegy $3\ldots4^\circ$-kal tolja el az átlagos egyensúlyi szöget.

**A HFI aszimmetriája.** A HFI átlaghibája $+25\ldots+125\ \text{A}$ között $+0{,}1\ldots+0{,}3^\circ$, $-75\ldots-25\ \text{A}$ között pedig $-5{,}9\ldots-6{,}2^\circ$. A különbséget a terheletlenül kalibrált feszültségsúly és a nagyfrekvenciás induktivitástábla eltérése magyarázza.

Terheletlenül, álló helyzetben a $w_u=0{,}568$ súly kompenzálja a $2{,}5\ \text{kHz}$-es vivőáram nullátmeneteinél jelentkező holtidőtorzítást, így a mért induktivitásmátrix szimmetrikus. Terhelés alatt az alapáram eltolja a fázisáramokat a nullátmenettől. Ilyenkor az effektív súly $w_u\approx0{,}520\ldots0{,}530$, közel az $51{,}8\ \mu\text{s}$-os mintavételi időzítéshez tartozó értékhez. A rögzített súly az egyirányban forgó vivőn $4{,}3\ldots4{,}8\ \mu\text{s}$ időeltérést és mindkét nyomatékirányban negatív, $-4{,}0\ldots-2{,}2^\circ$-os szögeltolást okoz. Pozitív $i_q$ mellett ez részben kioltja a keresőtábla szalienciatengelyének maradék eltérését, negatív $i_q$ mellett hozzáadódik. $\lvert i_q\rvert>125\ \text{A}$ esetén a vivőfrekvencián mért $L_{qq}$ differenciális induktivitás $22\ldots26\%$-kal kisebb a keresőtábla értékénél. A nagyáramú eltolás ekkor pozitív $i_q$ mellett $+5{,}2\ldots+6{,}7^\circ$, negatív $i_q$ mellett $-12{,}0\ldots-10{,}2^\circ$.

**A két ellenőrző sorozat összevetése.** A végleges szoftver közvetlenül az $\alpha\beta$ feszültségparancshoz adja a HFI-vivőt a PWM előállítása előtt (8.2.3. alfejezet). A nyeregpontból kiléptetés az indulást, a hurokerősítés átmeneti növelése a gyors irányváltást segíti (8.3.4. alfejezet). Az SMO fázisdetektorának feszültségmodellje $0{,}25$-ös súllyal használja a forgórendszerbeli áramderiváltat. Így az áramhullámosság kevésbé jut át a szögkorrekcióba (8.4.1. alfejezet).

A hibrid profilon a HFI RMS-szöghibája mindkét változattal $3{,}56^\circ$ volt. Az SMO RMS-szöghibája $3{,}73^\circ$-ról $2{,}96^\circ$-ra, szórása $3{,}03^\circ$-ról $2{,}41^\circ$-ra, csúcs–csúcs értéke $39{,}13^\circ$-ról $28{,}36^\circ$-ra csökkent, míg a teljes hibrid felvétel összesített RMS-hibája $3{,}33^\circ$ volt. Az SMO legnagyobb abszolút hibája a végleges felvételen $17{,}32^\circ$ volt. A 10-4. ábra (a) és (c) panelje az indításokat és a kormányzási profilokat, a (b) panel a fordulatszámfüggést hasonlítja össze.

![A két gyors próbapadi méréssorozat szöghibája](<../abrak/figures/chapter10/fig_10_11_final_v2_verification.png>)

*10-4. ábra: A próbapadi szöghiba összevetése. (a) HFI-RMS indításonként, a követés kezdetétől számított $0{,}25\ldots0{,}75\ \text{s}$-ban, terheletlenül. (b) Terheletlen HFI- és SMO-szöghiba a Cayley-forgatás előtti és a végleges hibrid felvételen (átlag és szórás). A függőleges pontozott vonalak az ábrázolt HFI-sávok széleit jelölik. (c) Követési RMS az aktív kormányzási szakaszokon és a teljes felvételen. Az (a) és (c) panel a két gyors méréssorozatot veti össze.*

A Cayley-forgatás (8.30) bevezetése után nagy sebességnél lényegesen kisebb lett a terheletlen SMO szögeltolása. A 10-4. ábra (b) panelje a forgatás bevezetése előtti hosszú hibrid felvételt veti össze a végleges felvétellel. A két adatsorra azonos szűrés vonatkozik. A terheletlen mintákat ($\lvert i_q\rvert<6\ \text{A}$) közös, $250\ \text{min}^{-1}$-es sávokba sorolták. Sávonként és becslőáganként legalább $0{,}10\ \text{s}$ névleges mérési idő kellett mindkét felvételből. A nulla körüli sávokban az ábra a HFI-követés adatait mutatja. A $+4000$ és $-4000\ \text{min}^{-1}$ körüli sávokban az SMO átlaghibája a korábbi $-5{,}21^\circ$ és $+5{,}12^\circ$ értékről rendre $-0{,}32^\circ$-ra és $-0{,}14^\circ$-ra csökkent. A javulás már az első gyors felvételen megjelent ($-0{,}50^\circ$ és $-0{,}09^\circ$, 12.5.1. alfejezet), a végleges felvételek RMS-hibája pedig itt körülbelül $1^\circ$ volt (12.5.2. alfejezet).

A nagy sebességű teszt teljes terhelési profilján a HFI RMS-szöghibája $5{,}72^\circ$, az SMO-é $5{,}44^\circ$ volt. A következő alfejezet az ezen a profilon végzett terheléslépcsőket is tárgyalja.

## 10.3. Hibrid üzem és átváltási tranziensek

Az öt fejlesztési felvételen a szögjelet $2\ \text{ms}$-onként rögzítették, így az átváltás hatása a közvetlenül előtte és utána mért hibából becsülhető. Csak olyan párok kerültek a kiértékelésbe, amelyek mindkét mintájában szenzor nélküli visszacsatolás és véges szöghiba volt, legfeljebb $3\ \text{ms}$ különbséggel. Így $29$ HFI → SMO és $21$ SMO → HFI átmenet adódott. A szöghiba-változás mediánja a két irányban rendre $0{,}56^\circ$ és $1{,}41^\circ$, 95. percentilise $1{,}23^\circ$ és $3{,}53^\circ$, maximuma $1{,}51^\circ$ és $3{,}58^\circ$ volt. Ezek az értékek az átmenet körüli teljes $1{,}5\ldots2{,}7\ \text{ms}$ alatti változást jellemzik (12.5.3. alfejezet, 12-11. táblázat).

A $100\ \mu\text{s}$-os naplózásból az átváltás első szabályozási ciklusa is kiértékelhető.
- Az első ellenőrző sorozat mind a $62$ átváltása hibajelzés nélkül zajlott le a négy felvételen. A $32$ HFI → SMO váltásnál az első ciklus szöglökésének mediánja felvételtől függően $0{,}17\ldots0{,}20^\circ$ volt. A $30$ SMO → HFI váltásnál a teljes, $0{,}8\ \text{ms}$-os előtöltés alatti változás mediánja $0{,}19\ldots0{,}21^\circ$.
- A végleges sorozatban a hibrid profilon irányonként $9$, a nagy sebességűn $4$, a kormányzási profilokon $15$ váltás történt, összesen $56$, mind hibakód nélkül. A HFI → SMO átadásnál a vezérlő a $2{,}5\ \text{kHz}$-es vivő két félperiódusát átlagolja a vivőhatás kioltására. Az első ciklus szöglökésének mediánja $0{,}04\ldots0{,}11^\circ$, maximuma $0{,}11\ldots0{,}24^\circ$ volt. Az SMO → HFI átadás szűrő-inicializálással és nyolc ciklusnyi előtöltéssel indult. Az első ciklusban a medián $0{,}02\ldots0{,}07^\circ$, a maximum $0{,}03\ldots0{,}12^\circ$ volt. A teljes előtöltés alatt ezek $0{,}11\ldots0{,}21^\circ$, illetve $0{,}61\ldots0{,}75^\circ$ értéket adtak.

A napló a becslőágakon belüli és az előtöltéshez tartozó állapotlépéseket is számolja. A három felvételen így rendre $28$, $14$ és $53$ állapotváltás adódott. SMO-követésből egyik esetben sem lépett közvetlenül vissza a becslő SMO-befogásba.

A 10-4a. ábra irányonként egy váltást nagyít ki a végleges hibrid felvételből. A példákban az első ciklus abszolút szögváltozása közel áll a megfelelő mediánhoz. Az SMO → HFI példánál az előtöltés végéig mért változás is közel van a mediánhoz.

![10-4a. ábra: HFI–SMO ágváltások idősora a végleges hibrid felvételen](<../abrak/figures/chapter10/fig_10_4a_handover_detail.png>)

*10-4a. ábra: Villamos szöghiba-változás az átváltás előtti utolsó mintához képest. (a) HFI → SMO. (b) SMO → HFI. A világoskék sáv a nyolcciklusos előtöltést jelöli.*

**Visszaváltás és terheléslépcsők.** A végleges $\pm4000\ \text{min}^{-1}$-es, $\pm25\ \text{N}\,\text{m}$-es teszt hibajelzés nélkül futott le. Az SMO csillapított fázisdetektorral működött, a helyreállítási áram határa $-205\ \text{A}$ és $+280\ \text{A}$ volt. Az első gyors méréssorozat ugyanezen tesztjén két rövid hibajelzést rögzítettek (12.5.2. alfejezet, 12-10. táblázat).

A fejlesztési nagy sebességű felvételen a szögadós visszacsatolásra visszaváltva a szűrt sebességjel $900\ \mu\text{s}$-ra nullára esett. Ez két helyreállítási hibajelzést okozott (12.5.3. alfejezet). A rövid és hosszú hibrid, valamint a $\pm2000\ \text{min}^{-1}$-es fejlesztési profil összesen $409{,}8\ \text{s}$ szenzor nélküli üzemében végig nulla maradt a hibakód.

**Kormányzási profilok.** Mind az öt profil hibajelzés nélkül futott le mindkét ECU-változattal. A teljes felvétel RMS-szöghibája $4{,}32^\circ$-ról $4{,}02^\circ$-ra csökkent. Ebbe az állóhelyzeti HFI-szünetek is beleszámítanak. A végleges szoftverrel az aktív szakaszok RMS-szöghibája $3{,}88\ldots4{,}46^\circ$ volt (10-4. ábra (c) panel). A HFI-ág hibája a $350^\circ/\text{s}$-os parkolás alatt $8{,}36^\circ$-ról $6{,}07^\circ$-ra, az $540^\circ/\text{s}$-os kitérő manőverben $13{,}57^\circ$-ról $10{,}95^\circ$-ra csökkent RMS-ben (12.5.2. alfejezet, 12-10. táblázat).

## 10.4. Beágyazott erőforrásigény

A $300\ \text{MHz}$-es AURIX TriCore TC36x mikrovezérlőn a gyors motorvezérlő megszakítás annak az operációsrendszer-taszknak a vermét használja, amelynek a futását megszakította. A verem $1024\ \text{B}$ méretű, és memóriavédelmi egység (MPU) védi (9-1. táblázat). A megfigyelő egyszeres pontosságú aritmetikát használ, futás közben nem foglal dinamikusan memóriát, és rövid függvényhívási láncokon fut. Az irányító–követő felépítésben csak az első tekercsrendszer vezérlőhívása futtatja a megfigyelőt.

A frissebb objektumfájlokból számítva a vizsgált HFI-hívási lánc $240\ \text{B}$ veremterületet igényel. Ebből a gyors motorvezérlő hívás $96\ \text{B}$-ot, a HFI-rutin $120\ \text{B}$-ot, a jelöltintegrálás $24\ \text{B}$-ot foglal. Az SMO-lánc $224\ \text{B}$-os igénye a gyors hívás $96\ \text{B}$-os, az SMO-rutin $96\ \text{B}$-os és a középponti modell $32\ \text{B}$-os veremkeretéből adódik. A koordinátor, a közvetlen $\alpha\beta$ injektálás és az inaktív SMO-ág előtöltése $0\ \text{B}$ saját veremkerettel fut. A korábban elemzett fordításban a két hívási lánc rendre $248\ \text{B}$-ot és $224\ \text{B}$-ot igényelt. A frissebb fordításban mindkét vizsgált lánc a rendelkezésre álló verem kevesebb mint $24\%$-át foglalja el. Az objektumfájlok és a méréseken futó program azonossága a mérési azonosítókból nem állapítható meg (12.5.2. alfejezet).

A napló az első tekercsrendszer gyors motorvezérlő hívásának idejét egy $300\ \mu\text{s}$-os referenciaablakhoz viszonyítja. Maga a szabályozás $100\ \mu\text{s}$-onként fut. A vezérlő a mért arányt lefelé kerekíti egész százalékra. Egy százalékpont így $3\ \mu\text{s}$-nak felel meg. A $13\%$-os naplóérték például azt jelenti, hogy a hívás legalább $39\ \mu\text{s}$-ig tartott, de $42\ \mu\text{s}$-nál rövidebb volt. A 10-3. táblázat közli a három vizsgálati csoport maximumát, a 10-5. ábra pedig megmutatja, mekkora részt foglalnak el a szabályozási periódusból.

**10-3. táblázat: A gyors motorvezérlő hívás naplózott futásideje. A mért maximumot a $3\ \mu\text{s}$-os naplózási felbontás miatt intervallum határolja. Az intervallum felső végpontja nyílt.**

| Felvételek | Összesített időtartam | Legnagyobb futásidő |
| --- | --- | --- |
| Öt fejlesztési felvétel | $554{,}8\ \text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Első ellenőrző sorozat | $422{,}3\ \text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Végleges sorozat | $586{,}8\ \text{s}$ | $39\ldots42\ \mu\text{s}$ |

![Az első tekercsrendszer mért futásidő-maximumai a szabályozási periódushoz viszonyítva](<../abrak/figures/chapter10/fig_10_fast_call_runtime_intervals.png>)

*10-5. ábra: Az első tekercsrendszer gyors motorvezérlő hívásának legnagyobb naplózott futásideje a $100\ \mu\text{s}$-os szabályozási periódushoz viszonyítva. A sraffozott sáv a naplózás $3\ \mu\text{s}$ széles intervallumát jelöli.*

A maximum mindhárom csoportban ugyanabba a tartományba esett. A leghosszabb megfigyelt hívás után a periódusból megközelítőleg $58\ldots61\ \mu\text{s}$ maradt a többi műveletre. A végleges sorozat átlagos futásideje $26{,}6\ldots29{,}6\ \mu\text{s}$ volt (a naplózott terhelés súlyozott átlaga $8{,}86\%$). Az egyes szoftvermódosítások futásidő-hatásának megállapításához azonos profilon és azonos becslőállapotban végzett mérések kellenek.

Az öt fejlesztési felvételen a gyors hívás átlagosan $33{,}1\ldots36{,}1\ \mu\text{s}$-ig tartott HFI-követésben és $27{,}5\ldots30{,}5\ \mu\text{s}$-ig SMO-követésben. Kikapcsolt megfigyelővel az átlag $17{,}7\ldots20{,}7\ \mu\text{s}$ volt. A különbség alapján a megfigyelő átlagos többletideje HFI-ágon körülbelül $15{,}5\ \mu\text{s}$, SMO-ágon $9{,}8\ \mu\text{s}$.

A második tekercsrendszer vezérlőhívása megfigyelő nélkül fut, és $500\ \text{min}^{-1}$ felett a második SPI-olvasást is kihagyja. Futásideje nem szerepel a naplóban, ezért a becslés a kikapcsolt megfigyelővel mért első hívás idejét használja helyette. Ezzel a két hívás együttes átlaga $44{,}2\ldots53{,}6\ \mu\text{s}$-ra becsülhető. A két futásidő-eloszlás 99,9. percentilisének összege $57\ldots63\ \mu\text{s}$. Ez tájékoztató érték. A megszakítás kezdetén és végén végzett műveletek ideje ezen felül jelentkezik.

A próbapadi mérések során nem jelentkezett futásidő-túllépés. A teljes megszakítás legrosszabb esetű futásidejének statikus igazolása (WCET) és a veremhatár ellenőrzése a sorozatgyártási minősítés része (10.8. alfejezet).

## 10.5. A becslő bekapcsolása és az állóhelyzeti indulás

**Átvétel szenzoros üzemből.** A tizenkét jelenetben a hajtás szögadós visszacsatolással áll be a kezdő munkapontra, majd a becsült szögre kapcsolva rámpával éri el a második munkapontot. Az értékelés két időablakot különít el: a B szakasz az átkapcsolást követő első $1{,}5\ \text{s}$, míg a C szakasz a szenzor nélküli üzem végéig tart, a rámpákkal és a második munkaponttal együtt (12.5.3. alfejezet).

A fejlesztési felvételen tíz jelenet futott le hibakód nélkül, és a szöghiba RMS-e HFI-ágon $3{,}66^\circ$, SMO-ágon $3{,}58^\circ$ volt. $400\ \text{min}^{-1}$ felett (3–9. és 11. jelenet) a becslő legfeljebb $2{,}0\ \text{ms}$ alatt állt követésbe, míg álló helyzetben és a $150\ \text{min}^{-1}$-es HFI-indításnál (0. és 1. jelenet) ehhez $13{,}9$, illetve $11{,}9\ \text{ms}$ kellett. Két forgó indulásnál (a 2. és a 10. jelenetben) az előtöltés hiánya miatt $9{,}2\ \text{ms}$-ig hibajelzés jelent meg, ám a szabályozás mindkétszer önállóan helyreállt (12.5.3. alfejezet, 12-13. táblázat).

A becslő előtöltésével mind a tizenkét jelenet hibajelzés nélkül lefutott: az állóhelyzeti indulás $13{,}91\ \text{ms}$ alatt érte el a követést, a tizenegy forgó induláshoz $100\ldots1500\ \text{min}^{-1}$ között $0{,}79\ldots0{,}81\ \text{ms}$ kellett, és a követés beállása előtti legnagyobb szöghiba jelenettől függően $0{,}5\ldots6{,}5^\circ$ volt (12.5.2. alfejezet).

**Állóhelyzeti kezdőszög-sorozatok.** Az első sorozatban a $48$ indítás kétszer járta be a villamos periódust $15^\circ$-os lépésekben, míg a végleges sorozat $35$ kezdőszöget vizsgált a $q$ tengely közelében alkalmazott $\pm45^\circ$-os nyeregpont-kiléptetéssel. A becslő mindkét sorozat minden indításánál helyes polaritást azonosított, a behúzási idő mediánja pedig $12{,}51\ \text{ms}$-ról $11{,}71\ \text{ms}$-ra csökkent.

A 10-6. ábrán az első sorozat leglassabb, $42{,}8\ \text{ms}$-os indulása a $q$ tengely közelében látható, míg a végleges sorozat $11$ megjelölt, tengelyközeli indítása $11{,}2\ldots16{,}9\ \text{ms}$ alatt állt követésbe (a teljes sorozat tartománya $10{,}6\ldots16{,}9\ \text{ms}$ volt). A 10-4. ábra (a) paneljén jelzett beállt ablakban a szöghiba RMS-e $2{,}04^\circ$-ról $1{,}85^\circ$-ra csökkent, a végleges felvétel teljes HFI-követési szakaszán, a $+10\ \text{N}\,\text{m}$-es lépcsővel együtt pedig $2{,}29^\circ$ adódott (12.5.2. alfejezet, 12-10. táblázat).

![A két állóhelyzeti indítássorozat behúzási ideje](<../abrak/figures/chapter10/fig_10_13_startup_pull_in.png>){width=88%}

*10-6. ábra: Behúzási idő a HFI-befogás első mintájától a HFI-követés első mintájáig. A körök azokat az új indításokat jelölik, amelyeknél a kezdeti villamos szöghiba a $+90^\circ$ vagy $-90^\circ$ körüli $\pm25^\circ$-os sávba esik.*

## 10.6. A mért profil visszajátszása a szimulációban

Az aktív terhelésű MIL-modell a hosszú hibrid fejlesztési felvétel fordulatszám- és nyomatékkérés-profilját játszotta vissza (12.5.1. alfejezet). A négy szakasz sorrendben a kis sebességű terhelt HFI-üzemet, a terheletlen sebességfutást, az $5\ \text{N}\,\text{m}$-es terheléssel végzett $\pm1500\ \text{min}^{-1}$-es fordulást és a nagy nyomatékkérésű üzemet vizsgálta. A koordinátor önállóan váltott a becslőágak között.

A próbapadi kiértékelés szenzor nélküli üzemben a diagnosztikai szöghibát használja (10.1.2. alfejezet). A MIL-ben az első tekercsrendszer egyesített szöghibajele adja az összevetés alapját. A két adatsorra azonos időablakot és körszöghelyes statisztikát alkalmaztak, az egyes szakaszok első $0{,}5\ \text{s}$-át kihagyva.

A 10-7. ábra a kalibrált, legfeljebb $20\ \text{N}\,\text{m}$ nyomatékkérésű tartományra adja meg a szöghibát. A 10-8. ábrán a terheletlen futás és az $5\ \text{N}\,\text{m}$-es fordulás idősora követhető.

![A visszajátszás próbapadi és szimulációs szöghibáinak párosított összehasonlítása](<../abrak/figures/chapter10/fig_10_replay_paired_errors.png>)

*10-7. ábra: A hosszú hibrid felvétel és MIL-visszajátszásának szakaszonkénti villamos szöghibája. Balra az RMS, jobbra a szórás látható. A vonalak az azonos szakasz és becslőág értékeit kötik össze.*

![10-8. ábra: A hosszú hibrid felvétel terheletlen és 5 N·m-es szakaszának visszajátszása](<../abrak/figures/chapter10/fig_10_10_m2_mil_replay_s2_s3.png>){width=85%}

*10-8. ábra: A próbapadi és a szimulált szöghiba terheletlen futásban (balra) és $5\ \text{N}\,\text{m}$-es fordulásban (jobbra), a mért fordulatszámmal és nyomatékkéréssel. A pontozott vonalak az átváltásokat, a szürke sáv a kiértékelésből kizárt kezdeti szakaszt jelöli.*

A terheletlen és az $5\ \text{N}\,\text{m}$-es szakaszban a HFI- és SMO-üzem időtartama legfeljebb $1\%$-kal tért el a próbapadi értéktől. Mind a hat átváltás $20\ \text{ms}$-on belül egyezett, a nyomatékszintenkénti medián $i_q$ eltérése pedig $1\%$-on belül maradt. A szöghiba az átváltást közrefogó minták között mindkét adatsorban legfeljebb körülbelül $1{,}3^\circ$-kal változott.

A HFI RMS-szöghibája ezen a két szakaszon is közel egyezett. A próbapadon $1{,}59^\circ$ és $2{,}53^\circ$, a MIL-ben $1{,}78^\circ$ és $2{,}73^\circ$ volt. A kis sebességű terhelt szakaszon a mért $3{,}89^\circ$-os hiba a szimulált $1{,}66^\circ$-os érték $2{,}3$-szerese volt. A nagy nyomatékú szakaszon $3{,}53^\circ$ és $0{,}62^\circ$ adódott, vagyis az arány $5{,}7$-szeres.

A teljes, $20\ \text{N}\,\text{m}$-ig terjedő tartományban a MIL kisebb RMS-szöghibát adott. HFI-ágon $1{,}96^\circ$ adódott a próbapadi $3{,}22^\circ$ mellett, SMO-ágon $1{,}33^\circ$ a próbapadi $3{,}11^\circ$ mellett. Az SMO-hiba szórása ugyanebben a sorrendben $0{,}99^\circ$, illetve $3{,}09^\circ$ volt.

A 10-7. ábra terheletlen SMO-értéke ($2{,}95^\circ$ RMS) a második szakasz teljes, kalibrált nyomatéktartományba eső részére vonatkozik. Ugyanezen felvétel szűkebb terheletlen tartományában, $\lvert i_q\rvert<6\ \text{A}$ és $\lvert n\rvert\le2500\ \text{min}^{-1}$ mellett $0{,}95^\circ$ RMS adódott.

A mért SMO-hiba nagy részét az átlagos eltolás ($\overline{\Delta\theta}_{\mathrm{diag}}$) adja. Az $5\ \text{N}\,\text{m}$-es szakaszon a $+3{,}25^\circ$-os statikus eltolás az RMS-hiba négyzetének $95{,}8\%$-át teszi ki ($3{,}32^\circ$ RMS). A szimulált jel átlagos eltolásának nagysága $0{,}69^\circ$. Az átlag levonása után megmaradó ingadozás szórása ($\sigma_{\Delta\theta,\mathrm{diag}}$) a próbapadon $0{,}67^\circ$, a MIL-ben $0{,}41^\circ$. Csak az állandósult ablakot vizsgálva $0{,}56^\circ$ és $0{,}23^\circ$ adódott.

A fejlesztési mérésekben az eltolás megismétlődött. Az $500\ldots2500\ \text{min}^{-1}$-es tartomány $20\ldots60\ \text{A}$-es sávjában a hosszú hibrid felvétel átlaghibája $+3{,}25^\circ$ volt $0{,}65^\circ$ szórással. Ugyanebben a sávban a rövid hibrid felvétel $+3{,}02^\circ$-ot, a $\pm2000\ \text{min}^{-1}$-es profil $+3{,}13^\circ$-ot adott. A hosszú felvételen a $60\ldots120\ \text{A}$-es sávban az átlag $+4{,}14^\circ$-ra nőtt, $0{,}67^\circ$ szórás mellett (12-12. táblázat). A fejlesztési felvételek teljes statisztikáját a 12-11. táblázat közli.

A méréssel és a MIL-lel kapott szöghibák különbségéhez több hatás járulhat hozzá. Ilyen a modell és az ECU eltérő megvalósítása (9-1. táblázat), a szögreferencia saját hibája és maradék késleltetése (10.1.2. alfejezet), az $51{,}8\ \mu\text{s}$-os mintavételi eltolás, az inverter holtidő-aszimmetriája, a $240\ \text{Hz}$-es torziós lengés és a (6.45) szerinti azonosítási fázismaradék. Együttes hatásuk nagyságrendje összhangban van a mért $+3{,}25^\circ\ldots+4{,}14^\circ$-os statikus eltolással. A visszajátszott $2\ \text{ms}$-os felvétel alapján a hozzájárulásuk külön-külön nem becsülhető meg. A végleges, $100\ \mu\text{s}$-os naplókból számolt feszültség- és árammérleg az átlagfluxus-tábla eltérését és a nagyáramú ellenálláskülönbséget jelölte meg fő okként (10.2. alfejezet).

Két helyen a MIL-ben megszakadt a követés. Az $5\ \text{N}\,\text{m}$-es szakasz nulla fordulatszámú átmeneténél $18\ \text{ms}$-os követésvesztés és $44{,}8^\circ$-os hibacsúcs jelent meg (10-8. ábra). A negyedik szakaszon a kalibrált tartományon kívüli $25\ \text{N}\,\text{m}$-es lépcső után ismételt helyreállítási kísérletek előzték meg a követés megszakadását.

## 10.7. Összevetés és következtetések

A szimuláció és a próbapad azonos motorfelépítést és $100\ \mu\text{s}$-os szabályozási ütemet használ. A MIL-ben a fizikai szög ismert, és az inverter hatásai ideálisan kompenzáltak. A próbapadi referencia a késleltetett szögadójelből származik (kompenzált késleltetés $1{,}5\,T_s=150\ \mu\text{s}$, 15 bites SPI-felbontás, adatlapi szöghiba legfeljebb $0{,}8^\circ$ mechanikai, 10.1.2. alfejezet), a mérést pedig az inverter, a mintavétel és a melegedés hatásai is befolyásolják. Közvetlen javulási arány csak azonos keresőtáblákkal és azonos profilon lenne értelmezhető. A visszajátszás a hat átváltás időpontját $20\ \text{ms}$-on belül követte, a szöghiba nagyságának, szórásának és terhelésfüggésének előrejelzéséhez azonban további modellpontosítás kell (10.6. alfejezet, 10-7. ábra).

Mindkét becslőág figyelembe veszi a munkapontfüggő mágneses viselkedést: a HFI kalibrált, szimmetrizált differenciális induktivitásmátrixot és hatodik harmonikus korrekciót, az ECU-n futó SMO pedig átlagfluxus-táblára épülő feszültségmodellt használ. A táblák integrálhatósága és pontossága önálló vizsgálatot igényel. A 10-4. táblázat a fő teljesítménymutatók számszerű eredményeit veti össze a szimulációban és a próbapadon.

**10-4. táblázat: A szimulációs és a próbapadi eredmények számszerű összevetése.**

| Vizsgálati mutató | Szimuláció (MIL) | Próbapad |
|---|---|---|
| Beállt szöghiba (RMS) | Visszajátszott profil: HFI $1{,}96^\circ$, SMO $1{,}33^\circ$ (10.6. alfejezet), paraméter-érzékenység: $16/18$ futáson $<2{,}5^\circ$, a $4\times$ durvább ADC-kvantálás követésvesztést okozott (9.6.4. alfejezet). | Hibrid profil: HFI $3{,}56^\circ$, SMO $2{,}96^\circ$ (teljes $3{,}33^\circ$), visszajátszott szegmens: HFI $3{,}22^\circ$, SMO $3{,}11^\circ$, öt kormányzási profil: $3{,}88\ldots 4{,}46^\circ$ (teljes $4{,}02^\circ$), állóhelyzeti üresjárat $1{,}85\ldots 2{,}04^\circ$ ($+10\ \text{N}\,\text{m}$-rel $2{,}29^\circ$), terheletlen SMO $\pm 4000\ \text{min}^{-1}$-ig $0{,}94\ldots 1{,}04^\circ$ (10.2–10.6. alfejezet). |
| Tranziens csúcshiba | Három felharmonikussal végzett gyors átváltási próbán az indulási tranziens csúcsa $30{,}45^\circ$ volt (9.6.3. alfejezet). | A végleges hibrid profilon az SMO legnagyobb abszolút hibája $17{,}32^\circ$, csúcs–csúcs értéke $28{,}36^\circ$ volt (10.2. alfejezet). |
| Induláskori polaritás és behúzási idő | Költségellenőrzéssel $7/7$ sikeres indulás a korábban hibás kezdőszögeken, a javítási jelölt $10/10$ teljes futásán pozitív terhelt átlagnyomaték (9.6.2. alfejezet). | Helyes polaritás $48/48$ ($12{,}51\ \text{ms}$ medián) és $35/35$ indításnál ($10{,}6\ldots 16{,}9\ \text{ms}$ teljes tartomány, $11{,}71\ \text{ms}$ medián, 10.5. alfejezet). |
| HFI–SMO átváltás | Gyors HFI → SMO próba és zavarelhárítás: három felharmonikussal $18/18$ értékelt zavaresemény stabil helyreállással (9.6.3. alfejezet). | $62/62$ és $56/56$ átváltás hibakód nélkül, az első ciklus szöglökésének mediánja a végleges kódon $0{,}04\ldots 0{,}11^\circ$ (HFI → SMO, max. $0{,}24^\circ$) és $0{,}02\ldots 0{,}07^\circ$ (SMO → HFI, max. $0{,}12^\circ$, 10.3. alfejezet). |
| Hatodik harmonikus korrekció | Az SMO szöghibájának hatodik harmonikus amplitúdója a két munkapontban $79{,}26\%$-kal, illetve $83{,}03\%$-kal csökkent (9.6.5. alfejezet). | A HFI szöghibájának hatodik harmonikus amplitúdója három névlegesen azonos munkaponton $54\ldots 71\%$-kal volt kisebb (12-14. táblázat). |
| Nyomatékképzés és szöghiba | A $0{,}90$-es fluxusskálán kis szöghiba mellett is $1{,}769\ \text{N}\,\text{m}$ átlagnyomaték-eltérés adódott (9.6.4. alfejezet). | A terhelőgép korrigált nyomatékjelének átlaga a második munkapontban a kért érték $97{,}5\ldots 99{,}3\%$-a volt (10.5. alfejezet, 12-13. táblázat). |
| Beágyazott futásidő és veremigény | — (nem valós idejű PC-s futtatás) | $100\ \mu\text{s}$-os ciklusidőben gyorshívás átlaga $26{,}6\ldots 29{,}6\ \mu\text{s}$, maximuma $39\ldots 42\ \mu\text{s}$, két hívásra becsült 99,9. percentilis összeg $57\ldots 63\ \mu\text{s}$, becslői többletidő $\approx 15{,}5\ \mu\text{s}$ (HFI) és $\approx 9{,}8\ \mu\text{s}$ (SMO). Statikus hívási részlánc: $240\ \text{B}$ (HFI) és $224\ \text{B}$ (SMO) a $1024\ \text{B}$-os MPU-keretből (10.4. alfejezet). |

**A közvetlen próbapadi összevetés korlátja.** A 7. fejezet szerinti skalár HFI és részleges feszültségmodellű SMO teljes terhelésű próbapadi vizsgálata gépvédelmi okból maradt el. A kiinduló eljárás MIL-vizsgálataiban $18/45$ nyílt hurkú HFI-ponton ($40{,}0\%$) polaritástévesztés, $29/84$ terhelt zárt hurkú ponton ($34{,}5\%$) pedig ellentétes előjelű nyomaték lépett fel, ami erős fékező nyomatéklökést adhatott volna a próbapadi tengelykapcsolóra (9.5. és 9.6.6. alfejezet, 9-8. táblázat). Ezzel szemben a továbbfejlesztett eljárás vizsgált terhelt MIL-sorozataiban (a $4\times$ durvább ADC-kvantálást kivéve) és a próbapadi felvételeken egyetlen esetben sem fordult elő polaritástévesztés vagy ellentétes nyomatékirány.

A 10-5. táblázat a feladatkiírás nyolc pontjához rendeli a dolgozat vonatkozó fejezeteit és fő bizonyítékait.

**10-5. táblázat: A feladatpontok és a bemutatott munka kapcsolata.**

| Feladatpont | Bemutatott munka és fő hivatkozások |
|---|---|
| 1. IPMSM-elmélet | Mágneses modell, differenciális induktivitásmátrix ($\mathbf L_{dq}$), kereszttelítődés és két háromfázisú tekercsrendszerű mezőorientált szabályozás (5.1–5.2. alfejezet, 5-1. és 5-2. ábra, 5-1. és 5-2. táblázat) |
| 2. Szakirodalmi áttekintés | A szaliencia- és indukáltfeszültség-alapú becslőelvek, hibrid átváltási módszerek és 2020 utáni szakirodalmi módszercsalád-összevetés (7.1. alfejezet, 7-1. táblázat) |
| 3. Algoritmusválasztás | A kiinduló HFI és SMO fizikai korlátainak elemzése és a teljes fluxustérképes hibrid architektúra levezetése (7.2–7.8. és 8.1. alfejezet, 9-8. táblázat) |
| 4. A két becslő megvalósítása és szimulációja | Teljes fluxustérképes HFI és implicit Super-Twisting SMO kidolgozása, MIL-vizsgálata és paraméter-érzékenységi elemzése (8.2–8.4. és 9.6. alfejezet, 10-4. táblázat) |
| 5. Váltóalgoritmus | Nyolcállapotú koordinátor ciklusszinkron előtöltéssel, átadáskori vivőkioltással és a $30^\circ$ feletti ugrások elleni védelemmel, MIL- és próbapadi igazolással (8.5., 9.6.3., 10.3. és 10.5. alfejezet) |
| 6. A próbapad megismerése | Kéttekercselésű EPS-hajtás, aktív dinamométer, torziós sajátfrekvencia-analízis, TLE5014SP16D-referencia és két időalapú XCP–CANape mérőlánc (10.1. alfejezet, 10-1. táblázat) |
| 7. Beágyazott implementáció és tesztelés | AUTOSAR CDD megvalósítás AURIX TC36x vezérlőn, $>1500\ \text{s}$ zárt hurkú próbapadi teszt, futásidőmérés és statikus veremszámítás (10.2–10.5. alfejezet, 10-3. és 10-4. táblázat) |
| 8. Összevetés és következtetések | A MIL és a próbapad módszertani összevetése, a hosszú hibrid profil visszajátszása a statikus eltolás és a dinamikus szórás szétválasztásával, valamint a fő mutatók számszerű összevetése (9.6.4–9.6.6., 10.6–10.8. alfejezet, 10-7. ábra, 10-4. táblázat) |

## 10.8. Összegzés és továbbfejlesztési irányok

A végleges próbapadi sorozat igazolta a méréssel azonosított mágneses modellre épülő hibrid becslő működését a vizsgált profilokon. A becslő mind a $35$ állóhelyzeti indításnál helyes polaritást adott, mind az $56$ ágváltás hibajelzés nélkül zajlott le, és a kormányzási profilok teljes követési RMS-szöghibája $4{,}02^\circ$ volt. A két szoftverváltozat összevetésében a hibrid profil HFI-hibája azonos maradt ($3{,}56^\circ$), az SMO RMS-hibája pedig az együttesen bevezetett módosítások után $3{,}73^\circ$-ról $2{,}96^\circ$-ra csökkent (10.2. alfejezet).

**Válaszok a vizsgálati kérdésekre.** A 4.2. alfejezetben feltett négy kérdésre a dolgozat eredményei az alábbi válaszokat adják:

1. *A diagonális és állandó induktivitású közelítés következményei:* a keresztirányú telítődés miatt a $k_H=1-L_{dd}/L_{qq}$ meredekség a $196$ ellenőrzött munkapontból $70$-ben előjelet vált, a mágneses főtengely pedig $134$ pontban több mint $20^\circ$-kal elfordul (7.7. alfejezet), ami a kiinduló becslő $84$ terhelt MIL-próbájából $29$ esetben ellentétes irányú átlagnyomatékhoz vezetett (9.5. alfejezet).
2. *A táblák felhasználása és érvényességi feltételei:* a HFI a szimmetrizált, $I_{\mathrm{mag}}$-invariánsan elforgatott differenciális induktivitásmátrixot és a közös középszögű hatodik felharmonikust használja háromintervallumos előrejelzéssel az $S>S_{\min}=0{,}12\ \text{rad}^{-1}$ érzékenységi kapun belül, míg az SMO az átlagfluxus- és átlaginduktivitás-táblából számított nem ohmos feszültséghez illeszt $\|\mathbf s\|>0{,}1\ \text{V/rad}$ feszültségérzékenység mellett (8.1–8.4. alfejezet).
3. *A helyzetbecslési és nyomatékképzési hatás szétválasztása:* a $0{,}90$-es fluxusskálázású kontrollban a HFI $0{,}355^\circ$-os RMS-hiba mellett is $1{,}769\ \text{N}\,\text{m}$ nyomatékeltérést mutatott a nyílt hurkú referencia-generátor eltérése miatt, a hatodik harmonikus SMO-korrekció önálló hozzájárulása pedig $79{,}26\%$–$83{,}03\%$ harmonikuscsökkenés mellett legfeljebb $0{,}52^\circ$-os teljes RMS-javulást adott (9.6.4–9.6.5. alfejezet).
4. *A MIL és a próbapad összevetése:* a $2{,}5^\circ$-os beállt RMS-cél a paraméter-érzékenységi MIL-sorozat $16/18$ futásán teljesült (kivéve a $4\times$ durvább ADC-kvantálást), míg a próbapadi $2{,}96^\circ$–$4{,}02^\circ$-os RMS-értéket a referencia-szenzor saját bizonytalansága, valamint a vizsgált motorpéldány $\bar\lambda_q$- és nagyáramú ellenálláseltérése magyarázza $35/35$ helyes indítás, $56/56$ hibamentes átváltás és $39\ldots42\ \mu\text{s}$-os csúcsfutásidő mellett (10.2–10.7. alfejezet).

**Önálló eredmények.** A kiinduló ECU-környezet a szerző korábbi vállalati munkájából származik. A dolgozat önálló eredményeit a 4.3. alfejezet (1)–(5) pontja foglalja össze:

1. Háromintervallumos, teljes fluxustérképes HFI közös középponti hatodik harmonikus korrekcióval, nyeregpont-kiléptetéssel a $q$-tengely közelében, irányváltási erősítéssel és 16 ciklusos bipoláris pólusmegerősítéssel (8.1. és 8.3. alfejezet).
2. Implicit Super-Twisting SMO csillapított forgórendszerbeli áramderiválttal és normamegőrző Cayley-integrátorral (8.4. alfejezet).
3. Nyolcállapotú koordinátor, amely a szabályozási ciklushoz igazítja az inaktív ág előtöltését, az átadáskor pedig kioltja a vivő hatását (8.2. és 8.5. alfejezet).
4. Méréssel azonosított, kétváltozós fluxustérkép felharmonikusokkal (6. fejezet).
5. Párosított kontrollokra épülő MIL-keret, körszöghelyes próbapadi kiértékelés és $100\ \mu\text{s}$-os ellenőrző méréssorozatok (9.4–9.6. és 10.1–10.6. alfejezet).

**Korlátok.** A mérések egyetlen motorpéldányon és egyetlen próbapadon készültek, közvetlen tekercshőmérséklet-mérés nélkül. A terhelésfüggő szögeltolás fő okai a feszültség- és induktivitásmérleg alapján azonosíthatók (10.2. alfejezet), a rájuk javasolt módosítások zárt hurkú ellenőrzése azonban még hátravan. A szögreferencia és a nyomatékmérő lánc önálló kalibrációja (10.1.2. alfejezet), valamint a teljes megszakítás futásidejének mérése (10.4. alfejezet) további feladat.

**Továbbfejlesztés.** A 10.2. alfejezetben feltárt eltérések hat fő fejlesztési irányt indokolnak:

1. A beágyazott $\bar\lambda_d$ és $\bar\lambda_q$ átlagfluxus-keresőtáblát a próbapadi motor állandósult állapotban azonosított fluxustérképéhez kell igazítani. Az újraszámított SMO-egyensúly alapján az $5\ldots20\ \text{N}\,\text{m}$-es munkapontok eltolása így $0{,}5^\circ$ alá csökkenhet.
2. A rögzített $8{,}0\ \text{m}\Omega$-os ellenállást a teljes áramkört lefedő $9{,}2\ldots9{,}5\ \text{m}\Omega$-os effektív tartomány alapján érdemes pontosítani. A melegedés követésére kétrétegű megoldás célszerű: alapul egy végfok-hőmérséklethez kötött, egyszerű termikus rézmodell szolgálhat, amelyet lassú online becslés csak a kis fordulatszámú HFI-sávban, tartós terhelés mellett pontosít. Mivel a HFI nem függ az ellenállástól, így elkerülhető a szög- és az ellenállás-becslő egymásra hatása.
3. Az SMO-modellben a hatodik térbeli felharmonikus szelektív kompenzálása és a $\pm10^\circ$-os fázisdetektor-korlát felülvizsgálata mérsékelheti az egyoldalú telítést a $600\ \text{min}^{-1}$ körüli, $240\ \text{Hz}$-es rezonanciatartományban.
4. A HFI pozitív és negatív $i_q$ melletti eltérését rövid távon áramfüggő feszültségsúllyal ($w_u=0{,}568$ a nullátmenet közelében, $w_u\approx0{,}520\ldots0{,}530$ terhelés alatt) vagy váltakozó forgásirányú vivővel lehet csökkenteni. Hosszabb távon a $\hat d$-tengelyű pulzáló négyszögvivő ($2{,}5$ vagy $5\ \text{kHz}$) ígéretes alternatíva, mert az időkésés nem forgatja el a válasz irányát, miközben kisebb a nyomatékhullámzás is.
5. A HFI differenciális induktivitás-keresőtábláját külön, $2{,}5\ \text{kHz}$-es méréssel érdemes újrakalibrálni, különösen a nagyáramú $L_{qq}$ telítés tartományában. Egy külön nagyfrekvenciás mérési lépéssel a $w_u$ feszültségsúly áramfüggése is közvetlenül meghatározható, elválasztva a HFI hangolását az SMO fluxustáblájától.
6. Az azonosítás pontosságát kétirányú ($\pm\omega_e$) fluxusméréssel lehet növelni, mert a két irány különbségéből az ellenállás és a szimmetrikus inverter-holtidő hibája kiesik, az összegből pedig pontosan meghatározhatók. Emellett célszerű a terhelés alatti fordulatszám-esést a tényleges ablakátlagos sebességgel korrigálni, két fordulatszámon elkülöníteni a mágneses felharmonikusokat a fázisaszimmetriától, valamint az induktivitástáblát konzervatív koenergia-illesztéssel és automatikus ellenőrző feltételekkel előállítani.

A módosításokat két lépésben célszerű próbapadon ellenőrizni: előbb a fluxustábla és az ellenállás frissítését, majd külön a HFI- és SMO-változtatásokat. A forgó motor szögadó nélküli átvételéhez a koordinátor előkészített cikluskezdeti döntési pontján próbálható ki a rövidzáras repülőindítás (*flying-start*), amely a rövidre zárt fázisokban felépülő áram sebességéből és irányából becsüli a kezdeti szöget és fordulatszámot. Az online fluxusadaptáció kidolgozása mellett a módszert több motorpéldányon és a teljes üzemi hőmérséklet-tartományban is célszerű vizsgálni.

## Irodalomjegyzék

* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).

* **[[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf)** Infineon Technologies AG: *TLE5014SP16 E0002 GMR-based Angle Sensor*. Rev. 1.1, 2019. április 4. Elérés: 2026. november 8.
* **[[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212)** Infineon Technologies AG: *TLE5014SP16D E0002 GMR-based Angle Sensor*. Rev. 1.0, 2019. május 9. Elérés: 2026. november 8.
* **[[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf)** Kistler Group: *Torque sensor with dual-range-option Type 4503B*. 4503B_000-767e-12.22, 2022. december. Elérés: 2026. november 8.
