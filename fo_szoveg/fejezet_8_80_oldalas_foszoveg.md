# 8. A teljes fluxustérképre épülő szenzor nélküli helyzetbecslő

A 7. fejezetben vizsgált kiinduló becslő egyszerűsített mágneses modellje miatt terhelés alatt a számított szög eltérhet a rotor tényleges helyzetétől. A továbbfejlesztés az 5. fejezet nemlineáris motorleírására és a 6. fejezetben azonosított keresőtáblákra épül [[23]](https://doi.org/10.1109/TIA.2006.882646), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[63]](https://doi.org/10.1109/TIA.2013.2258876).

Kis fordulatszámon a nagyfrekvenciás feszültséginjektálás (HFI) a vivőre adott áramválaszt veti össze a modellből számított válaszokkal. Nagyobb fordulatszámon a Super-Twisting csúszómód megfigyelő (SMO) a megfigyelt és a modellből számított feszültség eltéréséből korrigál. Mindkét ág ugyanarra a méréssel azonosított, áramfüggő mágneses leírásra épül.

A fejezet a közös motorleírástól és a mintavételi időzítéstől a két ág hibajelének képzésén át az indulás és az átváltás kezeléséig követi a jelutat.

**Saját hozzájárulás és ciklusfelépítés.** A kiinduló becslőt a 7. fejezet írja le. A jelen fejezetben bemutatott teljes fluxustérképes HFI- és SMO-modell, az indulási pólusazonosítás és $q$-tengelyi nyeregpont-kiléptetés, a nyolcállapotú hibrid koordinátor, az inaktív ági előtöltés, az átadási vivőkioltás, a feszültségrekonstrukció és a ciklusszintű időzítés a szerző saját kidolgozása (a szakirodalmi elemeket hivatkozások jelölik). A szoftveres modell a hurokban (MIL) szimulációs modell és az elektronikus vezérlőegység (ECU) célhardveres kódja közötti szerkezeti eltéréseket a 12-6. táblázat adja, a 9. fejezet eredményei az ott vizsgált MIL-változatra, a 10. fejezet eredményei pedig a célhardveres ECU-megvalósításra vonatkoznak. A $100\ \mu\text{s}$-os gyors megszakítás cikluslépéseit a 12-3. táblázat részletezi.

---

## 8.1. A teljes fluxustérképre épülő közös motorleírás és keresőtábla-konvenció

### 8.1.1. Koordináták, forgási fluxusvektor és differenciális induktivitásmátrix

Az álló $\alpha\beta$ és a forgó $dq$ rendszer között az (5.17) szerinti $\mathbf P$ mátrix teremt kapcsolatot. A motor tényleges villamos szöge és szögsebessége $\theta_e$ és $\omega_e$, becsült értékük $\hat\theta_e$ és $\hat\omega_e$. A keresőtáblát a becslő a $\varphi$ általános jelöltszögön értékeli ki. Így

$$
\mathbf x_{\alpha\beta}=\mathbf P(\varphi)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf P^T(\varphi)\mathbf x_{\alpha\beta}.
\tag{8.1}
$$

A $T_s=100\ \mu\text{s}$ lépésközű megvalósítás az 5.1.2. alfejezet $W$ és $W_\pi$ szögvisszahajtását alkalmazza. A $\operatorname{sat}_b(x)=\min(b,\max(-b,x))$ a szimmetrikus telítési korlátozás.

Az (5.26) állórészi feszültségegyenletben a $\boldsymbol\lambda_{\alpha\beta}=\mathbf P(\theta_e)\boldsymbol\lambda_{dq}$ fluxusderiváltjának forgási tagja az (5.36) szerint $\omega_e\mathbf J\boldsymbol\lambda_{dq}$. A becslő ezt az előjelkonvenciót a $\boldsymbol\lambda^\perp=\mathbf J\boldsymbol\lambda_{dq}$ vektorral használja. A 6. fejezetben azonosított keresőtáblák az $\mathbf i_{dq}=[i_d,i_q]^T$ áramvektor függvényében, $18\times27$ rácsponton ($i_d\in[-260;+80]\ \text{A}$, $i_q\in[-260;+260]\ \text{A}$, $20\ \text{A}$ lépésközzel) adják a fluxuskomponenseket és az (5.35) szerinti differenciális mátrix alapjául szolgáló táblázati értékeket:

$$
\boldsymbol\lambda^\perp(\mathbf i_{dq},\varphi)=
\begin{bmatrix}
\lambda^\perp_d\\
\lambda^\perp_q
\end{bmatrix}
=
\begin{bmatrix}
-\lambda_q(\mathbf i_{dq},\varphi)\\
\lambda_d(\mathbf i_{dq},\varphi)
\end{bmatrix},
\qquad
\mathbf L_{dq}(\mathbf i_{dq},\varphi)=
\begin{bmatrix}
L_{dd} & L_{dq}\\
L_{qd} & L_{qq}
\end{bmatrix}
=\frac{\partial(\lambda_d,\lambda_q)}{\partial(i_d,i_q)}.
\tag{8.2}
$$

Az (5.36) szerint a $\omega_e\boldsymbol\lambda^\perp$ forgási tag mellett a teljes fizikai modellben szerepel a rögzített áramnál vett $\omega_e\partial\boldsymbol\lambda_{dq}/\partial\theta_e$ tag is. Az ECU az áramderiválthoz a mért átlagos táblából kiinduló, szimmetrizált és elforgatott $\mathbf L_{dq,\mathrm{obs}}$ megfigyelői mátrixot használja. HFI-ben ehhez a középpontban kiértékelt hatodik rendű korrekció is hozzáadódik. A kalibrált mátrix elemei az alábbi fejezetben a megfelelő $L_{dd}$, $L_{dq}$, $L_{qd}$ és $L_{qq}$ komponensek. A jelöltáramok fizikai korlátja $|i_d|,|i_q|\le350\ \text{A}$, ezen belül az indexelő a rács szélére korlátozza a lekérdezést. Az inverz képzésének feltétele:

$$
D=\det\mathbf L_{dq,\mathrm{obs}}=L_{dd}L_{qq}-L_{dq}L_{qd},
\qquad
D > D_{\min}=10^{-10}\ \text{H}^2.
\tag{8.3}
$$

Amennyiben egy jelölt munkapontban a (8.3) feltétel sérül, vagy az elforgatott áramvektor nem véges, illetve kilép a $\pm 350\ \text{A}$-es fizikai értelmezési tartományból, a megfigyelő az adott jelöltet érvénytelennek minősíti és nullázza a korrekciót. A $\pm 350\ \text{A}$-es fizikai kapu és a keresőtábla peremére történő telítés biztosítja, hogy a megfigyelő átmeneti szöghiba vagy nagy áramú ($280\ \text{A}$-es) helyreállítás közben se vakuljon meg akkor, amikor az elforgatott $i_d$ komponens átmenetileg meghaladja a $+80\ \text{A}$-es táblázati határt.

### 8.1.2. Kereszttag-szimmetrizálás és nagyfrekvenciás hasonlósági forgatás

A 6.6. alfejezet mérési eredményei szerint a forgó mérési eljárással azonosított nyers átlagos differenciális induktivitástáblákban az $\bar L_{dq}$ és $\bar L_{qd}$ kereszttagok között szisztematikus különbség jelentkezett. Ez a (6.45) feltételes diagnosztikai értelmezésében összeegyeztethető az ohmos és inverteres feszültségmodell maradó eltérésével. Konzervatív mágneses koenergia-függvény ($W_{\mathrm{co}}(i_d,i_q)$) esetén azonban a Schwarz-tétel értelmében a kereszttagoknak meg kell egyezniük ($L_{dq}=\partial^2 W_{\mathrm{co}}/\partial i_d\partial i_q=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538), [[57]](https://doi.org/10.1109/CDC.2014.7040330). A nyers $d$-irányú fluxustábla lokális görbületéhez, illetve a $2{,}5\ \text{kHz}$-es HFI-vivőfrekvencián feltételezett vaslemezbeli örvényáramú árnyékoláshoz kapcsolt fizikai értelmezés független frekvenciafüggő mérésre váró hipotézis.

A táblázati előfeldolgozás a nyers átlagos differenciális induktivitásokra ($L_{dd,0}$, $L_{dq,0}$, $L_{qd,0}$, $L_{qq,0}$) ezért sima mezőgyengítési súlyfüggvényt ($w_{Id}$) alkalmaz, amely az üzemi tartományban ($i_d > -150\ \text{A}$) egységnyihez közeli, a szélső peremtartományon pedig zérushoz tart:

$$
w_{Id}(i_d)=\frac{1}{2}\left[1+\tanh\!\left(\frac{i_d+180\ \text{A}}{10\ \text{A}}\right)\right],
\qquad
L_{dq,\mathrm{sym}}=L_{qd,\mathrm{sym}}
=L_{dq,0}+w_{Id}\frac{L_{qd,0}-L_{dq,0}}{2}.
\tag{8.4}
$$

A szimmetrizált induktivitásmátrix főtengelye a kvázistatikus forgó fluxusmérés és a $2{,}5\ \text{kHz}$-es nagyfrekvenciás injektálás között kis terhelésen a $20\ \text{A}$-es táblázati rács véges differenciás deriválása, nagy áramoknál pedig a nagyfrekvenciás örvényáramú árnyékolás és a lokális telítés miatt kismértékben elfordul. Ezt a főtengely-eltérést két empirikus kompenzációs szögtag összege írja le: az $i_q=0\ \text{A}$ környezetére lokalizált $\alpha_{\mathrm{bump}}(i_d,i_q)$, valamint a nagyáramú tartományban ($\|\mathbf i_{dq}\|\gtrsim 125\ \text{A}$) érvényesülő $\alpha_{\mathrm{eddy}}(i_d,i_q)$ szögforgatás (a két szögtag, a $g_6$, a $\phi_6$ és a (8.23)–(8.24) küszöbei próbapadi mérések alapján empirikusan illesztettek):

$$
\begin{aligned}
\alpha_{\mathrm{bump}}(i_d,i_q)
&=-9{,}5^\circ\,\frac{i_q}{25\ \text{A}}
\exp\!\left[-\left(\frac{i_q}{32\ \text{A}}\right)^2-\left(\frac{i_d}{38\ \text{A}}\right)^2\right],\\
\alpha_{\mathrm{eddy}}(i_d,i_q)
&=+6{,}5^\circ\,\tanh\!\left(\frac{i_q}{40\ \text{A}}\right)
\frac{1}{2}\left[1+\tanh\!\left(\frac{\sqrt{i_d^2+i_q^2}-125\ \text{A}}{30\ \text{A}}\right)\right],\\
\alpha(i_d,i_q)
&=\bigl[\alpha_{\mathrm{bump}}(i_d,i_q)+\alpha_{\mathrm{eddy}}(i_d,i_q)\bigr]w_{Id}(i_d).
\end{aligned}
\tag{8.5}
$$

Az átlagos differenciális induktivitásmátrix kalibrált alakját az $\alpha(i_d,i_q)$ szöggel végrehajtott ortogonális hasonlósági transzformáció állítja elő:

$$
\bar{\mathbf L}_{dq,\mathrm{obs}}(\mathbf i_{dq})
=\mathbf P\bigl(\alpha(i_d,i_q)\bigr)^T
\begin{bmatrix}
L_{dd,0} & L_{dq,\mathrm{sym}}\\
L_{qd,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}
\mathbf P\bigl(\alpha(i_d,i_q)\bigr).
\tag{8.6}
$$

Mivel $\mathbf P(\alpha)$ ortogonális mátrix, a (8.6) hasonlósági transzformáció azonos adatsoron pontosan megőrzi az induktivitásmátrix nyomát ($L_{dd}+L_{qq}$), determinánsát ($D$) és sajátértékeit (a főirányú differenciális induktivitások nagyságát), a táblázati mátrix főtengelyének szögét az adott koordináta-rendszerben $-\alpha(i_d,i_q)$-val módosítja a (8.6) szerinti szorzási sorrendben. A 8-2. ábra (a) és (b) panelje az $i_d=0\ \text{A}$ metszeten szemlélteti a kalibrált keresőtáblát és a visszaforgatással rekonstruált illusztrációt: $i_d=0,\ i_q=0\ \text{A}$ munkapontban $L_{dd}=46{,}66\ \mu\text{H}$ és $L_{qq}=84{,}13\ \mu\text{H}$ ($L_{dd}<L_{qq}$), míg $i_q=140\ \text{A}$ terhelésnél a $q$-irányú főfluxus-telítődés miatt $L_{dd}=52{,}73\ \mu\text{H}$, $L_{qq}=41{,}32\ \mu\text{H}$ ($L_{dd}>L_{qq}$) és $L_{dq}=L_{qd}=-20{,}17\ \mu\text{H}$ (nyom $94{,}05\ \mu\text{H}$, determináns kb. $1772\ \mu\text{H}^2$). A referencia-bejárással való összevetést és a $(0,\pm160\ \text{A})$ szomszédsági interpoláció hatását a 7.7. alfejezet részletezi.

![8-1. ábra: A teljes fluxustérképre épülő szenzor nélküli szabályozási architektúra és jelút](<../abrak/figures/chapter8/fig_8_1_full_lut_architecture.png>)

*8-1. ábra: A kéttekercselésű, az első tekercsrendszerből számolt és a második által követett teljes fluxustérképes becslés adatfolyama. A nyilak a ciklusok között továbbadott tárolt jeleket is tartalmazzák, nem egyetlen megszakítás hívási sorrendjét ábrázolják (azt a 12-3. táblázat adja).*

### 8.1.3. Közös középszögű hatodik térbeli felharmonikus kompenzáció

A 6.4. alfejezetben a $h\in\{2,4,6\}$ térbeli felharmonikus rendek együtthatói is azonosításra kerültek. Szimmetrikus, csillagba kötött háromfázisú állandómágneses szinkronmotorban az állórész ötödik és hetedik térbeli mezőfelharmonikusa a szinkron forgó $dq$ koordináta-rendszerben hatodik rendű ($6\theta_e$) fluxus- és induktivitás-ingadozásként jelenik meg. A 12 állórészhoronnyal (24 tekercsoldallal) és 8 pólussal ($p=4$, a 12 és 8 legkisebb közös többszörösének $p$-ed része $6$ horonyperiódus/villamos periódus) rendelkező vizsgált gépben ez indokolja a hatodik rend külön kezelését. A megőrzött próbapadi amplitúdóösszesítésben a hatodik rend a második és negyedik rendnél nagyobb. A három közölt rendre korlátozott négyzetes amplitúdóarányt és értelmezési feltételeit a 12.11. függelék adja meg, ez nem a teljes szöghibajel energiájának részaránya.

A hatodik rendű differenciális induktivitás-járulékok ($\mathbf H_{A6},\mathbf H_{B6}$) szimmetrizálása és az átlagos induktivitásmátrixszal azonos $\alpha(i_d,i_q)$ szöggel történő elforgatása ($\tilde{\mathbf H}_{A6},\tilde{\mathbf H}_{B6}$) után a $2{,}5\ \text{kHz}$-es vivőfrekvencián jelentkező terhelésfüggő harmonikus fáziseltolást ($\phi_6$, legfeljebb $\pm 30^\circ$ a $6\theta_e$ argumentumban) és a mezőgyengítéstől függő amplitúdóskálázást ($g_6\in[0{,}65;1{,}20]$) a következő kalibrációs összefüggés írja le:

$$
\begin{aligned}
\phi_6(i_d,i_q)
&=-30{,}0^\circ\,\tanh\!\left(\frac{i_q}{35\ \text{A}}\right)
\left[1-\exp\!\left(-\frac{i_d^2+i_q^2}{(35\ \text{A})^2}\right)\right]w_{Id}(i_d),\\
g_6(i_d)
&=1+\left[0{,}65+0{,}275\left(1+\tanh\!\left(\frac{i_d+48\ \text{A}}{12\ \text{A}}\right)\right)-1\right]w_{Id}(i_d),\\
\mathbf H_{A6,\mathrm{kal}}
&=g_6\bigl(\tilde{\mathbf H}_{A6}\cos\phi_6-\tilde{\mathbf H}_{B6}\sin\phi_6\bigr),
\quad
\mathbf H_{B6,\mathrm{kal}}
=g_6\bigl(\tilde{\mathbf H}_{A6}\sin\phi_6+\tilde{\mathbf H}_{B6}\cos\phi_6\bigr).
\end{aligned}
\tag{8.7}
$$

Ha a két szögjelöltben ($\theta_\pm=\theta_0\pm\delta$) külön-külön történne a hatszoros szögfrekvenciájú ($6\theta_\pm=6\theta_0\pm 6\delta$) és a jelöltáramoktól ($\bar{\mathbf i}_{dq,\pm}$) függő hatodik felharmonikus korrekció kiértékelése, akkor a $6\delta=30^\circ$-os fáziseltolás ($60^\circ$-os teljes fáziskülönbség) és a felharmonikus tábla áramgradiense mesterségesen eltorzítaná a két jelölt különbségét, és nagy nyomatékon ($15\ldots 25\ \text{N}\,\text{m}$) megfordítaná a fázisdetektor hibajelének előjelét. A megvalósítás ezért mindkét szögjelöltben a saját $\bar{\mathbf i}_{dq,\pm}$ átlagáramán olvassa ki az átlagos keresőtáblát, de mindkét jelöltre **ugyanazt a középponti áramon ($\bar{\mathbf i}_{dq,0}$) és középszögön ($6\theta_0$) kiértékelt hatodik felharmonikus korrekciót** adja hozzá:

$$
(\boldsymbol\lambda^\perp,\mathbf L_{dq,\mathrm{obs}})_\pm
=(\bar{\boldsymbol\lambda}^\perp,\bar{\mathbf L}_{dq,\mathrm{obs}})\bigl(\bar{\mathbf i}_{dq,\pm}\bigr)
+\bigl(\Delta\boldsymbol\lambda^\perp_6(\bar{\mathbf i}_{dq,0},6\theta_0),\ \Delta\mathbf L_{dq,6}(\bar{\mathbf i}_{dq,0},6\theta_0)\bigr).
\tag{8.8}
$$

A $\cos(6\theta_0)$ és $\sin(6\theta_0)$ tényezőket a szoftver közvetlenül a középszög $\cos\theta_0,\sin\theta_0$ értékeiből, hatodrendű Csebisev-rekurzióval állítja elő, külön trigonometrikus függvényhívás és veremterhelés nélkül. A 8-2. ábra (c) panelje rögzített alapérzékenységű, zárt képletű szemléltetést mutat, nem mérést és nem keresőtáblás predikciót.

![8-2. ábra: A differenciális induktivitásmátrix szimmetrizálása, 2,5 kHz-es forgatása és a közös középszögű H6 korrekció](<../abrak/figures/chapter8/fig_8_2_lut_symmetrization_and_h6.png>)

*8-2. ábra: (a) A kalibrált keresőtábla és a visszaforgatással rekonstruált illusztráció. (b) A kalibráció forgatási szögei. (c) Zárt képletű szemléltetés külön és közös harmonikuskiértékeléshez, rögzített alapérzékenységgel ($0{,}544$). Nem mért görbe és nem a keresőtáblás prediktor számított karakterisztikája, csak a hatodik harmonikus aránya származik a keresőtáblából.*

A tárolt átlagos és felharmonikus differenciális induktivitástáblák bilineáris interpolációjának numerikus ellenőrzése $35\times53$ árampáron és $5^\circ$-os lépéssel $72$ villamos szögön összesen $133\,560$ induktivitásmátrixot értékelt ki. A legkisebb szinguláris érték $8{,}47\ \mu\text{H}$, a legnagyobb kettes normájú kondíciószám $7{,}53$, a szimmetrikus rész legkisebb sajátértéke $8{,}46\ \mu\text{H}$ volt, nempozitív érték nélkül. Ez a konkrét táblaváltozat véges mintájú ellenőrzése (12.2. függelék), nem folytonos tartománybeli pozitívdefinitség- vagy integrálhatóság-bizonyítás.

---

## 8.2. A végrehajtási keret, jelút és feszültségrekonstrukció

### 8.2.1. Kéttekercselésű szinkronizáció és cikluskezdeti pillanatkép

A két háromfázisú tekercsrendszer mezőorientált szabályozása egymás után fut le minden $T_s=100\ \mu\text{s}$-os gyors megszakítási ciklusban, közvetlenül a félbeszakított operációsrendszer-taszk $1024\ \text{B}$-os, memóriavédelmi egységgel (MPU) őrzött vermén. A futásidő- és veremkorlát betartása érdekében a helyzetbecslőt kizárólag az első tekercsrendszer futtatja: a közös állapotot, villamos szöget, szögsebességet és nyomatékengedélyt egyetlen koordinátor frissíti, a második tekercsrendszer pedig követőként használja az eredményt. A ciklus elején – a megfigyelő frissítése előtt – a koordinátor atomi pillanatképben rögzíti az első tekercsrendszer szögét, sebességét és indulási nyomatékengedélyét. Így ugyanabban a $100\ \mu\text{s}$-os ciklusban mindkét áramszabályozó garantáltan azonos időponthoz tartozó, konzisztens szög- és engedélyállapotból dolgozik, a második tekercsrendszer szögét pedig a rögzített $\Delta\theta_{\mathrm{winding}}$ tekercseltolás adja:

$$
\theta_{H2}=W\bigl(\theta_{H1}+\Delta\theta_{\mathrm{winding}}\bigr),
\qquad
\omega_{H2}=\omega_{H1}.
\tag{8.9}
$$

Kikapcsolt vagy hibaállapotból áramszabályozott üzembe lépve a koordinátor még a cikluskezdeti pillanatkép rögzítése előtt alaphelyzetbe állítja mindkét tekercsrendszer megfigyelőjét, és fizikai szögszenzor-olvasás nélkül $(\hat\theta_e=0\ \text{rad},\ \hat\omega_e=0\ \text{rad/s})$ kezdőállapotból indítja az állóhelyzeti HFI-behúzást. Az indulási pólusmegerősítés lezárultáig (illetve amíg a rendszer el nem éri a megerősített HFI- vagy SMO-üzemet) a cikluskezdeti nyomatékengedély hamis marad: ez idő alatt a gyors szabályozási hurok kihagyja a referencia-generátort, $\mathbf i_{\mathrm{ref}}=\mathbf 0$ áramreferenciát ír elő, a mezőorientált szabályozó sebességfüggő előrecsatolásának és Jacobi-mátrixának pedig $\omega_{\mathrm{ctrl}}=0\ \text{rad/s}$ értéket ad át, miközben a megfigyelő belső sebességbecslése zavartalanul fut.

A koordinátor az első tekercsrendszer álló $\alpha\beta$ koordináta-rendszerbeli áram- és feszültségmintáit két ötelemű előzménytárban tartja (a második tekercsrendszer csak saját áramelőzmény-tárat vezet a vivőszűréshez). Az $\mathbf i_0,\mathbf i_1,\dots,\mathbf i_4$ és $\mathbf u_0,\mathbf u_1,\dots,\mathbf u_4$ sorozatokban a $j=0$ index mindig a legfrissebb mintát jelöli.

### 8.2.2. Kétpontos vivőkioltó szűrő az áramszabályozó előtt

Aktív HFI üzemben az $f_c=2{,}5\ \text{kHz}$ frekvenciájú ($T_c=4T_s=400\ \mu\text{s}$ periódusidejű) forgó feszültségvivő nagyfrekvenciás áramválaszt hoz létre a mért fázisáramokban. Ha ez a vivőáram közvetlenül bekerül a $d$ és $q$ tengelyű arányos–integráló (PI) áramszabályozókba, jelentős, $2{,}5\ \text{kHz}$-es feszültséghullámosságot kelt az $\mathbf u_{dq}^*$ parancsban, nagy terhelésen ($25\ \text{N}\,\text{m}$, $\approx 210\ \text{A}$ alapharmonikus áramvektor mellett) pedig a vivőáram-csúcsok téves túláram-helyreállítási leoldást válthatnak ki. Mivel a négylépéses forgó vivő két mintával ($2T_s=200\ \mu\text{s}=\frac{1}{2}T_c$) eltolt értékei pontosan ellentétes előjelűek ($\mathbf u_{\mathrm{HFI},k}+\mathbf u_{\mathrm{HFI},k-2}=\mathbf 0$), a vivőkioltó szűrés egy kétpontos, tisztán véges impulzusválaszú (FIR) fésűszűrővel távolítja el a vivőáram összetevőjét (aktív injektálás és legalább 3 egymást követő vivőlépés után, beleértve az átváltási előtöltés 3–8. ciklusát is):

$$
\mathbf i_{\mathrm{clean}}=\frac{\mathbf i_0+\mathbf i_2}{2},
\qquad
H_1(z)=\frac{1+z^{-2}}{2}.
\tag{8.10}
$$

A $H_1(z)$ szűrő mindkét pólusa a $z=0$ origóban helyezkedik el, átvitele $f_c=2{,}5\ \text{kHz}$-en ($2\pi f_c T_s=\pi/2$) pontosan zérus ($|H_1(e^{j\pi/2})|=|\cos(\pi/2)|=0$): az ideális, állandósult vivőt teljesen kioltja, változó amplitúdójú vagy fázisú áramválaszból azonban maradhat tranziens vivőösszetevő. A célhardveres megvalósításban a $d$ és $q$ tengelyű PI áramszabályozók és a túláramvédelmi nagyságellenőrzés a teljes áramtartományban a vivőre szűrt $\mathbf i_{\mathrm{clean}}$ áramot használják (amikor pedig az injektálás inaktív, a szoftver közvetlenül a nyers áramot tartja meg, megtakarítva egy második Park-transzformációt). A MIL-változatban kis és közepes terhelésen ($\|\mathbf i_{\mathrm{ref}}\|\le 45\ \text{A}$) a szűrt $\mathbf i_{\mathrm{clean}}$, nagy áramoknál ($\|\mathbf i_{\mathrm{ref}}\|\ge 90\ \text{A}$) pedig fokozatos átmenettel a nyers $\mathbf i_0$ áram jut a szabályozóra.

### 8.2.3. Közvetlen $\alpha\beta$ feszültséginjektálás, kapocsfeszültség-rekonstrukció és időbeli feszültség-súlyozás

A 7.7. alfejezetben feltárt feszültségmodell-eltérés kiküszöböléséhez biztosítani kell, hogy az első tekercsrendszer $\mathbf u_0$ feszültség-előzménytárába a vivővel és a pólusimpulzussal növelt, moduláció előtti állórész-feszültségparancs kerüljön [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[26]](https://doi.org/10.1109/63.486169). A végleges célhardveres ECU-megvalósításban a feszültségút négy, szigorúan sorba kapcsolt lépésből áll:
1. Az inverz Park-transzformáció a PI-szabályozó és a keresőtáblás előrecsatolás $u_d^*, u_q^*$ kimenetéből előállítja az álló rendszerbeli $\mathbf u_{\alpha\beta,\mathrm{ctrl}}$ szabályozói feszültségvektort.
2. Amennyiben az első tekercsrendszer nem nagy sebességű SMO-állapotban van, az injektáló eljárás **közvetlenül az $\alpha\beta$ feszültségvektorhoz adja hozzá** a $2{,}5\ \text{kHz}$-es HFI-vivőt és az indulási $\pm\hat d$ pólusimpulzust, majd az első tekercsrendszeren ezt a teljes $\mathbf u_0=\mathbf u_{\alpha\beta,\mathrm{ctrl}}+\mathbf u_{\mathrm{inj}}$ vektort közvetlenül belépteti a feszültség-előzménytárba (a második tekercsrendszeren pedig egyetlen $\Delta\theta_{\mathrm{winding}}$ forgatással adja hozzá ugyanezt az injektált vektort, külön feszültségtár vezetése nélkül).
3. Az inverz Clarke-transzformáció előállítja a három fázisfeszültség-parancsot.
4. A térvektor-moduláció (SVPWM) elvégzi a közbenső köri $U_{\mathrm{DC}}$ feszültséggel történő normálást, a kalibrált holtidő-táblával a félvezető-híd holtidő-kompenzációját, a min–max nullsorrendű eltolást és a kitöltési tényezők korlátozását.

Ezzel a közvetlen $\alpha\beta$-tartományú összegezéssel az SVPWM holtidő-kompenzációja már a vivővel növelt feszültségparancsra hat. A megfigyelő ezt a parancsot használja az effektív feszültség közelítéseként, miközben a későbbi kitöltéskorlátozás módosíthatja a kapocsfeszültséget. A 9. fejezetben vizsgált MIL-szimulációs modellben és a korábbi szoftverváltozatban, ahol a HFI-vivő a moduláció előtt a $dq$ ágba épült be, a megfigyelők a végső, korlátozott $d_x\in[0;1]$ ($x\in\{A,B,C\}$) kitöltési tényezőkből visszaszámított kapocsfeszültséget használják [[33]](https://doi.org/10.1109/TIA.2005.844411), [[100]](https://doi.org/10.1109/TIE.2019.2921289). Ez az eljárás a vivőre szűrt $\mathbf i_{\mathrm{clean}}=[i_{\alpha,\mathrm{clean}},i_{\beta,\mathrm{clean}}]^T$ áramból inverz Clarke-transzformációval előállítja a három fázisáramot, levonja az inverter $D_{\mathrm{dead}}$ relatív holtidejét, és eltávolítja a közös módusú feszültségösszetevőt:

$$
\begin{aligned}
i_A &= i_{\alpha,\mathrm{clean}},
\qquad
i_B = \frac{-i_{\alpha,\mathrm{clean}}+\sqrt{3}\,i_{\beta,\mathrm{clean}}}{2},
\qquad
i_C = \frac{-i_{\alpha,\mathrm{clean}}-\sqrt{3}\,i_{\beta,\mathrm{clean}}}{2},\\
\tilde d_x &= d_x - \frac{D_{\mathrm{dead}}}{2}g(0{,}2\,i_x),
\qquad
\bar d = \frac{\tilde d_A+\tilde d_B+\tilde d_C}{3},
\qquad
u_x = U_{\mathrm{DC}}(\tilde d_x-\bar d).
\end{aligned}
\tag{8.11}
$$

Itt a $g(x)$ függvény a hiperbolikus tangens korlátos racionális közelítése, $D_{\mathrm{dead}}=2t_d/T_s=0{,}02425$ ($t_d\approx 1{,}21\ldots 1{,}25\ \mu\text{s}$ félhíd-holtidő a $100\ \mu\text{s}$-os periódusban), a $0{,}2\ \text{A}^{-1}$ együttható pedig az $I_{\mathrm{slope}}=5{,}0\ \text{A}$ kommutációs áramküszöb reciproka (9.6.1. alfejezet).

A valós mikrovezérlőben az általános időzítőmodul (GTM) a fázisáramok analóg–digitális (ADC) átalakítását a $100\ \mu\text{s}$-os PWM-perióduson belül nem a periódushatáron, hanem $51{,}8\ \mu\text{s}$-nál indítja el. A további körülbelül $5{,}0\ \mu\text{s}$ analóg szűrési és átalakítási késleltetéssel együtt az effektív mintavételi időpont $56{,}8\ \mu\text{s}$-ra adódik (10.1. alfejezet). Mivel két egymást követő áramminta ($\mathbf i_m\to\mathbf i_{m-1}$) közötti $100\ \mu\text{s}$-os időintervallum átnyúlik a PWM-periódushatáron, a 8-5. ábra (b) paneljén szemléltetett fizikai integrálási ablak $43{,}2\%$-ban a korábbi $\mathbf u_{m+1}$, és $56{,}8\%$-ban az újabb $\mathbf u_m$ PWM-feszültségvektort tartalmazza. Ennek megfelelően mind a HFI, mind az SMO az $m$-edik áramintervallum effektív állórész-feszültségét $w_u=0{,}568$ súlyozással képezi:

$$
\bar{\mathbf u}_m=(1-w_u)\mathbf u_{m+1}+w_u\mathbf u_m,
\qquad
w_u=0{,}568.
\tag{8.12}
$$

A fizikai referencia-szögszenzorhoz viszonyított diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$) képzésekor ugyanígy figyelembe kell venni a megfigyelő $0{,}5\,T_s=50\ \mu\text{s}$ predikciós fázissietését és a referencia-szögszenzor $1{,}0\,T_s=100\ \mu\text{s}$-os soros perifériás illesztőn (SPI) keresztüli kiolvasási késleltetését (összesen $1{,}5\,T_s=150\ \mu\text{s}$):

$$
\Delta\theta_{\mathrm{diag}}
=W_\pi\!\left(\hat\theta_e^+-1{,}5\,\hat\omega_e^+ T_s-W(\theta_{\mathrm{sensor}})\right).
\tag{8.13}
$$

---

## 8.3. A kis sebességű ág: teljes fluxustérképes nagyfrekvenciás injektálás

### 8.3.1. Forgó vivőinjektálás, bipoláris pólusimpulzus és harmadik differencia demoduláció

A kis sebességű ág az álló $\alpha\beta$ koordináta-rendszerben egy négylépéses, $-2{,}5\ \text{kHz}$ alapfrekvenciájú forgó feszültségvektort injektál [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552). A $k$-adik ciklusban kiadott vivővektor:

$$
\mathbf u_{\mathrm{HFI},k}=U_{\mathrm{inj,eff}}\,\mathbf s_{k\bmod 4},
\qquad
(\mathbf s_0,\mathbf s_1,\mathbf s_2,\mathbf s_3)
=(-\mathbf e_\beta,\ -\mathbf e_\alpha,\ +\mathbf e_\beta,\ +\mathbf e_\alpha),
\tag{8.14}
$$

ahol $U_{\mathrm{inj}}=5{,}0\ \text{V}$ a névleges injektálási amplitúdó, $\mathbf e_\alpha=[1;0]^T$ és $\mathbf e_\beta=[0;1]^T$. A bekapcsolási egyenáramú eltolódás elkerülésére a megvalósítás az első két ortogonális lépésben ($k=0,1$) fél amplitúdót ($U_{\mathrm{inj,eff}}=U_{\mathrm{inj}}/2=2{,}5\ \text{V}$), a harmadik lépéstől ($k\ge 2$) pedig teljes amplitúdót ($U_{\mathrm{inj,eff}}=U_{\mathrm{inj}}=5{,}0\ \text{V}$) alkalmaz, így a nagyfrekvenciás áramválasz tranziens ugrás nélkül közvetlenül a szimmetrikus $\pm\Delta i/2$ állandósult ciklusba lép be.

Induláskor vagy újrazáráskor még nem megerősített polaritás esetén, miután a nagyfrekvenciás szögkövető fáziszárt hurok (PLL) befogta a mágneses tengelyt, a megfigyelő egy 16 lépésből ($1{,}6\ \text{ms}$) álló, nulla középértékű bipoláris $\pm\hat d$ feszültségimpulzust szuperponál a PWM-kimenetre a mágneses északi és déli pólus megkülönböztetésére [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131). A 8-3. ábra (c) paneljén látható impulzusszekvencia:

$$
u_{d,\mathrm{pol}}[k_{\mathrm{pol}}]=
\begin{cases}
+0{,}35\,U_{\mathrm{inj}}=+1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{0,1,2,3\}\cup\{12,13,14,15\},\\[4pt]
-0{,}35\,U_{\mathrm{inj}}=-1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{4,5,6,7,8,9,10,11\}.
\end{cases}
\tag{8.15}
$$

A $+4\ /\ -8\ /\ +4$ ciklusos elrendezés feszültség-időterülete pontosan zérus, így egy háromszög alakú $d$-irányú áramhullámot (ellenállás és telítődés nélkül $1{,}75\ \text{V}\cdot 400\ \mu\text{s}/50\ \mu\text{H}\approx 14\ \text{A}$ csúcsértékkel, $\Delta\theta$ szöghibánál $\approx 14\ \text{A}\cdot\sin\Delta\theta$ keresztirányú komponenssel) hoz létre: a pozitív ($+i_d$) áramhullám a $4\ldots 7$. ciklusra, a negatív ($-i_d$) áramhullám a $12\ldots 15$. ciklusra esik, a 16. ciklus végére pedig az áramkitérés lecseng. Az indulási szög- és pólusmeghatározás a két futtatókörnyezetben eltér (12-6. táblázat): a MIL-prototípusban még 24, $15^\circ$-onkénti szögjelölt egyidejű pásztázása és ellentétes pólusú költségellenőrzés futott, a célhardveres ECU-ban azonban a kétjelöltes HFI-ág megfigyelői többletideje ($\approx 15{,}5\ \mu\text{s}$ hívásonként, 10.4. alfejezet) és a $100\ \mu\text{s}$-os periódus időkerete miatt a vezérlő ciklusonként kizárólag a $\theta_0\pm 5^\circ$ jelöltpárt értékeli ki, a $180^\circ$-os pólus-kétértelműséget pedig a (8.15) szerinti aktív, 16 ciklusos bipoláris impulzussal oldja fel.

A mért fázisáramokból a $2{,}5\ \text{kHz}$-es nagyfrekvenciás áramválaszt ($\mathbf m$) a legutóbbi négy $\alpha\beta$ árammintán ($\mathbf i_0,\mathbf i_1,\mathbf i_2,\mathbf i_3$) működő, harmadik rendű véges differenciaszűrő (binom-szűrő) választja le:

$$
\mathbf m=\frac{\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3}{4},
\qquad
H_{\mathrm{FIR}}(z)=\frac{(1-z^{-1})^3}{4}.
\tag{8.16}
$$

A (8.16) szerinti harmadik differenciaszűrő zérusa az egyenáramú összetevőnél ($z=1$) háromszoros, ezért az egyenletes mintavételezésű, legfeljebb másodfokú időpolinomokat (az állandó egyenáramú munkapontot, a lineáris áramrámpát és a másodfokú ívet) a $300\ \mu\text{s}$-os ablakon pontosan kioltja, miközben a $2{,}5\ \text{kHz}$-es ($z=\pm j$) vivőkomponenst átengedi (a forgó indukált feszültségből származó magasabb rendű szinuszos maradék nem másodfokú polinom, ezért annak teljes kioltása nem garantált).

![8-3. ábra: Az 5 V-os HFI érzékenységtérkép, a jelölt-költségfüggvény és a 16 ciklusos bipoláris pólusteszt](<../abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

*8-3. ábra: (a) A HFI érzékenységtérképe $5\ \text{V}$ injektálási amplitúdónál. (b) A tárolt induktivitástáblákból számított, nulla sebességű kvázistatikus $\mathbf L_{dq,\mathrm{obs}}^{-1}\mathbf u$ modell normált illesztési költségei az $i_d=-60\ \text{A}$, $i_q=100\ \text{A}$, $\theta_e=0$ munkapontban, $\pm5^\circ$ jelölttávolsággal. A zöld görbe a jobb oldali skálán ábrázolt költségkülönbség. A kvázistatikus közelítés a háromintervallumos prediktor időbeli folyamatait nem tartalmazza. (c) A 16 ciklusos, nulla feszültségterületű pólusimpulzus.*

### 8.3.2. Két szögjelölt háromintervallumos, teljes fluxustérképes predikciója

A skalár demoduláció helyett a kétjelöltes eljárás közvetlenül előrejelzi, milyen $\mathbf p_-$ és $\mathbf p_+$ szűrt áramválaszt adna a teljes nemlineáris motormodell két, a becsült középszög ($\theta_0$) körül $\pm\delta$ szöggel eltolt jelölt irányban:

$$
\theta_0=W\bigl(\theta_{\mathrm{pred}}-1{,}5\,\hat\omega_e T_s\bigr),
\qquad
\theta_-=\theta_0-\delta,
\qquad
\theta_+=\theta_0+\delta,
\qquad
\delta=5{,}0^\circ\ (0{,}087266\ \text{rad}).
\tag{8.17}
$$

A kalibrált $\delta=5{,}0^\circ$ jelölttávolság $2\delta=10{,}0^\circ$ szögtartományt fog át, így az $i_d\in[-80;-60]\ \text{A}$ környezeti lokális izotróp völgy mindkét oldalán biztosítja a szaliencia-mintavételezést. A véges jelölttávolság önmagában nem garantál minden munkapontban pozitív detektormeredekséget, ezért az érzékenységi kapuzást minden ciklusban a tényleges predikciókból kell meghatározni. A négymintás ablak vivőmentes átlagárama az álló koordináta-rendszerben $\bar{\mathbf i}_{\alpha\beta}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j$, amelyből a középszög munkaponti árama $\bar{\mathbf i}_{dq,0}=\mathbf P(\theta_0)^T\bar{\mathbf i}_{\alpha\beta}$, a két szögjelölt saját forgó koordináta-rendszerbeli átlagárama pedig $\bar{\mathbf i}_{dq,\pm}=\mathbf P(\theta_\pm)^T\bar{\mathbf i}_{\alpha\beta}$ (a 16 ciklusos indulási pólusteszt alatt $\bar{\mathbf i}_{dq,0}=\bar{\mathbf i}_{dq,\pm}=\mathbf 0$, hogy az előrejelzett vivőenergia kizárólag a feszültséglépésekre adott alapszaliencia-választ tükrözze).

Az (5.36) egyenletből az ohmos és a forgási feszültség levonása után az áramderivált a differenciális induktivitásmátrix inverzével számítható. Az ECU ezen a lépésen az explicit szögderiváltat elhagyja, a hatodik rend hatását a középpontban rögzített keresőtábla-korrekció viszi a modellbe. Mindkét $\theta_{\mathrm H}\in\{\theta_-,\theta_+\}$ jelölt pályájának integrálása a (8.8) szerinti $(\boldsymbol\lambda^\perp,\mathbf L_{dq,\mathrm{obs}})_\pm$ keresőtáblás értékekkel történik az ablak három egymást követő $100\ \mu\text{s}$-os időlépésén keresztül ($m=3,2,1$ sorrendben). Az $m$-edik intervallumban a (8.12) szerinti $\bar{\mathbf u}_m$ súlyozott feszültséggel, az $\bar{\mathbf i}_m=\frac{1}{2}(\mathbf i_m+\mathbf i_{m-1})$ középponti árammal és a $\theta_{\mathrm{H},m}=\theta_{\mathrm H}+(2-m)\hat\omega_e T_s$ pillanatnyi szöggel:

$$
\begin{aligned}
\mathbf i_{dq,m}&=\mathbf P(\theta_{\mathrm{H},m})^T\bar{\mathbf i}_m,
\qquad
\mathbf u_{dq,m}=\mathbf P(\theta_{\mathrm{H},m})^T\bar{\mathbf u}_m,
\qquad
\Delta\mathbf i_m=\mathbf i_{dq,m}-\bar{\mathbf i}_{dq,\pm},\\
\boldsymbol\lambda^\perp_m&=
\begin{bmatrix}
\lambda^\perp_{d,m}\\
\lambda^\perp_{q,m}
\end{bmatrix}
=
\begin{bmatrix}
\lambda^\perp_d-L_{qd}\Delta i_{d,m}-L_{qq}\Delta i_{q,m}\\
\lambda^\perp_q+L_{dd}\Delta i_{d,m}+L_{dq}\Delta i_{q,m}
\end{bmatrix},\\
\dot{\mathbf i}_{dq,m}
&=\mathbf L_{dq,\mathrm{obs}}^{-1}\bigl(\mathbf u_{dq,m}-R_s\mathbf i_{dq,m}-\hat\omega_e\boldsymbol\lambda^\perp_m\bigr),\\
\Delta\mathbf i_{\alpha\beta,m}
&=T_s\mathbf P(\theta_{\mathrm{H},m})\bigl(\dot{\mathbf i}_{dq,m}+\hat\omega_e\mathbf J\mathbf i_{dq,m}\bigr).
\end{aligned}
\tag{8.18}
$$

A (8.18) második sora a forgási fluxusvektort elsőrendű Taylor-sorfejtéssel aktualizálja a jelölt átlagárama körül (figyelembe véve a $\lambda^\perp_d=-\lambda_q$ és $\lambda^\perp_q=+\lambda_d$ előjelkonvenciót), a harmadik sor a $2\times 2$-es inverz induktivitásmátrixszal meghatározza a forgó rendszerbeli áramderiváltat, a negyedik sor pedig az (5.48) levezetésében használt áramtranszformációt visszafelé alkalmazza: $\dot{\mathbf i}_{\alpha\beta}=\mathbf P(\dot{\mathbf i}_{dq}+\hat\omega_e\mathbf J\mathbf i_{dq})$. Az időlépéssel szorozva ez adja a $\Delta\mathbf i_{\alpha\beta,m}$ áramnövekménybe. A három intervallum $\Delta\mathbf i_{\alpha\beta,m}$ árammegváltozásaiból a (8.16) harmadik differenciaszűrővel algebrailag megegyező ($\mathbf i_0-\mathbf i_1=\Delta\mathbf i_{\alpha\beta,1}$ helyettesítéssel adódó) súlyozás állítja elő a prediktált nagyfrekvenciás válaszvektort:

$$
\mathbf p_\pm
=\frac{1}{4}\Delta\mathbf i_{\alpha\beta,3}
-\frac{1}{2}\Delta\mathbf i_{\alpha\beta,2}
+\frac{1}{4}\Delta\mathbf i_{\alpha\beta,1}.
\tag{8.19}
$$

### 8.3.3. Skálafüggetlen amplitúdóillesztés, érzékenységi kapu és harmadrendű fáziszárt hurok

Egy teljes négylépéses vivőperiódus ($n\in\{0,1,2,3\}$) mért $\mathbf m_n$ és prediktált $\mathbf p_{\pm,n}$ válaszaiból legkisebb négyzetes illesztéssel adódik a két jelölt skalár amplitúdóaránya ($s_\pm$) és normált reziduális költsége ($J_\pm$):

$$
\begin{aligned}
M&=\sum_{n=0}^3\|\mathbf m_n\|^2,
\qquad
P_\pm=\sum_{n=0}^3\|\mathbf p_{\pm,n}\|^2,
\qquad
C_\pm=\sum_{n=0}^3\mathbf p_{\pm,n}^T\mathbf m_n,\\
s_\pm&=\frac{C_\pm}{P_\pm},
\qquad
J_\pm=\frac{1}{2M}\sum_{n=0}^3\bigl\|\mathbf m_n-s_\pm\mathbf p_{\pm,n}\bigr\|^2
=\frac{M-s_\pm C_\pm}{2M}.
\end{aligned}
\tag{8.20}
$$

A mért és az (5.36) alapján előrejelzett válasz eltérésének négyzetösszegét $s_\pm$ szerint deriválva a minimum feltétele $P_\pm s_\pm-C_\pm=0$. A $J_\pm$ költség a mért energia kétszeresére, $2M$-re normált. A (8.20) illesztés négymintás csúszó gyűrűpuffert használ ($n=0\ldots3$). Minden $T_s=100\ \mu\text{s}$-os ciklusban a legfrissebb válasz felülírja a legrégebbi elemet, így az első négy érvényes minta összegyűjtése után az illesztés és a PLL-frissítés minden ciklusban lefut. Az $s_\pm>0$ optimális skálatényező kiejti a mért és a prediktált válasz közös amplitúdóeltérését (például a hőmérsékletből vagy örvényáramból eredő induktivitás-skálahibát), így a $J_\pm\in[0;0{,}5]$ költség kizárólag a mért és prediktált áramválasz-ellipszis iránybeli eltérését méri, miközben az $s_\pm>0$ feltétel kizárja az ellentétes fázisú illesztést. A két jelölt normált iránykülönbségéből a lokális irányérzékenység ($S$) és a költséggradiens hibajele ($e_0$):

$$
S=\frac{1}{2\delta}\sqrt{\frac{\sum_{n=0}^3\bigl\|s_+\mathbf p_{+,n}-s_-\mathbf p_{-,n}\bigr\|^2}{M}},
\qquad
e_0=\frac{J_--J_+}{2\delta}.
\tag{8.21}
$$

Kis szöghiba környezetében $J(\theta_0\pm\delta)\approx\frac{1}{2}S^2(\theta_e-\theta_0\mp\delta)^2$, amiből $e_0\approx S^2(\theta_e-\theta_0)$: ha a valódi rotorhelyzet ($\theta_e$) előrébb jár a $\theta_0$ becslésnél, a $+\delta$ jelölt költsége kisebb ($J_+<J_-$), így $e_0>0$ előrefelé hajtja a becsült szöget. Véges $\delta$ és aszimmetrikus keresőtábla mellett $J_-=J_+$ nem általános azonosság $\theta_0=\theta_e$-nál (a 8-3. ábra (b) kvázistatikus példájában a költségkülönbség a $[-0{,}75;-0{,}50]^\circ$, $[10{,}00;10{,}25]^\circ$ és $[11{,}25;11{,}50]^\circ$ sávban is előjelet vált), így az $e_0\approx S^2(\theta_e-\theta_0)$ csak lokális kisjelű közelítés. A korrekció csak akkor engedélyezett ($\mathcal C=\mathrm{igaz}$), ha a négy minta összegyűlt, mindkét oldalon $s_\pm>0$, és teljesül az érzékenységi kapu feltétele:

$$
\mathcal C:\quad S > S_{\min}=0{,}12\ \text{rad}^{-1}.
\tag{8.22}
$$

Amennyiben $S\le S_{\min}$, a hibajel és a gyorsulásállapot nullázódik ($e_{\mathrm{H}}=0,\ a=0$), így a PLL nyílt hurkú sebességtartással halad át a lokális izotróp zónán ahelyett, hogy mérési zajra zárna rá. A konvergencia-ellenőrzés az $i_d\approx-66\ \text{A},\ i_q\approx 151\ \text{A}$ környezeti keskeny izotróp völgyön való áthaladáskor a pillanatnyi $\mathcal C$ feltétel mellett a szűrt érzékenységet ($S_f > S_{\min}$) is elfogadja $\bar J < 4J_{\mathrm{lock}}=0{,}112$ mellett, kiküszöbölve az egy-két ciklusos átmeneti újrazárási jelzéseket.

A HFI-szögkövetés egy harmadrendű, gyorsulásbecslővel kiegészített fáziszárt hurkot valósít meg. Mivel az $e_0\approx S^2(\theta_e-\theta_0)$ költséggradiens meredeksége a munkaponti $S$ irányérzékenységgel változik, a stabil huroksávszélesség és az egységes zárolási küszöbök érdekében a hibajelet és a minőségi mutatókat az $\alpha_q=0{,}05$ együtthatóval ($\approx 2\ \text{ms}$ időállandóval) szűrt érzékenység ($S_f$), a csúcskövető érzékenység ($S_*=\max(S,S_f^+)$), valamint az $S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$ felső és $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$ referencia-érzékenység segítségével normálja az algoritmus. Itt $e_{\mathrm{H}}$ az $S_{\mathrm{lim}}$ felett arányosan visszaskálázott PLL-hibajel, $e_p$ a publikált sebesség arányos tagjához használt csillapított hibajel, $q\in(0;1]$ a hibajelet az $S_{\mathrm{ref}}$ referencia-érzékenységre átszámító szög-ekvivalens skálatényező, $b\in[0{,}25;1{,}0]$ a vivőamplitúdótól ($U_{\mathrm{inj}}$) függő tényező ($U_{\mathrm{inj}}=5\ \text{V}$ esetén $b=0{,}5$), $\overline{e_{\mathrm{H}}^2}^{\,+}$ és $\bar J^+$ a szűrt négyzetes hiba és az átlagos illesztési költség, $m$ pedig a szög-ekvivalens négyzetes hibamutató:

$$
\begin{aligned}
S_f^+&=S_f+\alpha_q(S-S_f),
\qquad
S_*=\max(S,S_f^+),
\qquad
e_{\mathrm{H}}=e_0\min\!\left(1,\frac{S_{\mathrm{lim}}}{S}\right),\\
e_p&=e_{\mathrm{H}}\min\!\left(1,\frac{S_{\mathrm{ref}}}{S_*}\right),
\qquad
q=\min\!\left(1,\frac{S_{\mathrm{ref}}}{\min(S_*,S_{\mathrm{lim}})}\right),
\qquad
b=\operatorname{sat}_{[0{,}25;\,1{,}0]}(0{,}1\,A),\\
\overline{e_{\mathrm{H}}^2}^{\,+}&=\overline{e_{\mathrm{H}}^2}+\alpha_q\bigl(e_{\mathrm{H}}^2-\overline{e_{\mathrm{H}}^2}\bigr),
\qquad
\bar J^+=\bar J+\alpha_q\!\left(\frac{J_-+J_+}{2}-\bar J\right),
\qquad
m=\overline{e_{\mathrm{H}}^2}^{\,+}q^2.
\end{aligned}
\tag{8.23}
$$

**Kezdeti $q$-tengelyi nyeregpont-kiléptetés.** Ha állóhelyzeti induláskor (még nem megerősített polaritás és aktív befogó mód mellett) a becsült szög a valódi $d$-tengelyre merőleges $q$-tengely ($\Delta\theta_0\approx\pm 90^\circ$) környezetéből indul, a költségfüggvény lokális maximumon (nyeregpontban) helyezkedik el, ahol a pillanatnyi átlagköltség magas ($\frac{1}{2}(J_-+J_+)>3{,}5\,J_{\mathrm{lock}}=0{,}098$), a költséggradiens viszont kicsi. Ilyenkor a PLL egyszeri $\pm 45^\circ$-os ($\pm\pi/4$) szöglépést hajt végre a kisebb költségű jelölt irányába ($\hat\theta_e^+=W(\hat\theta_e+\operatorname{sgn}(e_{\mathrm{H}})\pi/4)$), lenullázza a sebesség- és gyorsulásintegrátort, és újratölti a négymintás válaszablakot. A $q$-tengely közeléből indított próbák behúzási idejét a 10.5. alfejezet közli.

A befogó és a követő üzemmód közötti váltást hiszterézises minőségi kapu vezérli (20 egymást követő ciklus, azaz $2{,}0\ \text{ms}$ megerősítési idővel):
* **Befogás $\to$ követés:** ha $\mathcal C$ igaz, $m q^2 b^2 < (0{,}015)^2$ és $\bar J^+ < 0{,}028$. Amikor ez az átmenet az első állóhelyzeti behúzás végén (még nem megerősített polaritásnál) következik be, a PLL lenullázza a kezdeti szöghiba ledolgozása közben felhalmozódott sebesség- és gyorsulásintegrátort ($\xi_\omega=0,\ a=0$), valamint szinkronizálja a vivőlépést és a válaszablakot a 16 ciklusos pólusteszt indításához, megelőzve a behúzás utáni szögtúllövést.
* **Követés $\to$ befogás:** ha $\neg\mathcal C$, vagy $m > (0{,}105)^2$, vagy $\bar J^+ > 4\cdot 0{,}028 = 0{,}112$. A már igazolt pólusmegerősítés ilyenkor csak a jelkonvergencia elvesztése esetén törlődik, gyors mechanikai sebességtranziens alatt a nyomatékengedély folyamatos marad.

A $w\in[0;1]$ átmeneti súly $10\ \text{ms}$ alatt változik a két mód között ($w=0$ a követő, $w=1$ a befogó mód). Megerősített polaritás és engedélyezett korrekció mellett, a gyors irányváltások követésére egy szög-ekvivalens gyors hibamutatóból ($e_{\mathrm{fast}}^2=\max(\overline{e_{\mathrm{H}}^2}^{\,+}\gamma^2,\ \frac{1}{2}(e_{\mathrm{H}}\gamma)^2)$, ahol $\gamma=(S_{\mathrm{ref}}/\operatorname{sat}_{[0{,}225;\,S_{\mathrm{lim}}]}(S_*))^2$) dinamikus irányváltási súly ($w_{\mathrm{dyn}}=\operatorname{sat}_{[0;\,1]}((e_{\mathrm{fast}}^2-2{,}5\,e_{\mathrm{lock}}^2)/(5{,}5\,e_{\mathrm{lock}}^2))$) és effektív súly ($w_{\mathrm{eff}}=\max(w,w_{\mathrm{dyn}})$) képződik. Az érzékenységgel skálázott erősítések és a harmadrendű PLL állapotfrissítése ($\omega_{\mathrm{H,max}}=3\omega_{\mathrm{high}}=502{,}65\ \text{rad/s}$, $a_{\max}=2000\ \text{rad/s}^2$, $a_{\mathrm{lim,eff}}=a_{\max}(1+3w_{\mathrm{dyn}})$):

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
\tag{8.24}
$$

A $\xi_\omega$ sebességintegrátor jelöltje az előző $a$ gyorsulásállapotot használja, a két integrátort a feltételes integrátortelítés-gátlás együtt frissíti. Kisjelű, folytonos idejű közelítésben ($e_{\mathrm{H}}\approx\kappa\tilde\theta_e$, $\kappa=S^2\min(1,S_{\mathrm{lim}}/S)$) a (8.24) telítésmentes határesetében a szög, a sebességintegrátor és a gyorsulásállapot egymásra épülő dinamikája adja a következő karakterisztikus polinomot: $s^3+K_P\kappa s^2+K_I\kappa s+K_A\kappa$, a Routh–Hurwitz-feltétel $K_PK_I\kappa>K_A$. Követő módban $S=0{,}7\ \text{rad}^{-1}$-nél ($g=1$) a pólusok $-53{,}6\pm j\,66{,}4$ és $-0{,}7\ \text{s}^{-1}$ (csillapítás $0{,}63$), az $S_{\min}=0{,}12\ \text{rad}^{-1}$ kapuhatáron ($g=4$) $-6{,}0\pm j\,28{,}6$ és $-0{,}7\ \text{s}^{-1}$ (csillapítás $0{,}21$, befogó módban $0{,}75$, illetve $0{,}25$). Az érzékenység csökkenésével romló csillapítás miatt nullázza a (8.22) kapu a hibajelet $S_{\min}$ alatt. Az egységek: $e_{\mathrm{H}}$ és $e_p$ rad⁻¹, $K_P$ rad²/s, $K_I$ rad²/s², $K_A$ rad²/s³, a $22{,}0$ konstans rad²/s, így a polinomegyütthatók s⁻¹, s⁻² és s⁻³ egységűek. A $-0{,}7\ \text{s}^{-1}$ pólus közelítőleg $-K_A/K_I\approx-0{,}67\ \text{s}^{-1}$, időállandója kb. $1{,}5\ \text{s}$, a gyorsulásbecslő lassú módusa.

### 8.3.4. Fésűszűrős energiaarányon alapuló pólusmegerősítés

A 16 ciklusos bipoláris $\pm\hat d$ impulzus során a polaritáskiértékelés a négymintás ablakban két félperiódussal ($200\ \mu\text{s}$-mal) eltolt mért ($\mathbf m_n$) és átlagolt prediktált ($\bar{\mathbf p}_n=\frac{1}{2}(\mathbf p_{-,n}+\mathbf p_{+,n})$) válaszok különbségének fésűszűrt energiáját ($\mathcal E$) és azok hányadosát ($E$) számítja ki. Mivel a $2{,}5\ \text{kHz}$-es vivő két lépéssel eltolt mintái ellentétes előjelűek, az $\mathbf x_n-\mathbf x_{n+2}$ fésűszűrés kétszeres amplitúdóval emeli ki a vivőválaszt, miközben kiejti a $\pm\hat d$ impulzus lassabb fel- és lefutási áramtranziensét, a nullaponti ($L_0$) prediktált energiával történő normálás ($E=\mathcal E(\mathbf m)/\mathcal E(\bar{\mathbf p})$) pedig kiküszöböli a tápfeszültség-ingadozás hatását. Ez induláskori és a megerősítés elvesztése utáni újraazonosítás, megerősített állapotban nem folyamatos üzemi pólusteszt:

$$
\mathcal E(\mathbf x)=\frac{1}{2}\sum_{n=0}^1\bigl\|\mathbf x_n-\mathbf x_{n+2}\bigr\|^2,
\qquad
E=\frac{\mathcal E(\mathbf m)}{\mathcal E(\bar{\mathbf p})},
\qquad
\eta_{\mathrm{pol}}=\frac{E_{+d}-E_{-d}}{E_{+d}+E_{-d}}.
\tag{8.25}
$$

A $+d$ áramhullám végén ($4$. ciklus, a $4\ldots 7$. mintákból) az algoritmus eltárolja az $E_{+d}$ normált energiát, a $-d$ áramhullám végén ($12$. ciklus, a $12\ldots 15$. mintákból) pedig összeveti az $E_{-d}$ energiával (ha a $+d$ félperiódus bizonyítéka érvénytelen vagy nem pozitív, a számláló a vivőciklus megszakítása nélkül újraindul). Pozitív $+d$ mágnesező impulzus alatt a valódi északi pólus irányában a permanens mágnes fluxusával azonos irányú gerjesztés jobban telíti a vasmagot, ami csökkenti a differenciális induktivitást ($L_{dd}$ csökken), így a mért nagyfrekvenciás áramválasz energiája megnő ($E_{+d}>E_{-d},\ \eta_{\mathrm{pol}}>0$). Ha ezzel szemben a PLL a déli pólusra ($\hat\theta_e+\pi$) zárt rá, akkor a $+d$ impulzus lemágnesezi a vasmagot ($L_{dd}$ nő), így $E_{+d}<E_{-d}$, és a normált aszimmetriamutató átlépi a negatív küszöböt:

$$
\eta_{\mathrm{pol}} < -0{,}004\,b
\quad\Longrightarrow\quad
\hat\theta_e^+\leftarrow W(\hat\theta_e+\pi).
\tag{8.26}
$$

A pólusazonosítás lezárulta után a rendszer megerősítettnek tekinti a polaritást, és feloldja az indulási nyomatékzárat. Mivel a MIL-modellben a pásztázás utáni első tengely-újrairányítás a szögkülönbséget a $\pm 90^\circ$-os tartományba hajtja vissza, a $90^\circ$-nál távolabbi kezdőszögnél a PLL az ellentétes pólusra kerülhet, ahol a magasabb szűrt modellköltség ($\bar J\ge 0{,}005$) akadályozza a gyűjtési mód lezárását. A MIL javítási jelöltje (9.6.2. alfejezet, a próbapadi szoftverben nem szerepel) a pásztázás után összeveti a modellköltséget az aktuális ($C_{\mathrm p}$) és az ellentétes ($C_{\mathrm o}$) szögön, és $C_{\mathrm p}<1{,}0$, $C_{\mathrm o}<0{,}5\,C_{\mathrm p}$ esetén $180^\circ$-kal átfordítja a szöget. Ha a (8.26) kiértékelés átfordítás nélkül zárul, nincs külön pozitív alsó küszöb a $|h|$ aszimmetria nagyságára, így közel zérus $\eta_{\mathrm{pol}}$ esetén az ismétlési szabály további fejlesztési feladat.

---

## 8.4. A nagy sebességű ág: implicit, teljes fluxustérképes Super-Twisting megfigyelő

### 8.4.1. Középponti nem-ohmos keresőtáblás feszültségmodell és forgórendszerbeli áramderivált-csillapítás

A nagy sebességű tartományban ($\ge 400\ \text{min}^{-1}$ felváltáskor, illetve $\ge 300\ \text{min}^{-1}$ visszaváltásig) működő SMO kiküszöböli a 7.5. alfejezetben elemzett konstans induktivitású EEMF-felbontás és a különálló $\vartheta_{\mathrm{flux}}$ fluxusszög-korrekció ellentmondását. A középponti modell az aktuális lépés $\theta_c=W(\hat\theta_e+0{,}5\,\omega_{\mathrm{int}} T_s)$ középszögén és az $\frac{1}{2}(\mathbf i_0+\mathbf i_1)$ középponti áramon kiértékeli a (8.2) és (8.6) szerinti $(\bar{\boldsymbol\lambda}^\perp,\bar{\mathbf L}_{dq,\mathrm{obs}})$ átlagos keresőtáblát, majd előállítja a teljes nem-ohmos (induktív és forgási) modellfeszültséget $\mathbf v(\theta_c)$. Az $\omega_{\mathrm{int}}$ az SMO belső szögléptetési sebessége az előző ciklus (8.35) szerinti frissítése után.

Az (5.48) állórészi feszültségegyenletből az ohmos esés levonása adja a nem-ohmos feszültséget. Az ECU az átlagolt táblákat használja, így az explicit $\partial\boldsymbol\lambda_{dq}/\partial\theta_e$ tag elmarad. Az álló rendszerű egyciklusos áramkülönbségből a valódi forgó rendszerű derivált közelítéséhez az (5.48) levezetése szerint le kell vonni a koordináta-forgás $\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}$ tagját. Az ECU a megmaradó deriváltat $\gamma_{\mathrm{SMO}}=0{,}25$-tel súlyozza, majd visszaadja a teljes forgási tagot:

$$
\begin{aligned}
\mathbf i_{dq}&=\mathbf P^T(\theta_c)\frac{\mathbf i_0+\mathbf i_1}{2},\\
\mathbf d_{dq,\mathrm{obs}}
&=\gamma_{\mathrm{SMO}}\left[\mathbf P^T(\theta_c)\frac{\mathbf i_0-\mathbf i_1}{T_s}
-\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}\right]+\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq},\\
\mathbf u_{L,dq}&=\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf d_{dq,\mathrm{obs}},\\
\mathbf v(\theta_c)
&=\mathbf P(\theta_c)\bigl[\mathbf u_{L,dq}+\omega_{\mathrm{int}}(\bar{\boldsymbol\lambda}^\perp-\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf J\mathbf i_{dq})\bigr].
\end{aligned}
\tag{8.27}
$$

A $\mathbf d_{dq,\mathrm{obs}}$ a megfigyelő segédvektora. A két $\omega_{\mathrm{int}}\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf J\mathbf i_{dq}$ tag kiesik, így a nem-ohmos feszültségben a valódi $\dot{\mathbf i}_{dq}$ derivált közelítése negyed súlyt kap, a forgási fluxustag megmarad. Az árammegfigyelő (8.31) szerinti saját áramlépését ez a szorzó közvetlenül nem érinti. A középső jelöltnél ($D>D_{\min}$) az álló rendszerű induktivitás $T_s$-sel osztott alakja és a megfigyelt feszültséghez használt induktív tag:

$$
\mathbf B=\frac{\mathbf P(\theta_c)\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf P^T(\theta_c)}{T_s},
\qquad
\mathbf u_{L,\alpha\beta}=\mathbf P(\theta_c)\mathbf u_{L,dq}.
\tag{8.28}
$$

![8-4. ábra: Az implicit középponti Super-Twisting SMO, a Cayley-forgatás és a véges differenciás keresőtáblás fázisdetektor](<../abrak/figures/chapter8/fig_8_4_midpoint_smo_and_cayley.png>)

*8-4. ábra: (a) A simított kapcsolófüggvény és a Newton-lépés érintője. (b) A Cayley-forgatás normája és fáziseltérése. (c) Szemléltető szinuszos detektormodell $\pm 10^\circ$-os telítéssel. Nem mért és nem a keresőtáblás detektor számított karakterisztikája.*

### 8.4.2. Cayley-forgatású integrátor és egylépéses Newton–Raphson implicit megoldó

A Super-Twisting megfigyelő mindkét álló tengelyen ($x\in\{\alpha,\beta\}$) egy $\varepsilon=8{,}3\ \text{A}$ határréteg-szélességű, analitikusan differenciálható kapcsolófüggvényt ($\sigma(e_{i,x})$) és az abból felépülő implicit korrekciós függvényt ($f(e_{i,x})$) alkalmaz ($K_1=4{,}4$, $K_2=41\,441$) [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179):

$$
\begin{aligned}
\sigma(e_{i,x})&=\frac{e_{i,x}}{\sqrt{e_{i,x}^2+\varepsilon^2}},
\qquad
f(e_{i,x})=\bigl(K_1\sqrt{|e_{i,x}|}+K_2 T_s\bigr)\sigma(e_{i,x}),\\
f'(e_{i,x})&=\frac{\bigl(K_1\sqrt{|e_{i,x}|}+K_2 T_s\bigr)\bigl(1-\sigma(e_{i,x})^2\bigr)+\frac{1}{2}K_1\sqrt{|e_{i,x}|}}{\sqrt{e_{i,x}^2+\varepsilon^2}}.
\end{aligned}
\tag{8.29}
$$

Az (5.48) sebességfüggő feszültségvektorában a $\mathbf P(\theta_e)$ forgatás szerepel. Ha a feszültségvektor forgó rendszerű összetevői egy lépésen belül állandónak vehetők, az álló rendszerű változást $\dot{\mathbf z}=\omega_{\mathrm{int}}\mathbf J\mathbf z$ közelíti. E forgási részre trapézszabályt alkalmazva $(\mathbf I-\chi\mathbf J)\mathbf z_r=(\mathbf I+\chi\mathbf J)\mathbf z$ adódik, ahol $\chi=\omega_{\mathrm{int}}T_s/2$. A digitális késleltetés kompenzációja [[14]](https://doi.org/10.1109/TIE.2019.2952824) rokon célú, az integrátorállapot ilyen forgatása azonban saját levezetés. Az egyszerű explicit Euler-forgatás ($(\mathbf I+\omega_{\mathrm{int}} T_s\mathbf J)\mathbf z$) minden lépésben $\sqrt{1+(\omega_{\mathrm{int}} T_s)^2}>1$ arányban növeli a vektor hosszát, ami magas fordulatszámon ($\pm 4000\ \text{min}^{-1}$) mesterséges amplitúdónövekedést és fázishibát okozna (a 8-4. ábra (b) panelje). Ehelyett az implicit megfigyelőlépés a másodrendű, egzaktul ortogonális (normatartó, $\|\mathbf z_r\|=\|\mathbf z\|$) **Cayley-forgatást** alkalmazza $\chi=\frac{1}{2}\omega_{\mathrm{int}} T_s$ paraméterrel:

$$
\mathbf z_r
=\bigl(\mathbf I-\chi\mathbf J\bigr)^{-1}\bigl(\mathbf I+\chi\mathbf J\bigr)\mathbf z
=\frac{1}{1+\chi^2}
\begin{bmatrix}
1-\chi^2 & -2\chi\\
2\chi & 1-\chi^2
\end{bmatrix}
\mathbf z.
\tag{8.30}
$$

Normál SMO-ciklusokban a megfigyelő aktuális árammintája $\mathbf i_{\mathrm{cur}}=\mathbf i_0$, az intervallumfeszültség pedig $\bar{\mathbf u}=(1-w_u)\mathbf u_2+w_u\mathbf u_1$. Amikor azonban a koordinátor $400\ \text{min}^{-1}$ felett HFI-ből SMO-ra vált át (és az előzménytárban még legalább négy vivőlépésnyi minta található), az átadási cikluson az SMO két félperiódus átlagolásával ($\mathbf i_{\mathrm{cur}}=\frac{1}{2}(\mathbf i_0+\mathbf i_2)$ és $\bar{\mathbf u}=\frac{1}{2}[(1-w_u)(\mathbf u_2+\mathbf u_4)+w_u(\mathbf u_1+\mathbf u_3)]$) kiejti az utolsó $2{,}5\ \text{kHz}$-es HFI-vivőimpulzust. Az (5.48) áramderiváltját visszalépő Euler-különbséggel közelítve az induktív tag $\mathbf B(\hat{\mathbf i}^+-\hat{\mathbf i})$. Az ECU az ohmos esést $R_s(\hat{\mathbf i}^++\hat{\mathbf i})/2$ alakban, az ismeretlen nem-ohmos feszültséget $\mathbf z_r+\mathbf f(\mathbf e_i)$ alakban helyettesíti be. Az $\mathbf e_i=\hat{\mathbf i}^+-\mathbf i_{\mathrm{cur}}$ új áramhibára ($\hat{\mathbf i}^+-\hat{\mathbf i}=\mathbf e_i-(\hat{\mathbf i}-\mathbf i_{\mathrm{cur}})$ helyettesítéssel) felírt implicit megfigyelőegyenlet az $\mathbf A_o=\mathbf B+\frac{1}{2}R_s\mathbf I$ mátrixszal:

$$
\mathbf A_o\mathbf e_i+\mathbf f(\mathbf e_i)=\mathbf b,
\qquad
\mathbf b=\mathbf B(\hat{\mathbf i}-\mathbf i_{\mathrm{cur}})+\bar{\mathbf u}-\frac{1}{2}R_s(\hat{\mathbf i}+\mathbf i_{\mathrm{cur}})-\mathbf z_r.
\tag{8.31}
$$

A (8.31) nemlineáris $2\times 2$-es egyenletrendszer megoldását a megvalósítás két lépésben közelíti: először az $e_{i,x}=0$ körüli érintővel ($\mathbf e_i^{(0)}$ linearizált kezdőmegoldás négyzetgyökvonás nélkül), majd egyetlen $2\times 2$-es Newton–Raphson finomítással ($\mathbf H$ Jacobi-mátrixszal):

$$
\begin{aligned}
\mathbf e_i^{(0)}&=\left(\mathbf A_o+\frac{K_2 T_s}{\varepsilon}\mathbf I\right)^{-1}\mathbf b,\\
\mathbf H&=\mathbf A_o+\operatorname{diag}\!\bigl(f'(e_{i,\alpha}^{(0)}),\ f'(e_{i,\beta}^{(0)})\bigr),\\
\mathbf e_i&=\mathbf e_i^{(0)}-\mathbf H^{-1}\bigl[\mathbf A_o\mathbf e_i^{(0)}+\mathbf f(\mathbf e_i^{(0)})-\mathbf b\bigr].
\end{aligned}
\tag{8.32}
$$

Az egyetlen Newton-lépés nem garantálja a nemlineáris maradék pontos eltűnését, de mivel $f'(e_{i,x})>0$ minden $e_{i,x}$-re ($1-\sigma^2>0$, $\varepsilon>0$), a tengelyenkénti nemlineáris tag szigorúan monoton és nem okoz többértelműséget. A $K_1$ és $K_2$ erősítések hangolt, a működési tartományban állandó értékek (nincs ütemezés).

**Folytonos idejű elméleti feltétel.** A Super-Twisting algoritmus stabilitásának elégséges feltétele [[77]](https://doi.org/10.1109/TAC.2012.2186179) szerint a perturbáció deriváltjára egyenletes, ismert korlát áll fenn ($|\rho|\le\bar\rho$). A megfigyelő tengelyenként skalárisra egyszerűsített alakjában $x_1=e_{i,x}$, $x_2=(E-z)/L$, $k_1=K_1/L$, $k_2=K_2/L$, ahol $E$ az indukált feszültség egy tengelyen vett összetevője, $L$ az eredő induktivitás, a Cayley-előforgatás után pedig $\rho=(\dot{\mathbf E}-\omega_{\mathrm{int}}\mathbf J\mathbf E)/L$. A $\zeta=\bigl(\sqrt{|x_1|}\operatorname{sign}x_1,\,x_2\bigr)$ koordinátájú, [[77]](https://doi.org/10.1109/TAC.2012.2186179)-ben használt alakú, $\mathbf P_{\mathrm{ST}}=\frac{1}{2}\begin{bmatrix}4k_2+k_1^2&-k_1\\-k_1&2\end{bmatrix}$ mátrixú Lyapunov-függvény deriváltja a szerző levezetése és numerikus ellenőrzése szerint negatív, ha $\bar\rho<\bar\rho_{\mathrm{lim}}=\frac{k_1}{4}\bigl(\sqrt{k_1^2+8k_2}-k_1\bigr)$.

**Számszerű becslés.** Az $L=41\ldots85\ \mu\text{H}$ tartományban ez $\bar\rho_{\mathrm{lim}}=3{,}8\cdot10^{8}\ldots8{,}8\cdot10^{8}\ \text{A/s}^2$, azaz $\bar\rho_{\mathrm{lim}}L=32{,}3\ldots36{,}0\ \text{kV/s}$, a $K_2$ $78\ldots87\,\%$-a. A perturbáció deriváltját a $|\boldsymbol\lambda|\dot\omega_{\mathrm{int}}+\omega_{\mathrm{int}}|\boldsymbol\lambda|\Delta\omega_{\mathrm{int}}+\omega_{\mathrm{int}} U_{\mathrm{sl}}$ felső korlát becsli ($|\boldsymbol\lambda|\le21{,}3\ \text{mWb}$ a 6. fejezet fluxustérképéből, $\Delta\omega_{\mathrm{int}}/\omega_{\mathrm{int}}=5\,\%$ sebességhiba-tartalék, $U_{\mathrm{sl}}=18{,}0\ \text{V}$ pedig a $28\ \text{V}$-os közbenső körből hajtott áramtranziens induktív feszültségkorlátja). A feltétel $\dot\omega_{\mathrm{int}}\le2\cdot10^{4}\ \text{rad/s}^2$ mellett kb. $3900\ \text{min}^{-1}$-ig teljesül. A kísérleti vizsgálatok $4000\ \text{min}^{-1}$-ig terjedtek (10. fejezet). A $6000\ \text{min}^{-1}$ az SMO-PLL $\omega_{\mathrm{S,max}}$ telítési határa és tervezési felső korlát, ahol a becsült igény a határ $1{,}6$-szerese.

**Alkalmazási határ.** A levezetés folytonos idejű, ideális előjelfüggvényes, skaláris modellre szól, ezért a diszkrét megoldóra és a Cayley-integrátorra csak irányadó: nem fedi a határréteg belsejét, a tengelycsatolást, az $R_s/L$ csillapítást, a forgatótagot és a perturbáció lépcsőit. A Cayley-forgatás normatartása algebrai tulajdonság. Az így kapott $\mathbf e_i$ közelítő áramhibából fáziskésést okozó aluláteresztő szűrő ($\alpha_E$) nélkül adódnak a frissített állapotok és a megfigyelt nem-ohmos feszültségvektor ($\mathbf v_{\mathrm{obs}}$):

$$
\hat{\mathbf i}^+=\mathbf i_{\mathrm{cur}}+\mathbf e_i,
\qquad
\mathbf z^+=\mathbf z_r+K_2 T_s\boldsymbol\sigma(\mathbf e_i),
\qquad
\mathbf v_{\mathrm{obs}}=K_1\sqrt{|\mathbf e_i|}\odot\boldsymbol\sigma(\mathbf e_i)+\mathbf z^++\mathbf u_{L,\alpha\beta}.
\tag{8.33}
$$

### 8.4.3. Véges differenciás keresőtáblás fázisdetektor és PI-PLL

Ahelyett, hogy az indukált feszültséget tisztán $q$-irányúnak feltételezné (mint a kiinduló (7.33) detektor), az SMO-fázisdetektor a megfigyelt $\mathbf v_{\mathrm{obs}}$ feszültség és a középponti keresőtáblás modell $\mathbf v(\theta_c)$ predikciója közötti $\mathbf r$ reziduumot vetíti a keresőtáblás modell $\delta_s=0{,}33^\circ$ ($0{,}00576\ \text{rad}$) lépésközzel számított véges differenciás szögérzékenységi vektorára ($\mathbf s$). A (8.27) modellfeszültség elsőrendű közelítése $\mathbf v(\theta_c+\Delta\varphi)\approx\mathbf v(\theta_c)+\mathbf s\,\Delta\varphi$. A $\|\mathbf r-\mathbf s\,\Delta\varphi\|^2+10^{-6}(\Delta\varphi)^2$ kifejezést minimalizálva a telítés előtti szögkorrekció a következő projekció:

$$
\mathbf s=\frac{\mathbf v(\theta_c+\delta_s)-\mathbf v(\theta_c-\delta_s)}{2\delta_s},
\qquad
\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c),
\qquad
e_{\mathrm{S}}=\operatorname{sat}_{10^\circ}\!\left(\frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2+10^{-6}}\right).
\tag{8.34}
$$

A $\theta_c\pm\delta_s$ jelöltszögek $\sin/\cos$ értékeit a szoftver a középponti $\sin\theta_c,\cos\theta_c$ vektor egyszeri $\pm\delta_s$ elforgatásával állítja elő, külön szögvisszahajtás nélkül. A (8.34) detektor csak érvényes keresőtáblás jelöltek és $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység esetén engedélyez korrekciót, különben $e_{\mathrm{S}}=0$. Helyi megfigyelhetősége a munkaponttól és a modellhibától függ. Általános pontosság vagy $\pi$-eltolásnál garantált előjelfordítás nem következik belőle.

Az SMO-szögkövető hurok ($\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$, azaz $6000\ \text{min}^{-1}$) a radiánban értelmezett $e_{\mathrm{S}}$ szöghibából feltételes integrátortelítés-gátlással frissít:

$$
\xi_\omega^*=\operatorname{sat}_{\omega_{\mathrm{S,max}}}(\xi_\omega+55\,674\,e_{\mathrm{S}} T_s),
\qquad
c^*=\xi_\omega^*+209\,e_{\mathrm{S}},
\qquad
\mathcal A=(c^*\le\omega_{\mathrm{S,max}}\ \lor\ e_{\mathrm{S}}\le0)\land(c^*\ge-\omega_{\mathrm{S,max}}\ \lor\ e_{\mathrm{S}}\ge0),
\qquad
\xi_\omega^+=\begin{cases}\xi_\omega^*,&\mathcal A,\\\xi_\omega,&\text{különben},\end{cases}
\qquad
\omega_{\mathrm{int}}^+=\operatorname{sat}_{\omega_{\mathrm{S,max}}}(\xi_\omega^++209\,e_{\mathrm{S}}),
\qquad
\hat\theta_e^+=W\bigl(\hat\theta_e+\omega_{\mathrm{int}}^+ T_s\bigr).
\tag{8.35}
$$

A (8.35) szerinti $\omega_{\mathrm{int}}^+$ a belső szögléptetés sebessége, míg a koordinátorhoz vezetett sebességjel maga az integrátorállapot: $\hat\omega_e^+=\xi_\omega^+$. A proporcionális korrekció így közvetlenül a szögléptetést gyorsítja, a publikált sebességjelbe azonban nem visz át fázisdetektor-zajt.

---

## 8.5. Hibrid állapotgép, inaktív ági előtöltés és tranziens védelem

### 8.5.1. A nyolcállapotú koordinátor és a sebességhiszterézis

A 8-5. ábra (a) paneljén látható koordinátor egyetlen $100\ \mu\text{s}$-os ciklusban csak az egyik megfigyelőág teljes, keresőtáblákat használó számítását futtatja. A másik ág eközben állapotkövetéssel készül az átvételre [[79]](https://doi.org/10.1109/TIE.2006.870867), [[87]](https://doi.org/10.3390/electronics15163526), [[96]](https://doi.org/10.1109/TPEL.2022.3151769). A tartományválasztást a $p=4$ póluspár mellett $300\ \text{min}^{-1}$ és $400\ \text{min}^{-1}$ fordulatszámnak megfelelő villamos szögsebesség-küszöbök vezérlik:

$$
\omega_{\mathrm{low}}=125{,}66371\ \text{rad/s}\ (300\ \text{min}^{-1}),
\qquad
\omega_{\mathrm{high}}=167{,}55161\ \text{rad/s}\ (400\ \text{min}^{-1}).
\tag{8.36}
$$

Kikapcsolt állapotból az inicializálás és a kezdeti HFI-befogás következik. Ha az előző állapot SMO-követés vagy SMO-befogás volt, a rendszer $|\hat\omega_e|\ge\omega_{\mathrm{low}}$ esetén az SMO-ágon marad, és $|\hat\omega_e|<\omega_{\mathrm{low}}$ esetén vált vissza HFI-re. Más állapotokból $|\hat\omega_e|\ge\omega_{\mathrm{high}}$ és konvergált, megerősített pólusú HFI-követési állapot esetén vált SMO-ra, ahol az SMO-követésbe lépés feltétele $\|\mathbf s\|>0{,}1\ \text{V/rad}$, a telítés előtti $|e_{\mathrm{S,raw}}|\le 10^\circ$ és a telítetlen PI-PLL sebesség. Ha az SMO már elérte a konvergált SMO-követési állapotot, akkor azt mindaddig megtartja, amíg $\|\mathbf s\|>0{,}1\ \text{V/rad}$ és a sebesség nem telített, így nagy nyomatékú tranziensek alatt a $\pm 10^\circ$-os korrekciókorlát egy-egy ciklusnyi érintése nem okoz állapotpergést az SMO-követés és az SMO-befogás között. A HFI-befogásból a HFI-követésbe a (8.23) kapu 20 ciklusos ($2{,}0\ \text{ms}$) megerősítése és a 16 ciklusos pólusteszt lezárulta után lép tovább, az SMO-ról HFI-re pedig $N_{\mathrm{warm}}=8$ ciklusos ($2\times 4$ minta $=0{,}8\ \text{ms}$, az ötelemű áramtár és a négymintás válaszpuffer teljes feltöltési ideje) átváltási előtöltésen át tér vissza, míg a $>30^\circ$-os (a $\pm10^\circ$-os detektorkorlát háromszorosát meghaladó) egyciklusos SMO-szögugrás védelmi beavatkozást vált ki. A 8-1. táblázat a nyolc állapotot és a kiértékelésben használt $0\ldots7$ kódot foglalja össze.

**8-1. táblázat: A hibrid koordinátor nyolc állapota és működési szerepe.**

| Kód | Állapot | Aktív számítás | Belépési feltétel és műszaki szerep |
|:---:|:---|:---|:---|
| 0 | Inicializálás | Kezdeti állapotok felvétele | Belépés kikapcsolt állapotból áramszabályozott vagy nyílt hurkú működés kérésekor |
| 1 | HFI-befogás | HFI-becslés és SMO-előtöltés | Kezdeti tengelykövetés, $q$-tengelyi nyeregpont-kiléptetés és 16 ciklusos ($1{,}6\ \text{ms}$) $\pm\hat d$ pólusazonosítás. Még nem megerősített polaritás, $i_{d,\mathrm{ref}}=i_{q,\mathrm{ref}}=0\ \text{A}$ |
| 2 | SMO-befogás | SMO-becslés és HFI-előtöltés | Az SMO kiválasztva ($|\hat\omega_e|\ge\omega_{\mathrm{high}}$), de kezdeti konvergenciája még nem igazolt, vagy $>1200\ \text{min}^{-1}$ feletti szögugrás utáni újra-előfeszítés |
| 3 | HFI-követés | HFI-becslés és SMO-előtöltés | Megerősített polaritás, befogott és konvergált kis sebességű becslő |
| 4 | Átváltási előtöltés | HFI-becslés és SMO-előtöltés | SMO-ról HFI-re visszaváltáskor az előzménytárak és a válaszpuffer feltöltése 8 cikluson ($0{,}8\ \text{ms}$) át |
| 5 | SMO-követés | SMO-becslés és HFI-előtöltés | Konvergált nagy sebességű becslő ($\|\mathbf s\|>0{,}1\ \text{V/rad}$ és telítetlen sebesség mellett megtartva) |
| 6 | Újrazárás | Aktív ág és előtöltés | HFI-konvergencia elvesztése vagy $\le 1200\ \text{min}^{-1}$ alatti $>30^\circ$-os SMO-szögugrás |
| 7 | Kikapcsolt megfigyelő | Nincs önálló becslés | Inaktív hajtás, közvetlen PWM-vezérlés, illetve a második tekercsrendszer külön megfigyelőpéldánya |

HFI-számításkor a polaritásmegerősítés hiánya korábbi HFI-követési, átváltási előtöltési vagy újrazárási állapotból újrazárást eredményez, megerősített polaritás mellett a jelkonvergencia ($\mathcal C\lor S_f>S_{\min}$ és $\bar J<4J_{\mathrm{lock}}$) elvesztése vezet újrazáráshoz, míg nem megerősített induló polaritás esetén HFI-befogás marad aktív. Az újrazárási állapot feltételes állapot- és készültségjelzés, nem bizonyítja önmagában a fizikai szinkronvesztést.

![8-5. ábra: A 8-állapotú hibrid állapotgép és a GTM–ADC mintavételi időzítés](<../abrak/figures/chapter8/fig_8_5_state_machine_and_isr_timing.png>)

*8-5. ábra: A koordinátor állapotgépe és az időzítési modell. (a) A nyolc állapot átmeneti gráfja a $300 / 400\ \text{min}^{-1}$ hiszterézissel és a 8 ciklusos átváltási előtöltéssel. (b) A feszültségablak modelljének effektív időpontja ($56{,}8\ \mu\text{s}$) és a $w_u=0{,}568$ súlyozás. A fizikai mintavételi apertúrát az ábra nem méri.*

### 8.5.2. Inaktív ági előtöltés és ugrásvédelem

A 7.7. alfejezetben feltárt átváltási tranziensek elkerülésére az inaktív megfigyelőág belső állapota folyamatosan szinkronban marad az aktív ág elfogadott $(\hat\theta_e^+,\hat\omega_e^+)$ becslésével [[87]](https://doi.org/10.3390/electronics15163526):
1. **SMO-előtöltés HFI üzemben:** keresőtábla-kiolvasás és Newton-lépés helyett ($0\ \text{B}$ veremigénnyel) a négymintás vivőperiódus vivőmentes átlagával előfeszíti az SMO áramát és a Super-Twisting integrátorát, majd a négymintás átlag $\approx 1{,}5\,T_s$ csoportkésleltetését (8.30) szerinti Cayley-forgatással ($\chi_{\mathrm{init}}=\frac{1}{2}(1{,}5\,\hat\omega_e^+ T_s)=0{,}75\,\hat\omega_e^+ T_s$) előreforgatja az aktuális intervallum középpontjára:

$$
\hat{\mathbf i}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j,
\qquad
\mathbf z=\bigl(\mathbf I-\chi_{\mathrm{init}}\mathbf J\bigr)^{-1}\bigl(\mathbf I+\chi_{\mathrm{init}}\mathbf J\bigr)\!\left(\frac{1}{4}\sum_{j=0}^3\mathbf u_j-R_s\hat{\mathbf i}\right),
\qquad
\theta_{\mathrm{SMO}}=\hat\theta_e^+,
\qquad
\xi_{\omega,\mathrm{SMO}}=\operatorname{sat}_{\omega_{\mathrm{S,max}}}(\hat\omega_e^+).
\tag{8.37}
$$

2. **HFI-előtöltés SMO üzemben és visszaváltás:** SMO üzem alatt a HFI-vivőinjektálás kikapcsolt, a HFI szöge és sebessége az SMO kimenetét követi, miközben megőrzi a már igazolt északi pólusmegerősítést és a követési erősítési súlyt ($w=0$). Ha a fordulatszám $\omega_{\mathrm{low}}$ ($300\ \text{min}^{-1}$) alá csökken, $N_{\mathrm{warm}}=8$ ciklusos ($0{,}8\ \text{ms}$) átváltási előtöltés indul. Az első 4 ciklusban (amíg az előzménytár még vivő előtti mintákat tartalmaz) a kétjelöltes keresőtáblás prediktor nem fut, a második 4 ciklusban feltöltődik a négymintás válaszpuffer, az utolsó (8.) előtöltési cikluson pedig a tényleges 4-mintás illesztési költséggel, hibával és érzékenységgel inicializálódnak a PLL szűrői, miközben a kimeneti szög az előtöltés végéig az előrebecsült $\theta_{\mathrm{pred}}=W(\hat\theta_e+\hat\omega_e T_s)$ pályát követi.
3. **SMO szögugrás-védelem:** a koordinátor minden SMO-lépésben ellenőrzi az egy ciklus alatti szögugrást:

$$
\theta_{\mathrm{pred}}=W(\hat\theta_e+\hat\omega_e T_s),
\qquad
\Delta\theta_{\mathrm{jump}}=\bigl|W_\pi(\theta_{\mathrm{SMO}}^+-\theta_{\mathrm{pred}})\bigr|.
\tag{8.38}
$$

Ha $\Delta\theta_{\mathrm{jump}} > 30{,}0^\circ$ ($0{,}5236\ \text{rad}$, vagy a becslés nem véges), a koordinátor elveti az ugrást és visszaállítja a $\theta_{\mathrm{pred}}$ szöget: a HFI sebességhatárán belül ($|\hat\omega_e|\le 3\omega_{\mathrm{high}}=1200\ \text{min}^{-1}$) 7 ciklusos HFI-újrazárási előtöltést indít, míg $1200\ \text{min}^{-1}$ felett a (8.37) szerinti vivőmentes előtöltéssel újra-előfeszíti az SMO-t az előrejelzett szögön és SMO-befogási állapotban marad (elkerülve a sebesség $1200\ \text{min}^{-1}$-re történő mesterséges csonkolását).

A végleges beágyazott konfiguráció fő kalibrációs paramétereit a 12-2. táblázat, a $100\ \mu\text{s}$-os megszakítási ciklus hívási sorrendjét a 12-3. táblázat adja.

A megfigyelő a már tárolt feszültség- és áramelőzményeket használja, az ugyanebben a megszakításban később kiadott és rögzített $\mathbf u_0$ feszültség pedig a következő kiértékelések előzménye lesz. A mezőorientált szabályozás (FOC) számára a 3. lépésben átvett szög a cikluskezdeti pillanatképből származik, nem a 4. lépésben frissített állapot azonnali visszacsatolása, ezért a 8-1. ábra jelúti nyilai és a táblázat sorrendje nem felcserélhetők.

---

## 8.6. Tervezési válaszok a kiinduló korlátokra

A 12-4. táblázat a tizenkét kiinduló korlátot öt csoportba rendezi, az egyenkénti hivatkozások pedig a 12-4. és 12-5. táblázatban szerepelnek.

**8-2. táblázat: A kiinduló korlátok, a rájuk adott tervezési válasz és a bizonyíték összevetése.**

| Korlát (12-4. táblázat sorszáma) | Válasz | Bizonyíték | Az igazolás határa |
|:---|:---|:---|:---|
| 1–3. A HFI-fázishiba diagonális modellje, izotróp zárás, kereszttelítődés | Teljes $2\times2$-es induktivitásmátrix, érzékenységi kapu, közös középponti hatodik harmonikus | 9.6.2., 9.6.4. és 9.6.6. alfejezet: mért táblák, párosított perturbáció, próbapadi harmonikus-összevetés | Véges mintájú ellenőrzés, a költségkülönbség egyes munkapontokon nem egyértelmű |
| 4. Pólus-kétértelműség és $q$-tengelyi nyeregpont | ECU: $\pm 45^\circ$-os nyeregpont-kiléptetés, 16 ciklusos $\pm\hat d$ impulzus, fésűszűrt energiaarány. MIL: 24 jelöltes pásztázás, költségellenőrzés | 10.5. alfejezet (próbapad, 48/48 és 35/35 indítás az impulzusra) és 9.6.2. alfejezet (MIL, 16/16 kezdőszög a költségellenőrzésre) | Rögzített kezdőszög-rács, a két eredmény különböző módszerre vonatkozik |
| 5–9. Az SMO modellje, ellenállása, feszültségbemenete és integrátora | Átlagos áramfüggő fluxus- és induktivitástáblák, $0{,}25$-ös forgórendszerbeli deriváltcsillapítás, $R_\Sigma(T)$, Cayley-forgatású implicit megfigyelő | 9.6.3–9.6.4. és 10.2–10.4. alfejezet: átváltási és rögzített SMO-futások $\pm 4000\ \text{min}^{-1}$-ig | Az egyes modellösszetevők hatása nincs külön szétválasztva |
| 10–11. Az átváltás időzítőre épülő kialakítása | Nyolcállapotú koordinátor, előtöltések, átadási vivőkioltás, ugrásvédelem | 9.6.3. és 10.2–10.4. alfejezet: zavarpróbák és próbapadi trajektóriák | Teljes megszakítás legrosszabb futásideje nincs meghatározva |
| 12. Időzítési kétértelműség | Cikluskezdeti pillanatkép, rögzített hívási sorrend | 12-3. táblázat és 10.2. alfejezet | A mérés és az objektumfájlok verzióazonossága közvetett |


**Korlátok.** Az eredmények az egyes vizsgálatok érvényességi körén belül értékelhetők (9–10. fejezet). A kalibrált szögtagok, a $g_6$, a $\phi_6$, a $w_{Id}$ tartományparaméterei, a küszöbök és az erősítések empirikus illesztésűek. Teljes értékkészletüket a 8-3. táblázat, illetve a 12.2. függelék közli. A hangolás az első mérési sorozat alapfelvételein történt, a rögzített paraméterek ellenőrzését a $100\ \mu\text{s}$-os ellenőrző méréssorozatok és az öt próbapadi EPS-kormányzási profil (10.2–10.5. alfejezet) adja. Nem bizonyított a szögtagok fizikai mechanizmusa, a fluxustérkép egzakt Jacobi-mátrixával való azonosság, a prediktor simasága és a megfigyelő teljes üzemi tartományú stabilitása.

**8-3. táblázat: A hangolási küszöbök és paraméterek összefoglalása.**

| Paraméter | Érték | Szerep, ok | Pont |
|:---|:---|:---|:---|
| Sebességhiszterézis | $300\ /\ 400\ \text{min}^{-1}$ | HFI $\leftrightarrow$ SMO váltási határok az ismételt kapcsolgatás ellen | 8.5.1. |
| Átváltási előtöltés, ugrásküszöb | $N_{\mathrm{warm}}=8$ ($0{,}8\ \text{ms}$), $30^\circ$ | Előzménytár-feltöltés visszaváltáskor, $>30^\circ$ SMO-ugrásnál védelmi újra-előfeszítés | 8.5.2. |
| Pólusimpulzus és fordítási küszöb | 16 ciklus ($1{,}6\ \text{ms}$), $h<-0{,}004\,b$ | Bipoláris $\pm\hat d$ impulzus és energiaarány-aszimmetria a $180^\circ$-os átfordításhoz | 8.3.4. |
| Ellenpólus-összevetés, zárolás (MIL) | $C_{\mathrm p}<1{,}0$, $C_{\mathrm o}<0{,}5\,C_{\mathrm p}$, $\bar J<0{,}005$ | Pásztázás utáni átfordítás és gyűjtési mód lezárása (MIL) | 8.3.4. |
| Érzékenységi kapu és normálás | $S_{\min}=0{,}12$, $S_{\mathrm{lim}}=0{,}70$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$ | $S_{\min}$ alatt $e=0$, felette a hibajel és a minőségi mutató normálása | 8.3.3. |
| Minőségi kapu és nyeregpont-lépés | $0{,}015/0{,}105$ (hiba), $0{,}028/0{,}112$ (költség), $\pm 45^\circ$ | Hiszterézises zárolás és $q$-tengelyi nyeregpont-kiléptetés ($>3{,}5\,J_{\mathrm{lock}}$) | 8.3.3. |
| HFI-PLL erősítések és átmenet | $K_P=220/400$, $K_I=15\,000/35\,000$, $K_A=10\,000$, $10\ \text{ms}$ | Érzékenységgel skálázott harmadrendű hurok, $w_{\mathrm{eff}}$ és $w_{\mathrm{dyn}}$ irányváltási erősítéssel | 8.3.3. |
| Super-Twisting erősítések | $K_1=4{,}4$, $K_2=41\,441$, $\varepsilon=8{,}3\ \text{A}$ | Állandó, hangolt értékek, simított határréteggel és Cayley-forgatással | 8.4.2. |
| SMO fázisdetektor | $\|\mathbf s\|>0{,}1\ \text{V/rad}$, $\delta_s=0{,}33^\circ$, $\pm10^\circ$ telítés | Korrekció megfelelő érzékenységnél, $0{,}25$-ös forgórendszerbeli deriváltcsillapítással | 8.4.1., 8.4.3. |
| SMO-PLL | $K_{P,\mathrm{S}}=209\ \text{s}^{-1}$, $K_{I,\mathrm{S}}=55\,674\ \text{s}^{-2}$, $\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$ | Szögkövetés integrátortelítés-gátlással, $6000\ \text{min}^{-1}$ sebességkorláttal | 8.4.3. |


---

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarron és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[73]](https://doi.org/10.1109/TIA.2004.840978)** Y.-S. Jeong, R. D. Lorenz, T. M. Jahns és S.-K. Sul: „Initial rotor position estimation of an interior permanent-magnet synchronous machine using carrier-frequency injection methods”. *IEEE Transactions on Industry Applications*, 41(1), 38–45, 2005, doi: [10.1109/TIA.2004.840978](https://doi.org/10.1109/TIA.2004.840978).
* **[[75]](https://doi.org/10.1109/41.184818)** V. I. Utkin: „Sliding mode control design principles and applications to electric drives”. *IEEE Transactions on Industrial Electronics*, 40(1), 23–36, 1993, doi: [10.1109/41.184818](https://doi.org/10.1109/41.184818).
* **[[76]](https://doi.org/10.1080/00207179308923053)** A. Levant: „Sliding order and sliding accuracy in sliding mode control”. *International Journal of Control*, 58(6), 1247–1263, 1993, doi: [10.1080/00207179308923053](https://doi.org/10.1080/00207179308923053).
* **[[77]](https://doi.org/10.1109/TAC.2012.2186179)** J. A. Moreno és M. Osorio: „Strict Lyapunov Functions for the Super-Twisting Algorithm”. *IEEE Transactions on Automatic Control*, 57(4), 1035–1040, 2012, doi: [10.1109/TAC.2012.2186179](https://doi.org/10.1109/TAC.2012.2186179).
* **[[79]](https://doi.org/10.1109/TIE.2006.870867)** C. Silva, G. M. Asher és M. Sumner: „Hybrid rotor position observer for wide speed-range sensorless PM motor drives including zero speed”. *IEEE Transactions on Industrial Electronics*, 53(2), 373–378, 2006, doi: [10.1109/TIE.2006.870867](https://doi.org/10.1109/TIE.2006.870867).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu és S. Vazquez: „Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”. *Electronics*, 15(16), 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).
* **[[88]](https://doi.org/10.1109/TIA.2008.921418)** J. Holtz: „Acquisition of Position Error and Magnet Polarity for Sensorless Control of PM Synchronous Machines”. *IEEE Transactions on Industry Applications*, 44(4), 1172–1180, 2008, doi: [10.1109/TIA.2008.921418](https://doi.org/10.1109/TIA.2008.921418).
* **[[96]](https://doi.org/10.1109/TPEL.2022.3151769)** X. Wu, T. Wu, S. Huang, W. Pan, M. Lyu, Y. He és H. Cui: „Hybrid Position Estimation Strategy With a Smooth Transition for IPMSM Sensorless Drives in the Wide Speed Range”. *IEEE Transactions on Power Electronics*, 37(7), 7916–7927, 2022, doi: [10.1109/TPEL.2022.3151769](https://doi.org/10.1109/TPEL.2022.3151769).
* **[[100]](https://doi.org/10.1109/TIE.2019.2921289)** Y. Wang, Y. Xu és J. Zou: „ILC-Based Voltage Compensation Method for PMSM Sensorless Control Considering Inverter Nonlinearity and Sampling Current DC Bias”. *IEEE Transactions on Industrial Electronics*, 67(7), 5980–5989, 2020, doi: [10.1109/TIE.2019.2921289](https://doi.org/10.1109/TIE.2019.2921289).
