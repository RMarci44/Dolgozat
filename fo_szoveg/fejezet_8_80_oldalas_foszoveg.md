# 8. A teljes fluxustérképre épülő szenzor nélküli helyzetbecslő

A 7. fejezet szerint a kiinduló szenzor nélküli becslő mindkét sebességtartományban egyszerűsített mágneses motorleírásra támaszkodott. A kis sebességű nagyfrekvenciás feszültséginjektálás (HFI) a kereszttelítődést elhanyagoló diagonális induktivitás-feltevéssel képezte a fázishibát, a főtengely elfordulását pedig utólagos, nyílt hurkú szögkorrekcióval vette figyelembe. A nagy sebességű Super-Twisting csúszómód megfigyelő (SMO) a kiterjesztett indukált feszültség (EEMF) egyenletébe munkaponti skalár induktivitásokat helyettesített, a térvektoros impulzusszélesség-moduláció (SVPWM) előtti feszültségparanccsal és fáziskésést okozó belső szűrővel. Ez a detektormeredekség munkapontfüggő előjelváltását, izotróp tartománybeli téves zárást, maradó szöghibát, polaritás-kétértelműséget, valamint átváltási és mintavételi inkonzisztenciát okozott.

A továbbfejlesztett architektúra az 5. fejezet motorleírására és a 6. fejezetben azonosított keresőtáblákra épül [[23]](https://doi.org/10.1109/TIA.2006.882646), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[63]](https://doi.org/10.1109/TIA.2013.2258876). A HFI prediktor kalibrált induktivitástenzort és közös középszögű hatodik harmonikus korrekciót használ, míg az SMO az átlagos keresőtáblás értékekkel dolgozik. A két ágat közös koordinátor, holtidő-kompenzált feszültség-rekonstrukció és vivőkioltó szűrő kapcsolja össze.

**Saját hozzájárulás és ciklusfelépítés.** A kiinduló becslőt a 7. fejezet írja le. A jelen fejezetben bemutatott teljes fluxustérképes HFI- és SMO-modell, az indulási pólusazonosítás, a nyolcállapotú hibrid koordinátor, az inaktív ági előtöltés, a holtidő-kompenzált feszültségrekonstrukció és a ciklusszintű időzítés a szerző saját kidolgozása (a szakirodalmi elemeket hivatkozások jelölik). A szoftveres modell a hurokban (MIL) szimulációs modell és az elektronikus vezérlőegység (ECU) kódja közötti eltéréseket a 12-6. táblázat adja, a 9. fejezet MIL-eredményei csak az ott vizsgált változatra vonatkoznak. A $100\ \mu\text{s}$-os megszakítási ciklus lépéseit (az áramok és a referencia-szögminta beolvasása, cikluskezdeti pillanatkép, az aktív becslő és az inaktív ág előtöltésének frissítése, vivőkioltás, szabályozás, a vivő és a pólusimpulzus hozzáadása, a kapocsfeszültség visszaszámítása) a 12-3. táblázat adja.

---

## 8.1. A teljes fluxustérképre épülő közös motorleírás és keresőtábla-konvenció

### 8.1.1. Koordináták, forgási fluxusvektor és differenciális induktivitás tenzor

Az álló $\alpha\beta$ és a szinkron forgó $dq$ koordináta-rendszerek közötti kapcsolatot az (5.17) összefüggéssel megegyező ortogonális forgatómátrix és a $\pi/2$ szögű elforgatás mátrixa írja le. Bármely $\theta$ villamos szögjelöltre:

$$
\mathbf R(\theta)=
\begin{bmatrix}
\cos\theta & -\sin\theta\\
\sin\theta & \cos\theta
\end{bmatrix},
\qquad
\mathbf J=
\begin{bmatrix}
0 & -1\\
1 & 0
\end{bmatrix},
\qquad
\mathbf x_{\alpha\beta}=\mathbf R(\theta)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf R(\theta)^T\mathbf x_{\alpha\beta}.
\tag{8.1}
$$

A $T_s=100\ \mu\text{s}$ lépésközű diszkrét megvalósításban a szögváltozók visszahajtását két operátor végzi. A $W(x)$ függvény a szöget a $[0;2\pi)$ intervallumba, a $W_\pi(x)$ függvény pedig a szögkülönbségeket a $[-\pi;\pi]$ tartományba képezi le, míg a $\operatorname{sat}_b(x)=\min(b,\max(-b,x))$ jelölés a szimmetrikus telítési korlátozást adja meg.

A 6. fejezetben azonosított keresőtáblák az $\mathbf i_{dq}=[i_d,i_q]^T$ áramvektor függvényében tárolják a mágneses jellemzőket egy $18\times 27$ rácspontból álló tartományon ($i_d\in[-260;+80]\ \text{A}$, $i_q\in[-260;+260]\ \text{A}$, $20\ \text{A}$ lépésközzel). A $\boldsymbol\lambda_{dq}=[\lambda_d,\lambda_q]^T$ jelöli a fluxuskapcsolódást. Ebből képezhető a $\boldsymbol\lambda^\perp=\mathbf J\boldsymbol\lambda_{dq}$ forgási fluxusvektor és az egzakt differenciális Jacobi-mátrix:

$$
\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta)=
\begin{bmatrix}
\lambda^\perp_D\\
\lambda^\perp_Q
\end{bmatrix}
=
\begin{bmatrix}
-\lambda_q(\mathbf i_{dq},\theta)\\
\lambda_d(\mathbf i_{dq},\theta)
\end{bmatrix},
\qquad
\mathbf L_{\mathrm{ex}}(\mathbf i_{dq},\theta)=
\begin{bmatrix}
L_{dd} & L_{dq}\\
L_{qd} & L_{qq}
\end{bmatrix}
=\frac{\partial(\lambda_d,\lambda_q)}{\partial(i_d,i_q)}.
\tag{8.2}
$$

A teljes fizikai egyenlet szögfüggő fluxusnál $d\boldsymbol\lambda_{dq}/dt=\mathbf L_{\mathrm{ex}}\dot{\mathbf i}_{dq}+\omega\partial\boldsymbol\lambda_{dq}/\partial\theta$ szerint további szögderiváltat is tartalmaz, az $\omega\boldsymbol\lambda^\perp$ forgási tag mellett [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). A megvalósításban használt $\mathbf L$ szimmetrizált, áramfüggően forgatott, kalibrált közelítés. A HFI a harmonikust a középszögön rögzíti. Az inverzképzést az alábbi determinánskapu védi:

$$
D=\det\mathbf L=L_{dd}L_{qq}-L_{dq}L_{qd},
\qquad
D > D_{\min}=10^{-10}\ \text{H}^2.
\tag{8.3}
$$

Amennyiben egy jelölt munkapontban a (8.3) feltétel sérül, vagy az áramvektor kilép a táblázat értelmezési tartományából, a megfigyelő az adott jelöltet érvénytelennek minősíti.

### 8.1.2. Kereszttag-szimmetrizálás és nagyfrekvenciás hasonlósági forgatás

