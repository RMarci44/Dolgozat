# 7. Kísérleti validáció és következtetések

## 7.1. A próbapad és a mérési módszer

A próbapadi vizsgálat azt ellenőrzi, hogyan működik a hibrid helyzetbecslő a motorvezérlőn zárt hurkú HFI- vagy SMO-visszacsatolással. A 7-1. ábra a mérőláncot mutatja. A hajtáslánc sematikus vázlata az F.5.1. alfejezetben található (F-20. ábra). A berendezés főbb adatait a 7-1. táblázat közli.

![7-1. ábra: A kéttekercselésű kísérleti hajtás és mérőlánc](<../abrak/figures/chapter10/fig_10_1_bench_setup.png>)

*7-1. ábra: A kéttekercselésű kísérleti hajtás és a próbapadi mérőlánc.*

### 7.1.1. A kísérleti hajtás és a terhelőgép

A próbapadon az EPS belső állandómágneses szinkronmotorja (IPMSM) nyomatékreferenciát kap, a fordulatszámot a közös tengelyhez kapcsolódó aktív dinamométer állítja be. A két háromfázisú tekercsrendszert külön inverterhíd táplálja, a vezérlés az AUTOSAR komplex eszközmeghajtó (CDD) rétegében, a $100\ \mu\text{s}$-os gyors megszakításban fut.

A tengelykapcsolók és a nyomatékmérő perem első torziós sajátfrekvenciája közel $240\ \text{Hz}$: $600\ \text{min}^{-1}$-nél ($f_{\mathrm{mech}}=10\ \text{Hz}$, $p=4$) a hatodik villamos felharmonikus ($6f_e=240\ \text{Hz}$) ezt gerjeszti. A $\pm550\ldots600\ \text{min}^{-1}$-es, $15\ldots20\ \text{N}\,\text{m}$-es sávban szögadóval $4{,}65\ldots8{,}23\ \text{N}\,\text{m}$, SMO-val $5{,}30\ldots8{,}92\ \text{N}\,\text{m}$ csúcs–csúcs nyomatékhullámzás jelent meg. A CAN-csatorna $\approx 169\ \text{Hz}$-es medián mintavétele miatt azonban a $240\ \text{Hz}$-es lengés átlapolódik, így a $8\ldots14\%$-os különbség alapján a két üzemmód nyomatékhullámzása nem hasonlítható össze megbízhatóan.

**7-1. táblázat: A próbapad és a mérőlánc főbb jellemzői.**

| Egység | Jellemző |
|---|---|
| Vizsgált motor | IPMSM, $p=4$, 12 horony (24 tekercsoldal), két háromfázisú tekercsrendszer |
| Inverter | Két háromfázisú MOSFET-híd, közös hűtőtest, $100\ \mu\text{s}$-os impulzusszélesség-modulációs (PWM) periódus |
| Vezérlő | AURIX TC36x, $300\ \text{MHz}$, AUTOSAR CDD, gyors megszakítás $100\ \mu\text{s}$ |
| Áramméréshez használt analóg–digitális (ADC) átalakító | 12 bit, körülbelül $0{,}125\ \text{A/LSB}$, időzítőmodul-indítás a PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál |
| Szögreferencia | Infineon TLE5014SP16D, soros periféria-illesztő (SPI), 15 bites regiszterfelbontás |
| Terhelőgép | Aktív dinamométer, tengelykapcsoló és nyomatékmérő perem |
| Adatgyűjtés | CANape, univerzális mérő- és kalibrációs protokoll (XCP), $100\ \mu\text{s}$-os és $2\ \text{ms}$-os raszter, MDF4 mérésiadat-formátum |
| Munkapont-határok | Nyomatékkorlát $25\ \text{N}\,\text{m}$ (próbapadi ECU-kalibráció, a MIL-ben $24\ \text{N}\,\text{m}$, 2-1. és 6-2. táblázat). A felvételek fordulatszám-tartománya legfeljebb közel $\pm4008\ \text{min}^{-1}$ |

### 7.1.2. Mérőlánc, időalapok és szögreferencia

