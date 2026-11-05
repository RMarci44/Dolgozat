# 8. A teljes fluxustérképre épülő szenzor nélküli helyzetbecslő

A 7. fejezet megmutatta, hogy a kiinduló szenzor nélküli helyzetbecslő mindkét sebességtartományban egyszerűsített mágneses motorleírásra támaszkodott. A kis sebességű nagyfrekvenciás feszültséginjektálás (HFI) a kereszttelítődést elhanyagoló diagonális induktivitás-feltevéssel képezte a fázishibát, a mágneses főtengely elfordulását pedig utólagos, nyílt hurkú táblázatos szögkorrekcióval vette figyelembe. A nagy sebességű Super-Twisting csúszómód megfigyelő (SMO) a konstans induktivitású kiterjesztett indukált feszültség (EEMF) egyenletébe helyettesített munkaponti skalár induktivitásokat, térvektor-moduláció (SVPWM) előtti feszültségparanccsal és fáziskésést okozó belső aluláteresztő szűrővel dolgozott. A 7-3. táblázat tizenkét pontban foglalta össze e közelítések következményeit: a detektormeredekség munkapontfüggő előjelváltását, az izotróp tartománybeli téves zárást, a kereszttelítődésből visszamaradó szöghibát, a polaritás-kétértelműséget, valamint az átváltási és mintavételi inkonzisztenciát.