A 6.6. alfejezet mérési eredményei szerint a forgó mérési eljárással azonosított nyers átlagos differenciális induktivitástáblákban az $\bar L_{dq}$ és $\bar L_{qd}$ kereszttagok között szisztematikus különbség jelentkezett. Ez a (6.43) feltételes diagnosztikai értelmezésében összeegyeztethető az ohmos és inverteres feszültségmodell maradó eltérésével. Konzervatív mágneses koenergia-függvény ($W_{\mathrm{co}}(i_d,i_q)$) esetén azonban a Schwarz-tétel értelmében a kereszttagoknak meg kell egyezniük ($L_{dq}=\partial^2 W_{\mathrm{co}}/\partial i_d\partial i_q=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538), [[57]](https://doi.org/10.1109/CDC.2014.7040330). A nyers $d$-irányú fluxustábla lokális görbületéhez, illetve a $2{,}5\ \text{kHz}$-es HFI-vivőfrekvencián feltételezett vaslemezbeli örvényáramú árnyékoláshoz kapcsolt fizikai értelmezés független frekvenciafüggő mérésre váró hipotézis.

A táblázati előfeldolgozás a nyers átlagos differenciális induktivitásokra ($L_{dd,0}$, $L_{dq,0}$, $L_{qd,0}$, $L_{qq,0}$) ezért sima mezőgyengítési súlyfüggvényt ($w_{Id}$) alkalmaz, amely az üzemi tartományban ($i_d > -150\ \text{A}$) egységnyihez közeli, a szélső peremtartományon pedig zérushoz tart:

$$
w_{Id}(i_d)=\frac{1}{2}\left[1+\tanh\!\left(\frac{i_d+180\ \text{A}}{10\ \text{A}}\right)\right],
\qquad
L_{dq,\mathrm{sym}}=L_{qd,\mathrm{sym}}
=L_{dq,0}+w_{Id}\frac{L_{qd,0}-L_{dq,0}}{2}.
\tag{8.4}
$$

A szimmetrizált tenzor főtengelyének nagyfrekvenciás korrekcióját két empirikus kompenzációs szögtag összege írja le: az $i_q=0\ \text{A}$ környezetére lokalizált $\alpha_{\mathrm{bump}}(i_d,i_q)$, valamint a nagyáramú tartományban alkalmazott $\alpha_{\mathrm{eddy}}(i_d,i_q)$ szögforgatás. A két tag, a $g_6$, a $\phi_6$ és a (8.23)–(8.24) küszöbei empirikusan illesztettek:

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

Az átlagos differenciális induktivitás tenzor kalibrált alakját az $\alpha(i_d,i_q)$ szöggel végrehajtott ortogonális hasonlósági transzformáció állítja elő:

$$
\mathbf L_{\mathrm{mean}}(\mathbf i_{dq})
=\mathbf R\bigl(\alpha(i_d,i_q)\bigr)^T
\begin{bmatrix}
L_{dd,0} & L_{dq,\mathrm{sym}}\\
L_{qd,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}
\mathbf R\bigl(\alpha(i_d,i_q)\bigr).
\tag{8.6}
$$

Mivel $\mathbf R(\alpha)$ ortogonális mátrix, a (8.6) transzformáció azonos adatsoron megőrzi a tenzor nyomát, determinánsát és sajátértékeit. A 8-2. ábra (a) és (b) panelje az $i_d=0\ \text{A}$ metszeten szemlélteti a kalibrált keresőtáblát és a visszaforgatással rekonstruált illusztrációt: $i_d=0,\ i_q=0\ \text{A}$ munkapontban $L_{dd}=46{,}66\ \mu\text{H}$ és $L_{qq}=84{,}13\ \mu\text{H}$, míg $i_q=140\ \text{A}$ terhelésnél $L_{dd}=52{,}73\ \mu\text{H}$, $L_{qq}=41{,}32\ \mu\text{H}$ és $L_{dq}=L_{qd}=-20{,}17\ \mu\text{H}$ (nyom $94{,}05\ \mu\text{H}$, determináns kb. $1772\ \mu\text{H}^2$, a 7.7. alfejezet referencia-bejárásával való összevetést és a $(0,\pm160\ \text{A})$ szomszédsági interpoláció hatását a 7.7. alfejezet részletezi).

![8-1. ábra: A teljes fluxustérképre épülő szenzor nélküli szabályozási architektúra és jelút](<../abrak/figures/chapter8/fig_8_1_full_lut_architecture.png>)

*8-1. ábra: A kéttekercselésű, az első tekercsrendszerből számolt és a második által követett teljes fluxustérképes becslés adatfolyama. A nyilak a ciklusok között továbbadott tárolt jeleket is tartalmazzák, nem egyetlen megszakítás hívási sorrendjét ábrázolják (azt a 12-3. táblázat adja).*

### 8.1.3. Közös középszögű hatodik térbeli felharmonikus kompenzáció

A 6.4. alfejezetben a $h\in\{2,4,6\}$ térbeli felharmonikus rendek együtthatói is azonosításra kerültek. Szimmetrikus, csillagba kötött háromfázisú állandómágneses szinkronmotorban az állórész ötödik és hetedik térbeli mezőfelharmonikusa a szinkron forgó $dq$ koordináta-rendszerben hatodik rendű ($6\theta_e$) fluxus- és induktivitás-ingadozásként jelenik meg. A 12 állórészhoronnyal (24 tekercsoldallal) és 8 pólussal ($p=4$, a 12 és 8 legkisebb közös többszörösének $p$-ed része $6$ horonyperiódus/villamos periódus) rendelkező vizsgált gépben ez adja a mágneses anizotrópia domináns szögfüggő összetevőjét (a próbapadi szöghiba-hullámzás energiájának $88\ldots96\%$-át). A hatodik rendű differenciális induktivitás-járulékok ($\mathbf H_{A6},\mathbf H_{B6}$) szimmetrizálása és az átlagos tenzorral azonos $\alpha(i_d,i_q)$ szöggel történő elforgatása után a nagyfrekvenciás fázis ($\phi_6$) és telítési skálatényező ($g_6$) illesztése a következő alakot ölti:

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

Külön szögjelöltes harmonikuskiértékelés esetén a hatszoros szögfrekvenciájú tag is befolyásolja a jelöltek különbségét. A megvalósítás ezért mindkét szögjelöltben a saját átlagáramán olvassa ki az átlagos táblát, de ugyanazt a középszögben és középponti áramon kiértékelt hatodik felharmonikus korrekciót adja hozzá:

$$
(\boldsymbol\lambda^\perp,\mathbf L)_\pm
=(\boldsymbol\lambda^\perp,\mathbf L)_{\mathrm{mean}}\bigl(\bar{\mathbf i}_{dq,\pm}\bigr)
+\bigl(\Delta\boldsymbol\lambda^\perp_6(\bar{\mathbf i}_{dq,c},6\theta_c),\ \Delta\mathbf L_6(\bar{\mathbf i}_{dq,c},6\theta_c)\bigr).
\tag{8.8}
$$

A 8-2. ábra (c) panelje rögzített alapérzékenységű, zárt képletű szemléltetést mutat, nem mérést és nem keresőtáblás predikciót.

![8-2. ábra: A differenciális induktivitás tenzor szimmetrizálása, 2,5 kHz-es forgatása és a közös középszögű H6 korrekció](<../abrak/figures/chapter8/fig_8_2_lut_symmetrization_and_h6.png>)

*8-2. ábra: (a) A kalibrált keresőtábla és a visszaforgatással rekonstruált illusztráció. (b) A kalibráció forgatási szögei. (c) Zárt képletű szemléltetés külön és közös harmonikuskiértékeléshez, rögzített alapérzékenységgel ($0{,}544$). Nem mért görbe és nem a keresőtáblás prediktor számított karakterisztikája, csak a hatodik harmonikus aránya származik a keresőtáblából.*

A tárolt átlagos és felharmonikus differenciális induktivitástáblák bilineáris interpolációjának numerikus ellenőrzése $35\times53$ árampáron és $5^\circ$-os lépéssel $72$ villamos szögön összesen $133\,560$ tenzort értékelt ki: a legkisebb szinguláris érték $8{,}47\ \mu\text{H}$, a legnagyobb kettes normájú kondíciószám $7{,}53$, a szimmetrikus rész legkisebb sajátértéke $8{,}46\ \mu\text{H}$ volt, nempozitív érték nélkül. Ez a konkrét táblaváltozat véges mintájú ellenőrzése (12.2. függelék), nem folytonos tartománybeli pozitívdefinitség- vagy integrálhatóság-bizonyítás.

---

## 8.2. A végrehajtási keret, jelút és feszültségrekonstrukció

### 8.2.1. Kéttekercselésű szinkronizáció és cikluskezdeti pillanatkép

A két háromfázisú tekercsrendszer szabályozása egymás után fut le minden $T_s=100\ \mu\text{s}$-os ciklusban. A helyzetbecslő csak az első tekercsrendszer jeleiből számol, a közös állapotot, szöget és sebességet egyetlen koordinátor frissíti, a második tekercsrendszer követőként használja az eredményt. A ciklus elején mindkét szabályozó azonos időponthoz tartozó pillanatképet kap, a második tekercsrendszer szögét pedig a rögzített $\Delta\theta_{\mathrm{winding}}$ tekercseltolás adja:

$$
\theta_{H2}=W\bigl(\theta_{H1}+\Delta\theta_{\mathrm{winding}}\bigr),
\qquad
\omega_{H2}=\omega_{H1}.
\tag{8.9}
$$

A koordinátor az első tekercsrendszer álló koordináta-rendszerbeli áram- és feszültségmintáit két ötelemű előzménytárban tartja. Az $\mathbf i_0,\mathbf i_1,\dots,\mathbf i_4$ és $\mathbf u_0,\mathbf u_1,\dots,\mathbf u_4$ sorozatokban a $j=0$ index mindig a legfrissebb mintát jelöli.

### 8.2.2. Kétpontos vivőkioltó szűrő az áramszabályozó előtt

Aktív HFI üzemben az $f_c=2{,}5\ \text{kHz}$ frekvenciájú ($T_c=4T_s=400\ \mu\text{s}$ periódusidejű) forgó feszültségvivő nagyfrekvenciás áramválaszt hoz létre a mért fázisáramokban. Ha ez a vivőáram közvetlenül bekerül a $d$ és $q$ tengelyű arányos-integráló (PI) áramszabályozókba, jelentős, $2{,}5\ \text{kHz}$-es feszültséghullámosságot kelt az $\mathbf u_{dq}^*$ parancsban. Mivel a négylépéses forgó vivő két mintával ($2T_s=200\ \mu\text{s}=\frac{1}{2}T_c$) eltolt értékei pontosan ellentétes előjelűek ($\mathbf u_{\mathrm{HFI},k}+\mathbf u_{\mathrm{HFI},k-2}=\mathbf 0$), a vivőkioltó szűrés egy kétpontos, tisztán véges impulzusválaszú (FIR) fésűszűrővel csillapítja a vivőáram összetevőjét (befejezett előtöltés és legalább 3 injektálási lépés után):

$$
\mathbf i_{\mathrm{clean}}=\frac{\mathbf i_0+\mathbf i_2}{2},
\qquad
H_1(z)=\frac{1+z^{-2}}{2}.
\tag{8.10}
$$

A $H_1(z)$ szűrő mindkét pólusa a $z=0$ origóban helyezkedik el, átvitele $f_c=2{,}5\ \text{kHz}$-en ($\omega T_s=\pi/2$) pontosan zérus ($|H_1(e^{j\pi/2})|=|\cos(\pi/2)|=0$): az ideális, állandósult vivőt kioltja, de változó amplitúdójú vagy fázisú áramválaszból maradhat vivőösszetevő. A célhardveres megvalósításban a $d$ és $q$ tengelyű PI áramszabályozók a teljes áramtartományban a vivőre szűrt $\mathbf i_{\mathrm{clean}}$ áramot kapják, míg a MIL-változatban kis és közepes terhelésen ($\|\mathbf i_{\mathrm{ref}}\|\le 45\ \text{A}$) a szűrt $\mathbf i_{\mathrm{clean}}$, nagy áramoknál ($\|\mathbf i_{\mathrm{ref}}\|\ge 90\ \text{A}$) pedig fokozatos átmenettel a nyers $\mathbf i_0$ áram jut a szabályozóra.

### 8.2.3. Kapocsfeszültség-rekonstrukció és időbeli feszültség-súlyozás

A 7.7. alfejezet feszültségmodell-eltérésének csökkentésére a megfigyelők a végső, korlátozott $d_x\in[0;1]$ ($x\in\{A,B,C\}$) kitöltési tényezőkből visszaszámított kapocsfeszültséget használják, a holtidő-torzítás online kompenzálásának elvét követve [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[26]](https://doi.org/10.1109/63.486169). A visszaszámítás saját megoldás, a hivatkozások csak a kompenzálás elvét adják. Az inverter nemlinearitása és az áramminta egyenáramú eltolódása torzítja a becsült indukált feszültséget, ami helyzetbecslési hibát okoz. Ezt iteratív tanuláson alapuló, táblázatban tárolt előrecsatolt feszültségkompenzációval csökkentették [[100]](https://doi.org/10.1109/TIE.2019.2921289). A kapocsfeszültség-rekonstrukció először a vivőre szűrt $\mathbf i_{\mathrm{clean}}=[i_{\alpha,\mathrm{clean}},i_{\beta,\mathrm{clean}}]^T$ áramból inverz Clarke-transzformációval előállítja a három fázisáramot, majd figyelembe veszi az inverter $D_{\mathrm{dead}}$ relatív holtidejét, és eltávolítja a közös módusú feszültségösszetevőt:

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
u_x = U_{\mathrm{dc}}(\tilde d_x-\bar d).
\end{aligned}
\tag{8.11}
$$

A $g(x)$ függvény a hiperbolikus tangens korlátos racionális közelítése, alakja eltér az egzakt $\tanh(x)$ függvénytől. Itt $D_{\mathrm{dead}}=2t_d/T_s=0{,}02425$ ($t_d\approx 1{,}21\ldots 1{,}25\ \mu\text{s}$ félhíd-holtidő a $100\ \mu\text{s}$-os periódusban), a $0{,}2\ \text{A}^{-1}$ együttható pedig az $I_{\mathrm{slope}}=5{,}0\ \text{A}$ kommutációs áramküszöb reciproka (9.6.1. alfejezet). A (8.11) szerinti $u_A,u_B,u_C$ fázisfeszültség-becslések Clarke-transzformáltja felülírja a feszültségelőzménytár legfrissebb $\mathbf u_0$ elemét, így a megfigyelő bemenete figyelembe veszi a kiadott vivőimpulzust, az impulzusszélesség-moduláció (PWM) telítését és a holtidő-torzítás modelljét [[33]](https://doi.org/10.1109/TIA.2005.844411).

A valós mikrokontrollerben az általános időzítő modul (GTM) a fázisáramok analóg-digitális (ADC) átalakítását a $100\ \mu\text{s}$-os PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja el. A korábbi időzítési modell további körülbelül $5{,}0\ \mu\text{s}$ analóg szűrési és átalakítási késleltetéssel, így $56{,}8\ \mu\text{s}$ effektív időponttal számol, ami nem azonos a fizikai mintavételi apertúra független mérésével (10.1. alfejezet). A 8-5. ábra (b) paneljén szemléltetett közelítésben az integrálási ablak $43{,}2\%$-ban a korábbi $\mathbf u_{m+1}$, és $56{,}8\%$-ban az újabb $\mathbf u_m$ PWM-feszültségvektort tartalmazza. Ennek megfelelően mind a HFI, mind az SMO az $m$-edik intervallum effektív kapocsfeszültségét $w_u=0{,}568$ súlyozással becsüli:

$$
\bar{\mathbf u}_m=(1-w_u)\mathbf u_{m+1}+w_u\mathbf u_m,
\qquad
w_u=0{,}568.
\tag{8.12}
$$

A fizikai szenzorhoz viszonyított diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$) képzésekor ugyanígy figyelembe kell venni a $0{,}5\,T_s=50\ \mu\text{s}$ predikciós fázissietést és a referencia-szögszenzor $1{,}0\,T_s=100\ \mu\text{s}$-os soros perifériás illesztőn (SPI) keresztüli kiolvasási késleltetését:

$$
\Delta\theta_{\mathrm{diag}}
=W_\pi\!\left(\theta^+-1{,}5\,\omega^+ T_s-W(\theta_{\mathrm{sensor}})\right).
\tag{8.13}
$$

---

## 8.3. A kis sebességű ág: teljes fluxustérképes nagyfrekvenciás injektálás

### 8.3.1. Forgó vivőinjektálás, bipoláris pólusimpulzus és harmadik differencia demoduláció

A kis sebességű ág az álló $\alpha\beta$ koordináta-rendszerben egy négylépéses, $-2{,}5\ \text{kHz}$ alapfrekvenciájú forgó feszültségvektort injektál [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552). A $k$-adik ciklusban kiadott vivővektor:

$$
\mathbf u_{\mathrm{HFI},k}=A_{\mathrm{eff}}\,\mathbf s_{k\bmod 4},
\qquad
(\mathbf s_0,\mathbf s_1,\mathbf s_2,\mathbf s_3)
=(-\mathbf e_\beta,\ -\mathbf e_\alpha,\ +\mathbf e_\beta,\ +\mathbf e_\alpha),
\tag{8.14}
$$

ahol $A=5{,}0\ \text{V}$ a névleges injektálási amplitúdó, $\mathbf e_\alpha=[1;0]^T$ és $\mathbf e_\beta=[0;1]^T$. A bekapcsolási egyenáramú eltolódás elkerülésére a megvalósítás az első két ortogonális lépésben ($k=0,1$) fél amplitúdót ($A_{\mathrm{eff}}=A/2=2{,}5\ \text{V}$), a harmadik lépéstől ($k\ge 2$) pedig teljes amplitúdót ($A_{\mathrm{eff}}=A=5{,}0\ \text{V}$) alkalmaz, így a nagyfrekvenciás áramválasz tranziens ugrás nélkül közvetlenül a szimmetrikus $\pm\Delta i/2$ állandósult ciklusba lép be.

Induláskor vagy újrazáráskor még nem megerősített polaritás esetén, miután a nagyfrekvenciás szögkövető fáziszárt hurok (PLL) befogta a mágneses tengelyt, a megfigyelő egy 16 lépésből ($1{,}6\ \text{ms}$) álló, nulla középértékű bipoláris $\pm\hat d$ feszültségimpulzust szuperponál a PWM-kimenetre a mágneses északi és déli pólus megkülönböztetésére [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131). A 8-3. ábra (c) paneljén látható impulzusszekvencia:

$$
u_{d,\mathrm{pol}}[k_{\mathrm{pol}}]=
\begin{cases}
+0{,}35\,A=+1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{0,1,2,3\}\cup\{12,13,14,15\},\\[4pt]
-0{,}35\,A=-1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{4,5,6,7,8,9,10,11\}.
\end{cases}
\tag{8.15}
$$

A $+4\ /\ -8\ /\ +4$ ciklusos feszültségterület zérus, jóllehet telítődés és veszteségek mellett maradó áram lehetséges. A 9.6.2. alfejezet MIL-prototípusa az induláshoz 24 szögjelöltes ($15^\circ$-os lépésközű) kezdeti pásztázást és ellentétes pólusú költségellenőrzést (8.3.4. alfejezet) alkalmazott, míg a beágyazott megvalósítás a (8.15) szerinti aktív, 16 ciklusos impulzust használja (10.5. alfejezet, 12-6. táblázat). Időigény szempontjából a HFI-ág megfigyelői többletideje két jelöltnél kb. $15{,}5\ \mu\text{s}$ hívásonként (10.4. alfejezet), ami 24 jelölt egyciklusú kiértékelésénél meghaladná a $100\ \mu\text{s}$-os periódusból megmaradó $52\ldots 61\ \mu\text{s}$ tartalékot, ezért a vezérlő ciklusonként csak a $\theta_0\pm 5^\circ$ jelöltpárt számítja. A $\pm 1{,}75\ \text{V}$-os impulzus áramcsúcsa ellenállás és telítődés nélkül $1{,}75\ \text{V}\cdot400\ \mu\text{s}/50\ \mu\text{H}\approx14\ \text{A}$, amely $\Delta\theta$ szöghibánál kb. $14\ \text{A}\cdot\sin\Delta\theta$ keresztirányú áramkomponenst ad.

A nagyfrekvenciás áramválasz a legutóbbi négy mért árammintából ($\mathbf i_0,\mathbf i_1,\mathbf i_2,\mathbf i_3$), harmadik rendű véges differenciaszűrővel (binom-szűrővel) állítható elő:

$$
\mathbf m=\frac{\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3}{4},
\qquad
H_{\mathrm{FIR}}(z)=\frac{(1-z^{-1})^3}{4}.
\tag{8.16}
$$

A (8.16) harmadik differencia az egyenletes mintavételezésű, legfeljebb másodfokú időpolinomokat pontosan kioltja. Forgó indukált feszültségből származó általános áramjel nem ilyen polinom, ezért annak teljes kioltása nem garantált.

![8-3. ábra: Az 5 V-os HFI érzékenységtérkép, a jelölt-költségfüggvény és a 16 ciklusos bipoláris pólusteszt](<../abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

*8-3. ábra: (a) A HFI érzékenységtérképe $5\ \text{V}$ injektálási amplitúdónál. (b) A tárolt induktivitástáblákból számított, nulla sebességű kvázistatikus $\mathbf L^{-1}\mathbf u$ modell normált illesztési költségei az $i_d=-60\ \text{A}$, $i_q=100\ \text{A}$, $\theta_e=0$ munkapontban, $\pm5^\circ$ jelölttávolsággal. A zöld görbe a jobb oldali skálán ábrázolt költségkülönbség. A kvázistatikus közelítés a háromintervallumos prediktor időbeli folyamatait nem tartalmazza. (c) A 16 ciklusos, nulla feszültségterületű pólusimpulzus.*

### 8.3.2. Két szögjelölt háromintervallumos, teljes fluxustérképes predikciója

A skalár demoduláció helyett a kétjelöltes eljárás közvetlenül előrejelzi, milyen $\mathbf p_-$ és $\mathbf p_+$ szűrt áramválaszt adna a teljes nemlineáris motormodell két, a becsült középszög ($\theta_0$) körül $\pm\delta$ szöggel eltolt jelölt irányban:

$$
\theta_0=W\bigl(\theta_{\mathrm{pred}}-1{,}5\,\omega T_s\bigr),
\qquad
\theta_-=\theta_0-\delta,
\qquad
\theta_+=\theta_0+\delta,
\qquad
\delta=5{,}0^\circ\ (0{,}087266\ \text{rad}).
\tag{8.17}
$$

A kalibrált $\delta=5{,}0^\circ$ jelölttávolság $2\delta=10{,}0^\circ$ szögtartományt fog át. A véges jelölttávolság önmagában nem bizonyít megfelelő középponti detektormeredekséget vagy egyértelmű helyi zárást, ezért a kapuzást minden kiértékelésben a tényleges predikciókból kell meghatározni. A négymintás ablak átlagárama az álló koordináta-rendszerben $\bar{\mathbf i}_{\alpha\beta}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j$, amelyből a két jelölt saját forgó koordináta-rendszerbeli munkaponti árama $\bar{\mathbf i}_{dq,\pm}=\mathbf R(\theta_\pm)^T\bar{\mathbf i}_{\alpha\beta}$ (az indulási pólusteszt alatt $\bar{\mathbf i}_{dq,\pm}=\mathbf 0$).

Mindkét $\theta_c\in\{\theta_-,\theta_+\}$ jelölt pályájának integrálása a (8.8) szerinti $(\boldsymbol\lambda^\perp,\mathbf L)$ keresőtáblás értékekkel történik az ablak három időlépésén keresztül ($m=3,2,1$ sorrendben). Az $m$-edik intervallumban a (8.12) szerinti $\bar{\mathbf u}_m$ feszültséggel, az $\bar{\mathbf i}_m=\frac{1}{2}(\mathbf i_m+\mathbf i_{m-1})$ középponti árammal és a $\theta_m=\theta_c+(2-m)\omega T_s$ pillanatnyi szöggel:

$$
\begin{aligned}
\mathbf i_{dq,m}&=\mathbf R(\theta_m)^T\bar{\mathbf i}_m,
\qquad
\mathbf u_{dq,m}=\mathbf R(\theta_m)^T\bar{\mathbf u}_m,
\qquad
\Delta\mathbf i_m=\mathbf i_{dq,m}-\bar{\mathbf i}_{dq,\pm},\\
\boldsymbol\lambda^\perp_m&=
\begin{bmatrix}
\lambda^\perp_{D,m}\\
\lambda^\perp_{Q,m}
\end{bmatrix}
=
\begin{bmatrix}
\lambda^\perp_D-L_{qd}\Delta i_{d,m}-L_{qq}\Delta i_{q,m}\\
\lambda^\perp_Q+L_{dd}\Delta i_{d,m}+L_{dq}\Delta i_{q,m}
\end{bmatrix},\\
\dot{\mathbf i}_{dq,m}
&=\mathbf L^{-1}\bigl(\mathbf u_{dq,m}-R_s\mathbf i_{dq,m}-\omega\boldsymbol\lambda^\perp_m\bigr),\\
\Delta\mathbf i_{\alpha\beta,m}
&=T_s\mathbf R(\theta_m)\bigl(\dot{\mathbf i}_{dq,m}+\omega\mathbf J\mathbf i_{dq,m}\bigr).
\end{aligned}
\tag{8.18}
$$

A három intervallum $\Delta\mathbf i_{\alpha\beta,m}$ árammegváltozásaiból a (8.16) harmadik differenciaszűrővel algebrailag megegyező ($\mathbf i_0-\mathbf i_1=\Delta\mathbf i_{\alpha\beta,1}$ helyettesítéssel adódó) súlyozás állítja elő a prediktált nagyfrekvenciás válaszvektort:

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

A (8.20) illesztés négymintás csúszó gyűrűpufferen ($n=0\ldots3$) dolgozik: minden $T_s=100\ \mu\text{s}$-os ciklusban a legfrissebb válasz felülírja a legrégebbi elemet, és az első négy érvényes minta összegyűlése után az illesztés és a PLL-frissítés ciklusonként ($100\ \mu\text{s}$-onként) lefut. Az $s_\pm>0$ skálatényező kiküszöböli a mért és prediktált válasz közös amplitúdóeltérését, és kizárja az ellentétes irányú illesztést. A két jelölt normált iránykülönbségéből a lokális irányérzékenység ($S$) és a költséggradiens hibajele ($e_0$):

$$
S=\frac{1}{2\delta}\sqrt{\frac{\sum_{n=0}^3\bigl\|s_+\mathbf p_{+,n}-s_-\mathbf p_{-,n}\bigr\|^2}{M}},
\qquad
e_0=\frac{J_--J_+}{2\delta}.
\tag{8.21}
$$

Véges $\delta$ és aszimmetrikus keresőtábla mellett $J_-=J_+$ nem általános azonosság $\theta_0=\theta$-nál (a 8-3. ábra (b) kvázistatikus példájában a költségkülönbség a $[-11{,}50;-11{,}25]^\circ$, $[-10{,}25;-10{,}00]^\circ$ és $[0{,}50;0{,}75]^\circ$ sávban is előjelet vált), így az $e_0\approx S^2(\theta-\theta_0)$ csak lokális kisjelű közelítés. A korrekció csak akkor engedélyezett ($\mathcal C=\mathrm{igaz}$), ha a négy minta összegyűlt, $s_\pm>0$, és teljesül az érzékenységi kapu feltétele:

$$
\mathcal C:\quad S > S_{\min}=0{,}12\ \text{rad}^{-1}.
\tag{8.22}
$$

Amennyiben $S\le S_{\min}$, a hibajel és a gyorsulásállapot nullázódik ($e=0,\ a=0$), így a PLL nyílt hurkú sebességtartással halad át a lokális izotróp zónán ahelyett, hogy mérési zajra zárna rá.

A HFI-szögkövetés egy harmadrendű, gyorsulásbecslővel kiegészített fáziszárt hurkot valósít meg. Az $\alpha_q=0{,}05$ szűrési együtthatóval szűrt érzékenységből ($S_f$) és az $S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$ referenciaértékekből a normált hibajelek és minőségi mutatók:

$$
\begin{aligned}
S_f^+&=S_f+\alpha_q(S-S_f),
\qquad
S_*=\max(S,S_f^+),
\qquad
e=e_0\min\!\left(1,\frac{S_{\mathrm{lim}}}{S}\right),\\
e_p&=e\min\!\left(1,\frac{S_{\mathrm{ref}}}{S_*}\right),
\qquad
q=\min\!\left(1,\frac{S_{\mathrm{ref}}}{\min(S_*,S_{\mathrm{lim}})}\right),
\qquad
b=\operatorname{clamp}(0{,}1\,A,\,0{,}25,\,1{,}0),\\
\overline{e^2}^{\,+}&=\overline{e^2}+\alpha_q\bigl(e^2-\overline{e^2}\bigr),
\qquad
\bar J^+=\bar J+\alpha_q\!\left(\frac{J_-+J_+}{2}-\bar J\right),
\qquad
m=\overline{e^2}^{\,+}q^2.
\end{aligned}
\tag{8.23}
$$

A befogó és a követő üzemmód közötti váltást hiszterézises minőségi kapu vezérli (20 egymást követő ciklus, azaz $2{,}0\ \text{ms}$ megerősítési idővel):
* **Befogás $\to$ követés:** ha $\mathcal C$ igaz, $m q^2 b^2 < (0{,}015)^2$ és $\bar J^+ < 0{,}028$.
* **Követés $\to$ befogás:** ha $\neg\mathcal C$, vagy $m > (0{,}105)^2$, vagy $\bar J^+ > 4\cdot 0{,}028 = 0{,}112$.

A $w\in[0;1]$ átmeneti súly $10\ \text{ms}$ alatt változik a két mód között ($w=0$ a követő, $w=1$ a befogó mód). Az érzékenységgel skálázott erősítések és a harmadrendű PLL állapotfrissítése ($\omega_{\max}=3\omega_{\mathrm{high}}=502{,}65\ \text{rad/s}$, $a_{\max}=2000\ \text{rad/s}^2$):

$$
\begin{aligned}
g&=\operatorname{clamp}\!\left(\frac{S_{\mathrm{lim}}}{S_*},\,1{,}0,\,2{,}0\right)^2,
\qquad
K_P=g\bigl[220+w(400-220)\bigr],\\
K_I&=g\bigl[15\,000+w(35\,000-15\,000)\bigr],
\qquad
K_A=10\,000\,g,\\
a^*&=\operatorname{sat}_{a_{\max}}(a+K_A e T_s),
\qquad
v^*=\operatorname{sat}_{\omega_{\max}}\bigl[v+(K_I e+a)T_s\bigr],\\
c^*&=v^*+K_Pe,\qquad
\mathcal A=(c^*\le\omega_{\max}\ \lor\ e\le0)\land(c^*\ge-\omega_{\max}\ \lor\ e\ge0),\\
(a^+,v^+)&=\begin{cases}(a^*,v^*),&\mathcal A,\\(a,v),&\text{különben},\end{cases}\\
\theta^+&=W\!\left[\theta+\operatorname{sat}_{\omega_{\max}}(v^++K_P e)T_s\right],
\qquad
\omega^+=\operatorname{sat}_{\omega_{\max}}\bigl(v^++22{,}0\,e_p b\bigr).
\end{aligned}
\tag{8.24}
$$

A sebességintegrátor jelöltje az előző $a$ gyorsulásállapotot használja, a két integrátort a feltételes integrátortelítés-gátlás együtt frissíti. Kisjelű, folytonos idejű közelítésben ($e\approx\kappa\varepsilon$, $\kappa=S^2\min(1,S_{\mathrm{lim}}/S)$) a karakterisztikus polinom $s^3+K_P\kappa s^2+K_I\kappa s+K_A\kappa$, a Routh–Hurwitz-feltétel $K_PK_I\kappa>K_A$. Követő módban $S=0{,}7\ \text{rad}^{-1}$-nél ($g=1$) a pólusok $-53{,}6\pm j\,66{,}4$ és $-0{,}7\ \text{s}^{-1}$ (csillapítás $0{,}63$), az $S_{\min}=0{,}12\ \text{rad}^{-1}$ kapuhatáron ($g=4$) $-6{,}0\pm j\,28{,}6$ és $-0{,}7\ \text{s}^{-1}$ (csillapítás $0{,}21$, befogó módban $0{,}75$, illetve $0{,}25$). Az érzékenység csökkenésével romló csillapítás miatt nullázza a (8.22) kapu a hibajelet $S_{\min}$ alatt. Az egységek: $e$ és $e_p$ rad⁻¹, $K_P$ rad²/s, $K_I$ rad²/s², $K_A$ rad²/s³, a $22{,}0$ konstans rad²/s, így a polinomegyütthatók s⁻¹, s⁻² és s⁻³ egységűek. A $-0{,}7\ \text{s}^{-1}$ pólus közelítőleg $-K_A/K_I\approx-0{,}67\ \text{s}^{-1}$, időállandója kb. $1{,}5\ \text{s}$, a gyorsulásbecslő lassú módusa.

### 8.3.4. Fésűszűrős energiaarányon alapuló pólusmegerősítés

A 16 ciklusos bipoláris $\pm\hat d$ impulzus során a polaritáskiértékelés a mért ($\mathbf m_n$) és az átlagolt prediktált ($\bar{\mathbf p}_n=\frac{1}{2}(\mathbf p_{-,n}+\mathbf p_{+,n})$) válaszok páratlan lépéspárjainak fésűszűrt energiáját ($\mathcal E$) és azok hányadosát ($E$) számítja ki. Ez induláskori és a megerősítés elvesztése utáni újraazonosítás, megerősített állapotban nem folyamatos üzemi pólusteszt:

$$
\mathcal E(\mathbf x)=\frac{1}{2}\sum_{n=0}^1\bigl\|\mathbf x_n-\mathbf x_{n+2}\bigr\|^2,
\qquad
E=\frac{\mathcal E(\mathbf m)}{\mathcal E(\bar{\mathbf p})},
\qquad
h=\frac{E_{+d}-E_{-d}}{E_{+d}+E_{-d}}.
\tag{8.25}
$$

Pozitív $+d$ mágnesező impulzus alatt a valódi északi pólus irányában a vasmag telítődése csökkenti a differenciális induktivitást ($L_{dd}$ csökken), így a mért nagyfrekvenciás áramválasz energiája megnő ($E_{+d}>E_{-d},\ h>0$). Ha ezzel szemben a PLL a déli pólusra ($\theta+\pi$) zárt rá, akkor a $+d$ impulzus lemágnesezi a vasmagot, így $E_{+d}<E_{-d}$, és a normált aszimmetriamutató átlépi a negatív küszöböt:

$$
h < -0{,}004\,b
\quad\Longrightarrow\quad
\theta^+\leftarrow W(\theta+\pi).
\tag{8.26}
$$

A pólusazonosítás lezárulta után a rendszer megerősítettnek tekinti a polaritást, és feloldja az indulási nyomatékzárat. Mivel a MIL-modellben a pásztázás utáni első tengely-újrairányítás a szögkülönbséget a $\pm 90^\circ$-os tartományba hajtja vissza, a $90^\circ$-nál távolabbi kezdőszögnél a PLL az ellentétes pólusra kerülhet, ahol a magasabb szűrt modellköltség ($\bar J\ge 0{,}005$) akadályozza a gyűjtési mód lezárását. A MIL javítási jelöltje (9.6.2. alfejezet, a próbapadi szoftverben nem szerepel) a pásztázás után összeveti a modellköltséget az aktuális ($C_{\mathrm p}$) és az ellentétes ($C_{\mathrm o}$) szögön, és $C_{\mathrm p}<1{,}0$, $C_{\mathrm o}<0{,}5\,C_{\mathrm p}$ esetén $180^\circ$-kal átfordítja a szöget. Ha a (8.26) kiértékelés átfordítás nélkül zárul, nincs külön pozitív alsó küszöb a $|h|$ aszimmetria nagyságára, így közel zérus $h$ esetén az ismétlési szabály további fejlesztési feladat.

---

## 8.4. A nagy sebességű ág: implicit, teljes fluxustérképes Super-Twisting megfigyelő

### 8.4.1. Középponti nem-ohmos keresőtáblás feszültségmodell

A nagy sebességű tartományban ($\ge 400\ \text{min}^{-1}$ felváltáskor, illetve $\ge 300\ \text{min}^{-1}$ visszaváltásig) működő SMO kiküszöböli a 7.5. alfejezetben elemzett konstans induktivitású EEMF-felbontás és a különálló $\vartheta_{\mathrm{flux}}$ fluxusszög-korrekció ellentmondását. A középponti modell az aktuális lépés $\theta_c=\theta+0{,}5\,\omega T_s$ középszögén és az $\frac{1}{2}(\mathbf i_0+\mathbf i_1)$ középponti áramon kiértékeli a (8.2) és (8.6) szerinti $(\boldsymbol\lambda^\perp,\mathbf L)_{\mathrm{mean}}$ táblát, majd előállítja a teljes nem-ohmos (induktív + forgási) modellfeszültséget $\mathbf v(\theta_c)$.

Az SMO csak az átlagos fluxus- és induktivitástáblákat használja, az explicit szögfüggő fluxusderivált és a közös középszögű harmonikus korrekció elhagyásával:

$$
\begin{aligned}
\mathbf i_{dq}&=\mathbf R(\theta_c)^T\frac{\mathbf i_0+\mathbf i_1}{2},
\qquad
\dot{\mathbf i}_{dq}
=\mathbf R(\theta_c)^T\frac{\mathbf i_0-\mathbf i_1}{T_s},\\
\mathbf u_L&=\mathbf L\dot{\mathbf i}_{dq},
\qquad
\mathbf v(\theta_c)
=\mathbf R(\theta_c)\bigl[\mathbf u_L+\omega(\boldsymbol\lambda^\perp-\mathbf L\mathbf J\mathbf i_{dq})\bigr].
\end{aligned}
\tag{8.27}
$$

Itt $\dot{\mathbf i}_{dq}$ az állórészi áramlépés ($\mathbf i_0-\mathbf i_1$) középszöggel forgatott koordináta-rendszerbe vetített értéke. Mivel $\dot{\mathbf i}_{dq}\approx\dot{\mathbf i}_{dq,\mathrm{phys}}+\omega\mathbf J\mathbf i_{dq}$, a (8.27) utolsó sora $\mathbf v(\theta_c)\approx\mathbf R(\theta_c)[\mathbf L\dot{\mathbf i}_{dq,\mathrm{phys}}+\omega\boldsymbol\lambda^\perp]$ alakban közvetlenül megadja a teljes nem-ohmos (induktív és forgási) modellfeszültséget (egy közbenső kísérleti változatban vizsgált $0{,}25$-ös áramderivált-csillapítást a végleges megvalósítás a $25\ \text{N}\,\text{m}$-es tranziens követés érdekében elhagyta, lásd 12.7.5. alfejezet). A középső jelöltnél ($D>D_{\min}$ esetén) az álló rendszerű differenciális induktivitás-mátrix és az induktív feszültségvektor:

$$
\mathbf B=\frac{\mathbf R(\theta_c)\mathbf L\mathbf R(\theta_c)^T}{T_s},
\qquad
\mathbf u_{L,\alpha\beta}=\mathbf R(\theta_c)\mathbf u_L=\mathbf B(\mathbf i_0-\mathbf i_1).
\tag{8.28}
$$

![8-4. ábra: Az implicit középponti Super-Twisting SMO, a Cayley-forgatás és a véges differenciás keresőtáblás fázisdetektor](<../abrak/figures/chapter8/fig_8_4_midpoint_smo_and_cayley.png>)

*8-4. ábra: (a) A simított kapcsolófüggvény és a Newton-lépés érintője. (b) A Cayley-forgatás normája és fáziseltérése. (c) Szemléltető szinuszos detektormodell $\pm 10^\circ$-os telítéssel. Nem mért és nem a keresőtáblás detektor számított karakterisztikája.*

### 8.4.2. Cayley-forgatású integrátor és egylépéses Newton–Raphson implicit megoldó

A Super-Twisting megfigyelő mindkét álló tengelyen ($x\in\{\alpha,\beta\}$) egy $\varepsilon=8{,}3\ \text{A}$ határréteg-szélességű, analitikusan differenciálható kapcsolófüggvényt ($\sigma(e_x)$) és az abból felépülő implicit korrekciós függvényt ($f(e_x)$) alkalmaz ($K_1=4{,}4$, $K_2=41\,441$) [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179):

$$
\begin{aligned}
\sigma(e_x)&=\frac{e_x}{\sqrt{e_x^2+\varepsilon^2}},
\qquad
f(e_x)=\bigl(K_1\sqrt{|e_x|}+K_2 T_s\bigr)\sigma(e_x),\\
f'(e_x)&=\frac{\bigl(K_1\sqrt{|e_x|}+K_2 T_s\bigr)\bigl(1-\sigma(e_x)^2\bigr)+\frac{1}{2}K_1\sqrt{|e_x|}}{\sqrt{e_x^2+\varepsilon^2}}.
\end{aligned}
\tag{8.29}
$$

Mivel az álló $\alpha\beta$ koordináta-rendszerben az indukált feszültség vektora $\omega$ szögsebességgel forog, a Super-Twisting algoritmus $\mathbf z$ integrátorállapotát minden időlépésben előre kell forgatni $\omega T_s$ szöggel. A digitális késleltetés kompenzációja [[14]](https://doi.org/10.1109/TIE.2019.2952824) rokon célú, az integrátorállapot ilyen forgatása azonban saját levezetés. Az egyszerű explicit Euler-forgatás ($(\mathbf I+\omega T_s\mathbf J)\mathbf z$) minden lépésben $\sqrt{1+(\omega T_s)^2}>1$ arányban növeli a vektor hosszát, ami magas fordulatszámon ($\pm 4000\ \text{min}^{-1}$) mesterséges amplitúdónövekedést és fázishibát okozna (a 8-4. ábra (b) panelje). Ehelyett az implicit megfigyelőlépés a másodrendű, egzaktul ortogonális (normatartó, $\|\mathbf z_r\|=\|\mathbf z\|$) **Cayley-forgatást** alkalmazza $\chi=\frac{1}{2}\omega T_s$ paraméterrel:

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

Az $\mathbf e=\hat{\mathbf i}^+-\mathbf i_0$ új áramhibára ($\hat{\mathbf i}^+-\hat{\mathbf i}=\mathbf e-(\hat{\mathbf i}-\mathbf i_0)$ helyettesítéssel) felírt implicit megfigyelőegyenlet az $\bar{\mathbf u}=(1-w_u)\mathbf u_2+w_u\mathbf u_1$ feszültséggel és az $\mathbf A_o=\mathbf B+\frac{1}{2}R_s\mathbf I$ mátrixszal:

$$
\mathbf A_o\mathbf e+\mathbf f(\mathbf e)=\mathbf b,
\qquad
\mathbf b=\mathbf B(\hat{\mathbf i}-\mathbf i_0)+\bar{\mathbf u}-\frac{1}{2}R_s(\hat{\mathbf i}+\mathbf i_0)-\mathbf z_r.
\tag{8.31}
$$

A (8.31) nemlineáris $2\times 2$-es egyenletrendszer megoldását a megvalósítás két lépésben közelíti: először az $e_x=0$ körüli érintővel ($\mathbf e^{(0)}$ linearizált kezdőmegoldás négyzetgyökvonás nélkül), majd egyetlen $2\times 2$-es Newton–Raphson finomítással ($\mathbf H$ Jacobi-mátrixszal):

$$
\begin{aligned}
\mathbf e^{(0)}&=\left(\mathbf A_o+\frac{K_2 T_s}{\varepsilon}\mathbf I\right)^{-1}\mathbf b,\\
\mathbf H&=\mathbf A_o+\operatorname{diag}\!\bigl(f'(e_\alpha^{(0)}),\ f'(e_\beta^{(0)})\bigr),\\
\mathbf e&=\mathbf e^{(0)}-\mathbf H^{-1}\bigl[\mathbf A_o\mathbf e^{(0)}+\mathbf f(\mathbf e^{(0)})-\mathbf b\bigr].
\end{aligned}
\tag{8.32}
$$

Az egyetlen Newton-lépés nem garantálja a nemlineáris maradék pontos eltűnését, de mivel $f'(e_x)>0$ minden $e_x$-re ($1-\sigma^2>0$, $\varepsilon>0$), a tengelyenkénti nemlineáris tag szigorúan monoton és nem okoz többértelműséget. A $K_1$ és $K_2$ erősítések hangolt, a működési tartományban állandó értékek (nincs ütemezés). A Super-Twisting algoritmus stabilitásának elégséges feltétele [[77]](https://doi.org/10.1109/TAC.2012.2186179) szerint a perturbáció deriváltjára egyenletes, ismert korlát áll fenn ($|\rho|\le\delta$). A megfigyelő tengelyenként skalárisra egyszerűsített, folytonos idejű alakjában $x_1=e$, $x_2=(E-z)/L$, $k_1=K_1/L$, $k_2=K_2/L$, ahol $E$ az indukált feszültség egy tengelyen vett összetevője, $L$ az eredő induktivitás, a Cayley-előforgatás után pedig $\rho=(\dot{\mathbf E}-\omega\mathbf J\mathbf E)/L$. A $\zeta=\bigl(\sqrt{|x_1|}\operatorname{sign}x_1,\,x_2\bigr)$ koordinátájú, [[77]](https://doi.org/10.1109/TAC.2012.2186179)-ben használt alakú, $\mathbf P=\frac{1}{2}\begin{bmatrix}4k_2+k_1^2&-k_1\\-k_1&2\end{bmatrix}$ mátrixú Lyapunov-függvény deriváltja a szerző levezetése és numerikus ellenőrzése szerint negatív, ha $\delta<\delta_{\max}=\frac{k_1}{4}\bigl(\sqrt{k_1^2+8k_2}-k_1\bigr)$. Az $L=41\ldots85\ \mu\text{H}$ tartományban ez $\delta_{\max}=3{,}8\cdot10^{8}\ldots8{,}8\cdot10^{8}\ \text{A/s}^2$, azaz $\delta_{\max}L=32{,}3\ldots36{,}0\ \text{kV/s}$, a $K_2$ $78\ldots87\,\%$-a. A perturbáció deriváltját a $|\boldsymbol\lambda|\dot\omega+\omega|\boldsymbol\lambda|\Delta\omega+\omega U_{\mathrm{sl}}$ felső korlát becsli ($|\boldsymbol\lambda|\le21{,}3\ \text{mWb}$ a 6. fejezet fluxustérképéből, $\Delta\omega/\omega=5\,\%$ sebességhiba-tartalék, $U_{\mathrm{sl}}=18{,}0\ \text{V}$ pedig a $28\ \text{V}$-os közbenső körből hajtott áramtranziens induktív feszültségkorlátja). Következtetés: a feltétel $\dot\omega\le2\cdot10^{4}\ \text{rad/s}^2$ mellett kb. $3900\ \text{min}^{-1}$-ig teljesül, a kísérleti vizsgálatok $4000\ \text{min}^{-1}$-ig terjedtek (10. fejezet), míg a $6000\ \text{min}^{-1}$ (az SMO-PLL $\omega_{\max}$ telítési határa) tervezési felső korlát, ahol a becsült igény a határ $1{,}6$-szerese. A levezetés folytonos idejű, ideális előjelfüggvényes, skaláris modellre szól, ezért a diszkrét megoldóra és a Cayley-integrátorra csak irányadó, a határréteg belsejét, a tengelycsatolást, az $R_s/L$ csillapítást, a forgatótagot és a perturbáció lépcsőit nem fedi. A Cayley-forgatás normatartása algebrai tulajdonság. Az így kapott $\mathbf e$ közelítő áramhibából fáziskésést okozó aluláteresztő szűrő ($\alpha_E$) nélkül adódnak a frissített állapotok és a megfigyelt nem-ohmos feszültségvektor ($\mathbf v_{\mathrm{obs}}$):

$$
\hat{\mathbf i}^+=\mathbf i_0+\mathbf e,
\qquad
\mathbf z^+=\mathbf z_r+K_2 T_s\boldsymbol\sigma(\mathbf e),
\qquad
\mathbf v_{\mathrm{obs}}=K_1\sqrt{|\mathbf e|}\odot\boldsymbol\sigma(\mathbf e)+\mathbf z^++\mathbf u_{L,\alpha\beta}.
\tag{8.33}
$$

### 8.4.3. Véges differenciás keresőtáblás fázisdetektor és PI-PLL

Ahelyett, hogy az indukált feszültséget tisztán $q$-irányúnak feltételezné (mint a kiinduló (7.33) detektor), az SMO-fázisdetektor a megfigyelt $\mathbf v_{\mathrm{obs}}$ feszültség és a középponti keresőtáblás modell $\mathbf v(\theta_c)$ predikciója közötti $\mathbf r$ reziduumot vetíti a keresőtáblás modell $\delta_s=0{,}33^\circ$ ($0{,}00576\ \text{rad}$) lépésközzel számított véges differenciás szögérzékenységi vektorára ($\mathbf s$):

$$
\mathbf s=\frac{\mathbf v(\theta_c+\delta_s)-\mathbf v(\theta_c-\delta_s)}{2\delta_s},
\qquad
\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c),
\qquad
e=\operatorname{sat}_{10^\circ}\!\left(\frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2+10^{-6}}\right).
\tag{8.34}
$$

A (8.34) detektor csak érvényes keresőtáblás jelöltek és $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység esetén engedélyez korrekciót, különben $e=0$. Helyi megfigyelhetősége a munkaponttól és a modellhibától függ. Általános pontosság vagy $\pi$-eltolásnál garantált előjelfordítás nem következik belőle.

Az SMO-szögkövető hurok ($\omega_{\max}=2513{,}27\ \text{rad/s}$, azaz $6000\ \text{min}^{-1}$) a radiánban értelmezett $e$ szöghibából feltételes integrátortelítés-gátlással frissít:

$$
v^*=\operatorname{sat}_{\omega_{\max}}(v+55\,674\,e T_s),
\qquad
c^*=v^*+209\,e,
\qquad
\mathcal A=(c^*\le\omega_{\max}\ \lor\ e\le0)\land(c^*\ge-\omega_{\max}\ \lor\ e\ge0),
\qquad
v^+=\begin{cases}v^*,&\mathcal A,\\v,&\text{különben},\end{cases}
\qquad
\omega_{\mathrm{int}}^+=\operatorname{sat}_{\omega_{\max}}(v^++209\,e),
\qquad
\theta^+=W\bigl(\theta+\omega_{\mathrm{int}}^+ T_s\bigr).
\tag{8.35}
$$

A (8.35) szerinti $\omega_{\mathrm{int}}^+$ a belső szögléptetés sebessége, míg a koordinátorhoz vezetett sebességjel az integrátorállapot: $\omega^+=v^+$. A proporcionális korrekció így közvetlenül a szögléptetést befolyásolja, az átadott sebességjelbe azonban nem kerül be.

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

Kikapcsolt állapotból az inicializálás és a kezdeti HFI-befogás következik. Ha az előző állapot SMO-követés vagy SMO-befogás volt, a rendszer $|\omega|\ge\omega_{\mathrm{low}}$ esetén az SMO-ágon marad, és $|\omega|<\omega_{\mathrm{low}}$ esetén vált vissza HFI-re. Más állapotokból $|\omega|\ge\omega_{\mathrm{high}}$ és követésképes HFI ($\mathcal C$ igaz és $\bar J<4J_{\mathrm{lock}}=0{,}112$) esetén vált SMO-ra, ahol az SMO-követés feltétele $\|\mathbf s\|>0{,}1\ \text{V/rad}$, a telítés előtti $|e_{\mathrm{raw}}|\le 10^\circ$ és a telítetlen PI-PLL sebesség. A HFI-befogásból a HFI-követésbe a (8.23) kapu 20 ciklusos ($2{,}0\ \text{ms}$) megerősítése után lép tovább, az SMO-ról HFI-re pedig $N_{\mathrm{warm}}=8$ ciklusos ($2\times 4$ minta $=0{,}8\ \text{ms}$, az ötelemű áramtár és a négymintás válaszpuffer teljes feltöltési ideje) átváltási előtöltésen át tér vissza, míg a $>30^\circ$-os (a $\pm10^\circ$-os detektorkorlát háromszorosát meghaladó) egyciklusos SMO-szögugrás újrazárást vált ki. A 8-1. táblázat a nyolc állapotot és a kiértékelésben használt $0\ldots7$ kódot foglalja össze. A HFI és az SMO együttes tiltása nem külön állapot, hanem érvénytelen szenzor nélküli konfiguráció.

**8-1. táblázat: A hibrid koordinátor nyolc állapota és működési szerepe.**

| Kód | Állapot | Aktív számítás | Belépési feltétel és műszaki szerep |
|:---:|:---|:---|:---|
| 0 | Inicializálás | Kezdeti állapotok felvétele | Belépés kikapcsolt állapotból áramszabályozott vagy nyílt hurkú működés kérésekor |
| 1 | HFI-befogás | HFI-becslés és SMO-előtöltés | Kezdeti tengelykövetés és 16 ciklusos ($1{,}6\ \text{ms}$) $\pm\hat d$ pólusazonosítás. Még nem megerősített polaritás, $i_{d,\mathrm{ref}}=i_{q,\mathrm{ref}}=0\ \text{A}$ |
| 2 | SMO-befogás | SMO-becslés és HFI-előtöltés | Az SMO kiválasztva ($|\omega|\ge\omega_{\mathrm{high}}$), de követéskészsége még nem igazolt |
| 3 | HFI-követés | HFI-becslés és SMO-előtöltés | Megerősített polaritás, befogott és követésképes kis sebességű becslő |
| 4 | Átváltási előtöltés | HFI-becslés és SMO-előtöltés | SMO-ról HFI-re visszaváltáskor az előzménytárak feltöltése 8 cikluson ($0{,}8\ \text{ms}$) át |
| 5 | SMO-követés | SMO-becslés és HFI-előtöltés | Követésképes nagy sebességű becslő |
| 6 | Újrazárás | Aktív ág és előtöltés | HFI-követés feltételeinek hiánya vagy $>30^\circ$-os SMO-szögugrás |
| 7 | Kikapcsolt megfigyelő | Nincs önálló becslés | Inaktív hajtás, közvetlen PWM-vezérlés, illetve a második tekercsrendszer külön megfigyelőpéldánya |

HFI-számításkor a polaritásmegerősítés hiánya korábbi HFI-követési, átváltási előtöltési vagy újrazárási állapotból újrazárást eredményez. Megerősített polaritás mellett a HFI-befogási mód vagy a követéskészség hiánya is ide vezet. Nem megerősített induló polaritás esetén ehelyett HFI-befogás következik. Az újrazárási állapot feltételes állapot- és készültségjelzés, nem bizonyítja önmagában a fizikai szinkronvesztést.

![8-5. ábra: A 8-állapotú hibrid állapotgép és a GTM–ADC mintavételi időzítés](<../abrak/figures/chapter8/fig_8_5_state_machine_and_isr_timing.png>)

*8-5. ábra: A koordinátor állapotgépe és az időzítési modell. (a) A nyolc állapot átmeneti gráfja a $300 / 400\ \text{min}^{-1}$ hiszterézissel és a 8 ciklusos átváltási előtöltéssel. (b) A feszültségablak modelljének effektív időpontja ($56{,}8\ \mu\text{s}$) és a $w_u=0{,}568$ súlyozás. A fizikai mintavételi apertúrát az ábra nem méri.*

### 8.5.2. Inaktív ági előtöltés és ugrásvédelem

A 7.7. alfejezetben feltárt átváltási tranziensek elkerülésére az inaktív megfigyelőág belső állapota folyamatosan szinkronban marad az aktív ág elfogadott $(\theta^+,\omega^+)$ becslésével [[87]](https://doi.org/10.3390/electronics15163526):
1. **SMO-előtöltés HFI üzemben:** keresőtábla-kiolvasás és Newton-lépés helyett a négymintás vivőperiódus átlagával előfeszíti az áram- és integrátorállapotot:

$$
\hat{\mathbf i}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j,
\qquad
\mathbf z=\frac{1}{4}\sum_{j=0}^3\mathbf u_j-R_s\hat{\mathbf i},
\qquad
\theta_{\mathrm{SMO}}=\theta^+,
\qquad
v_{\mathrm{SMO}}=\operatorname{sat}_{\omega_{\max}}(\omega^+).
\tag{8.37}
$$

2. **HFI-előtöltés SMO üzemben és visszaváltás:** az injektálás ilyenkor kikapcsolt, a HFI szöge és sebessége az SMO kimenetét követi. Ha a fordulatszám $\omega_{\mathrm{low}}$ alá csökken, $N_{\mathrm{warm}}=8$ ciklusos ($0{,}8\ \text{ms}$) előtöltés indul. A vivőinjektálás már működik, és feltölti az áram- és feszültségtárakat érvényes válaszokkal, a kimeneti szög azonban az előtöltés végéig az előrebecsült $\theta_{\mathrm{pred}}=W(\theta+\omega T_s)$ pályát követi.
3. **SMO szögugrás-védelem és a dq-koordináta-rendszer átforgatása:** a koordinátor minden SMO-lépésben ellenőrzi az egy ciklus alatti szögugrást:

$$
\theta_{\mathrm{pred}}=W(\theta+\omega T_s),
\qquad
\Delta\theta_{\mathrm{jump}}=\bigl|W_\pi(\theta_{\mathrm{SMO}}^+-\theta_{\mathrm{pred}})\bigr|.
\tag{8.38}
$$

Ha $\Delta\theta_{\mathrm{jump}} > 30{,}0^\circ$ ($0{,}5236\ \text{rad}$), a koordinátor elveti az ugrást, visszaállítja a $\theta_{\mathrm{pred}}$ szöget, és 8 ciklusos újrazárási előtöltést indít.

A végleges beágyazott konfiguráció fő kalibrációs paramétereit a 12-2. táblázat, a $100\ \mu\text{s}$-os megszakítási ciklus hívási sorrendjét a 12-3. táblázat adja.

A megfigyelő a már tárolt feszültség- és áramelőzményeket használja, az ugyanebben a megszakításban később rekonstruált feszültség pedig a következő kiértékelések előzménye lesz. A mezőorientált szabályozás (FOC) számára a 3. lépésben átvett szög a cikluskezdeti pillanatképből származik, nem a 4. lépésben frissített állapot azonnali visszacsatolása, ezért a 8-1. ábra jelúti nyilai és a táblázat sorrendje nem felcserélhetők.

---

## 8.6. Tervezési válaszok a kiinduló korlátokra

A 12-4. táblázat tizenkét kiinduló korlátját a 8-2. táblázat öt csoportba foglalva, a bizonyítékkal és az igazolás határával adja meg, az egyenkénti hivatkozásokat a 12-4. és 12-5. táblázat tartalmazza.

**8-2. táblázat: A kiinduló korlátok, a rájuk adott válasz és a bizonyíték összevetése.**

| Korlát (12-4. táblázat sorszáma) | Válasz | Bizonyíték | Az igazolás határa |
|:---|:---|:---|:---|
| 1–3. A HFI-fázishiba diagonális modellje, izotróp zárás, kereszttelítődés | Teljes $2\times2$-es induktivitástenzor, érzékenységi kapu, közös középszögű hatodik harmonikus | 9.6.2., 9.6.4. és 9.6.6. alfejezet: mért táblák, párosított perturbáció | Véges mintájú ellenőrzés, a költségkülönbség egyes munkapontokon nem egyértelmű |
| 4. Pólus-kétértelműség | ECU: 16 ciklusos $\pm\hat d$ impulzus, fésűszűrt energiaarány. MIL: 24 jelöltes pásztázás, költségellenőrzés | 10.5. alfejezet (próbapad, 48/48 indítás az impulzusra) és 9.6.2. alfejezet (MIL, 16/16 kezdőszög a költségellenőrzésre) | Rögzített kezdőszög-rács, a két eredmény különböző módszerre vonatkozik |
| 5–9. Az SMO modellje, ellenállása, feszültségbemenete és integrátora | Teljes fluxustérképes feszültségmodell, $R_\Sigma(T)$, kapocsfeszültség-rekonstrukció, implicit megfigyelő | 9.6.3–9.6.4. és 10.4. alfejezet: átváltási és rögzített SMO-futások | Az egyes modellösszetevők hatása nincs szétválasztva |
| 10–11. Az átváltás időzítőre épülő kialakítása | Nyolcállapotú koordinátor, előtöltések, ugrásvédelem | 9.6.3. és 10.2–10.4. alfejezet: zavarpróbák és próbapadi trajektóriák | Teljes megszakítás legrosszabb futásideje nincs meghatározva |
| 12. Időzítési kétértelműség | Cikluskezdeti pillanatkép, rögzített hívási sorrend | 12-3. táblázat és 10.2. alfejezet | A mérés és az objektumfájlok verzióazonossága nem bizonyított |


**Korlátok.** Az eredmények az egyes vizsgálatok érvényességi körén belül értékelhetők (9–10. fejezet). A szögtagok, a $g_6$, a $\phi_6$, a $w_{Id}$ középpontja és szélessége, a (8.23)–(8.24) küszöbei és erősítései, valamint a Super-Twisting erősítések empirikusan illesztettek. Az empirikus paraméterek hangolása az első mérési sorozat alapfelvételein történt, ezért a rögzített paraméterekkel végzett ellenőrzést a második, $100\ \mu\text{s}$-os mérési kampány és az öt szabványos vezetési ciklus (10.2–10.5. alfejezet) adja. Nem bizonyított a szögtagok fizikai mechanizmusa, a fluxustérkép egzakt Jacobi-mátrixával való azonosság, a prediktor simasága és a megfigyelő teljes üzemi tartományú stabilitása. A küszöböket és hangolási paramétereket a 8-3. táblázat gyűjti össze (a próbapadi kalibrációval egyezően, a külön jelölt MIL-sorok kivételével).

**8-3. táblázat: A hangolási küszöbök és paraméterek összefoglalása.**

| Paraméter | Érték | Szerep, ok | Pont |
|:---|:---|:---|:---|
| Sebességhiszterézis | $300\ /\ 400\ \text{min}^{-1}$ | HFI $\leftrightarrow$ SMO váltási határok az ismételt kapcsolgatás ellen | 8.5.1. |
| Átváltási előtöltés, ugrásküszöb | $N_{\mathrm{warm}}=8$ ($0{,}8\ \text{ms}$), $30^\circ$ | Előzménytár-feltöltés visszaváltáskor, $>30^\circ$ SMO-ugrásnál újrazárás | 8.5.2. |
| Pólusimpulzus és fordítási küszöb | 16 ciklus ($1{,}6\ \text{ms}$), $h<-0{,}004\,b$ | Bipoláris $\pm\hat d$ impulzus és energiaarány-aszimmetria a $180^\circ$-os átfordításhoz | 8.3.4. |
| Ellenpólus-összevetés, zárolás (MIL) | $C_{\mathrm p}<1{,}0$, $C_{\mathrm o}<0{,}5\,C_{\mathrm p}$, $\bar J<0{,}005$ | Pásztázás utáni átfordítás és gyűjtési mód lezárása (MIL) | 8.3.4. |
| Érzékenységi kapu és normálás | $S_{\min}=0{,}12$, $S_{\mathrm{lim}}=0{,}70$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$ | $S_{\min}$ alatt $e=0$, felette a hibajel és a minőségi mutató normálása | 8.3.3. |
| Minőségi kapu (befogás / követés) | $0{,}015/0{,}105$ (hiba), $0{,}028/0{,}112$ (költség) | Hiszterézises zárolás a téves feloldás elkerülésére | 8.3.3. |
| HFI-PLL erősítések és átmenet | $K_P=220/400$, $K_I=15\,000/35\,000$, $K_A=10\,000$, $10\ \text{ms}$ | Érzékenységgel skálázott harmadrendű hurok, $w$ lágy átmenettel | 8.3.3. |
| Super-Twisting erősítések | $K_1=4{,}4$, $K_2=41\,441$, $\varepsilon=8{,}3\ \text{A}$ | Állandó, hangolt értékek, simított határréteggel | 8.4.2. |
| SMO fázisdetektor | $\|\mathbf s\|>0{,}1\ \text{V/rad}$, $\delta_s=0{,}33^\circ$, $\pm10^\circ$ telítés | Korrekció megfelelő érzékenységnél, a kiugró hibák vágásával | 8.4.3. |
| SMO-PLL | $K_{P}=209\ \text{s}^{-1}$, $K_{I}=55\,674\ \text{s}^{-2}$, $\omega_{\max}=2513{,}27\ \text{rad/s}$ | Szögkövetés integrátortelítés-gátlással, $6000\ \text{min}^{-1}$ sebességkorláttal | 8.4.3. |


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