A becslés pontosságához össze kell hangolni a PWM-et, az árammintavételt és a szögadó kiolvasását [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[33]](https://doi.org/10.1109/TIA.2005.844411). A GTM a PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja az ADC-t, amit az (5.8) szerinti $w_u=0{,}568$ feszültségsúly vesz figyelembe. Az (5.9) diagnosztikai szöghiba $150\ \mu\text{s}$-os korrekciója $50\ \mu\text{s}$ predikciós előretolásból és $100\ \mu\text{s}$ szenzorkésésből adódik (a kompenzálatlan késés meredeksége $0{,}25^\circ/(100\ \text{min}^{-1})\approx 104\ \mu\text{s}$, így $\pm4000\ \text{min}^{-1}$-en $10\ \mu\text{s}$ eltérés is $0{,}96^\circ$ villamos szöghiba). A kiértékelés kizárólag a szenzor nélküli visszacsatolás mintáira terjed ki.

A TLE5014SP16D tokjában két azonos érzékelőlapka külön csatornán méri ugyanazt a rotorszöget, így a szögmérés redundáns. Az SPI-n kiolvasható 15 bites érték lépésköze $360^\circ/32\,768=0{,}011^\circ$ mechanikai, illetve $0{,}044^\circ$ villamos szög [[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212). A villamos nullpontot a mechanikai helyzet és a tekercsrendszerek közötti fáziseltolás kalibrációja állítja be.

A szögadó alapadatlapja gyári állapotban, álló mágnes mellett és külön linearizáló keresőtábla nélkül legfeljebb $0{,}8^\circ$ mechanikai hibát ad meg a $-40\ldots85\,{}^\circ\text{C}$ tartományban [[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf). Ez négy póluspárnál $3{,}2^\circ$ villamos szögnek felel meg. Forgáskor ehhez maradék késleltetési hiba is társulhat. A szögbecslés próbapadi hibájába ezért a referencia eltérése is beleszámít.

Az EPS-motor és a terhelőgép között Kistler 4503B mérőperem méri az átadott tengelynyomatékot. A nyúlásmérő bélyegek a mérőtengely rugalmas csavarodását érzékelik. A beépített változat méréshatára $50\ \text{N}\,\text{m}$, névleges fordulatszáma $12\,000\ \text{min}^{-1}$, valamint szög- és fordulatszámjelet is szolgáltat. A hiszterézist is magában foglaló linearitási hiba és az ismételt mérések szórása egyaránt a méréshatár $0{,}05\%$-án belül marad. A nyomatékkimenet csoportkésleltetése $10\ \text{kHz}$-en kisebb mint $220\ \mu\text{s}$ [[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf). A kiértékelés a terhelőgép CAN-on továbbított nyomatékjelén alapul. A naplóban két egymást követő nyomatékadat között jellemzően $5{,}93\ \text{ms}$ telt el (medián). Ez korlátozza, milyen gyors nyomatékváltozás követhető a mérésből.

### 7.1.3. A mérések vezérlése és a vizsgált felvételek

A próbák során CANape-szkriptek írják elő a fordulatszám- és nyomatékprofilokat, valamint a visszacsatolás átkapcsolásának időpontjait. Így az egyes szoftverváltozatok azonos vezérlési sorrenddel vizsgálhatók. A kiértékelés külön vizsgálja az indulást, a követést és a becslőágak közötti átmeneteket. A felvételek a fejlesztés három szakaszában készültek.

1. **Fejlesztési felvételek.** A hiba okainak feltárásához és a szimulációs visszajátszáshoz használt korábbi mérések. A szögjelet $2\ \text{ms}$-onként, a futásidőt és a hibakódot $100\ \mu\text{s}$-onként rögzítették. A függelék ezeket alapfelvételeknek nevezi.
2. **Első ellenőrző sorozat.** A köztes ECU-változat már Cayley-forgatással és előtöltéssel működött. A $100\ \mu\text{s}$-os szögnaplózás a kapcsolások gyors részét is követhetővé tette.
3. **Végleges sorozat.** Négy felvétel készült $100\ \mu\text{s}$-os szögnaplózással, összesen $586{,}8\ \text{s}$ időtartamban (7-2. táblázat). A hibakód végig nulla maradt, és nem volt szükség a becslő újrazárására.

**7-2. táblázat: A véglegesített $100\ \mu\text{s}$-os próbapadi méréssorozat felvételei és fő eredményei. A szöghiba villamos szögben értendő.**

| Felvétel | Vizsgálati kérdés | Fő eredmény |
|---|---|---|
| Hibrid validáció ($151{,}6\ \text{s}$) | Mekkora a szöghiba a két becslőágon a teljes munkapontsorozatban? | HFI $3{,}56^\circ$, SMO $2{,}96^\circ$ RMS |
| Nagy sebességű profil ($62{,}9\ \text{s}$) | Követhető-e a $\pm4000\ \text{min}^{-1}$-ig és $\pm25\ \text{N}\,\text{m}$-ig terjedő profil? | Mind a nyolc ágváltás hibakód nélkül zajlott. |
| Öt EPS-kormányzási profil ($122{,}1\ \text{s}$) | Mekkora a szöghiba dinamikus irányváltásokkal? | Aktív ablakonként $3{,}88\ldots4{,}46^\circ$, a teljes felvétel követési mintáin $4{,}02^\circ$ RMS |
| Kezdőszög-sorozat ($250{,}2\ \text{s}$) | Sikerül-e álló helyzetből helyes polaritással indulni? | $35/35$ indítás, $10{,}6\ldots16{,}9\ \text{ms}$ behúzási idő |

A végleges sorozat három terhelési és kormányzási profilját az F-21. ábra, a két ellenőrző sorozat részletes adatait pedig az F-14. táblázat tartalmazza (F.5.2. alfejezet).

## 7.2. Szöghiba és terhelésfüggés

A 7-2. ábra azt mutatja, mekkora szöghibák fordultak elő a végleges sorozatban, és hogyan változott az átlagos hiba a nyomatékképző árammal.

![7-2. ábra: A szöghiba eloszlása és áramfüggése szenzor nélküli üzemben](<../abrak/figures/chapter10/fig_10_3_final_bench_angle_error.png>)

*7-2. ábra: Diagnosztikai villamos szöghiba a négy végleges felvétel HFI- és SMO-követési szakaszain. A (b) panel a szöghiba átlagát és szórását mutatja $25\ \text{A}$-es, legalább 50 mintát tartalmazó áramsávonként.*

Egy áramsávba eltérő fordulatszámú állandósult és átmeneti szakaszok is kerülhetnek. A két szélső sávban az SMO átlaghibája $-13{,}8^\circ$, illetve $+10{,}4^\circ$. A $-225\ldots-200\ \text{A}$-es sávot a nagy sebességű profil egyik terhelt, kis fordulatszámú szakasza adja ($-424\ \text{min}^{-1}$ medián).

A terhelés hatása közel azonos fordulatszámon is megfigyelhető. A végleges hibrid felvételen, $600\ \text{min}^{-1}$ közelében az SMO átlaghibája kis áramnál ($\lvert i_q\rvert<6\ \text{A}$, $0{,}50\ \text{s}$) $+0{,}06^\circ$, terhelés alatt ($i_q=100\ldots125\ \text{A}$, $4{,}34\ \text{s}$) pedig $+3{,}20^\circ$ volt.

**Az SMO terhelésfüggő szögeltolása.** $25\ldots150\ \text{A}$ között a $\pm2{,}2^\circ\ldots\pm4{,}3^\circ$-os eltolás fő forrása az átlagfluxus-keresőtábla: a tárolt $\bar\lambda_q$ érték $0{,}5\ldots1{,}0\ \text{mWb}$-vel ($8\ldots21\%$-kal) kisebb a próbapadi motorénál (a szögadós kontroll $744\ldots3934\ \text{min}^{-1}$ között hasonló, $+0{,}9\ldots+1{,}0\ \text{mWb}$ eltérést adott). Mivel mind a $\delta u_d=-\omega_e\,\delta\lambda_q$ feszültséghiba, mind a fázisdetektor érzékenysége arányos $\omega_e$-vel, az egyensúlyi szöghiba előjele az $i_q$ előjelével vált, és közel független a fordulatszámtól. A 3. fejezet független fluxustérképével újraszámítva az $5\ldots20\ \text{N}\,\text{m}$-es eltolás $0{,}5^\circ$ alá csökken.

A szélső ($\lvert i_q\rvert=175\ldots225\ \text{A}$) sávokban ($\lvert n\rvert=424\ldots600\ \text{min}^{-1}$, $i_d=-100\ldots-137\ \text{A}$) két további hatás adódik hozzá:
- **Ellenálláseltérés.** Az effektív modell-ellenállás terhelés alatt $\approx9{,}2\ \text{m}\Omega$, szemben a vezérlőben rögzített $8{,}0\ \text{m}\Omega$-mal (a $29\,{}^\circ\text{C}$-os állóhelyzeti kontroll $8{,}3\ldots8{,}6\ \text{m}\Omega$-ot adott, összhangban a (3.9) szerinti $+1{,}18\ \text{m}\Omega$-os eltéréssel). A negatív $\delta R\,i_d$ feszültséghiba motoros üzemben felerősíti a fluxuseltérést: $9{,}5\ \text{m}\Omega$-mal újraszámítva a $\pm25\ \text{N}\,\text{m}$-es hiba $-0{,}6^\circ$-ra és $-1{,}8^\circ$-ra csökken.
- **A fázisdetektor telítése.** Erős mezőgyengítésben $600\ \text{min}^{-1}$-en az érzékenység $3{,}1$-ről $1{,}7\ \text{V/rad}$-ra esik, és a $6\theta_e$ felharmonikus, valamint a $240\ \text{Hz}$-es rezonancia miatt a minták $66\ldots68\%$-ában telítődik a $\pm10^\circ$-os korlát, további $\approx 3\ldots4^\circ$-os eltolást okozva.

**A HFI aszimmetriája.** A HFI átlaghibája $+25\ldots+125\ \text{A}$ között $+0{,}1\ldots+0{,}3^\circ$, $-75\ldots-25\ \text{A}$ között $-5{,}9\ldots-6{,}2^\circ$. Terheléskor az alapáram eltolja a fázisáramokat a nullátmenettől, így a tényleges effektív feszültségsúly $w_u\approx0{,}520\ldots0{,}530$-ra csökken ($51{,}8\ \mu\text{s}$ közelében). A rögzített $w_u=0{,}568$ súlyhoz képest ez $3{,}8\ldots4{,}8\ \mu\text{s}$ időeltérést és mindkét irányban $-4{,}0\ldots-2{,}2^\circ$-os szögeltolást okoz. Az $\lvert i_q\rvert>125\ \text{A}$ tartományban emellett a $2{,}5\ \text{kHz}$-es $L_{qq}$ $22\ldots26\%$-kal kisebb a táblázaténál, ezért a nagyáramú eltolás $+5{,}2\ldots+6{,}7^\circ$, illetve $-12{,}0\ldots-10{,}2^\circ$ értékű.

**A végleges hangolás hatása.** A végleges ECU-változat több célzott finomítást egyesít: a HFI-vivő közvetlenül a PWM-moduláció előtti $\alpha\beta$ feszültségparancshoz adódik hozzá (5.2.3. alfejezet), a $q$ tengelyi nyeregpont-kiléptetés az indulást, a dinamikus hurokerősítés a gyors irányváltásokat javítja (5.3.4. alfejezet), míg az SMO feszültségmodelljében a $0{,}25$-ös forgórendszerbeli áramderivált-csillapítás mérsékli a zajt (5.4.1. alfejezet).

E módosítások együttes hatása a hibrid profilon különösen az SMO-ágban látszik: míg a HFI RMS-hibája változatlanul $3{,}56^\circ$ maradt, az SMO RMS-szöghibája $3{,}73^\circ$-ról $2{,}96^\circ$-ra, szórása $3{,}03^\circ$-ról $2{,}41^\circ$-ra, csúcs–csúcs ingadozása pedig $39{,}1^\circ$-ról $28{,}4^\circ$-ra csökkent (legnagyobb abszolút SMO-hiba: $17{,}3^\circ$, teljes hibrid RMS: $3{,}33^\circ$). A 7-3. ábra (a) és (c) panelje az indításokat és a kormányzási profilokat, a (b) panel pedig a fordulatszámfüggést foglalja össze.

![A két gyors próbapadi méréssorozat szöghibája](<../abrak/figures/chapter10/fig_10_11_final_v2_verification.png>)

*7-3. ábra: Próbapadi szöghiba-összevetés. (a) HFI RMS-szöghiba állóhelyzeti indításonként ($0{,}25\ldots0{,}75\ \text{s}$). (b) Terheletlen HFI- és SMO-szöghiba (átlag és szórás) a Cayley-forgatás előtti és a végleges hibrid felvételen. (c) Aktív és teljes követési RMS a kormányzási profilokon (két gyors méréssorozat).*

Az (5.20) Cayley-forgatás bevezetése nagy sebességnél jelentősen csökkentette a terheletlen SMO szögeltolását (7-3. ábra (b) panel, $250\ \text{min}^{-1}$-es sávokban, $\lvert i_q\rvert<6\ \text{A}$ mellett). A $+4000$ és $-4000\ \text{min}^{-1}$ körüli tartományban az átlagos SMO-szöghiba a korábbi $-5{,}21^\circ$ és $+5{,}12^\circ$ értékről $-0{,}32^\circ$-ra, illetve $-0{,}14^\circ$-ra mérséklődött, a végleges felvételek RMS-hibája pedig közel $1^\circ$ lett (F.5.1–F.5.2. alfejezet).

A nagy sebességű teszt teljes terhelési profilján a HFI RMS-szöghibája $5{,}72^\circ$, az SMO-é $5{,}44^\circ$ volt. A következő alfejezet az ezen a profilon végzett terheléslépcsőket is tárgyalja.

## 7.3. Hibrid üzem, áramkövetés és átváltási tranziensek

A $100\ \mu\text{s}$-os szögnaplózás lehetővé teszi az ágváltások első szabályozási ciklusának közvetlen kiértékelését (7-4. ábra). A végleges sorozat három dinamikus felvételén összesen $56$ ágváltás zajlott le hibakód nélkül (a hibrid profilon irányonként $9$, a nagy sebességűn $4$, a kormányzási profilokon $15$).
- **HFI → SMO átadás:** a két félperiódus átlagolása kioltja a $2{,}5\ \text{kHz}$-es vivő hatását, így az első ciklus szöglökésének mediánja mindössze $0{,}04\ldots0{,}11^\circ$, maximuma $0{,}11\ldots0{,}24^\circ$ maradt.
- **SMO → HFI átadás:** a szűrő-inicializálással és nyolc ciklusnyi ($0{,}8\ \text{ms}$-os) előtöltéssel indított visszaváltás első ciklusában a medián szöglökés $0{,}02\ldots0{,}07^\circ$ (maximum $0{,}03\ldots0{,}12^\circ$), a teljes előtöltési ablakban pedig $0{,}11\ldots0{,}21^\circ$ (maximum $0{,}61\ldots0{,}75^\circ$) volt.

A két korábbi méréssorozathoz képest jelentős az előrelépés: az első ellenőrző sorozat $62$ hibamentes átváltásán az első ciklus szöglökésének mediánja még $0{,}17\ldots0{,}20^\circ$ (HFI → SMO) és $0{,}19\ldots0{,}21^\circ$ (SMO → HFI) volt, míg a $2\ \text{ms}$-os mintavételű fejlesztési felvételeken ($29$ HFI → SMO és $21$ SMO → HFI váltás) az átmenet körüli teljes $1{,}5\ldots2{,}7\ \text{ms}$-os szakasz mediánja $0{,}56^\circ$ és $1{,}41^\circ$ (maximuma $1{,}51^\circ$ és $3{,}58^\circ$) értéket adott. A végleges felvételeken az ágakon belüli lépésekkel együtt összesen $28$, $14$ és $53$ állapotváltás történt, és SMO-követésből egyszer sem lépett vissza a becslő SMO-befogásba.

A 7-4. ábra a végleges hibrid felvételből irányonként egy olyan jellemző átváltást mutat, amelynél a szöglökés közel esik a teljes sorozat mediánjához.

![7-4. ábra: HFI–SMO ágváltások idősora a végleges hibrid felvételen](<../abrak/figures/chapter10/fig_10_4a_handover_detail.png>)

*7-4. ábra: Villamos szöghiba-változás az átváltás előtti utolsó mintához képest. (a) HFI → SMO. (b) SMO → HFI. A világoskék sáv a nyolcciklusos előtöltést jelöli.*

**Visszaváltás és terheléslépcsők.** A végleges $\pm4000\ \text{min}^{-1}$-es, $\pm25\ \text{N}\,\text{m}$-es teszt hibajelzés nélkül futott le csillapított fázisdetektorral (helyreállítási áramhatár: $-205\ \text{A}$ és $+280\ \text{A}$), megszüntetve az első ellenőrző sorozatban észlelt két átmeneti hibajelzést (F-14. táblázat). Hasonlóképpen a fejlesztési sorozat hibrid és $\pm2000\ \text{min}^{-1}$-es felvételeinek $409{,}8\ \text{s}$-os szenzor nélküli üzemében is végig nulla maradt a hibakód (korábban csak a nagy sebességű profil szögadós visszakapcsolásakor esett ki rövid időre a szűrt sebességjel).

**Kormányzási profilok.** Mind az öt EPS-kormányzási profil hibajelzés nélkül futott le, a végleges hangolással az aktív szakaszok RMS-szöghibája $3{,}88\ldots4{,}46^\circ$, a teljes felvétel követési mintáin pedig $4{,}02^\circ$ volt (a korábbi $4{,}32^\circ$ helyett, 7-3. ábra (c) panel). A dinamikus irányváltási erősítés különösen a gyors manőverekben javította a HFI-ág követését: a $350^\circ/\text{s}$-os parkolás alatt $8{,}36^\circ$-ról $6{,}07^\circ$-ra, az $540^\circ/\text{s}$-os kitérő manőverben pedig $13{,}57^\circ$-ról $10{,}95^\circ$-ra csökkent a HFI RMS-hibája (F-14. táblázat).

**Zárt hurkú áramkövetés.** A belső áramszabályozó (2.2.3. alfejezet) szenzor nélküli próbapadi működését a 7-5. ábra szemlélteti két végleges felvételen. A kis fordulatszámú, HFI-üzemű terheléslépcsőkön az (5.6) szerint vivőkioltott mért áramok szorosan követik az MTPA-referenciát a $dq$ síkon és időben is ((a)–(b) panel). Ezen a szakaszon a dinamikus lépcsőkkel együtt a követési RMS-hiba $4{,}82\ \text{A}$ ($d$) és $3{,}95\ \text{A}$ ($q$), ami a $182{,}5\ \text{A}$-es csúcsáram kevesebb mint $2{,}7\%$-a. A nagy sebességű gyorsítás során a HFI → SMO átváltás után belép a mezőgyengítés, majd $4000\ \text{min}^{-1}$-en a terheléslépcső is túllövés nélkül lezajlik, $1{,}39\ \text{A}$-es ($d$) és $0{,}88\ \text{A}$-es ($q$) RMS-hibával ((c) panel).

![7-5. ábra: A belső áramszabályozó zárt hurkú próbapadi működése a dq síkon és két jellemző idősoron](<../abrak/figures/chapter10/fig_10_4b_bench_current_controller_dq.png>)

*7-5. ábra: Az áramszabályozó zárt hurkú próbapadi működése szenzor nélküli üzemben. (a) MTPA-pálya a $dq$ síkon. (b) Terheléslépcsők HFI-módban. (c) Gyorsítás és terheléslépcső HFI → SMO átváltással.*

## 7.4. Beágyazott erőforrásigény

A $300\ \text{MHz}$-es AURIX TriCore TC36x mikrovezérlőn a gyors motorvezérlő megszakítás annak az operációsrendszer-taszknak a vermét használja, amelynek a futását megszakította. A verem $1024\ \text{B}$ méretű, és memóriavédelmi egység (MPU) védi (6-1. táblázat). A megfigyelő egyszeres pontosságú lebegőpontos aritmetikát használ, futás közben nem foglal dinamikusan memóriát, és rövid függvényhívási láncokon fut. Az irányító–követő felépítésben csak az első tekercsrendszer vezérlőhívása futtatja a megfigyelőt.

A lefordított hívási láncok statikus veremelemzése szerint a vizsgált HFI-hívási lánc $240\ \text{B}$ veremterületet igényel: ebből a gyors motorvezérlő hívás $96\ \text{B}$-ot, a HFI-rutin $120\ \text{B}$-ot, a jelöltintegrálás $24\ \text{B}$-ot foglal. Az SMO-lánc $224\ \text{B}$-os igénye a gyors hívás $96\ \text{B}$-os, az SMO-rutin $96\ \text{B}$-os és a középponti modell $32\ \text{B}$-os veremkeretéből adódik, míg a koordinátor, a közvetlen $\alpha\beta$ injektálás és az inaktív SMO-ág előtöltése $0\ \text{B}$ saját veremkerettel fut. A korábban elemzett fordítási változatban a két hívási lánc rendre $248\ \text{B}$-ot és $224\ \text{B}$-ot igényelt, így a vizsgált fordításban mindkettő a rendelkezésre álló verem kevesebb mint $24\%$-át foglalja el. Érvényességi korlát, hogy a statikusan elemzett bináris fordítás és a próbapadi felvételeken futó program pontos buildazonosítójának összevetése a naplózott mérési metaadatokból utólag nem igazolható.

A napló az első tekercsrendszer gyors motorvezérlő hívásának idejét egy $300\ \mu\text{s}$-os referenciaablakhoz viszonyítja. Maga a szabályozás $100\ \mu\text{s}$-onként fut. A vezérlő a mért arányt lefelé kerekíti egész százalékra. Egy százalékpont így $3\ \mu\text{s}$-nak felel meg. A $13\%$-os naplóérték például azt jelenti, hogy a hívás legalább $39\ \mu\text{s}$-ig tartott, de $42\ \mu\text{s}$-nál rövidebb volt. A 7-3. táblázat közli a három vizsgálati csoport maximumát, a 7-6. ábra pedig megmutatja, mekkora részt foglalnak el a szabályozási periódusból.

**7-3. táblázat: A gyors motorvezérlő hívás naplózott futásideje. A mért maximumot a $3\ \mu\text{s}$-os naplózási felbontás miatt intervallum határolja. Az intervallum felső végpontja nyílt.**

| Felvételek | Összesített időtartam | Legnagyobb futásidő |
| --- | --- | --- |
| Öt fejlesztési felvétel | $554{,}8\ \text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Első ellenőrző sorozat | $422{,}3\ \text{s}$ | $39\ldots42\ \mu\text{s}$ |
| Végleges sorozat | $586{,}8\ \text{s}$ | $39\ldots42\ \mu\text{s}$ |

![Az első tekercsrendszer mért futásidő-maximumai a szabályozási periódushoz viszonyítva](<../abrak/figures/chapter10/fig_10_fast_call_runtime_intervals.png>)

*7-6. ábra: Az első tekercsrendszer gyors motorvezérlő hívásának legnagyobb naplózott futásideje a $100\ \mu\text{s}$-os szabályozási periódushoz viszonyítva. A sraffozott sáv a naplózás $3\ \mu\text{s}$ széles intervallumát jelöli.*

A maximum mindhárom csoportban ugyanabba a tartományba esett, így a legrosszabb megfigyelt hívás után is $\approx 58\ldots61\ \mu\text{s}$ maradt a periódusból (a végleges sorozat átlaga $26{,}6\ldots29{,}6\ \mu\text{s}$, súlyozott terhelés $8{,}86\%$). A fejlesztési felvételeken a gyors hívás HFI-követésben $33{,}1\ldots36{,}1\ \mu\text{s}$, SMO-követésben $27{,}5\ldots30{,}5\ \mu\text{s}$, kikapcsolt megfigyelővel $17{,}7\ldots20{,}7\ \mu\text{s}$ volt, így a becslő többletideje $\approx 15{,}5\ \mu\text{s}$ (HFI) és $\approx 9{,}8\ \mu\text{s}$ (SMO). A második tekercsrendszer megfigyelő nélküli hívásával (és $500\ \text{min}^{-1}$ feletti SPI-kihagyással) a két hívás együttes átlaga $44{,}2\ldots53{,}6\ \mu\text{s}$, a 99,9. percentilisek összege $57\ldots63\ \mu\text{s}$ (a megszakítás keretműveletein felül). Futásidő-túllépés nem fordult elő, a teljes WCET statikus igazolása sorozatgyártási feladat (7.8. alfejezet).

## 7.5. A becslő bekapcsolása és az állóhelyzeti indulás

**Átvétel szenzoros üzemből.** A tizenkét jelenetben a hajtás szögadós visszacsatolással áll be a kezdő munkapontra, majd a becsült szögre kapcsolva rámpával éri el a második munkapontot. Az értékelés két időablakot különít el: a B szakasz az átkapcsolást követő első $1{,}5\ \text{s}$, míg a C szakasz a szenzor nélküli üzem végéig tart, a rámpákkal és a második munkaponttal együtt.

A fejlesztési felvételen tíz jelenet futott le hibakód nélkül, és a szöghiba RMS-e HFI-ágon $3{,}66^\circ$, SMO-ágon $3{,}58^\circ$ volt. $400\ \text{min}^{-1}$ felett (3–9. és 11. jelenet) a becslő legfeljebb $2{,}0\ \text{ms}$ alatt állt követésbe, míg álló helyzetben és a $150\ \text{min}^{-1}$-es HFI-indításnál (0. és 1. jelenet) ehhez $13{,}9$, illetve $11{,}9\ \text{ms}$ kellett. Két forgó indulásnál (a 2. és a 10. jelenetben) az előtöltés hiánya miatt $9{,}2\ \text{ms}$-ig hibajelzés jelent meg, ám a szabályozás mindkétszer önállóan helyreállt. A második munkapont állandósult ablakában a terhelőgép korrigált nyomatékjelének átlaga a kért nyomaték $97{,}5\ldots 99{,}3\%$-át adta (a mérőlánc pontossági korlátai: 7.1.2. alfejezet).

A becslő előtöltésével mind a tizenkét jelenet hibajelzés nélkül lefutott: álló helyzetből indítva a becslő $13{,}91\ \text{ms}$ alatt váltott követésre, a tizenegy forgó induláshoz $100\ldots1500\ \text{min}^{-1}$ között $0{,}79\ldots0{,}81\ \text{ms}$ kellett, és a követés beállása előtti legnagyobb szöghiba jelenettől függően $0{,}5\ldots6{,}5^\circ$ volt.

**Állóhelyzeti kezdőszög-sorozatok.** Az első sorozatban a $48$ indítás kétszer járta be a villamos periódust $15^\circ$-os lépésekben, míg a végleges sorozat $35$ kezdőszöget vizsgált a $q$ tengely közelében alkalmazott $\pm45^\circ$-os nyeregpont-kiléptetéssel. A becslő mindkét sorozat minden indításánál helyes polaritást azonosított, a behúzási idő mediánja pedig $12{,}51\ \text{ms}$-ról $11{,}71\ \text{ms}$-ra csökkent.

A 7-7. ábrán az első sorozat leglassabb, $42{,}8\ \text{ms}$-os indulása a $q$ tengely közelében látható, míg a végleges sorozat $11$ megjelölt, tengelyközeli indítása $11{,}2\ldots16{,}9\ \text{ms}$ alatt állt követésbe (a teljes sorozat tartománya $10{,}6\ldots16{,}9\ \text{ms}$ volt). A 7-3. ábra (a) paneljén jelzett beállt ablakban a szöghiba RMS-e $2{,}04^\circ$-ról $1{,}85^\circ$-ra csökkent, a végleges felvétel teljes HFI-követési szakaszán, a $+10\ \text{N}\,\text{m}$-es lépcsővel együtt pedig $2{,}29^\circ$ adódott (F-14. táblázat, F.5.2. alfejezet).

![A két állóhelyzeti indítássorozat behúzási ideje](<../abrak/figures/chapter10/fig_10_13_startup_pull_in.png>){width=88%}

*7-7. ábra: Behúzási idő a HFI-befogás első mintájától a HFI-követés első mintájáig. A körök azokat az új indításokat jelölik, amelyeknél a kezdeti villamos szöghiba a $+90^\circ$ vagy $-90^\circ$ körüli $\pm25^\circ$-os sávba esik.*

## 7.6. A mért profil visszajátszása a szimulációban

Az aktív terhelésű MIL-modell a hosszú hibrid fejlesztési felvétel profilját játszotta vissza négy szakaszban (terhelt kis sebesség, terheletlen futás, $5\ \text{N}\,\text{m}$-es fordulás $\pm1500\ \text{min}^{-1}$-ig, nagy nyomaték), azonos időablakon, $0{,}5\ \text{s}$-os kezdeti kihagyással. A 7-8. ábra a kalibrált, legfeljebb $20\ \text{N}\,\text{m}$-es tartomány párosított hibáját, az F-22. ábra (F.5.2. alfejezet) pedig a terheletlen és az $5\ \text{N}\,\text{m}$-es szakasz idősorát mutatja be.

![A visszajátszás próbapadi és szimulációs szöghibáinak párosított összehasonlítása](<../abrak/figures/chapter10/fig_10_replay_paired_errors.png>)

*7-8. ábra: A hosszú hibrid felvétel és MIL-visszajátszásának szakaszonkénti villamos szöghibája. Balra az RMS, jobbra a szórás látható. A vonalak az azonos szakasz és becslőág értékeit kötik össze.*

A szimuláció megbízhatóan reprodukálta a hibrid rendszer időzítését és üzemmódváltásait. A terheletlen és az $5\ \text{N}\,\text{m}$-es szakaszon a HFI- és SMO-ágak működési időtartama, valamint a medián $i_q$ áram $1\%$-on belül egyezett a próbapaddal. Mind a hat átváltás időpontja $20\ \text{ms}$-on belül maradt, a szögváltozás csúcsa $1{,}3^\circ$ körül alakult, és a HFI RMS-hibája is közel állt a méréshez (próbapadon $1{,}59^\circ$ és $2{,}53^\circ$, MIL-ben $1{,}78^\circ$ és $2{,}73^\circ$).

Terhelés alatt azonban a szimuláció következetesen alulbecsülte a próbapadi szöghibát (7-8. ábra). A teljes $20\ \text{N}\,\text{m}$-es tartományban a MIL-ben $1{,}96^\circ$ (HFI) és $1{,}33^\circ$ (SMO) RMS adódott, míg a próbapadon $3{,}22^\circ$ és $3{,}11^\circ$. Különösen nagy nyomatékon nőtt meg az arány ($3{,}53^\circ$ a szimulált $0{,}62^\circ$-kal szemben, míg kis sebességű terhelésnél $3{,}89^\circ$ és $1{,}66^\circ$ adódott). A 7-8. ábrán látható terheletlen SMO-érték ($2{,}95^\circ$ RMS) a teljes második szakaszra vonatkozik, a szűken vett terheletlen ablakban ($\lvert i_q\rvert<6\ \text{A}$, $\lvert n\rvert\le2500\ \text{min}^{-1}$) a hiba $0{,}95^\circ$ RMS maradt.

Fontos mérnöki tanulság, hogy a mért SMO-hiba túlnyomó részét nem zaj, hanem állandó irányú szögeltolás okozza. Az $5\ \text{N}\,\text{m}$-es szakaszon a $+3{,}25^\circ$-os eltolás a teljes négyzetes hiba $95{,}8\%$-át adja ($3{,}32^\circ$ RMS, szemben a MIL $0{,}69^\circ$-os eltolásával). Az átlag levonása után a szórás már a próbapadon is kicsi: $0{,}67^\circ$ (állandósult ablakban $0{,}56^\circ$), a MIL $0{,}41^\circ$-os ($0{,}23^\circ$-os) értékéhez közel. Ez a $+3{,}0\ldots+4{,}1^\circ$-os eltolás a $20\ldots60\ \text{A}$-es sávban a többi fejlesztési felvételen is megismétlődött (F-15. táblázat, F.5.3. alfejezet).

A próbapad és a MIL közötti eltérés fő forrása a $100\ \mu\text{s}$-os naplók alapján a beágyazott $\bar\lambda_q$ fluxustábla- és a nagyáramú ellenálláseltérés (7.2. alfejezet), amihez a szögadó pontossági és késleltetési korlátai (7.1.2. alfejezet), az $51{,}8\ \mu\text{s}$-os mintavétel, a holtidő-aszimmetria és a $240\ \text{Hz}$-es lengés is hozzájárul. A szimulációban két szélső ponton szakadt meg a követés: az $5\ \text{N}\,\text{m}$-es átmenetnél $18\ \text{ms}$-ra ($44{,}8^\circ$-os csúcs, F-22. ábra), valamint a kalibrált tartományon kívüli $25\ \text{N}\,\text{m}$-es lépcső után.

## 7.7. Összevetés és következtetések

A szimuláció és a próbapad azonos motorfelépítést és $100\ \mu\text{s}$-os szabályozási ütemet használ, a mérési környezet azonban jelentősen eltér. A MIL-ben a valódi rotorszög közvetlenül ismert, és az inverter hatásai ideálisan kompenzáltak, míg a próbapadon a referencia a $150\ \mu\text{s}$-mal korrigált mágneses szögadótól származik (adatlapi hiba legfeljebb $0{,}8^\circ$ mechanikai, 7.1.2. alfejezet), és jelen van a melegedés, a mintavételi időzítés és a hajtáslánc rugalmassága is. A szimulációs visszajátszás az üzemmódváltások dinamikáját és időzítését nagy pontossággal ($20\ \text{ms}$-on belül) követte, a terhelésfüggő szögeltolás előrejelzéséhez pedig a beágyazott $\bar\lambda_q$ tábla és az ellenállás pontosítása szükséges (7.6. alfejezet, 7-8. ábra).

Mindkét becslőág közvetlenül a munkapontfüggő mágneses karakterisztikára épül: a HFI kalibrált, szimmetrizált differenciális induktivitásmátrixot és hatodik harmonikus korrekciót, az ECU-n futó SMO pedig átlagfluxus-táblára épülő feszültségmodellt használ. A 7-4. táblázat a két környezet fő teljesítménymutatóit foglalja össze.

**7-4. táblázat: A szimulációs és a próbapadi eredmények számszerű összevetése.**

| Vizsgálati mutató | Szimuláció (MIL) | Próbapad |
|---|---|---|
| Beállt szöghiba (RMS) | Visszajátszott profil: HFI $1{,}96^\circ$, SMO $1{,}33^\circ$ (7.6. alfejezet), paraméter-érzékenység: $16/18$ futáson $<2{,}5^\circ$, a $4\times$ durvább ADC-kvantálás követésvesztést okozott (6.6.4. alfejezet). | Hibrid profil: HFI $3{,}56^\circ$, SMO $2{,}96^\circ$ (teljes $3{,}33^\circ$), visszajátszott szegmens: HFI $3{,}22^\circ$, SMO $3{,}11^\circ$, öt kormányzási profil: $3{,}88\ldots 4{,}46^\circ$ (teljes $4{,}02^\circ$), állóhelyzeti üresjárat $1{,}85\ldots 2{,}04^\circ$ ($+10\ \text{N}\,\text{m}$-rel $2{,}29^\circ$), terheletlen SMO $\pm 4000\ \text{min}^{-1}$-ig $0{,}94\ldots 1{,}04^\circ$ (7.2–7.6. alfejezet). |
| Tranziens csúcshiba | Három felharmonikussal végzett gyors átváltási próbán az indulási tranziens csúcsa $30{,}45^\circ$ volt (6.6.3. alfejezet). | A végleges hibrid profilon az SMO legnagyobb abszolút hibája $17{,}3^\circ$, csúcs–csúcs értéke $28{,}4^\circ$ volt (7.2. alfejezet). |
| Induláskori polaritás és behúzási idő | Költségellenőrzéssel $7/7$ sikeres indulás a korábban hibás kezdőszögeken, a javítási jelölt $10/10$ teljes futásán pozitív terhelt átlagnyomaték (6.6.2. alfejezet). | Helyes polaritás $48/48$ ($12{,}51\ \text{ms}$ medián) és $35/35$ indításnál ($10{,}6\ldots 16{,}9\ \text{ms}$ teljes tartomány, $11{,}71\ \text{ms}$ medián, 7.5. alfejezet). |
| HFI–SMO átváltás | Gyors HFI → SMO próba és zavarelhárítás: három felharmonikussal $18/18$ értékelt zavaresemény stabil helyreállással (6.6.3. alfejezet). | $62/62$ és $56/56$ átváltás hibakód nélkül, az első ciklus szöglökésének mediánja a végleges kódon $0{,}04\ldots 0{,}11^\circ$ (HFI → SMO, max. $0{,}24^\circ$) és $0{,}02\ldots 0{,}07^\circ$ (SMO → HFI, max. $0{,}12^\circ$, 7.3. alfejezet). |
| Hatodik harmonikus korrekció | Az SMO szöghibájának hatodik harmonikus amplitúdója a két munkapontban $79{,}3\%$-kal, illetve $83{,}0\%$-kal csökkent (6.6.5. alfejezet). | A HFI szöghibájának hatodik harmonikus amplitúdója három névlegesen azonos munkaponton $54\ldots 71\%$-kal volt kisebb (F-16. táblázat). |
| Nyomatékképzés és szöghiba | A $0{,}90$-es fluxusskálán kis szöghiba mellett is $1{,}77\ \text{N}\,\text{m}$ átlagnyomaték-eltérés adódott (6.6.4. alfejezet). | A terhelőgép korrigált nyomatékjelének átlaga a második munkapontban a kért érték $97{,}5\ldots 99{,}3\%$-a volt (7.1.2. és 7.5. alfejezet). |
| Beágyazott futásidő és veremigény | — (nem valós idejű számítógépes futtatás) | $100\ \mu\text{s}$-os ciklusidőben a gyors hívás átlaga $26{,}6\ldots 29{,}6\ \mu\text{s}$, maximuma $39\ldots 42\ \mu\text{s}$, két hívásra becsült 99,9. percentilis összeg $57\ldots 63\ \mu\text{s}$, becslői többletidő $\approx 15{,}5\ \mu\text{s}$ (HFI) és $\approx 9{,}8\ \mu\text{s}$ (SMO). Statikus hívási részlánc: $240\ \text{B}$ (HFI) és $224\ \text{B}$ (SMO) az $1024\ \text{B}$-os MPU-keretből (7.4. alfejezet). |

**A közvetlen próbapadi összevetés korlátja.** A 4. fejezet szerinti skalár HFI és részleges feszültségmodellű SMO teljes terhelésű próbapadi vizsgálata gépvédelmi okból maradt el. A kiinduló eljárás MIL-vizsgálataiban $18/45$ nyílt hurkú HFI-ponton ($40{,}0\%$) polaritástévesztés, $29/84$ terhelt zárt hurkú ponton ($34{,}5\%$) pedig ellentétes előjelű nyomaték lépett fel, ami erős fékező nyomatéklökést adhatott volna a próbapadi tengelykapcsolóra (6.5. és 6.6.6. alfejezet, 6-6. táblázat). Ezzel szemben a továbbfejlesztett eljárás vizsgált terhelt MIL-sorozataiban (a $4\times$ durvább ADC-kvantálást kivéve) és a próbapadi felvételeken egyetlen esetben sem fordult elő polaritástévesztés vagy ellentétes nyomatékirány.

A 7-5. táblázat a feladatkiírás nyolc pontjához rendeli a dolgozat vonatkozó fejezeteit és fő bizonyítékait.

**7-5. táblázat: A feladatpontok és a bemutatott munka kapcsolata.**

| Feladatpont | Bemutatott munka és fő hivatkozások |
|---|---|
| 1. IPMSM-elmélet | Mágneses modell, differenciális induktivitásmátrix ($\mathbf L_{dq}$), kereszttelítődés és két háromfázisú tekercsrendszerű mezőorientált szabályozás (2.1–2.2. alfejezet, 2-1–2-6. ábra, 2-1. és 2-2. táblázat) |
| 2. Szakirodalmi áttekintés | A szaliencia- és indukáltfeszültség-alapú becslőelvek, hibrid átváltási módszerek és 2020 utáni szakirodalmi módszercsalád-összevetés (4.1. alfejezet, 4-1. táblázat) |
| 3. Algoritmusválasztás | A kiinduló HFI és SMO fizikai korlátainak elemzése és a teljes fluxustérképes hibrid architektúra levezetése (4.2–4.8. és 5.1. alfejezet, 6-6. táblázat) |
| 4. A két becslő megvalósítása és szimulációja | Teljes fluxustérképes HFI és implicit Super-Twisting SMO kidolgozása, MIL-vizsgálata és paraméter-érzékenységi elemzése (5.2–5.4. és 6.6. alfejezet, 7-4. táblázat) |
| 5. Váltóalgoritmus | Nyolcállapotú koordinátor ciklusszinkron előtöltéssel, átadáskori vivőkioltással és a $30^\circ$ feletti ugrások elleni védelemmel, MIL- és próbapadi igazolással (5.5., 6.6.3., 7.3. és 7.5. alfejezet) |
| 6. A próbapad megismerése | Kéttekercselésű EPS-hajtás, aktív dinamométer, torziós sajátfrekvencia-analízis, TLE5014SP16D-referencia és két időalapú XCP–CANape mérőlánc (7.1. alfejezet, 7-1. táblázat) |
| 7. Beágyazott implementáció és tesztelés | AUTOSAR CDD megvalósítás AURIX TC36x vezérlőn, összesen $1563{,}9\ \text{s}$ zárt hurkú próbapadi teszt (ebből $586{,}8\ \text{s}$ a végleges sorozatban), futásidőmérés és statikus veremszámítás (7.2–7.5. alfejezet, 7-3. és 7-4. táblázat) |
| 8. Összevetés és következtetések | A MIL és a próbapad módszertani összevetése, a hosszú hibrid profil visszajátszása a statikus eltolás és a dinamikus szórás szétválasztásával, valamint a fő mutatók számszerű összevetése (6.6.4–6.6.6., 7.6–7.8. alfejezet, 7-8. ábra, 7-4. táblázat) |

## 7.8. Összegzés és továbbfejlesztési irányok

A végleges próbapadi sorozat igazolta a méréssel azonosított mágneses modellre épülő hibrid becslő működését a vizsgált profilokon. A becslő mind a $35$ állóhelyzeti indításnál helyesen azonosította a polaritást. A $56$ ágváltás mindegyike hibajelzés nélkül zajlott le. A kormányzási profilok követési szakaszaira együttesen számított RMS-szöghiba $4{,}02^\circ$ volt. A két szoftverváltozat összevetésében a hibrid profil HFI-hibája azonos maradt ($3{,}56^\circ$), az SMO RMS-hibája pedig az együttesen bevezetett módosítások után $3{,}73^\circ$-ról $2{,}96^\circ$-ra csökkent (7.2. alfejezet).

**Válaszok a vizsgálati kérdésekre.** Az 1.2. alfejezetben feltett négy kérdésre a dolgozat eredményei az alábbi válaszokat adják:

1. *A diagonális és állandó induktivitású közelítés következményei:* a keresztirányú telítődés miatt a $k_H=1-L_{dd}/L_{qq}$ meredekség a $196$ ellenőrzött munkapontból $70$-ben előjelet vált, a mágneses főtengely pedig $134$ pontban több mint $20^\circ$-kal elfordul (4.7. alfejezet). A kiinduló hibrid becslő $84$ terhelt MIL-próbájából összesen $29$ esetben volt az átlagnyomaték iránya a kéréssel ellentétes (6.5. alfejezet).
2. *A táblák felhasználása és érvényességi feltételei:* a HFI a szimmetrizált, $I_{\mathrm{mag}}$-invariánsan elforgatott differenciális induktivitásmátrixot és a közös középszögű hatodik felharmonikust használja háromintervallumos előrejelzéssel az $S>S_{\min}=0{,}12\ \text{rad}^{-1}$ érzékenységi kapun belül, míg az SMO az átlagfluxus- és átlaginduktivitás-táblából számított nem ohmos feszültséghez illeszt $\|\mathbf s\|>0{,}1\ \text{V/rad}$ feszültségérzékenység mellett (5.1–5.4. alfejezet).
3. *A helyzetbecslési és nyomatékképzési hatás szétválasztása:* a $0{,}90$-es fluxusskálázású kontrollban a HFI $0{,}36^\circ$-os RMS-hiba mellett is $1{,}77\ \text{N}\,\text{m}$ nyomatékeltérést mutatott a nyílt hurkú referencia-generátor eltérése miatt, a hatodik harmonikus SMO-korrekció önálló hozzájárulása pedig $79{,}3\ldots 83{,}0\%$ harmonikuscsökkenés mellett legfeljebb $0{,}52^\circ$-os teljes RMS-javulást adott (6.6.4–6.6.5. alfejezet).
4. *A MIL és a próbapad összevetése:* a 6.4. alfejezetben rögzített $2{,}5^\circ$-os beállt RMS-cél a paraméter-érzékenységi MIL-sorozat $16/18$ futásán teljesült (a két kivétel a $4\times$ durvább ADC-kvantáláshoz tartozott). A próbapadi RMS-szöghiba $2{,}96\ldots 4{,}02^\circ$ volt. Az eltéréshez a szögreferencia bizonytalansága, valamint a vizsgált motorpéldány $\bar\lambda_q$ fluxuskomponensének és nagyáramú ellenállásának eltérése is hozzájárul. A próbapadon $35/35$ indításnál volt helyes a polaritás, és $56/56$ átváltás zajlott le hibajelzés nélkül. Az első tekercsrendszer gyors motorvezérlő hívásának legnagyobb mért futásideje a $39\ldots42\ \mu\text{s}$-os tartományba esett (7.2–7.7. alfejezet).

**Önálló eredmények.** A kiinduló ECU-környezet korábbi vállalati fejlesztési munkából származik. A dolgozat önálló eredményeit az 1.3. alfejezet (1)–(5) pontja foglalja össze:

1. Háromintervallumos, teljes fluxustérképes HFI közös középszögű hatodik harmonikus korrekcióval, nyeregpont-kiléptetéssel a $q$ tengely közelében, irányváltási erősítéssel és 16 ciklusos bipoláris pólusmegerősítéssel (5.1. és 5.3. alfejezet).
2. Implicit Super-Twisting SMO csillapított forgórendszerbeli áramderiválttal és normamegőrző Cayley-integrátorral (5.4. alfejezet).
3. Nyolcállapotú koordinátor, amely a szabályozási ciklushoz igazítja az inaktív ág előtöltését, az átadáskor pedig kioltja a vivő hatását (5.2. és 5.5. alfejezet).
4. Méréssel azonosított, kétváltozós fluxustérkép felharmonikusokkal (3. fejezet).
5. Párosított kontrollokra épülő MIL-keret, körszöghelyes próbapadi kiértékelés és $100\ \mu\text{s}$-os ellenőrző méréssorozatok (6.4–6.6. és 7.1–7.6. alfejezet).

**Korlátok.** A mérések egyetlen motorpéldányon és egyetlen próbapadon készültek, közvetlen tekercshőmérséklet-mérés nélkül. A terhelésfüggő szögeltolás fő okai a feszültség- és induktivitásmérleg alapján azonosíthatók (7.2. alfejezet), a rájuk javasolt módosítások zárt hurkú ellenőrzése azonban még hátravan. A szögreferencia és a nyomatékmérő lánc önálló kalibrációja (7.1.2. alfejezet), a teljes megszakítás futásidejének mérése, valamint a statikusan elemzett bináris buildazonosítójának közvetlen naplózása (7.4. alfejezet) további feladat.

**Továbbfejlesztés.** A 7.2. alfejezetben feltárt eltérések hat fő fejlesztési irányt indokolnak:

1. A beágyazott $\bar\lambda_d,\bar\lambda_q$ átlagfluxus-keresőtábla igazítása a próbapadi állandósult fluxustérképhez (az $5\ldots20\ \text{N}\,\text{m}$-es SMO-eltolás $0{,}5^\circ$ alá csökkenthető).
2. A rögzített $8{,}0\ \text{m}\Omega$-os modell-ellenállás frissítése a $9{,}2\ldots9{,}5\ \text{m}\Omega$-os effektív tartományra, majd kétrétegű hőkompenzáció (végfok-hőmérsékleten alapuló rézmodell és lassú online becslés kizárólag az ellenállástól független HFI-sávban).
3. A hatodik felharmonikus szelektív SMO-kompenzálása és a $\pm10^\circ$-os fázisdetektor-korlát felülvizsgálata a $600\ \text{min}^{-1}$-es, $240\ \text{Hz}$-es rezonanciatartományban.
4. A HFI $i_q$-aszimmetriájának csökkentése áramfüggő $w_u$ súllyal ($0{,}568\to 0{,}520\ldots0{,}530$), váltakozó irányú vivővel vagy $\hat d$ tengelyű pulzáló négyszögvivővel ($2{,}5\ldots5\ \text{kHz}$).
5. A HFI differenciális induktivitás-keresőtábláját külön, $2{,}5\ \text{kHz}$-es méréssel érdemes újrakalibrálni, különösen a nagyáramú $L_{qq}$ telítés tartományában. Egy külön nagyfrekvenciás mérési lépéssel a $w_u$ feszültségsúly áramfüggése is közvetlenül meghatározható, elválasztva a HFI hangolását az SMO fluxustáblájától.
6. Az azonosítás pontosságát kétirányú ($\pm\omega_e$) fluxusméréssel lehet növelni, mert a két irány különbségéből az ellenállás és a szimmetrikus inverter-holtidő hibája kiesik, az összegből pedig pontosan meghatározhatók. Emellett célszerű a terhelés alatti fordulatszám-esést a tényleges ablakátlagos sebességgel korrigálni, két fordulatszámon elkülöníteni a mágneses felharmonikusokat a fázisaszimmetriától, valamint az induktivitástáblát konzervatív koenergia-illesztéssel és automatikus ellenőrző feltételekkel előállítani.

A módosításokat két lépésben célszerű próbapadon ellenőrizni: előbb a fluxustábla és az ellenállás frissítését, majd külön a HFI- és SMO-változtatásokat. A forgó motor szögadó nélküli átvételéhez a koordinátor előkészített cikluskezdeti döntési pontján próbálható ki a rövidzáras repülőindítás (*flying-start*), amely a rövidre zárt fázisokban felépülő áram sebességéből és irányából becsüli a kezdeti szöget és fordulatszámot. Az online fluxusadaptáció kidolgozása mellett a módszert több motorpéldányon és a teljes üzemi hőmérséklet-tartományban is célszerű vizsgálni.

## Irodalomjegyzék

* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).

* **[[107]](https://www.infineon.com/assets/row/public/documents/30/49/infineon-tle5014sp16-e0002-datasheet-en.pdf)** Infineon Technologies AG: *TLE5014SP16 E0002 GMR-based Angle Sensor*. Rev. 1.1, 2019. április 4. Elérés: 2026. november 8.
* **[[108]](https://www.infineon.com/dgdl/Infineon-TLE5014SP16D%2BE0002-DataSheet-v01_00-EN.pdf?fileId=5546d46270c4f93e0170c92e1bc10212)** Infineon Technologies AG: *TLE5014SP16D E0002 GMR-based Angle Sensor*. Rev. 1.0, 2019. május 9. Elérés: 2026. november 8.
* **[[109]](https://kistler.cdn.celum.cloud/SAPCommerce_Download_original/000-767e.pdf)** Kistler Group: *Torque sensor with dual-range-option Type 4503B*. 4503B_000-767e-12.22, 2022. december. Elérés: 2026. november 8.