A továbbfejlesztett architektúra az 5. fejezet motorleírására és a 6. fejezetben azonosított keresőtáblákra épül [[23]](https://doi.org/10.1109/TIA.2006.882646), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[63]](https://doi.org/10.1109/TIA.2013.2258876). A HFI prediktor kalibrált induktivitástenzort és közös középszögű hatodik harmonikus korrekciót használ, míg az SMO az átlagos LUT-értékekkel dolgozik. A két ágat közös koordinátor, holtidő-kompenzált feszültség-rekonstrukció és vivőkioltó szűrő kapcsolja össze.

A fejezet a közös motorleírástól a két becslőágon át a hibrid vezérlésig vezeti végig az algoritmust. A 8.1. alfejezet a közös keresőtáblás motorleírást, a kereszttag-szimmetrizálást, a $2{,}5\ \text{kHz}$-es gerjesztéshez kalibrált hasonlósági forgatást és a közös középszögű hatodik térbeli felharmonikus kompenzációt tárgyalja. A 8.2. alfejezet a kéttekercselésű végrehajtási keretet, az ötelemű áram- és feszültség-FIFO-kat, a vivőkioltó szűrőt és a kapocsfeszültség visszaszámítását mutatja be. A 8.3. alfejezet a két szögjelöltes, irány-normalizált teljes fluxustérképes HFI algoritmust, a 8.4. alfejezet az implicit középponti Super-Twisting SMO megfigyelőt és a Cayley-forgatású integrátort vezeti le. A 8.5. alfejezet a nyolcállapotú hibrid állapotgépet, az inaktív ági előtöltést és a tranziens védelmeket ismerteti, végül a 8.6. alfejezet összefoglalja a 7-3. táblázat korlátaira adott tervezési válaszokat.

---

## 8.1. A teljes fluxustérképre épülő közös motorleírás és LUT-konvenció

### 8.1.1. Koordináták, forgási fluxusvektor és differenciális induktivitás tenzor

Az álló $\alpha\beta$ és a szinkron forgó $dq$ koordináta-rendszerek közötti kapcsolatot a (5.17) összefüggéssel megegyező ortogonális forgatómátrix és a $\pi/2$ szögű elforgatás mátrixa írja le. Bármely $\theta$ villamos szögjelöltre:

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

A $T_s=100\ \mu\text{s}$ lépésközű diszkrét megvalósításban a szögváltozók visszahajtását két operátor végzi. A $W(x)$ függvény a szöget a $[0,2\pi)$ intervallumba, a $W_\pi(x)$ függvény pedig a szögkülönbségeket a $[-\pi,\pi]$ tartományba képezi le, míg a $\operatorname{sat}_b(x)=\min(b,\max(-b,x))$ jelölés a szimmetrikus telítési korlátozást adja meg.

A 6. fejezetben azonosított keresőtáblák az $\mathbf i_{dq}=[i_d,i_q]^T$ áramvektor függvényében tárolják a mágneses jellemzőket egy $18\times 27$ rácspontból álló tartományon ($i_d\in[-260,+80]\ \text{A}$, $i_q\in[-260,+260]\ \text{A}$, $20\ \text{A}$ lépésközzel). A korábbi fejezetekkel egyezően $\boldsymbol\lambda_{dq}=[\lambda_d,\lambda_q]^T$ jelöli a fluxuskapcsolódást. Ebből a $\boldsymbol\lambda^\perp=\mathbf J\boldsymbol\lambda_{dq}$ forgási fluxusvektor és az egzakt differenciális Jacobi-mátrix:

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

A teljes fizikai egyenlet szögfüggő fluxusnál $d\boldsymbol\lambda_{dq}/dt=\mathbf L_{\mathrm{ex}}\dot{\mathbf i}_{dq}+\omega\partial\boldsymbol\lambda_{dq}/\partial\theta$ szerint további szögderiváltat is tartalmaz, a $\omega\boldsymbol\lambda^\perp$ forgási tag mellett [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). A megvalósításban használt $\mathbf L$ szimmetrizált, áramfüggően forgatott, kalibrált közelítés. A tárolt fluxustérkép egzakt Jacobi-mátrixával való azonossága és integrálhatósága külön igazolást igényel. A HFI a harmonikust a középszögön fagyasztja; az SMO átlagos LUT-ot használ. Az inverzhez a kód az alábbi determinánskaput alkalmazza:

$$
D=\det\mathbf L=L_{dd}L_{qq}-L_{dq}L_{qd},
\qquad
D > D_{\min}=10^{-10}\ \text{H}^2.
\tag{8.3}
$$

Amennyiben egy jelölt munkapontban a (8.3) feltétel sérül, vagy az áramvektor kilép a táblázat értelmezési tartományából, a megfigyelő az adott jelöltet érvénytelennek minősíti. A pozitív alsó determinánskorlát invertálhatóságot biztosít; a jó kondíció és a pozitív definitás igazolásához külön vizsgálat szükséges.

### 8.1.2. Kereszttag-szimmetrizálás és nagyfrekvenciás hasonlósági forgatás

A 6.6.5. alfejezet 6-6. táblázata szerint a forgó mérési eljárással azonosított nyers átlagos differenciális induktivitástáblákban az $\bar L_{dq}$ és $\bar L_{qd}$ kereszttagok között szisztematikus különbség jelentkezett. Ez a (6.43) feltételes diagnosztikai értelmezésében összeegyeztethető az ohmos és inverteres feszültségmodell maradó eltérésével; az egyedi fizikai ok azonosítása további vizsgálatot igényel. Konzervatív mágneses koenergia-függvény ($W_{\mathrm{co}}(i_d,i_q)$) esetén azonban a Schwarz-tétel értelmében a kereszttagoknak meg kell egyezniük ($L_{dq}=\partial^2 W_{\mathrm{co}}/\partial i_d\partial i_q=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538), [[57]](https://doi.org/10.1109/CDC.2014.7040330). Az $i_q=0\ \text{A}$ tengely környezetében, illetve nagy áramoknál alkalmazott szögkorrekció empirikus kalibráció. A nyers $d$-irányú fluxustábla lokális görbületéhez, illetve a $2{,}5\ \text{kHz}$-es HFI-vivőfrekvencián feltételezett vaslemezbeli örvényáramú árnyékoláshoz kapcsolt fizikai értelmezés független frekvenciafüggő mérésre váró hipotézis.

A kalibrációhoz felhasznált és az értékelésre fenntartott adatok függetlensége az archivált információkból nem állapítható meg minden paraméterre. Az ugyanazon adatokon megfigyelt javulás ezért nem tekinthető önálló validációnak: ehhez a paraméterek rögzítése után külön mérési sorozaton és új munkapontokon kell a modellt ellenőrizni.

A táblázati előfeldolgozás ezért egy sima mezőgyengítési súlyfüggvényt ($w_{Id}$) vezet be, amely az üzemi tartományban ($i_d > -150\ \text{A}$) egységnyihez közeli, a szélső peremtartományon pedig zérushoz tart:

$$
w_{Id}(i_d)=\frac{1}{2}\left[1+\tanh\!\left(\frac{i_d+180\ \text{A}}{10\ \text{A}}\right)\right],
\qquad
L_{dq,\mathrm{sym}}=L_{qd,\mathrm{sym}}
=L_{dq,0}+w_{Id}\frac{L_{qd,0}-L_{dq,0}}{2}.
\tag{8.4}
$$

A szimmetrizált tenzor főtengelyének nagyfrekvenciás korrekcióját két empirikus kompenzációs szögtag összege írja le: az $i_q=0\ \text{A}$ környezetére lokalizált $\alpha_{\mathrm{bump}}(i_d,i_q)$, valamint a nagyáramú tartományban alkalmazott $\alpha_{\mathrm{eddy}}(i_d,i_q)$ szögforgatás. A két tag önálló fizikai mechanizmushoz rendelése külön bizonyítást igényel:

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

Mivel $\mathbf R(\alpha)$ ortogonális mátrix, a (8.6) transzformáció megőrzi a tenzor nyomát, determinánsát és sajátértékeit, de ezek pozitivitását önmagában nem igazolja. A 8-2. ábra (a) és (b) panelje az $i_d=0\ \text{A}$ metszeten szemlélteti a kalibrált LUT-t és a visszaforgatással rekonstruált illusztrációt: $i_d=0,\ i_q=0\ \text{A}$ munkapontban $L_{dd}=46{,}66\ \mu\text{H}$ és $L_{qq}=84{,}13\ \mu\text{H}$, míg $i_q=140\ \text{A}$ terhelésnél $L_{dd}=52{,}73\ \mu\text{H}$, $L_{qq}=41{,}32\ \mu\text{H}$ és $L_{dq}=L_{qd}=-20{,}17\ \mu\text{H}$.

![8-1. ábra: A teljes fluxustérképre épülő szenzor nélküli szabályozási architektúra és jelút](<abrak/figures/chapter8/fig_8_1_full_lut_architecture.png>)

*8-1. ábra: A kéttekercselésű, az első tekercsrendszerből számolt és a második által követett teljes fluxustérképes becslés adatfolyama. A nyilak a tárolt, ciklusok között továbbadott jeleket is magukban foglalják; nem egyetlen megszakítás hívási sorrendjét ábrázolják. A konkrét végrehajtási sorrendet a 8-3. táblázat adja meg.*

### 8.1.3. Közös középszögű hatodik térbeli felharmonikus kompenzáció

A 6.4. alfejezetben a $h\in\{2,4,6\}$ térbeli felharmonikus rendek együtthatói is azonosításra kerültek. Szimmetrikus, csillagba kötött háromfázisú állandómágneses szinkronmotorban az állórész ötödik és hetedik térbeli mezőfelharmonikusa a szinkron forgó $dq$ koordináta-rendszerben hatodik rendű ($6\theta_e$) fluxus- és induktivitás-ingadozásként jelenik meg, amely a 12 állórészhoronnyal (24 tekercsoldallal) és 8 pólussal ($p=4$, $\operatorname{lkkt}(12,8)/p=6$ horonyperiódus/villamos periódus) rendelkező vizsgált gépben a mágneses anizotrópia domináns szögfüggő összetevőjét adja. A hatodik rendű differenciális induktivitás-járulékok ($\mathbf H_{A6},\mathbf H_{B6}$) szimmetrizálása és az átlagos tenzorral azonos $\alpha(i_d,i_q)$ szöggel történő elforgatása után a nagyfrekvenciás fázis ($\phi_6$) és telítési skálatényező ($g_6$) illesztése a következő alakot ölti:

$$
\begin{aligned}
\phi_6(i_d,i_q)
&=-30{,}0^\circ\,\tanh\!\left(\frac{i_q}{35\ \text{A}}\right)
\left[1-\exp\!\left(-\frac{i_d^2+i_q^2}{(35\ \text{A})^2}\right)\right]w_{Id}(i_d),\\
g_6(i_d)
&=1+\left[0{,}65+0{,}55\cdot\frac{1}{2}\left(1+\tanh\!\left(\frac{i_d+48\ \text{A}}{12\ \text{A}}\right)\right)-1\right]w_{Id}(i_d),\\
\mathbf H_{A6,\mathrm{kal}}
&=g_6\bigl(\tilde{\mathbf H}_{A6}\cos\phi_6-\tilde{\mathbf H}_{B6}\sin\phi_6\bigr),
\qquad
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

A közös harmonikus kiértékelés kiküszöböli a külön $\pm\delta$-ból származó harmonikus fáziskülönbséget; a nemlineáris teljes prediktor érzékenységének simasága és pontossága továbbra is külön vizsgálatot igényel. A 8-2. ábra (c) panelje kizárólag feltételezett szemléltető modellt mutat, a LUT-predikcióktól és mérésektől elkülönítve.

![8-2. ábra: A differenciális induktivitás tenzor szimmetrizálása, 2,5 kHz-es forgatása és a közös középszögű H6 korrekció](<abrak/figures/chapter8/fig_8_2_lut_symmetrization_and_h6.png>)

*8-2. ábra: (a) A kalibrált LUT és a visszaforgatással rekonstruált illusztráció. (b) A kalibráció forgatási szögei. (c) Feltételezett szemléltető érzékenységi modell külön és közös harmonikuskiértékeléshez. Az (a) panel rekonstruált része és a (c) panel kizárólag illusztráció; a (c) karakterisztikája a méréstől és a LUT-prediktor számításától független feltételezés.*

A tárolt átlagos és felharmonikus differenciális induktivitástáblák bilineáris interpolációjának numerikus ellenőrzése a tenzor invertálhatóságát és kondicionáltságát vizsgálta. A teljes táblatartomány rácspontjain és cellafelező koordinátáin, $35\times53$ árampáron és $5^\circ$-os lépéssel $72$ villamos szögön összesen $133\,560$ tenzort értékelve a legkisebb szinguláris érték $8{,}47\ \mu\text{H}$, a legnagyobb kettes normájú kondíciószám $7{,}53$ volt. A szimmetrikus rész legkisebb sajátértéke $8{,}46\ \mu\text{H}$; a minták között nem volt nempozitív érték. Ez a konkrét táblaváltozat véges mintájú numerikus ellenőrzése, nem folytonos tartománybeli pozitívdefinitség-bizonyítás, nem a táblák teljes fizikai érvényességi tartományának igazolása, és nem azonos a fluxusfelület Jacobi-mátrixával való konzisztencia ellenőrzésével. A forrásfájlok azonosítói és a mintavételi szabályok a 12.2. függelékben megadott eredményállományban szerepelnek.

---

## 8.2. A végrehajtási keret, jelút és feszültségrekonstrukció

### 8.2.1. Kéttekercselésű szinkronizáció és cikluskezdeti pillanatkép

A két háromfázisú tekercsrendszer szabályozása egymás után fut le minden $T_s=100\ \mu\text{s}$-os ciklusban. A helyzetbecslő csak az első tekercsrendszer jeleiből számol, a közös állapotot, szöget és sebességet egyetlen koordinátor frissíti. A második tekercsrendszer követőként használja az eredményt. A ciklus elején mindkét szabályozó számára azonos időponthoz tartozó pillanatkép készül; a második tekercsrendszer szöge a rögzített $\Delta\theta_{\mathrm{winding}}$ tekercseltolással képződik:

$$
\theta_{H2}=W\bigl(\theta_{H1}+\Delta\theta_{\mathrm{winding}}\bigr),
\qquad
\omega_{H2}=\omega_{H1}.
\tag{8.9}
$$

A koordinátor az első tekercsrendszer álló koordináta-rendszerbeli áram- és feszültségmintáit két ötelemű előzménytárban tartja. Az $\mathbf i_0,\mathbf i_1,\dots,\mathbf i_4$ és $\mathbf u_0,\mathbf u_1,\dots,\mathbf u_4$ sorozatokban a $j=0$ index mindig a legfrissebb mintát jelöli.

### 8.2.2. Kétpontos FIR vivőkioltó szűrő az áramszabályozó előtt

Aktív HFI üzemben a $f_c=2{,}5\ \text{kHz}$ frekvenciájú ($T_c=4T_s=400\ \mu\text{s}$ periódusidejű) forgó feszültségvivő nagyfrekvenciás áramválaszt hoz létre a mért fázisáramokban. Ha ez a vivőáram közvetlenül bekerül a $d$ és $q$ tengelyű PI áramszabályozókba, akkor – különösen kis alapharmonikus áramnál, ahol a szabályozó proporcionális erősítése magas – jelentős, $2{,}5\ \text{kHz}$-es feszültséghullámosságot kelt az $\mathbf u_{dq}^*$ parancsban. Mivel a négylépéses forgó vivő két mintával ($2T_s=200\ \mu\text{s}=\frac{1}{2}T_c$) eltolt értékei pontosan ellentétes előjelűek ($\mathbf u_{\mathrm{HFI},k}+\mathbf u_{\mathrm{HFI},k-2}=\mathbf 0$), a vivőkioltó szűrés egy kétpontos, tisztán véges impulzusválaszú (FIR) fésűszűrővel csillapítja a vivőáram összetevőjét (befejezett előtöltés és legalább 3 injektálási lépés után):

$$
\mathbf i_{\mathrm{clean}}=\frac{\mathbf i_0+\mathbf i_2}{2},
\qquad
H_1(z)=\frac{1+z^{-2}}{2}.
\tag{8.10}
$$

A $H_1(z)$ szűrő mindkét pólusa a $z=0$ origóban helyezkedik el, átvitele $f_c=2{,}5\ \text{kHz}$-en ($\omega T_s=\pi/2$) pontosan zérus ($|H_1(e^{j\pi/2})|=|\cos(\pi/2)|=0$): az ideális, állandósult vivőt kioltja, de változó amplitúdójú vagy fázisú áramválaszból maradhat vivőösszetevő. A $d$ és $q$ tengelyű PI áramszabályozók bemenetén a szűrt $\mathbf i_{\mathrm{clean}}$ és a nyers $\mathbf i_0$ áramot egy áramamplitúdó-függő súlytényező ($w_{\mathrm{clean}}$) kombinálja, amely kis és közepes terhelésen ($\|\mathbf i_{\mathrm{ref}}\|\le 45\ \text{A}$) egységnyi, nagy áramoknál ($\|\mathbf i_{\mathrm{ref}}\|\ge 90\ \text{A}$, ahol az áramszabályozó erősítés-ütemezése már alacsony $K_P$ értéket használ) pedig fokozatosan nullára csökken, mérsékelve a fáziskésést gyors nyomatékváltások során.

### 8.2.3. Kapocsfeszültség-rekonstrukció és időbeli feszültség-súlyozás

A 7.7.3. alfejezetben kimutatott feszültségmodell-eltérés csökkentésére a megfigyelők nem az SVPWM előtti feszültségparancsot, hanem a végső, korlátozott $d_x\in[0,1]$ ($x\in\{A,B,C\}$) fázis-kitöltési tényezőkből visszaszámított kapocsfeszültség-becslést használják [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[26]](https://doi.org/10.1109/63.486169). A kapocsfeszültség-rekonstrukció először a vivőre szűrt $\mathbf i_{\mathrm{clean}}=[i_{\alpha,\mathrm{clean}},i_{\beta,\mathrm{clean}}]^T$ áramból inverz Clarke-transzformációval előállítja a három fázisáramot, majd figyelembe veszi az inverter $D_{\mathrm{dead}}$ relatív holtidejét, és eltávolítja a közös módusú feszültségösszetevőt:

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

A $g(x)$ függvény a hiperbolikus tangens korlátos racionális közelítése, alakja eltér az egzakt $\tanh(x)$ függvénytől. A (8.11) szerinti $u_A,u_B,u_C$ fázisfeszültség-becslések Clarke-transzformáltja felülírja a feszültségelőzménytár legfrissebb $\mathbf u_0$ elemét. A megfigyelő feszültségbemenetének becslése így figyelembe veszi a kiadott vivőimpulzust, a PWM-telítést és a holtidő-torzítás modelljét [[33]](https://doi.org/10.1109/TIA.2005.844411). A rekonstrukció modellalapú kapocsfeszültség-becslést szolgáltat, amelynek pontossága az alkalmazott invertermodelltől is függ.

A valós mikrokontrollerben az időzítő periféria (GTM) a fázisáramok A/D-átalakítását a $100\ \mu\text{s}$-os PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja el. A korábbi időzítési modell további körülbelül $5{,}0\ \mu\text{s}$ analóg szűrési és átalakítási késleltetéssel, így $56{,}8\ \mu\text{s}$ effektív időponttal számol; ez nem azonos a fizikai mintavételi apertúra független mérésével (10.1.2. alfejezet). A 8-5. ábra (b) paneljén szemléltetett közelítésben az integrálási ablak $43{,}2\%$-ban a korábbi $\mathbf u_{m+1}$, és $56{,}8\%$-ban az újabb $\mathbf u_m$ PWM-feszültségvektort tartalmazza. Ennek megfelelően mind a HFI, mind az SMO az $m$-edik intervallum effektív kapocsfeszültségét $w_u=0{,}568$ súlyozással becsüli:

$$
\bar{\mathbf u}_m=(1-w_u)\mathbf u_{m+1}+w_u\mathbf u_m,
\qquad
w_u=0{,}568.
\tag{8.12}
$$

A fizikai szenzorhoz viszonyított diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$) képzésekor ugyanígy figyelembe kell venni a $0{,}5\,T_s=50\ \mu\text{s}$ predikciós fázissietést és a referencia-szögszenzor $1{,}0\,T_s=100\ \mu\text{s}$ SPI-kiolvasási késleltetését:

$$
\Delta\theta_{\mathrm{diag}}
=W_\pi\!\left(\theta^+-1{,}5\,\omega^+ T_s-W(\theta_{\mathrm{sensor}})\right).
\tag{8.13}
$$

---

## 8.3. A kis sebességű ág: teljes fluxus-LUT alapú nagyfrekvenciás injektálás

### 8.3.1. Forgó vivőinjektálás, bipoláris pólusimpulzus és harmadik differencia demoduláció

A kis sebességű ág az álló $\alpha\beta$ koordináta-rendszerben egy négylépéses, $-2{,}5\ \text{kHz}$ alapfrekvenciájú forgó feszültségvektort injektál [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552). A $k$-adik ciklusban kiadott vivővektor:

$$
\mathbf u_{\mathrm{HFI},k}=A_{\mathrm{eff}}\,\mathbf s_{k\bmod 4},
\qquad
(\mathbf s_0,\mathbf s_1,\mathbf s_2,\mathbf s_3)
=(-\mathbf e_\beta,\ -\mathbf e_\alpha,\ +\mathbf e_\beta,\ +\mathbf e_\alpha),
\tag{8.14}
$$

ahol $A=5{,}0\ \text{V}$ a névleges injektálási amplitúdó, $\mathbf e_\alpha=[1,0]^T$ és $\mathbf e_\beta=[0,1]^T$. A 7.4.1. alfejezetben tárgyalt bekapcsolási egyenáramú eltolódás (DC-bias) elkerülésére a megvalósítás az első két ortogonális lépésben ($k=0,1$) fél amplitúdót ($A_{\mathrm{eff}}=A/2=2{,}5\ \text{V}$), a harmadik lépéstől ($k\ge 2$) pedig teljes amplitúdót ($A_{\mathrm{eff}}=A=5{,}0\ \text{V}$) alkalmaz, így a nagyfrekvenciás áramválasz tranziens ugrás nélkül közvetlenül a szimmetrikus $\pm\Delta i/2$ állandósult ciklusba lép be.

Induláskor vagy újrazáráskor még nem megerősített polaritás esetén, miután a HFI PLL behúzott a mágneses tengelyre, a megfigyelő egy 16 lépésből ($1{,}6\ \text{ms}$) álló, nulla középértékű bipoláris $\pm\hat d$ feszültségimpulzust szuperponál a PWM-kimenetre a mágneses északi és déli pólus megkülönböztetésére [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418). A 8-3. ábra (c) paneljén látható impulzusszekvencia:

$$
u_{d,\mathrm{pol}}[k_{\mathrm{pol}}]=
\begin{cases}
+0{,}35\,A=+1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{0,1,2,3\}\cup\{12,13,14,15\},\\[4pt]
-0{,}35\,A=-1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{4,5,6,7,8,9,10,11\}.
\end{cases}
\tag{8.15}
$$

A $+4\ /\ -8\ /\ +4$ ciklusos feszültségterület zérus; az eredeti áramhoz való visszatérés csak ideális, állandó induktivitás és elhanyagolható egyéb feszültségtagok esetén következik ebből. Telítődés és veszteségek mellett maradó áram lehetséges.

A nagyfrekvenciás áramválasz a legutóbbi négy mért árammintából ($\mathbf i_0,\mathbf i_1,\mathbf i_2,\mathbf i_3$), harmadik rendű véges differenciaszűrővel (binom-szűrővel) állítható elő:

$$
\mathbf m=\frac{\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3}{4},
\qquad
H_{\mathrm{FIR}}(z)=\frac{(1-z^{-1})^3}{4}.
\tag{8.16}
$$

A (8.16) harmadik differencia az egyenletes mintavételezésű, legfeljebb másodfokú időpolinomokat pontosan kioltja. Forgó indukált feszültségből származó általános áramjel nem ilyen polinom, ezért annak teljes kioltása nem garantált.

![8-3. ábra: Az 5 V-os HFI érzékenységtérkép, a jelölt-költségfüggvény és a 16 ciklusos bipoláris pólusteszt](<abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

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

A kalibrált $\delta=5{,}0^\circ$ jelölttávolság $2\delta=10{,}0^\circ$ szögtartományt fog át. A nagy terhelésű, közel izotróp sáv környezetében ez eltérő válaszokat adhat akkor is, amikor egy kisebb szögátfogás gyengén különítené el a jelölteket. A véges jelölttávolság azonban önmagában nem bizonyít megfelelő középponti detektormeredekséget vagy egyértelmű helyi zárást; a kapuzást minden kiértékelésben a tényleges predikciókból kell meghatározni. A 8-3. ábra (b) egy konkrét munkapont táblázatos modelljét mutatja, nem a teljes működési tartomány igazolását. A négymintás ablak átlagárama az álló keretben $\bar{\mathbf i}_{\alpha\beta}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j$, amelyből a két jelölt saját forgó keretbeli munkaponti árama $\bar{\mathbf i}_{dq,\pm}=\mathbf R(\theta_\pm)^T\bar{\mathbf i}_{\alpha\beta}$ (az indulási pólusteszt alatt $\bar{\mathbf i}_{dq,\pm}=\mathbf 0$).

Mindkét $\theta_c\in\{\theta_-,\theta_+\}$ jelölt pályájának integrálása a (8.8) szerinti $(\boldsymbol\lambda^\perp,\mathbf L)$ LUT-értékekkel történik az ablak három időlépésén keresztül ($m=3,2,1$ sorrendben). Az $m$-edik intervallumban a (8.12) szerinti $\bar{\mathbf u}_m$ feszültséggel, az $\bar{\mathbf i}_m=\frac{1}{2}(\mathbf i_m+\mathbf i_{m-1})$ középponti árammal és a $\theta_m=\theta_c+(2-m)\omega T_s$ pillanatnyi szöggel:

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

A (8.20) illesztésben az $s_\pm$ skálatényező kiejti a mért és a prediktált válasz közös skalár amplitúdóeltérését. Ez az akkumulátorfeszültség, a hőmérséklet vagy a telítődés hatását csak annyiban kompenzálja, amennyiben az ilyen skálázásként írható le. Az $s_+>0$ és $s_->0$ előjelfeltétel kizárja az ellentétes irányú válaszra való illesztést. A két jelölt normált iránykülönbségéből a lokális irányérzékenység ($S$) és a költséggradiens hibajele ($e_0$) a következő:

$$
S=\frac{1}{2\delta}\sqrt{\frac{\sum_{n=0}^3\bigl\|s_+\mathbf p_{+,n}-s_-\mathbf p_{-,n}\bigr\|^2}{M}},
\qquad
e_0=\frac{J_--J_+}{2\delta}.
\tag{8.21}
$$

A két költség egyenlősége $\theta_0=\theta$ mellett nem általános azonosság. Véges $\delta$ és nemlineáris, aszimmetrikus LUT mellett modell-, differencia- és zajtorzítás maradhat; a 8-3. ábra (b) egy adott munkapont táblákból számított detektorkarakterisztikáján szemlélteti ezt a hatást. A példában a költségkülönbség három mintaközben vált előjelet: a becsült középszög mínusz valódi szög szerinti eltérés $[-11{,}50;-11{,}25]^\circ$, $[-10{,}25;-10{,}00]^\circ$ és $[0{,}50;0{,}75]^\circ$ intervallumában. Ez az offline kvázistatikus modellben sem egyértelmű detektorkarakterisztikát jelez, de nem bizonyít három stabil zárási pontot a teljes beágyazott becslőben. A $e_0\approx S^2(\theta-\theta_0)$ összefüggés ezért csak megfelelően szabályos helyi kisjelű közelítésként használható. A korrekció csak akkor engedélyezett ($\mathcal C=\mathrm{ igaz}$), ha a négy minta összegyűlt, $s_\pm>0$, és teljesül az érzékenységi kapu feltétele:

$$
\mathcal C:\quad S > S_{\min}=0{,}12\ \text{rad}^{-1}.
\tag{8.22}
$$

Amennyiben $S\le S_{\min}$, a hibajel és a gyorsulásállapot nullázódik ($e=0,\ a=0$), így a PLL nyílt hurkú sebességtartással halad át a lokális izotróp zónán ahelyett, hogy mérési zajra zárna rá.

A HFI-szögkövetés egy harmadrendű (Type-3), gyorsulásbecslővel kiegészített fáziszárt hurkot valósít meg. Az $\alpha_q=0{,}05$ szűrési együtthatóval szűrt érzékenységből ($S_f$) és a $S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$, $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$ referenciaértékekből a normált hibajelek és minőségi mutatók:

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

A kereső (befogás) és a követő (követés) üzemmód közötti váltást hiszterézises minőségi kapu vezérli (20 egymást követő ciklus, azaz $2{,}0\ \text{ms}$ megerősítési idővel):
* **Behúzás $\to$ követés (keresésből követésbe):** ha $\mathcal C$ igaz, $m q^2 b^2 < (0{,}015)^2$ és $\bar J^+ < 0{,}028$.
* **Követés $\to$ behúzás (követésből keresésbe):** ha $\neg\mathcal C$, vagy $m > (0{,}105)^2$, vagy $\bar J^+ > 4\cdot 0{,}028 = 0{,}112$.

A $w\in[0,1]$ átmeneti súly $10\ \text{ms}$ alatt változik a két mód között. Az érzékenységgel skálázott erősítések és a harmadrendű PLL állapotfrissítése ($\omega_{\max}=3\omega_{\mathrm{high}}=502{,}65\ \text{rad/s}$, $a_{\max}=2000\ \text{rad/s}^2$):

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

A sebességintegrátor jelöltje az előző $a$ gyorsulásállapotot használja; a két integrátort a feltételes antiwindup együtt fogadja el vagy tartja meg. A Type-3 hurok pólusai a detektorérzékenységtől és az erősítésütemezéstől is függenek: a $K_P,K_I$ értékek mellett ezek ismerete is szükséges a sajátfrekvencia és a csillapítás meghatározásához.

### 8.3.4. Fésűszűrős energiaarányon alapuló pólusmegerősítés

A 16 ciklusos bipoláris $\pm\hat d$ impulzus során a polaritáskiértékelés a mért ($\mathbf m_n$) és az átlagolt prediktált ($\bar{\mathbf p}_n=\frac{1}{2}(\mathbf p_{-,n}+\mathbf p_{+,n})$) válaszok páratlan lépéspárjainak fésűszűrt energiáját ($\mathcal E$) és azok hányadosát ($E$) számítja ki. Ez induláskori és a megerősítés elvesztése utáni újraazonosítás; megerősített állapotban nem folyamatos üzemi pólusteszt:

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

A pólusazonosítás lezárulta után a rendszer megerősítettnek tekinti a polaritást, és feloldja az indulási nyomatékzárat. A vizsgált megvalósításban a megerősítés az eljárás befejezését jelzi: ha a kiértékelés a (8.26) szerinti átfordítás nélkül zárul, nincs külön pozitív alsó küszöb az aszimmetria nagyságára. A mért energia alsó kapuja ezért nem azonos a pólusok megfelelő elkülöníthetőségének igazolásával. Közel zérus $h$ mellett a megtartott polaritás fizikai helyessége ebből a jelzőből önmagában nem következik. A gyenge bizonyíték felismerése és az ehhez tartozó ismétlési vagy tiltási szabály további fejlesztési és validációs feladat; a dolgozat nem tételez fel ilyen, még nem igazolt védelmet.

---

## 8.4. A nagy sebességű ág: implicit teljes fluxus-LUT Super-Twisting megfigyelő

### 8.4.1. Középponti nem-ohmos LUT feszültségmodell

A nagy sebességű tartományban ($\ge 400\ \text{min}^{-1}$ felváltáskor, illetve $\ge 300\ \text{min}^{-1}$ visszaváltásig) működő SMO kiküszöböli a 7.5. alfejezetben elemzett konstans induktivitású EEMF-felbontás és a különálló $\vartheta_{\mathrm{flux}}$ fluxusszög-korrekció ellentmondását. A középponti modell az aktuális lépés $\theta_c=\theta+0{,}5\,\omega T_s$ középszögén és az $\frac{1}{2}(\mathbf i_0+\mathbf i_1)$ középponti áramon kiértékeli a (8.2) szerinti $(\boldsymbol\lambda^\perp,\mathbf L)_{\mathrm{mean}}$ táblát, majd előállítja a teljes nem-ohmos (induktív + forgási) modellfeszültséget $\mathbf v(\theta_c)$:

Az SMO csak az átlagos fluxus- és induktivitástáblákat használja, az explicit szögfüggő fluxusderivált és a közös középszögű harmonikus korrekció elhagyásával. Az alábbi modell ezért az általános szögfüggő fizikai egyenlet átlagolt, kalibrált közelítése.

$$
\begin{aligned}
\mathbf i_{dq}&=\mathbf R(\theta_c)^T\frac{\mathbf i_0+\mathbf i_1}{2},
\qquad
\mathbf g_{dq}
=0{,}25\,\mathbf R(\theta_c)^T\frac{\mathbf i_0-\mathbf i_1}{T_s}
+0{,}75\,\omega\mathbf J\mathbf i_{dq},\\
\mathbf u_L&=\mathbf L\mathbf g_{dq},
\qquad
\mathbf v(\theta_c)
=\mathbf R(\theta_c)\bigl[\mathbf u_L+\omega(\boldsymbol\lambda^\perp-\mathbf L\mathbf J\mathbf i_{dq})\bigr].
\end{aligned}
\tag{8.27}
$$

A $\mathbf g_{dq}$ segédmennyiség nem a forgó rendszerű áram valódi időderiváltja. A középponti differenciaközelítésben $\dot{\mathbf i}_{dq,\mathrm{phys}}\approx\mathbf R(\theta_c)^T(\mathbf i_0-\mathbf i_1)/T_s-\omega\mathbf J\mathbf i_{dq}$, ezért $\mathbf g_{dq}\approx0{,}25\,\dot{\mathbf i}_{dq,\mathrm{phys}}+\omega\mathbf J\mathbf i_{dq}$. Ezt a (8.27) utolsó sorába helyettesítve $\mathbf v(\theta_c)\approx\mathbf R(\theta_c)[0{,}25\,\mathbf L\dot{\mathbf i}_{dq,\mathrm{phys}}+\omega\boldsymbol\lambda^\perp]$ adódik. A súlyozás tehát a diszkrét áramdifferencia zaját mérsékli, de a valódi áramtranziens induktív feszültségét is negyedére súlyozza; ez kalibrált modellkompromisszum, nem a teljes tranziens feszültségegyenlet egzakt átalakítása. Állandó $dq$ áram mellett a forgási tag megmarad. A középső jelöltnél ($D>D_{\min}$ esetén) az álló rendszerű differenciális induktivitás-mátrix és az induktív feszültségvektor:

$$
\mathbf B=\frac{\mathbf R(\theta_c)\mathbf L\mathbf R(\theta_c)^T}{T_s},
\qquad
\mathbf u_{L,\alpha\beta}=\mathbf R(\theta_c)\mathbf u_L.
\tag{8.28}
$$

![8-4. ábra: Az implicit középponti Super-Twisting SMO, a Cayley-forgatás és a véges differenciás LUT fázisdetektor](<abrak/figures/chapter8/fig_8_4_midpoint_smo_and_cayley.png>)

*8-4. ábra: (a) A simított kapcsolófüggvény és a Newton-lépés érintője. (b) A Cayley-forgatás normája és fáziseltérése. (c) Szemléltető szinuszos detektormodell és $\pm 10^\circ$-os telítés; nem a tényleges LUT-detektor számított karakterisztikája.*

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

Mivel az álló $\alpha\beta$ koordináta-rendszerben az indukált feszültség vektora $\omega$ szögsebességgel forog, a Super-Twisting algoritmus $\mathbf z$ integrátorállapotát minden időlépésben előre kell forgatni $\omega T_s$ szöggel [[14]](https://doi.org/10.1109/TIE.2019.2952824). Az egyszerű explicit Euler-forgatás ($(\mathbf I+\omega T_s\mathbf J)\mathbf z$) minden lépésben $\sqrt{1+(\omega T_s)^2}>1$ arányban növeli a vektor hosszát, ami magas fordulatszámon ($\pm 4000\ \text{min}^{-1}$) mesterséges amplitúdónövekedést és fázishibát okozna (8-4. ábra (b) panel). Ehelyett az implicit megfigyelőlépés a másodrendű, egzaktul ortogonális (normatartó, $\|\mathbf z_r\|=\|\mathbf z\|$) **Cayley-forgatást** alkalmazza $h=\frac{1}{2}\omega T_s$ paraméterrel:

$$
\mathbf z_r
=\bigl(\mathbf I-h\mathbf J\bigr)^{-1}\bigl(\mathbf I+h\mathbf J\bigr)\mathbf z
=\frac{1}{1+h^2}
\begin{bmatrix}
1-h^2 & -2h\\
2h & 1-h^2
\end{bmatrix}
\mathbf z.
\tag{8.30}
$$

Az $\mathbf e=\hat{\mathbf i}^+-\mathbf i_0$ új áramhibára felírt implicit trapéz-diszkretizált megfigyelőegyenlet a $\bar{\mathbf u}=(1-w_u)\mathbf u_2+w_u\mathbf u_1$ feszültséggel és az $\mathbf A_o=\mathbf B+\frac{1}{2}R_s\mathbf I$ mátrixszal:

$$
\mathbf A_o\mathbf e+\mathbf f(\mathbf e)=\mathbf b,
\qquad
\mathbf b=\mathbf B(\hat{\mathbf i}-\mathbf i_1)-\mathbf u_{L,\alpha\beta}+\bar{\mathbf u}-\frac{1}{2}R_s(\hat{\mathbf i}+\mathbf i_0)-\mathbf z_r.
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

Az egyetlen Newton-lépés nem garantálja a nemlineáris maradék $\mathbf A_o\mathbf e+\mathbf f(\mathbf e)-\mathbf b$ eltűnését. A Cayley-rész normatartása a forgatási művelet tulajdonsága, nem a teljes kapcsolt megfigyelő stabilitásbizonyítása. A megvalósítás állandó műveletszámú közelítését a vizsgált munkapontok diszkrét működése alapján kell értékelni.

Az így kapott $\mathbf e$ közelítő áramhibából közvetlenül, fáziskésést okozó aluláteresztő szűrő ($\alpha_E$) nélkül adódnak a frissített állapotok és a megfigyelt nem-ohmos feszültségvektor ($\mathbf v_{\mathrm{obs}}$):

$$
\hat{\mathbf i}^+=\mathbf i_0+\mathbf e,
\qquad
\mathbf z^+=\mathbf z_r+K_2 T_s\boldsymbol\sigma(\mathbf e),
\qquad
\mathbf v_{\mathrm{obs}}=K_1\sqrt{|\mathbf e|}\odot\boldsymbol\sigma(\mathbf e)+\mathbf z^++\mathbf u_{L,\alpha\beta}.
\tag{8.33}
$$

### 8.4.3. Véges differenciás LUT fázisdetektor és PI-PLL

Ahelyett, hogy az indukált feszültséget tisztán $q$-irányúnak feltételezné (mint a kiinduló (7.33) detektor), az SMO-fázisdetektor a megfigyelt $\mathbf v_{\mathrm{obs}}$ feszültség és a középponti LUT-modell $\mathbf v(\theta_c)$ predikciója közötti $\mathbf r$ reziduumot vetíti a LUT-modell $\delta_s=0{,}33^\circ$ ($0{,}00576\ \text{rad}$) lépésközzel számított véges differenciás szögérzékenységi vektorára ($\mathbf s$):

$$
\mathbf s=\frac{\mathbf v(\theta_c+\delta_s)-\mathbf v(\theta_c-\delta_s)}{2\delta_s},
\qquad
\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c),
\qquad
e=\operatorname{sat}_{10^\circ}\!\left(\frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2+10^{-6}}\right).
\tag{8.34}
$$

A (8.34) detektor csak érvényes LUT-jelöltek és $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység esetén engedélyez korrekciót, különben $e=0$. Helyi megfigyelhetősége a munkaponttól és a modellhibától függ; általános pontosság vagy $\pi$-eltolásnál garantált előjelfordítás nem következik belőle.

Az SMO-szögkövető hurok ($K_{P,\mathrm{SMO}}=209\ \text{s}^{-1}$, $K_{I,\mathrm{SMO}}=55\,674\ \text{s}^{-2}$, $\omega_{\max}=2513{,}27\ \text{rad/s}$, azaz $6000\ \text{min}^{-1}$) a radiánban értelmezett $e$ szöghibából feltételes antiwinduppal frissít:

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

A (8.35) szerinti $\omega_{\mathrm{int}}^+$ a belső szögléptetés sebessége, míg a koordinátorhoz vezetett sebességjel az integrátorállapot: $\omega^+=v^+$. A proporcionális korrekció így közvetlenül a szögléptetést befolyásolja, az átadott sebességjelbe azonban nem kerül be. A két mennyiség megkülönböztetése az előtöltés és a sebességhiszterézis értelmezéséhez is szükséges.

---

## 8.5. Hibrid állapotgép, inaktív ági előtöltés és tranziens védelem

### 8.5.1. A nyolcállapotú koordinátor és a sebességhiszterézis

A 8-5. ábra (a) paneljén látható koordinátor egyetlen $100\ \mu\text{s}$-os ciklusban csak az egyik megfigyelőág teljes, keresőtáblákat használó számítását futtatja. A másik ág eközben állapotkövetéssel készül az átvételre [[79]](https://doi.org/10.1109/TIE.2006.870867), [[87]](https://doi.org/10.3390/electronics15163526). A tartományválasztást a $p=4$ póluspár mellett $300\ \text{min}^{-1}$ és $400\ \text{min}^{-1}$ fordulatszámnak megfelelő villamos szögsebesség-küszöbök vezérlik:

$$
\omega_{\mathrm{low}}=125{,}66371\ \text{rad/s}\ (300\ \text{min}^{-1}),
\qquad
\omega_{\mathrm{high}}=167{,}55161\ \text{rad/s}\ (400\ \text{min}^{-1}).
\tag{8.36}
$$

Kikapcsolt állapotból az inicializálás és a kezdeti HFI-befogás következik. Ha az előző állapot SMO-követés vagy SMO-befogás volt, a rendszer $|\omega|\ge\omega_{\mathrm{low}}$ esetén az SMO-ágon marad, és $|\omega|<\omega_{\mathrm{low}}$ alatt vált vissza HFI-re. Más állapotokból $|\omega|\ge\omega_{\mathrm{high}}$ és követésképes HFI esetén vált SMO-ra. A 8-1. táblázat a nyolc állapotot és a kiértékelésben használt $0\ldots7$ kódot foglalja össze. A HFI és az SMO együttes tiltása nem külön állapot, hanem érvénytelen szenzor nélküli konfiguráció.

**8-1. táblázat: A hibrid koordinátor nyolc állapota és működési szerepe.**

| Kód | Állapot | Aktív számítás | Belépési feltétel és műszaki szerep |
|:---:|:---|:---|:---|
| 0 | Inicializálás | Kezdeti állapotok felvétele | Belépés kikapcsolt állapotból áramszabályozott vagy nyílt hurkú működés kérésekor |
| 1 | HFI-befogás | HFI-becslés és SMO-előtöltés | Kezdeti tengelykövetés és 16 ciklusos ($1{,}6\ \text{ms}$) $\pm\hat d$ pólusazonosítás; még nem megerősített polaritás, $i_{d,\mathrm{ref}}=i_{q,\mathrm{ref}}=0\ \text{A}$ |
| 2 | SMO-befogás | SMO-becslés és HFI-előtöltés | Az SMO kiválasztva ($|\omega|\ge\omega_{\mathrm{high}}$), de követéskészsége még nem igazolt |
| 3 | HFI-követés | HFI-becslés és SMO-előtöltés | Megerősített polaritás, befogott és követésképes kis sebességű becslő |
| 4 | Átváltási előtöltés | HFI-becslés és SMO-előtöltés | SMO-ról HFI-re visszaváltáskor az előzménytárak feltöltése 8 cikluson ($0{,}8\ \text{ms}$) át |
| 5 | SMO-követés | SMO-becslés és HFI-előtöltés | Követésképes nagy sebességű becslő |
| 6 | Újrazárás | Aktív ág és előtöltés | HFI-követés feltételeinek hiánya vagy $>30^\circ$-os SMO-szögugrás |
| 7 | Kikapcsolt megfigyelő | Nincs önálló becslés | Inaktív hajtás, közvetlen PWM-vezérlés, illetve a második tekercsrendszer külön megfigyelőpéldánya |

HFI-számításkor a polaritásmegerősítés hiánya korábbi HFI-követési, átváltási előtöltési vagy újrazárási állapotból újrazárást eredményez; megerősített polaritás mellett a HFI-befogási mód vagy a követéskészség hiánya is ide vezet. Nem megerősített induló polaritás esetén ehelyett HFI-befogás következik. Az újrazárási állapot feltételes állapot- és készültségjelzés, nem bizonyítja önmagában a fizikai szinkronvesztést; az előtöltés alatt is előfordulhat. Az SMO szögugrása ettől külön feltétel.

![8-5. ábra: A 8-állapotú hibrid állapotgép és a GTM–ADC mintavételi időzítés](<abrak/figures/chapter8/fig_8_5_state_machine_and_isr_timing.png>)

*8-5. ábra: A koordinátor állapotgépe és az időzítési modell. (a) A nyolc állapot átmeneti gráfja a $300 / 400\ \text{min}^{-1}$ hiszterézissel és a 8 ciklusos átváltási előtöltéssel. (b) A feszültségablak modelljének effektív időpontja ($56{,}8\ \mu\text{s}$) és a $w_u=0{,}568$ súlyozás; a fizikai mintavételi apertúrát az ábra nem méri.*

### 8.5.2. Inaktív ági előtöltés és ugrásvédelem

A 7.7.4. alfejezetben feltárt átváltási tranziensek elkerülésére az inaktív megfigyelőág belső állapota folyamatosan szinkronban marad az aktív ág elfogadott $(\theta^+,\omega^+)$ becslésével [[87]](https://doi.org/10.3390/electronics15163526):
1. **SMO-előtöltés HFI üzemben:** LUT-kiolvasás és Newton-lépés helyett a négymintás vivőperiódus átlagával előfeszíti az áram- és integrátorállapotot:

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

2. **HFI-előtöltés SMO üzemben és visszaváltás:** az injektálás ilyenkor kikapcsolt, a HFI szöge és sebessége az SMO kimenetét követi. Követésképes SMO mellett a rendszer megőrzi a megerősített polaritást és a befogott állapotot, így $300\ \text{min}^{-1}$-nél visszaváltáskor nem indít újabb 16 ciklusos pólustesztet. Ha a fordulatszám $\omega_{\mathrm{low}}$ alá csökken, $N_{\mathrm{warm}}=8$ ciklusos ($0{,}8\ \text{ms}$) előtöltés indul. A vivőinjektálás már működik, és feltölti az áram- és feszültségtárakat érvényes válaszokkal, a kimeneti szög azonban az előtöltés végéig az előrebecsült $\theta_{\mathrm{pred}}=W(\theta+\omega T_s)$ pályát követi.
3. **SMO szögugrás-védelem és DQ-keret átforgatás:** a koordinátor minden SMO-lépésben ellenőrzi az egy ciklus alatti szögugrást:

$$
\theta_{\mathrm{pred}}=W(\theta+\omega T_s),
\qquad
\Delta\theta_{\mathrm{jump}}=\bigl|W_\pi(\theta_{\mathrm{SMO}}^+-\theta_{\mathrm{pred}})\bigr|.
\tag{8.38}
$$

Ha $\Delta\theta_{\mathrm{jump}} > 30{,}0^\circ$ ($0{,}5236\ \text{rad}$), a koordinátor elveti az ugrást, visszaállítja a $\theta_{\mathrm{pred}}$ szöget, és 8 ciklusos újrazárási előtöltést indít. Ha folyamatos áramszabályozott üzemben bármely okból, például a $180^\circ$-os pólusfordításkor, $|\Delta\theta|>90^\circ$ szögugrás történik, a koordinátakeret-váltás $\Delta\theta$ szöggel elforgatja a $d$ és $q$ tengelyű PI-szabályozók integrátorait, előző hibáit és referencia-puffereit, így mérsékli a váltásból eredő szabályozási tranzienst.

A végleges beágyazott konfiguráció fő kalibrációs paramétereit a 8-2. táblázat, a $100\ \mu\text{s}$-os megszakítási ciklus szigorú hívási sorrendjét pedig a 8-3. táblázat foglalja össze.

**8-2. táblázat: A továbbfejlesztett helyzetbecslő fő kalibrációs paraméterei.**

| Modul | Paraméter | Jelölés | Érték | Fizikai szerep és méretezési alap |
|:---|:---|:---:|:---:|:---|
| **Koordinátor** | Feszültség-időablak súlya | $w_u$ | $0{,}568$ | Az újabb PWM-feszültség súlya az $51{,}8\ \mu\text{s}$-os GTM–ADC mintavételhez |
| **Koordinátor** | Alsó / felső váltási küszöb | $\omega_{\mathrm{low}}/\omega_{\mathrm{high}}$ | $300 / 400\ \text{min}^{-1}$ | SMO $\leftrightarrow$ HFI váltási hiszterézis ($125{,}66 / 167{,}55\ \text{rad/s}$) |
| **Koordinátor** | SMO-szögugrás határa | $\Delta\theta_{\max}$ | $30{,}0^\circ$ | Egyciklusos SMO szögugrás-korlát a 8 ciklusos visszaváltáshoz |
| **HFI** | Vivőamplitúdó | $A$ | $5{,}0\ \text{V}$ | A $-2{,}5\ \text{kHz}$-es forgó vivő amplitúdója (első 2 ciklusban $2{,}5\ \text{V}$) |
| **HFI** | Jelölttávolság | $\delta$ | $5{,}0^\circ$ | A két LUT-szögjelölt ($\theta_0\pm\delta$) fél-átfogása ($0{,}0873\ \text{rad}$) |
| **HFI** | Érzékenységi küszöb | $S_{\min}$ | $0{,}12\ \text{rad}^{-1}$ | Minimális irány-érzékenységi kapu ($\mathcal C$) |
| **HFI** | Arányos / integrális / gyorsulási erősítés | $K_P,K_I,K_A$ | $220,\ 15\,000,\ 10\,000$ | Ütemezett harmadrendű PLL-erősítések |
| **HFI** | Befogási / újrakeresési hibaküszöb | $e_{\mathrm{lock}},e_{\mathrm{unlock}}$ | $0{,}015 / 0{,}105\ \text{rad}^{-1}$ | Behúzás $\leftrightarrow$ követés normált hibaküszöbei |
| **HFI** | Modellköltség küszöbe | $J_{\mathrm{lock}}$ | $0{,}028$ | Belépési modellköltség-küszöb (kilépési határ: $4 J_{\mathrm{lock}}=0{,}112$) |
| **HFI** | Pólusfordítás küszöbe | $h_{\mathrm{flip}}$ | $0{,}004$ | A 16 ciklusos ($\pm 1{,}75\ \text{V}$) $\pm\hat d$ pólusteszt fordítási küszöbe |
| **SMO** | Áramhiba-határréteg | $\varepsilon$ | $8{,}3\ \text{A}$ | Az implicit Super-Twisting simított határréteg-szélessége |
| **SMO** | Super-Twisting erősítések | $K_1, K_2$ | $4{,}4,\ 41\,441$ | Super-Twisting gyökös és integrális erősítések |
| **SMO** | Detektorlépés | $\delta_s$ | $0{,}33^\circ$ | Véges differenciás LUT feszültségérzékenység lépésköze |
| **SMO** | Arányos és integrális PLL-erősítés | $K_{P,\mathrm{S}},K_{I,\mathrm{S}}$ | $209,\ 55\,674$ | Nagy sebességű PI-PLL erősítések ($\omega_{\max}=6000\ \text{min}^{-1}$) |

**8-3. táblázat: A $100\ \mu\text{s}$-os gyors megszakítási ciklus végrehajtási sorrendje.**

| Lépés | Eljárás | Tekercs | Művelet és adatkapcsolat |
|:---:|:---|:---:|:---|
| **1.** | Mérési adatok beolvasása | Közös | Fázisáramok és 1 referencia-szögminta beolvasása; $>500\ \text{min}^{-1}$ felett a második szinkron soros szögolvasás elmarad |
| **2.** | Cikluskezdeti pillanatkép | Első | A szög, a sebesség és az indulási engedély rögzítése mindkét tekercsrendszer számára |
| **3.** | Szögadatok előállítása | Első | Az előző ciklus végén előállított $\theta_{H1}$ és a hozzá tartozó $\sin/\cos$ értékek átvétele a mezőorientált szabályozáshoz |
| **4.** | Megfigyelőfrissítés | Első | Áramtár léptetése, az aktív becslő számítása és az inaktív ág előtöltése, majd az állapotgép és a $\Delta\theta_{\mathrm{diag}}$ frissítése |
| **5.** | Áramszűrés és áramszabályozás | Első | Kétpontos FIR vivőkioltás ($\mathbf i_{\mathrm{clean}}$), $dq$ PI-szabályozás és előrecsatolás; az indulás lezárásáig $\mathbf i_{\mathrm{ref}}=\mathbf 0,\ \omega_{\mathrm{ctrl}}=0$ |
| **6.** | Injektálás és feszültségrekonstrukció | Első | Feszültségtár léptetése, vivő és $\pm\hat d$ pólusimpulzus hozzáadása, majd a holtidő-kompenzált $\mathbf u_0$ visszaszámítása |
| **7.** | Követő tekercsrendszer szabályozása | Második | A közös pillanatképből képzett $\theta_{H2}$ és szinkronizált vivőlépés használata, külön megfigyelőhívás nélkül |

A 8-1. ábra zárt adatfolyamának felbontásakor a megfigyelő a már tárolt feszültség- és áramelőzményeket használja; az ugyanebben a megszakításban később rekonstruált feszültség a következő kiértékelések előzménye lesz. A FOC számára a 3. lépésben átvett szög a cikluskezdeti pillanatképből származik, nem a 4. lépésben frissített állapot azonnali visszacsatolása. Ezért a jelúti nyilak és a táblázat sorrendje nem felcserélhető.

---

## 8.6. Tervezési válaszok a kiinduló korlátokra

A 8-4. táblázat tételesen szembeállítja a 7. fejezet záró 7-3. táblázatában rögzített tizenkét kiinduló korlátot a jelen fejezetben levezetett matematikai és szoftverarchitekturális megoldásokkal.

**8-4. táblázat: Tervezési válaszok a 7-3. táblázatban rögzített korlátokra.**

| # | Ág | A kiinduló eljárás korlátja (7-3. táblázat) | A továbbfejlesztett teljes fluxustérképes architektúra megoldása | Egyenlet / Alfejezet |
|:---:|:---:|:---|:---|:---:|
| **1.** | HFI | $k_{\mathrm{diag}}=1-L_{dd}/L_{qq}$ eltűnik vagy előjelet vált nagy terhelésen | Teljes $2\times 2$-es $\mathbf L(\mathbf i_{dq})$ tenzoros 3-intervallumos áramválasz-predikció két szögjelöltre ($\theta_0\pm 5^\circ$) és skálafüggetlen LS-illesztés | (8.18)–(8.21), 8.3.2–8.3.3. |
| **2.** | HFI | Téves zárás izotróp tartományban ($\rho_L\to 0$) | Explicit irány-érzékenységi mérték ($S$) és kapuzás ($S > S_{\min}=0{,}12\ \text{rad}^{-1}$), amely alatt $e=0$ és $a=0$ | (8.21)–(8.22), 8.3.3. |
| **3.** | HFI | Maradó szöghiba kereszttelítődés és horony-harmonikusok miatt | Kereszttag-szimmetrizált, $2{,}5\ \text{kHz}$-re forgatott $\mathbf L_{\mathrm{mean}}$ + közös középszögű 6. felharmonikus közvetlenül a prediktorban | (8.4)–(8.8), 8.1.2–8.1.3. |
| **4.** | HFI | $\hat\theta_H$ és $\hat\theta_H+\pi$ felcserélődése, $52\ \text{ms}$-os zavarérzékeny impulzusteszt | Szinkronizált 16 ciklusos ($1{,}6\ \text{ms}$, $\pm 1{,}75\ \text{V}$) nulla középértékű $\pm\hat d$ impulzus, indulási nyomatékzár és fésűszűrt energiaarány ($h$) | (8.15), (8.25)–(8.26), 8.3.1, 8.3.4. |
| **5.** | SMO | Differenciális $L_d,L_q$ behelyettesítése konstans induktivitású EEMF-egyenletbe | Középponti, teljes fluxustérképes nem-ohmos feszültségmodell $\mathbf v(\theta_c)$ és $\mathbf B=\mathbf R\mathbf L\mathbf R^T/T_s$ tenzor | (8.27)–(8.28), 8.4.1. |
| **6.** | SMO | Az $\mathbf e$ és az aktív fluxus iránya eltér, külön $\vartheta_{\mathrm{flux}}$ táblakorrekció | A megfigyelt $\mathbf v_{\mathrm{obs}}$ közvetlen összevetése a $\mathbf v(\theta_c\pm 0{,}33^\circ)$ véges differenciás LUT fázisdetektorral | (8.34), 8.4.3. |
| **7.** | SMO | Állandó $R_s^r=3{,}75\ \text{m}\Omega$ miatti hőmérsékletfüggő feszültséghiba | A 6. fejezetben azonosított, hőmérséklet-kompenzált $R_\Sigma(T)$ ellenállásmodell közvetlen használata mindkét megfigyelőben | (8.18), (8.31), 8.3–8.4. |
| **8.** | SMO | SVPWM előtti feszültségparancs bemenet és mintavételi fázishiba | SVPWM utáni, simított holtidő-kompenzációval végzett kapocsfeszültség-rekonstrukció és $w_u=0{,}568$ időbeli feszültség-súlyozás | (8.11)–(8.12), 8.2.3. |
| **9.** | SMO | $\alpha_E=0{,}5$ LPF fáziskésés és explicit Euler-integrátor amplitúdóhiba | LPF nélküli implicit trapéz-megfigyelő (0. lépés + $1\times$ Newton), normatartó Cayley-forgatású $\mathbf z_r$ integrátorral | (8.29)–(8.33), 8.4.2. |
| **10.** | Átváltás | Minőségkapu nélküli, pusztán időzítőre épülő $5\ \text{ms}$-os áttűnés | 8-állapotú koordinátor, követéskészség kapuk, vivőmentes SMO-előtöltés, pólusmegőrző HFI-előtöltés, 8 ciklusos átváltási előtöltés és $>30^\circ$ ugrásvédelem | (8.36)–(8.38), 8.5.1–8.5.2. |
| **11.** | Átváltás | Kevert szögből képzett sebességlökés és PI-szabályozó tranziens | Korlátozott PI-sebesség, kétpontos FIR vivőkioltás és szabályozói koordinátakeret-váltás | (8.10), (8.35), 8.2.2, 8.5.2. |
| **12.** | Végrehajtás | A két tekercsrendszer és a kétszeres SMO-hívás időzítési kétértelműsége | Cikluskonzisztens cikluskezdeti pillanatkép; az első tekercsrendszerben számított, a második által követett szög és ágválasztás | (8.9), 8-3. táblázat, 8.2.1. |

A táblázat a követelményekhez rendelt tervezett megoldásokat foglalja össze; teljesülésük az egyes vizsgálatok érvényességi körén belül értékelhető. A 9. fejezet eltérő pontkészletű, párosítás nélküli MIL-mátrixokat tárgyal; a fluxus $-10\%$-os perturbációja sikertelen esetet is eredményezett. A 10. fejezet a rendelkezésre álló próbapadi trajektóriákat értékeli, általános robusztussági igazolás nélkül.

**8-5. táblázat: A tervezési válaszokhoz kapcsolódó vizsgálatok és korlátaik.** A sorszámok a 8-4. táblázatra utalnak, a hivatkozások a részletes eredményeket és feltételeket adják meg.

| Tervezési válasz | Rendelkezésre álló bizonyíték | Az igazolás határa |
|:---|:---|:---|
| 1–3. HFI-modell, érzékenység és harmonikusok | 6.6.1., 8.1., 9.6.2., 9.6.4. és 9.6.6.: mért táblák, interpolált C-tenzor, HFI-pontok és párosított perturbáció | A tenzorellenőrzés véges mintájú; a kvázistatikus jelöltköltség példája nem egyértelmű detektorkarakterisztikát is ad. A szimulációs SMO H6-kontrollja nem az ECU HFI-kompenzációjának független igazolása. |
| 4. Indulási pólus | 9.6.2.: fordított pólusú, zajos indulás és három terhelési munkapont | A három munkapont nem három független indulás. A próbapadi sikerarány nincs meghatározva. |
| 5–7. SMO és ellenállásmodell | 6.6.5., 9.6.3–9.6.4. és 10.4.: feltételes ellenállásdiagnosztika, átváltás és rögzített SMO-lefutások | A negatív fluxuseltérítés sikertelen esetet adott. Az egyes modellösszetevők önálló hatása nincs szétválasztva. |
| 8–9. Feszültségrekonstrukció és numerika | 8.2.3–8.4. és 10.1.2.: implementációs levezetés és előzetes időzítési megfigyelés | A fizikai mintavételi apertúra és az önálló összehasonlító mérés még nem igazolt. |
| 10–12. Átváltás és végrehajtás | 8-3. táblázat, 9.6.3. és 10.2–10.4.: hívási sorrend, MIL-zavarpróbák és próbapadi trajektóriák | A teljes megszakítás legrosszabb futásideje és teljes veremhatára nincs meghatározva. A mérés és az objektumfájlok verzióazonossága nem bizonyított. |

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
