# 5. A teljes fluxustérképre épülő szenzor nélküli helyzetbecslő

A 4-2. ábrán látható, hogy az $i_d=0\ \text{A}$, $i_q=140\ \text{A}$ munkapontban a két főátlóbeli differenciális induktivitás már csaknem egyenlő, a kereszttag azonban továbbra is jelentős. A teljes induktivitásmátrix így erős telítődésben is hordozza azt az irányfüggést, amelyből a kis sebességű becslő szöginformációt nyerhet. Nagyobb fordulatszámon a redukált feszültségmodell mellett fellépő terhelésfüggő szögeltolás indokolja a teljes mágneses karakterisztika beépítését. A fejezetben bemutatott hibrid megfigyelő mindkét ága a 2. fejezet nemlineáris motorleírására és a 3. fejezetben azonosított keresőtáblákra épül [[23]](https://doi.org/10.1109/TIA.2006.882646), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[63]](https://doi.org/10.1109/TIA.2013.2258876).

A fejezet felépítése a jelfeldolgozási lánc sorrendjét követi:
1. **Közös mágneses modell és keresőtáblák (5.1. alfejezet):** a forgási fluxusvektor és a differenciális induktivitásmátrix definíciója, az átlagos induktivitástábla szimmetrizálása és nagyfrekvenciás főirány-kalibrációja, valamint a hatodik térbeli felharmonikus táblák illesztése.
2. **Végrehajtási keret és jelút (5.2. alfejezet):** a két tekercsrendszer $100\ \mu\text{s}$-os szinkronizációja, az áramszabályozó előtti vivőkioltó szűrés, valamint az effektív állórészfeszültség előállítása.
3. **Kis sebességű HFI-becslő (5.3. alfejezet):** a $2{,}5\ \text{kHz}$-es forgó vivőinjektálás, a két szögjelölt háromintervallumos áramválasz-predikciója, a skálafüggetlen fáziszárt hurok és az indulási pólusmegerősítés.
4. **Nagy sebességű SMO-becslő (5.4. alfejezet):** a keresőtáblás nem ohmos modellfeszültség, a Cayley-forgatású Super-Twisting árammegfigyelő és a véges differenciás fázisdetektor.
5. **Hibrid koordinátor és tervezési összegzés (5.5–5.6. alfejezet):** a két megfigyelőág közötti hiszterézises átváltás, az inaktív ág előtöltése, az ugrásvédelem és a 4. fejezet korlátaira adott válaszok összefoglalása.

**Saját hozzájárulás.** A fejlesztés önálló eredménye a fluxustérképre épülő két becslőág (HFI és implicit SMO), az indulási pólusazonosítás, a hibrid koordinátor, az inaktív ág előtöltése és a feszültségminták ciklusonkénti súlyozása. A szoftveres modell a hurokban (MIL) szimulációs környezet és az elektronikus vezérlőegység (ECU) célhardveres kódja közötti szerkezeti eltéréseket a 6-1. táblázat foglalja össze. A teljes hibrid helyzetbecslő jelútját és moduljainak adatkapcsolatát az 5-1. ábra mutatja be.

![5-1. ábra: A teljes fluxustérképes hibrid helyzetbecslő adatfolyama](<../abrak/figures/chapter8/fig_8_1_full_lut_architecture.png>)

*5-1. ábra: A teljes fluxustérképes hibrid helyzetbecslő adatfolyama a $100\ \mu\text{s}$-os gyors ciklusban.*

## 5.1. Motorleírás és keresőtáblák

### 5.1.1. Forgási fluxusvektor és differenciális induktivitás

Az álló $\alpha\beta$ és a forgó $dq$ koordinátarendszer között a (2.2) szerinti $\mathbf P(\theta)$ forgatómátrix teremt kapcsolatot. A motor tényleges villamos szöge és szögsebessége $\theta_e$ és $\omega_e$, becsült értékük $\hat\theta_e$ és $\hat\omega_e$, a keresőtábla kiértékeléséhez választott villamos szöget pedig $\theta$ jelöli:

$$
\mathbf x_{\alpha\beta}=\mathbf P(\theta)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf P^T(\theta)\mathbf x_{\alpha\beta}.
\tag{5.1}
$$

A $T_s=100\ \mu\text{s}$ lépésközű megvalósítás a 2.1.2. alfejezetben definiált $W(\cdot)\in[0;2\pi)$ és $W_\pi(\cdot)\in[-\pi;\pi)$ szögvisszahajtó operátorokat, valamint a $\operatorname{sat}_b(x)=\min(b,\max(-b,x))$ szimmetrikus telítési korlátozást használja.

A (2.3) és (2.5) állórészi feszültségegyenletben a fluxuskapcsolódás forgási tagja $\omega_e\mathbf J\boldsymbol\lambda_{dq}$. A megfigyelő ezt a $90^\circ$-kal elforgatott fluxusvektort $\boldsymbol\lambda^\perp=\mathbf J\boldsymbol\lambda_{dq}$ alakban tárolja. A 3. fejezetben azonosított keresőtáblák az $\mathbf i_{dq}=[i_d,i_q]^T$ áramvektor függvényében, $18\times27$ rácsponton ($i_d\in[-260;+80]\ \text{A}$, $i_q\in[-260;+260]\ \text{A}$, $20\ \text{A}$ lépésközzel) adják meg a forgási fluxuskomponenseket és a differenciális induktivitásmátrix elemeit:

$$
\begin{gathered}
\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta)=
\begin{bmatrix}
\lambda^\perp_d\\
\lambda^\perp_q
\end{bmatrix}
=
\begin{bmatrix}
-\lambda_q(\mathbf i_{dq},\theta)\\
\lambda_d(\mathbf i_{dq},\theta)
\end{bmatrix},\\
\mathbf L_{dq}(\mathbf i_{dq},\theta)=
\begin{bmatrix}
L_{dd} & L_{dq}\\
L_{qd} & L_{qq}
\end{bmatrix}
=\frac{\partial(\lambda_d,\lambda_q)}{\partial(i_d,i_q)}.
\end{gathered}
\tag{5.2}
$$

A megfigyelőben az áramderivált számításához használt differenciális induktivitásmátrixot $\mathbf L_{dq,\mathrm{obs}}$ jelöli. Kiolvasás előtt a szoftver ellenőrzi a $|i_d|,|i_q|\le350\ \text{A}$ áramhatárt, az érvényes tartományon belül pedig a táblaperemre ($[-260;+80]\ \text{A}$, illetve $[-260;+260]\ \text{A}$) telíti az indexeket. A mátrix invertálhatóságát a $D=\det\mathbf L_{dq,\mathrm{obs}}=L_{dd}L_{qq}-L_{dq}L_{qd}>10^{-10}\ \text{H}^2$ feltétel ellenőrzi (ha ez nem teljesül, a kiértékelés érvénytelen). A fejezet egyenleteiben $R_s=8{,}0\ \text{m}\Omega$ a megfigyelő rögzített összevont állórész-modell-ellenállása, amely közel áll a 3.2. alfejezet $R_\Sigma(22\,{}^\circ\text{C})=7{,}82\ \text{m}\Omega$ értékéhez, míg a hőmérsékletfüggő adaptációt a 7.8. alfejezet tárgyalja.

### 5.1.2. Szimmetrizálás és hasonlósági forgatás

A 3. fejezetben azonosított nyers induktivitástábla a forgó motor állandósult feszültségmérlegéből, szomszédos áramrácspontok fluxuskülönbségéből készült, míg a kis sebességű szögbecslés a $2{,}5\ \text{kHz}$-es vivőfeszültségre adott áramválasz irányát követi. A nyers táblával végzett próbapadi mérésekben az állandósult villamos szöghiba kis pozitív áramnál negatív volt (közel $-8{,}4^\circ$ csúccsal), közepes terhelésen megszűnt, nagy áramon pedig pozitív előjelet vett fel (5-2. ábra (b) panel). A megfigyelőben használt, villamos szög szerint átlagolt $\bar{\mathbf L}_{dq,\mathrm{obs}}$ keresőtábla ezért két lépésben, a kereszttagok szimmetrizálásával és ortogonális hasonlósági forgatással igazítja a modellt a nagyfrekvenciás áramválaszhoz.

Konzervatív koenergiafüggvény ($W_{\mathrm{co}}(i_d,i_q)$) esetén a Schwarz-tétel szerint a két kereszttag egyenlő ($L_{dq}=\partial^2 W_{\mathrm{co}}/\partial i_d\partial i_q=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538), [[57]](https://doi.org/10.1109/CDC.2014.7040330), a forgó méréssel azonosított nyers táblákban azonban az ohmos és inverteres feszültségmodell maradó hibája miatt eltértek egymástól (3.6. alfejezet). Az első lépés ezért az üzemi tartományban mindkét nyers kereszttagot a számtani átlagukkal helyettesíti:

$$
\bar L_{dq,\mathrm{sym}}=\frac{L_{dq,0}+L_{qd,0}}{2},
\qquad
\mathbf L_{\mathrm{sym}}=
\begin{bmatrix}
L_{dd,0} & \bar L_{dq,\mathrm{sym}}\\
\bar L_{dq,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}.
\tag{5.3}
$$

Egy szimmetrikus $2\times 2$-es differenciális induktivitásmátrix sajátvektorai kijelölik a legkisebb és a legnagyobb induktivitás merőleges főirányait ($\theta_{\mathrm{p}}$), amelyek $\bar L_{dq,\mathrm{sym}}\ne 0$ esetén elfordulnak a $dq$ tengelyektől [[23]](https://doi.org/10.1109/TIA.2006.882646). A $2{,}5\ \text{kHz}$-es próbapadi azonosítás két okból mutatott főirány-eltérést a nyers táblától: kis áramon az $i_d=i_q=0\ \text{A}$ rácsponti lokális fluxuscsúcs torzította az $L_{dq,0}$ tagot, nagy áramon pedig a nagyfrekvenciás örvényáramú árnyékolás erősebben csökkentette az $L_{qq}$-t [[39]](https://doi.org/10.1109/TIA.2003.816538), [[121]](https://doi.org/10.1109/TIE.2014.2327590), ellentétes irányba tolva az állandósult szöghibát (5-2. ábra (b) panel).

![5-2. ábra: Táblázati főiránykorrekció és nagyfrekvenciás mérési ellenőrzés](<../abrak/figures/chapter8/fig_8_2_inductance_axis_calibration.png>)

*5-2. ábra: Az átlagos induktivitástábla főiránykorrekciója az $i_d=0\ \text{A}$ metszeten (a). A nyers és a kalibrált táblával mért villamos szöghiba $2{,}5\ \text{kHz}$-en és az MTPA-pályán kiértékelt $\alpha_{\mathrm{kal}}$ illesztés (b).*

Mivel a főirány-eltérés közel $-\Delta\theta_{\mathrm{p}}$ szöghibát okoz, a második lépés a kizárólag $I_{\mathrm{mag}}=\sqrt{i_d^2+i_q^2}$-től és $i_q$ előjelétől függő $\alpha_{\mathrm{kal}}=\alpha_{\mathrm{kis}}+\alpha_{\mathrm{nagy}}$ szöggel végrehajtott ortogonális hasonlósági transzformációval forgatja el $\mathbf L_{\mathrm{sym}}$-et ($\bar{\mathbf L}_{dq,\mathrm{obs}}$, pontos egyenletek: F.3.5. alfejezet, (F.33)–(F.34)). Az áramnorma-függő forgatás a szomszédos szögjelöltek érzékenységét és a mátrix sajátértékeit is változatlanul hagyja (4.7. alfejezet). Az 5-2. ábra (b) panelje szerint a kisáramú tag csúcsa $-8{,}5^\circ$, a nagyáramú pedig $\pm 6{,}5^\circ$-hoz tart, amivel a nyers tábla $\pm 8{,}4^\circ$-os hibája a teljes tartományban $\pm 2{,}3^\circ$-on belülre ($1{,}3^\circ$ RMS) csökkent.

### 5.1.3. A hatodik térbeli felharmonikus tábla és kalibrációja

A 3.4. alfejezetben azonosított $h\in\{2,4,6\}$ térbeli felharmonikus rendek közül a 12 állórészhornyos, 8 pólusú ($p=4$) gépben az ötödik és hetedik mezőfelharmonikus a $dq$ rendszerben hatodik rendű ($6\theta_e$) hullámként jelenik meg és dominál (F-16. táblázat, 7.7. alfejezet) [[15]](https://doi.org/10.1002/9781118524336), [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160). A hatodik rendű összetevő kompenzációja nélkül a szöghiba egy villamos periódus alatt hat teljes lengést végez (5-3. ábra (a) panel) [[94]](https://doi.org/10.1109/ACCESS.2021.3136917). A szimmetrizált és előforgatott hatodik rendű tagokat a $2{,}5\ \text{kHz}$-es örvényáramú fáziseltolódás ($\phi_6$, legfeljebb $-30^\circ$) és mezőgyengítési skálázás ($g_6\in[0{,}65;1{,}20]$) figyelembevételével kalibrálja a szoftver $\mathbf H_{A6,\mathrm{kal}}$ és $\mathbf H_{B6,\mathrm{kal}}$ táblákra (F.3.5. alfejezet, (F.35)) [[121]](https://doi.org/10.1109/TIE.2014.2327590).

Az átlagos és a hatodik rendű tagok összegéből a megfigyelő szögfüggő differenciális induktivitásmátrixa bármely $\theta_e$ villamos szögnél:

$$
\begin{gathered}
\mathbf L_{dq,\mathrm{obs}}(\mathbf i_{dq},\theta_e)
=\bar{\mathbf L}_{dq,\mathrm{obs}}(\mathbf i_{dq})
\\
{}+\mathbf H_{A6,\mathrm{kal}}(\mathbf i_{dq})\cos(6\theta_e)
\\
{}+\mathbf H_{B6,\mathrm{kal}}(\mathbf i_{dq})\sin(6\theta_e),
\end{gathered}
\tag{5.4}
$$

és ugyanezzel a szerkezettel egészül ki a forgási feszültséghez tartozó $\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta_e)$ fluxusvektor is. A $\cos(6\theta_e)$ és $\sin(6\theta_e)$ tényezőket a szoftver hatodrendű Csebisev-polinom-rekurzióval állítja elő, külön trigonometrikus függvényhívás nélkül [[122]](https://doi.org/10.1201/9781420036114). Az 5-3. ábra igazolja, hogy míg üresjáratban ($\phi_6=0^\circ$) a nyers hatodik tábla is közel tizedére csökkenti a szöghiba-hullámot, terhelésen a fázis- és amplitúdó-kalibráció elengedhetetlen.

![5-3. ábra, felső panelek](<../abrak/figures/chapter8/fig_8_2b_sixth_harmonic_compensation_felso.png>)

*5-3. ábra: A hatodik térbeli felharmonikus kompenzációja $50\ \text{min}^{-1}$-en. (a) Üresjáratban a szöghiba amplitúdója egy villamos periódusban $5{,}9^\circ$-ról $0{,}6^\circ$-ra csökkent.*

![5-3. ábra, alsó panelek](<../abrak/figures/chapter8/fig_8_2b_sixth_harmonic_compensation_also.png>)

*5-3. ábra (folytatás): (b) A hatodik rendű szöghiba-amplitúdó öt terhelési lépcsőn.*

## 5.2. A végrehajtási keret, jelút és feszültségrekonstrukció

Az 5.1. alfejezetben felépített keresőtáblás mágneses modellt a kis sebességű (5.3. alfejezet) és a nagy sebességű (5.4. alfejezet) becslőág közös, $T_s=100\ \mu\text{s}$ lépésközű megszakítási keretben értékeli ki. Ehhez rögzíteni kell a két tekercsrendszer szinkronizációját, a közös áram- és feszültség-előzménytárak frissítési rendjét, a vivőáram leválasztását az áramszabályozó előtt, valamint a mintavételi ablakra jutó effektív állórészfeszültség rekonstrukcióját.

### 5.2.1. Kéttekercselésű szinkronizáció és cikluskezdeti pillanatkép

A két háromfázisú tekercsrendszer ($H1$ és $H2$) mezőorientált szabályozása egymás után fut le minden $T_s=100\ \mu\text{s}$-os gyors megszakítási ciklusban, a félbeszakított operációsrendszer-feladat $1024\ \text{B}$-os, memóriavédelmi egységgel (MPU) őrzött vermén [[46]](https://doi.org/10.1109/TPEL.2019.2900599), [[91]](https://doi.org/10.3390/en16031326). A futásidő- és veremkorlát betartására a helyzetbecslőt kizárólag az első tekercsrendszer ($H1$) futtatja: a közös állapotot, villamos szöget, szögsebességet és nyomatékengedélyt egyetlen koordinátor frissíti, a második tekercsrendszer ($H2$) pedig követőként veszi át az eredményt. Mivel a megfigyelő az első tekercsrendszer áramszabályozása előtt fut le, a koordinátor még a ciklus elején atomi pillanatképben rögzíti az előző ciklus végén előállított $\theta_{H1}=\theta_{\mathrm{ctrl}}$ szabályozói szöget, $\omega_{H1}$ sebességet és nyomatékengedélyt, míg az aktuális ciklusban számított új becslés a következő cikluskezdeti pillanatképpel lép életbe. Így mindkét áramszabályozó garantáltan azonos időponthoz tartozó állapotból dolgozik, a második tekercsrendszer szögét pedig a rögzített $\Delta\theta_{\mathrm{winding}}$ tekercseltolás adja:

$$
\theta_{H2}=W\bigl(\theta_{H1}+\Delta\theta_{\mathrm{winding}}\bigr),
\qquad
\omega_{H2}=\omega_{H1}.
\tag{5.5}
$$

Kikapcsolt vagy hibaállapotból áramszabályozott üzembe lépve a koordinátor még a pillanatkép rögzítése előtt alaphelyzetbe állítja a megfigyelőt és fizikai szögszenzor kiolvasása nélkül $(\hat\theta_e=0\ \text{rad},\ \hat\omega_e=0\ \text{rad/s})$ kezdőállapotból indítja a becslést. Amíg a kezdeti szög- és pólusazonosítás le nem zárul, a nyomatékengedély hamis marad: ez idő alatt a gyors szabályozási hurok $\mathbf i_{\mathrm{ref}}=\mathbf 0$ áramreferenciát és $\omega_{\mathrm{ctrl}}=0\ \text{rad/s}$ előrecsatolási sebességet ír elő, miközben a megfigyelő belső sebességbecslése zavartalanul fut.

A két becslőág időablakos számításaihoz a koordinátor az első tekercsrendszer álló $\alpha\beta$ rendszerbeli áram- és feszültségmintáit két ötelemű előzménytárban ($\mathbf i_0,\dots,\mathbf i_4$ és $\mathbf u_0,\dots,\mathbf u_4$, ahol $j=0$ a legfrissebb elem) tartja, a második tekercsrendszer pedig csak saját áramtárat vezet a vivőszűréshez.

### 5.2.2. Kétpontos vivőkioltó szűrő az áramszabályozó előtt

Kis fordulatszámon a helyzetbecsléshez injektált $f_c=2{,}5\ \text{kHz}$ frekvenciájú ($T_c=4T_s=400\ \mu\text{s}$ periódusidejű) négylépéses forgó feszültségvivő nagyfrekvenciás áramválaszt kelt a mért fázisáramokban. Ha ez közvetlenül bekerül az arányos–integráló (PI) áramszabályozókba, $2{,}5\ \text{kHz}$-es feszültséghullámosságot okoz az $\mathbf u_{dq}^*$ parancsban, próbapadi $25\ \text{N}\,\text{m}$-es csúcsterhelésen ($\approx 210\ \text{A}$ alapharmonikus áram mellett) pedig téves túláramvédelmi leoldást válthat ki [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246). Mivel a $4T_s$ periódusú vivő két mintával ($2T_s=200\ \mu\text{s}=\frac{1}{2}T_c$) eltolt értékei ellentétes előjelűek, egy kétpontos, véges impulzusválaszú (FIR) fésűszűrő távolítja el a vivőáramot (aktív injektálás és legalább 3 egymást követő vivőlépés után):

$$
\mathbf i_{\mathrm{clean}}=\frac{\mathbf i_0+\mathbf i_2}{2},
\qquad
H_1(z)=\frac{1+z^{-2}}{2}.
\tag{5.6}
$$

A $H_1(z)$ szűrő átvitele $f_c=2{,}5\ \text{kHz}$-en ($2\pi f_c T_s=\pi/2$) pontosan zérus ($|H_1(e^{j\pi/2})|=|\cos(\pi/2)|=0$), így az állandósult vivőt kioltja, változó amplitúdójú vagy fázisú áramválaszból azonban maradhat tranziens összetevő. A PI-áramszabályozók és a túláramvédelem a teljes áramtartományban ezt a vivőmentes $\mathbf i_{\mathrm{clean}}$ áramot használják, inaktív injektálásnál pedig közvetlenül a már előállított nyers $\mathbf i_0$ áramot tartják meg, így nincs szükség a szűrt áram külön Park-transzformációjára.

### 5.2.3. Közvetlen feszültséginjektálás és súlyozás

A 4.7. alfejezetben feltárt modellhiba kiküszöböléséhez az első tekercsrendszer $\mathbf u_0$ feszültségtárába a nagyfrekvenciás gerjesztéssel növelt, moduláció előtti állórész-feszültségparancsnak kell kerülnie [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[26]](https://doi.org/10.1109/63.486169). Az áramszabályozóban a feszültségút négy egymást követő lépésből áll:
1. Az inverz Park-transzformáció a PI-szabályozó és a keresőtáblás előrecsatolás $\mathbf u_{dq}^*$ kimenetéből a (2.16) szerinti, $\tau_u=300\ \mu\text{s}$-mal előretartott $\theta_{e,u}$ szöggel előállítja az álló rendszerbeli $\mathbf u_{\alpha\beta,\mathrm{ctrl}}=\mathbf P(\theta_{e,u})\mathbf u_{dq}^*$ szabályozói feszültségvektort (míg a Park-transzformáció a $\tau_i=89\ \mu\text{s}$-mal előretartott $\theta_{e,i}$ szöget használja, 2.2.4. alfejezet, 2-6. ábra).
2. Aktív nagyfrekvenciás gerjesztés esetén az injektáló eljárás **közvetlenül az $\alpha\beta$ feszültségvektorhoz adja hozzá** az $\mathbf u_{\mathrm{inj}}$ gerjesztőfeszültséget (5.3.1. alfejezet), majd az első tekercsrendszeren ezt a teljes $\mathbf u[k]$ vektort belépteti az előzménytár $\mathbf u_0$ helyére:

   $$
   \mathbf u[k]=\mathbf u_{\alpha\beta,\mathrm{ctrl}}+\mathbf u_{\mathrm{inj}},
   \qquad
   \mathbf u_{\mathrm{inj},H2}=\mathbf P\bigl(\Delta\theta_{\mathrm{winding}}\bigr)\mathbf u_{\mathrm{inj},H1}.
   \tag{5.7}
   $$

3. A második tekercsrendszer szinkronban veszi át az első tekercsrendszer vivőlépését és az (5.7) szerint $\Delta\theta_{\mathrm{winding}}$ szöggel elforgatva adja hozzá saját $\mathbf u_{\alpha\beta,\mathrm{ctrl}}$ feszültségéhez, így mindkét tekercsrendszer ugyanazt a fizikai rotortengelyt gerjeszti.
4. Az inverz Clarke-transzformáció és a térvektormoduláció (SVPWM) már erre a vivővel növelt $\mathbf u[k]$ feszültségparancsra alkalmazza a kalibrált holtidő-kompenzációt és a nullsorrendű eltolást (2.2.4. alfejezet) [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411). Mivel a modulátor holtidő-kompenzációja révén a kapcsokon közvetlenül az előírt parancs jelenik meg, a célhardveres megfigyelőben nincs szükség a kitöltési tényezőkből történő utólagos holtidő-visszaszámításra.

A valós mikrovezérlőben az általános időzítőmodul (GTM) a fázisáramok analóg–digitális (ADC) átalakítását a $k$-adik $[0;\ 100]\ \mu\text{s}$-os PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja el, ami a $\approx 5{,}0\ \mu\text{s}$ analóg szűrési és átalakítási késleltetéssel együtt $+56{,}8\ \mu\text{s}$ effektív mintavételi időpontot ad az $\mathbf i_0=\mathbf i[k]$ árammintára (az előző $\mathbf i_1=\mathbf i[k-1]$ minta $-43{,}2\ \mu\text{s}$-nál született, 5-4. ábra felső sávja). Az átalakítás lezárultáig ($0\to +56{,}8\ \mu\text{s}$) a processzormagon az alacsonyabb prioritású operációsrendszer-feladatok futnak, majd $+56{,}8\ \mu\text{s}$-nál az ADC-megszakítás elindítja a gyors szabályozási ciklust. Mivel a megfigyelő és a két tekercsrendszer szabályozásának együttes futásideje átlagosan $44\ldots 54\ \mu\text{s}$ (7.4. alfejezet), a számítás átnyúlik a $100\ \mu\text{s}$-os periódushatáron ($\approx 108\ \mu\text{s}$-ig). A $+56{,}8\ \mu\text{s}$-os árammintából számított $\mathbf u[k]$ feszültségparancsot a GTM árnyékregiszterei ezért a $200\ \mu\text{s}$-os periódushatáron élesítik (effektív középpontja $+267{,}8\ \mu\text{s}$), ami a 2.2.4. alfejezetben (2-6. ábra) bemutatott $T_{d,\mathrm{kal}}=\tau_u-\tau_i=300-89=211\ \mu\text{s}$ ($\approx 2\,T_s$) késleltetést adja (5-4. ábra alsó sávja).

A gyors megszakításon belül **előbb** fut le a megfigyelő a már beléptetett $\mathbf i_0=\mathbf i[k]$ árammintával, és **csak utána** fut le az első tekercsrendszer áramszabályozója, amely az új $\mathbf u[k]$ parancsot beírja a feszültségtárba (5-4. ábra középső sávja). A megfigyelő futásakor a feszültségtár így még egy ciklussal korábbi állapotot tartalmaz: $\mathbf u_0=\mathbf u[k-1]$ (amely csak $+100\ \mu\text{s}$-tól jelenik meg a kapcsokon), $\mathbf u_1=\mathbf u[k-2]$ (a $[0;\ 100]\ \mu\text{s}$ periódus feszültsége) és $\mathbf u_2=\mathbf u[k-3]$ (a $[-100;\ 0]\ \mu\text{s}$ periódus feszültsége). A legfrissebb $\mathbf i_1\to\mathbf i_0$ ($m=1$, $-43{,}2\to +56{,}8\ \mu\text{s}$) intervallum első $43{,}2\%$-át ($-43{,}2\to 0\ \mu\text{s}$) tehát a korábbi $\mathbf u_2$, a fennmaradó $56{,}8\%$-át ($0\to +56{,}8\ \mu\text{s}$) pedig az újabb $\mathbf u_1$ feszültségvektor hajtja meg (általánosan az $\mathbf i_m\to\mathbf i_{m-1}$ intervallumot $\mathbf u_{m+1}$ és $\mathbf u_m$):

$$
\bar{\mathbf u}_m=(1-w_u)\mathbf u_{m+1}+w_u\mathbf u_m,
\qquad
w_u=0{,}568.
\tag{5.8}
$$

![5-4. ábra: A GTM–ADC mintavételi időzítés, a gyors megszakítás végrehajtási sorrendje és az időbeli feszültségsúlyozás](<../abrak/figures/chapter8/fig_8_2c_isr_timing.png>)

*5-4. ábra: A $100\ \mu\text{s}$-os szabályozási ciklus idődiagramja. Felül a PWM-feszültség, az áramminták és a feszültségsúlyozás, középen a gyors megszakítás és az előzménytárak frissítése, alul a szögelőretartások láthatók.*

A fizikai referenciaszenzorhoz viszonyított diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$) képzésekor az aktuális ciklusban frissített $\hat\theta_e^+$ és $\hat\omega_e^+$ becslésből ugyanígy figyelembe kell venni a megfigyelő $0{,}5\,T_s=50\ \mu\text{s}$ predikciós fázissietését (5.3.4. és 5.4.1. alfejezet), valamint a referenciaszenzor $1{,}0\,T_s=100\ \mu\text{s}$-os soros periféria-illesztőn (SPI) keresztüli kiolvasási késleltetését (összesen $1{,}5\,T_s=150\ \mu\text{s}$):

$$
\Delta\theta_{\mathrm{diag}}
=W_\pi\!\left(\hat\theta_e^+-1{,}5\,\hat\omega_e^+ T_s-W(\theta_{\mathrm{sensor}})\right).
\tag{5.9}
$$

## 5.3. Nagyfrekvenciás injektálás kis sebességnél

Míg a kiinduló HFI-algoritmus a becsült $\hat q$ tengelyre vetített skalár áramválaszból képezte a szöghibajelet és a kereszttelítődést csak utólagos szögtáblával korrigálta (4.4. és 4.7. alfejezet), addig a továbbfejlesztett eljárás közvetlenül a teljes, nemlineáris motormodellre épül, amelyet az 5.1. alfejezet keresőtáblái írnak le. Az algoritmus minden ciklusban leválasztja a mért állórészáramból a $2{,}5\ \text{kHz}$-es vivőre adott nagyfrekvenciás áramválaszt (5.3.1. alfejezet), majd a keresőtáblákból meghatározza, mekkora áramválasz adódna a becsült szög körül szimmetrikusan felvett két jelöltszögnél ($\theta_0\pm\delta$, 5.3.2. alfejezet). A mért és a két prediktált válaszvektor legkisebb négyzetes illesztési költsége adja a szöghibajelet: a két jelölt költségének különbsége hajtja a harmadrendű fáziszárt hurkot (5.3.3. és 5.3.4. alfejezet). A hurok a mágneses tengelyt $180^\circ$-os bizonytalansággal azonosítja. A két lehetséges pólusirány közül álló helyzetben egy 16 ciklusos bipoláris feszültségimpulzusra adott áramválasz energia-aszimmetriája alapján választ a becslő (5.3.5. alfejezet).

### 5.3.1. A forgó vivő és az áramválasz leválasztása

A kis sebességű ág az álló $\alpha\beta$ rendszerben egy négylépéses, óramutató járásával megegyező irányban forgó, $-2{,}5\ \text{kHz}$ alapfrekvenciájú ($-90^\circ$-onként léptetett) $\mathbf u_{\mathrm{HFI},k}$ feszültségvektort injektál az $\alpha$ és $\beta$ tengelyekre (a vektor-alakot az F.3.5. alfejezet (F.36) egyenlete adja meg) [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552). A névleges amplitúdó $U_{\mathrm{inj}}=5{,}0\ \text{V}$, az első két indítási lépés ($k=0,1$) azonban csak fél amplitúdóval ($2{,}5\ \text{V}$) gerjeszt, hogy az áramválasz szimmetrikusan lengjen $0\ \text{A}$ körül. Az indulási pólusazonosításhoz a HFI-ág a mágneses tengely befogása után a becsült $\hat d$ irányban egy $1{,}6\ \text{ms}$-os bipoláris feszültségimpulzust is a vivőhöz ad [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131):

$$
u_{d,\mathrm{pol}}[k_{\mathrm{pol}}]=
\begin{cases}
+0{,}35\,U_{\mathrm{inj}}=+1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{0\ldots 3\}\cup\{12\ldots 15\},\\[4pt]
-0{,}35\,U_{\mathrm{inj}}=-1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{4\ldots 11\}.
\end{cases}
\tag{5.10}
$$

A becsült $\hat d$ irányba elforgatott impulzus és a forgó vivő összege adja az (5.7) egyenlet $\mathbf u_{\mathrm{inj}}$ vektorát. A mért fázisáramokból a $2{,}5\ \text{kHz}$-es nagyfrekvenciás áramválaszt ($\mathbf m$) a legutóbbi négy $\alpha\beta$ árammintán ($\mathbf i_0,\dots,\mathbf i_3$) működő, harmadrendű FIR differenciaszűrő választja le:

$$
\mathbf m=\frac{\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3}{4},
\qquad
H_{\mathrm{FIR}}(z)=\frac{1-3z^{-1}+3z^{-2}-z^{-3}}{4}=\frac{(1-z^{-1})^3}{4}.
\tag{5.11}
$$

A 4.4. alfejezet (4.2) szűrője másodrendű. Az új szűrő három egymást követő különbséget képez ($z=1$-nél háromszoros zérus), így a $300\ \mu\text{s}$-os négymintás ablakon az állandó munkaponti áramot, a lineáris áramrámpát és a másodfokú (ívelt) alapáram-változást is kioltja. A félperiódusonként ellentétes előjelű nagyfrekvenciás tagok ($\mathbf i_{2,\mathrm{HFI}}=-\mathbf i_{0,\mathrm{HFI}}$, $\mathbf i_{3,\mathrm{HFI}}=-\mathbf i_{1,\mathrm{HFI}}$) előjelhelyesen $\mathbf m_{\mathrm{HFI}}=-\frac{1}{2}(\mathbf i_{0,\mathrm{HFI}}+\mathbf i_{1,\mathrm{HFI}})$ alakban összegződnek.

### 5.3.2. A két szögjelölt számított áramválasza

A skalár demoduláció helyett a kétjelöltes eljárás a négymintás ablak $1{,}5\,T_s$-mal korábbi középszöge ($\theta_0=W(\theta_{\mathrm{pred}}-1{,}5\,\hat\omega_e T_s)$, ahol $\theta_{\mathrm{pred}}=W(\hat\theta_e+\hat\omega_e T_s)$ az egy lépéssel előre becsült szög) körül $\pm\delta=5{,}0^\circ$-kal eltolt $\theta_-=\theta_0-\delta$ és $\theta_+=\theta_0+\delta$ jelöltirányokra előrejelzi a szűrt áramválaszt [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[115]](https://doi.org/10.1109/TIA.2013.2293000). Az algoritmus a négy áramminta $\bar{\mathbf i}_{\alpha\beta}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j$ átlagát külön-külön a két jelölt forgó rendszerébe ($\bar{\mathbf i}_{dq,\pm}=\mathbf P^T(\theta_\pm)\bar{\mathbf i}_{\alpha\beta}$) transzformálja, és az így kapott munkapontokban olvassa ki az átlagos keresőtáblákat. A hatodik térbeli felharmonikust a $6\times(\pm 5^\circ)=\pm 30^\circ$-os fázistorzulás elkerülésére egyszer, a $\theta_0$ középszögnél és középponti áramon értékeli ki, majd ezt a korrekciót mindkét jelölthöz felhasználja.

A prediktor a $\theta_{\mathrm H}\in\{\theta_-,\theta_+\}$ jelöltszög mindhárom $100\ \mu\text{s}$-os szakaszán ($\mathbf i_m\to\mathbf i_{m-1}$, $m=3,2,1$) a szakasz felezőpontjában ($\bar{\mathbf i}_m=(\mathbf i_m+\mathbf i_{m-1})/2$, az (5.8) szerinti $\bar{\mathbf u}_m$ feszültséggel és a $\theta_{\mathrm{H},m}=\theta_{\mathrm H}+(2-m)\hat\omega_e T_s$ szöggel) írja fel a motormodellt. Az átlagáramon már kiolvasott $\boldsymbol\lambda^\perp$ fluxust a differenciális induktivitásmátrixszal korrigálja a $\Delta\mathbf i_m$ kisjelű árameltérés mentén, majd az így számított $\mathrm d\mathbf i_{dq,m}/\mathrm dt$ áramderiváltból az állórészrendszerbe visszaforgatva adja a $\Delta\mathbf i_{\alpha\beta,m}$ növekményt. A predikció a hatodik rendű induktivitáskorrekciót az ablak közepén rögzíti, és a kis sebességű, rövid intervallumon elhanyagolja a (2.5) egyenlet külön $\omega_e\partial\boldsymbol\lambda_{dq}/\partial\theta_e$ járulékát:

$$
\begin{aligned}
\mathbf i_{dq,m}&=\mathbf P^T(\theta_{\mathrm{H},m})\bar{\mathbf i}_m,\\
\mathbf u_{dq,m}&=\mathbf P^T(\theta_{\mathrm{H},m})\bar{\mathbf u}_m,\\
\Delta\mathbf i_m&=\mathbf i_{dq,m}-\bar{\mathbf i}_{dq,\pm},\\
\boldsymbol\lambda^\perp_m
&=\boldsymbol\lambda^\perp+\mathbf J\mathbf L_{dq,\mathrm{obs}}\Delta\mathbf i_m,\\
\frac{\mathrm d\mathbf i_{dq,m}}{\mathrm dt}
&=\mathbf L_{dq,\mathrm{obs}}^{-1}\bigl(\mathbf u_{dq,m}-R_s\mathbf i_{dq,m}-\hat\omega_e\boldsymbol\lambda^\perp_m\bigr),\\
\Delta\mathbf i_{\alpha\beta,m}
&=T_s\mathbf P(\theta_{\mathrm{H},m})\left(\frac{\mathrm d\mathbf i_{dq,m}}{\mathrm dt}+\hat\omega_e\mathbf J\mathbf i_{dq,m}\right).
\end{aligned}
\tag{5.12}
$$

A három intervallum árammegváltozásaiból az (5.11) szűrővel algebrailag egyenértékű $\frac{1}{4}\Delta\mathbf i_{\alpha\beta,3}-\frac{1}{2}\Delta\mathbf i_{\alpha\beta,2}+\frac{1}{4}\Delta\mathbf i_{\alpha\beta,1}$ súlyozás adja a prediktált $\mathbf p_\pm$ válaszvektort.

### 5.3.3. Illesztés, érzékenységi kapu és hibajel

A négy utolsó vivőlépés pufferében ($n\in\{0\ldots 3\}$) az eljárás először meghatározza a mért $\mathbf m_n$ és a két jelölthöz tartozó, számított $\mathbf p_{\pm,n}$ áramválaszok energiaösszegét ($M=\sum_{n=0}^3\|\mathbf m_n\|^2$ és $P_\pm=\sum_{n=0}^3\|\mathbf p_{\pm,n}\|^2$), valamint a kettő közötti $N_\pm=\sum_{n=0}^3\mathbf p_{\pm,n}^T\mathbf m_n$ korrelációösszeget. Ebből számítja az $s_\pm=N_\pm/P_\pm$ optimális amplitúdó-illesztési tényezőt, amely a két irány arányát megőrizve kiejti a közös hőmérsékleti és örvényáramú induktivitási skálahibát. A maradék áramkülönbségből képzett, mért energiára normált $\mathcal J_\pm=(M-s_\pm N_\pm)/(2M)$ irányhiba mutatja meg, mennyire illeszkedik az adott szögjelölt a mért áramválaszhoz [[68]](https://doi.org/10.1007/978-0-387-40065-5_10) (levezetés: F.3.5. alfejezet, (F.39)). A két költség különbségéből adódik az előjeles $e_0$ hibajel, a skálázott jelöltek eltéréséből pedig a lokális $S$ irányérzékenység (5-5. ábra):

$$
e_0=\frac{\mathcal J_--\mathcal J_+}{2\delta},
\qquad
S=\frac{1}{2\delta}\sqrt{\frac{\sum_{n=0}^3\bigl\|s_+\mathbf p_{+,n}-s_-\mathbf p_{-,n}\bigr\|^2}{M}}.
\tag{5.13}
$$

![5-5. ábra: Az 5 V-os HFI érzékenységtérkép és a kétjelöltes költségfüggvény](<../abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

*5-5. ábra: A HFI irányérzékenység-térképe $5\ \text{V}$ injektálásnál (a). A $\mathcal J_-$ és $\mathcal J_+$ irányhiba, valamint az $e_0$ hibajel a kijelölt $(-20,\ 80)\ \text{A}$ munkapontban (b).*

Kis hibánál $e_0\approx S^2(\theta_e-\theta_0)$. Az 5-5. ábra (b) paneljén a nullátmenet azért tolódik $-2{,}4^\circ$-hoz, mert a $\pm 5^\circ$-os jelöltek eltérő $(i_d,i_q)$ pontokon olvassák ki a telítődő táblát. A szögkorrekció csak négy érvényes minta, pozitív amplitúdó-illesztés ($s_\pm>0$) és a $\mathcal C$ érzékenységi kapu ($S > S_{\min}=0{,}12\ \text{rad}^{-1}$, (F.40)) teljesülése esetén engedélyezett, különben a hibajel és a gyorsulásállapot nullázódik, és a hurok az utolsó sebességgel vezeti tovább a szöget. Nagy érzékenységnél az $e_0$ meredekségének korlátozására a hurok $S_{\mathrm{lim}}$ felett arányosan visszaosztja a hibajelet:

$$
e_{\mathrm H}=e_0\min\!\left(1,\frac{S_{\mathrm{lim}}}{S}\right),
\qquad
S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}.
\tag{5.14}
$$

Az üzemmódváltás minőségkapujához a hurok elsőrendű szűrővel ($\approx 2\ \text{ms}$ időállandóval) számítja az átlagos illesztési költség simított $\bar{\mathcal J}$ értékét. A hibajel amplitúdó- és érzékenységfüggését a $k_q$ érzékenységnormáló tényező és a $b$ vivőamplitúdó-tényező kompenzálja ($U_{\mathrm{inj}}=5{,}0\ \text{V}$ névleges gerjesztésnél $b=0{,}5$, pontos kifejezések: F.3.5. alfejezet, (F.41)), az ugyancsak $\approx 2\ \text{ms}$-os időállandóval szűrt négyzetes hibamutató pedig $m_{\mathrm H}=k_q^2\overline{e_{\mathrm H}^2}$.

### 5.3.4. Üzemmódváltás és harmadrendű fáziszárt hurok

A fáziszárt hurok két belső üzemmód között vált. Befogó üzemmódban nagyobb huroksávszélességgel gyorsan behúzza a szögbecslést a rotor mágneses tengelyére, míg stabil zárolás után követő üzemmódba lépve kisebb erősítéssel mérsékli a becsült sebességjel zaját. Az elszigetelt zavarcsúcsok okozta téves váltások elkerülésére mindkét átmenet csak akkor történik meg, ha feltételei legalább $20$ egymást követő cikluson ($2{,}0\ \text{ms}$-on) át folyamatosan teljesülnek.

* **Befogás $\to$ követés:** a hurok akkor lép követő üzemmódba, ha nyitva van a $\mathcal C$ érzékenységi kapu, a szűrt illesztési költség elég kicsi ($\bar{\mathcal J}<\mathcal J_{\mathrm{lock}}=0{,}028$), és az amplitúdó- és érzékenységfüggéstől megtisztított hibamutató is a küszöb alatt marad ($m_{\mathrm H}(k_q b)^2<e_{\mathrm{lock}}^2$, ahol $e_{\mathrm{lock}}=0{,}015\ \text{rad}^{-1}$). A $k_q$ tényező az $S_{\mathrm{ref}}<S<S_{\mathrm{lim}}$ tartományban kompenzálja a hibajel meredekségének terhelésfüggő változását, míg a $b$ szorzó a befogási feltételt a vivőamplitúdóhoz skálázza ((F.41)). Az első állóhelyzeti befogás zárásakor a hurok nullázza a behúzás során felhalmozott sebesség- és gyorsulásállapotot, majd elindítja a pólustesztet (5.3.5. alfejezet).
* **Követés $\to$ befogás:** ha a $\mathcal C$ érzékenységi kapu bezárul, a hibamutató meghaladja az $m_{\mathrm H}>e_{\mathrm{unlock}}^2$ ($e_{\mathrm{unlock}}=0{,}105\ \text{rad}^{-1}$) határt, vagy a szűrt költség $\bar{\mathcal J}>4\mathcal J_{\mathrm{lock}}=0{,}112$ fölé emelkedik, a hurok nagyobb sávszélességű befogásra vált vissza. A belépési és kilépési küszöbök közötti hiszterézissáv meggátolja a határfelület melletti oszcilláló oda-vissza kapcsolást.

A küszöbértékek végső hangolása próbapadi mérések alapján történt: a mért illesztési költség és hibamutató időbeli lefutásához igazítva csökkentették a nyomatéklépcsőknél fellépő téves visszaváltásokat és a nagy terhelésű befogási időt. A pólusmegerősítés üzemmódváltás után is érvényes marad mindaddig, amíg a szűrt érzékenység és az illesztés elfogadható, így a nyomatékengedély nem szakad meg rövid érzékenységesésekkor sem (például az $i_d\approx-66\ \text{A}$, $i_q\approx151\ \text{A}$ körüli keskeny izotróp völgy keresztezésekor).

**Kilépés a $q$ tengely környezetéből.** Ha induláskor a becsült szög a valódi $q$ tengely közelébe esik ($\Delta\theta_0\approx\pm90^\circ$), mindkét jelölt rosszul illeszkedik a mért áramválaszhoz: a két költség nagy és közel azonos, ezért az $e_{\mathrm H}$ hibajel kicsi marad, és a hurok alig mozdítja a becsült szöget. A nyeregpontból való kilépéshez a hurok a két pillanatnyi költség átlagát figyeli: ha a polaritás megerősítése előtt $\frac{1}{2}(\mathcal J_-+\mathcal J_+)>3{,}5\,\mathcal J_{\mathrm{lock}}=0{,}098$, akkor $45^\circ$-kal elmozdítja a becsült szöget az $e_{\mathrm H}$ előjele szerinti irányban, miközben nullázza az integrátorokat és újratölti a négymintás válaszablakot (7.5. alfejezet).

A harmadrendű fáziszárt hurok az $e_{\mathrm H}$ hibajel alapján három állapotot frissít. Az (5.15) egyenletben az $a$ gyorsulás módosítja a $\xi_\omega$ sebességállapotot, a frissített sebesség pedig továbbvezeti a $\hat\theta_e$ becsült szöget. A $K_P e_{\mathrm H}$ tag közvetlenül a szöget korrigálja.

$$
\begin{gathered}
a^+=a+K_A e_{\mathrm H}T_s,\\
\xi_\omega^+=\xi_\omega+(K_I e_{\mathrm H}+a)T_s,\\
\hat\theta_e^+=W\!\left[\hat\theta_e+(\xi_\omega^++K_P e_{\mathrm H})T_s\right].
\end{gathered}
\tag{5.15}
$$

Az állapotok korlátozását, a telítésgátlást és a publikált sebesség képzését az F.3.5. alfejezet ((F.42)) tartalmazza. A $K_P$, $K_I$ és $K_A$ erősítések három tényezőtől függenek: az érzékenységi $g\in[1;4]$ szorzótól (amely $S<S_{\mathrm{lim}}$ esetén ellensúlyozza a hibajel meredekségének esését), a befogó ($K_P=400\ \text{rad}^2/\text{s}$, $K_I=35\,000\ \text{rad}^2/\text{s}^2$) és követő ($K_P=220\ \text{rad}^2/\text{s}$, $K_I=15\,000\ \text{rad}^2/\text{s}^2$) üzemmódok közötti $10\ \text{ms}$-os átmenettől ($K_A=10\,000\ \text{rad}^2/\text{s}^3$), valamint megerősített polaritás melletti gyors irányváltáskor egy átmeneti dinamikus erősítésemeléstől. A folytonos idejű kisjelű Routh–Hurwitz-elemzés szerint a hurok az $S_{\min}=0{,}12\ \text{rad}^{-1}$ kapuhatáron ($g=4$) is stabil ($\zeta\approx 0{,}21$, míg $S=0{,}70\ \text{rad}^{-1}$-nél $\zeta\approx 0{,}63$, csillapítási görbe: F-6. ábra).


### 5.3.5. Fésűszűrős energiaarányon alapuló pólusmegerősítés

A befogás után a pólusteszt választja ki a két ellentétes tengelyirány közül az északi pólust, mivel a mágnessel egyező előmágnesezésnél kisebb a differenciális induktivitás és nagyobb a nagyfrekvenciás áramválasz. Az (5.10) feszültségimpulzus $0\text{–}3.$ ciklusban adott $+1{,}75\ \text{V}$-os szakasza a $4.$ ciklusra $+d$ irányú áramcsúcsot ($+14\ \text{A}$, $50\ \mu\text{H}$-s veszteségmentes közelítésben) épít fel, a $4\text{–}11.$ ciklus $-1{,}75\ \text{V}$-os szakasza a $12.$ ciklusra $-d$ irányba fordítja az áramot ($-14\ \text{A}$), végül a $12\text{–}15.$ ciklus $+1{,}75\ \text{V}$-os szakasza visszaállítja a kiinduló nullapontra, ezért a becslő a két áramcsúcsot a $4\text{–}7.$ ($+d$), illetve a $12\text{–}15.$ ($-d$) ciklusablakokban értékeli ki. A nyomatékzár eközben nullán tartja az áramreferenciát ($i_{dq,\mathrm{ref}}=\mathbf 0$).

A két áramcsúcs körüli ablakban (4–7., illetve 12–15. minta) a pólusteszt a félperiódusos különbségképzéssel kioltja a lassú alapáramot, összeveti a mért vivőenergiát a nulla áramra számított alapszaliencia-modell válaszával és az $E_{+d},E_{-d}$ arányokból képzi az $\eta_{\mathrm{pol}}=(E_{+d}-E_{-d})/(E_{+d}+E_{-d})$ aszimmetriamutatót [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131). Ha $+\hat d$ az északi pólusra mutat, $\eta_{\mathrm{pol}}>0$, az ellenkező iránynál a hurok átfordítja a szöget:

$$
\eta_{\mathrm{pol}} < -0{,}004\,b
\quad\Longrightarrow\quad
\hat\theta_e^+\leftarrow W(\hat\theta_e+\pi).
\tag{5.16}
$$

A 16 ciklus lezárulta után a rendszer külön keresőtábla-hívás nélkül feloldja a nyomatékzárat (7.5. alfejezet). Az (5.16) szerinti $180^\circ$-os átfordítás (vagy $>90^\circ$-os egyciklusos ugrás) esetén a keretprogram a $\Delta\theta$ különbséggel elforgatja a PI-integrátorokat és az előző referenciát is a feszültség- és áramlökés elkerülésére.

## 5.4. Super-Twisting megfigyelő nagy sebességnél

Nagyobb fordulatszámon a rotor forgása olyan feszültségösszetevőt hoz létre, amelyből követhető a rotorszög. A kapocsfeszültség és a mért állórészáram alapján az árammegfigyelő megbecsüli a feszültség ohmos esésen felüli részét. Ezt veti össze a fázisdetektor azzal a vektorral, amely a motormodell szerint az aktuális szögbecsléshez tartozik, majd az eltérésből meghatározza a szögkorrekció irányát és nagyságát.

A kiinduló megfigyelő tisztán $q$ irányúnak tekintette az indukált feszültséget, a terhelésfüggő szögeltérést pedig külön aktívfluxus-szöggel kezelte (4.5. alfejezet) [[21]](https://doi.org/10.1109/TPEL.2008.2002394), [[22]](https://doi.org/10.1109/TIE.2003.809391). A továbbfejlesztett ágban a várt feszültségvektor a szögátlagolt fluxus- és induktivitástáblákból származik, a méréshez illeszkedő feszültségbecslést pedig az implicit Super-Twisting árammegfigyelő állítja elő [[90]](https://doi.org/10.1109/TPEL.2020.3048922), [[105]](https://doi.org/10.1109/TIA.2018.2858753).

### 5.4.1. A nem ohmos modellfeszültség számítása

A motormodell az állórészhez rögzített $\alpha\beta$ rendszerben határozza meg az aktuális szögbecsléshez tartozó, ohmos esésen felüli $\mathbf v(\theta_c)$ feszültségvektort. A kiértékelés a legfrissebb ($\mathbf i_0$) és az előző ($\mathbf i_1$) áramminta közötti felezőpontban történik, az előző ciklusból ismert $\hat\theta_e$ szögből és az 5.4.3. alfejezet fáziszárt hurka által előállított $\omega_{\mathrm{int}}$ belső szögléptetési sebességből képzett $\theta_c=W(\hat\theta_e+0{,}5\,\omega_{\mathrm{int}}T_s)$ középponti szögnél. A két minta átlagát ezzel a szöggel a forgó rendszerbe transzformálva adódik az $\mathbf i_{dq}=\mathbf P^T(\theta_c)(\mathbf i_0+\mathbf i_1)/2$ munkapont, amelynél a szoftver kiolvassa a szögátlagolt keresőtáblákból az (5.2) szerinti $\bar{\boldsymbol\lambda}^\perp$ forgási fluxusvektort és az 5.1.2. alfejezet szerint kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ differenciális induktivitásmátrixot [[90]](https://doi.org/10.1109/TPEL.2020.3048922).

Az álló rendszerben az áramvektor állandó $i_d$ és $i_q$ mellett is együtt forog a rotorral, ezért a két áramminta különbségéből képzett $(\mathbf i_0-\mathbf i_1)/T_s$ hányados a munkapont-változáson felül a koordinátarendszer elfordulását is tartalmazza. A (2.2) szerinti Park-transzformáció időderiváltja alapján a rotorhoz viszonyított tényleges áramváltozás az elfordulási járulék levonásával adódik: $\mathrm d\mathbf i_{dq}/\mathrm dt=\mathbf P^T(\theta_c)(\mathbf i_0-\mathbf i_1)/T_s-\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}$.

A forgó rendszerbeli (2.5) feszültségegyenlet szerint, szögátlagolt fluxustérképpel ($\partial\bar{\boldsymbol\lambda}_{dq}/\partial\theta_e=\mathbf 0$) az ohmos esésen felüli feszültség a rotorhoz viszonyított áramváltozás induktív tagjából ($\bar{\mathbf L}_{dq,\mathrm{obs}}\,\mathrm d\mathbf i_{dq}/\mathrm dt$) és a forgási fluxusfeszültségből ($\omega_{\mathrm{int}}\bar{\boldsymbol\lambda}^\perp$) tevődik össze. Mivel a véges különbségből számított $\mathrm d\mathbf i_{dq}/\mathrm dt$ felerősíti a PWM-kapcsolásból és a hatodik térbeli felharmonikusból eredő áramhullámosságot, a modell ezt a tranziens tagot a próbapadi hangoláskor beállított $\gamma_{\mathrm{SMO}}=0{,}25$ forgórendszerbeli áramderivált-csillapítási tényezővel mérsékli. A szöghelyzetet hordozó forgási tag teljes súllyal szerepel, a $\mathbf P(\theta_c)$ mátrix pedig a két összetevő összegét az álló $\alpha\beta$ rendszerbe forgatja:

$$
\mathbf v(\theta_c)
=\mathbf P(\theta_c)\left[
\gamma_{\mathrm{SMO}}\bar{\mathbf L}_{dq,\mathrm{obs}}\frac{\mathrm d\mathbf i_{dq}}{\mathrm dt}
+\omega_{\mathrm{int}}\bar{\boldsymbol\lambda}^{\perp}
\right].
\tag{5.17}
$$

Az 5.4.2. alfejezet álló rendszerű árammegfigyelője az ohmos és az állórészi induktív esés ($\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}\,\mathrm d\mathbf i_{\alpha\beta}/\mathrm dt$) levonása után maradó, a (2.6) egyenlet jobb oldalán szereplő sebességfüggő feszültségtagot becsüli meg. Ahhoz, hogy az 5.4.2. alfejezetben meghatározott $\mathbf v_{\mathrm{obs}}$ megfigyelt feszültség ugyanazt a teljes nem ohmos feszültséget, tranziensben pedig ugyanazzal a $\gamma_{\mathrm{SMO}}$ csillapítással adja vissza, mint az (5.17) szerinti $\mathbf v(\theta_c)$, a zavarbecsléshez következetes $\mathbf u_{L,\alpha\beta}$ állórészi induktív esést kell hozzáadni. Ha a $\gamma_{\mathrm{SMO}}=0{,}25$ csillapítás közvetlenül a nyers állórészi $\mathrm d\mathbf i_{\alpha\beta}/\mathrm dt=\mathbf P(\theta_c)(\mathrm d\mathbf i_{dq}/\mathrm dt+\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq})$ deriváltra hatna, akkor az állandósult terhelésen ($\mathrm d\mathbf i_{dq}/\mathrm dt=\mathbf 0$) is jelen lévő $\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}$ forgási összetevő szintén $0{,}25$-szörösére esne. Emiatt a két ág közötti induktív egyensúly felborulna, és a terhelőárammal arányos fázishiba lépne fel. Ezért a $\gamma_{\mathrm{SMO}}=0{,}25$ tényező kizárólag a zajos, véges különbséggel számított $\mathrm d\mathbf i_{dq}/\mathrm dt$ tagot csillapítja a forgó rendszerben, míg a stacionárius $\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}$ forgási tag változatlanul $1{,}0$-es egységsúllyal kerül vissza a $\mathbf P(\theta_c)$ transzformáció elé. Az így kapott $\tilde{\mathbf d}_{i,\alpha\beta}$ csillapított állórész-áramderivált-becsléssel állandósult terhelésen nem keletkezik szögeltolás:

$$
\begin{aligned}
\tilde{\mathbf d}_{i,\alpha\beta}
&=\mathbf P(\theta_c)\left[\gamma_{\mathrm{SMO}}\frac{\mathrm d\mathbf i_{dq}}{\mathrm dt}
+\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}\right],\\
\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}
&=\mathbf P(\theta_c)\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf P^T(\theta_c),\\
\mathbf u_{L,\alpha\beta}
&=\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}\tilde{\mathbf d}_{i,\alpha\beta}.
\end{aligned}
\tag{5.18}
$$

### 5.4.2. Az árammegfigyelő implicit megoldása

A $\mathbf v(\theta_c)$ modellfeszültséggel a $\mathbf v_{\mathrm{obs}}$ nem ohmos feszültségvektor vethető össze. Ennek meghatározásához az árammegfigyelő először a kapocsfeszültségből és a mért állórészáramból becsüli meg a (2.6) szerinti sebességfüggő feszültségtagot, majd hozzáadja az (5.18) szerinti $\mathbf u_{L,\alpha\beta}$ állórészi induktív esést. Az áram zajérzékeny deriválása helyett az algoritmus az álló $\alpha\beta$ rendszerben szimulálja az $\hat{\mathbf i}$ állórészáramot és visszacsatolt korrekciós feszültséggel a mért áramhoz igazítja. Követés közben ez a korrekció adja a keresett feszültséget (4.5. alfejezet). Ehhez két állapot frissül ciklusról ciklusra: az $\hat{\mathbf i}$ becsült áram és az állandósult feszültségtagot tároló $\mathbf z$ zavarbecslő integrátor.

Ha a visszacsatolás az előző ciklus áramhibájából számolna, a nagy erősítések $T_s=100\ \mu\text{s}$ mintavételi idő mellett túllövést és kapcsolási rezgést okoznának [[103]](https://doi.org/10.1109/VSS.2018.8460395). Az implicit megfogalmazásban ezért a korrekció már a lépés végén kialakuló $\hat{\mathbf i}^+$ becsült áram és a feldolgozott $\bar{\mathbf i}$ áramminta (normál ciklusban $\mathbf i_0$, átváltáskor átlagolt minta) különbségétől, az $\mathbf e_i=\hat{\mathbf i}^+-\bar{\mathbf i}=[e_{i,\alpha},\ e_{i,\beta}]^T$ lépésvégi áramhibától függ. Az ugrásszerű előjelfüggvényt mindkét ($\alpha$ és $\beta$) tengelyen a folytonos $\phi(e)$ kapcsolófüggvény váltja fel [[75]](https://doi.org/10.1109/41.184818), amely nagy hibánál $\pm 1$-hez tart, zérus körül pedig a próbapadon hangolt $\varepsilon=8{,}3\ \text{A}$ szélességű átmenettel elsimítja a kapcsolási rezgést. Mivel az implicit lépésben az integrátor egyciklusos növekménye is az $\mathbf e_i$ hibától függ, a (4.8) szerinti Super-Twisting törvény gyökös arányos tagja és az integrátornövekmény egyetlen $f(e)$ korrekciós feszültségben vonható össze, állandó $K_1=4{,}4\ \text{V}/\sqrt{\text{A}}$ és $K_2=41\,441\ \text{V/s}$ hangolt erősítésekkel [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179):

$$
\phi(e)=\frac{e}{\sqrt{e^2+\varepsilon^2}},
\qquad
f(e)=\bigl(K_1\sqrt{|e|}+K_2 T_s\bigr)\phi(e).
\tag{5.19}
$$

Egy mintavételi ciklusban az árammegfigyelő az alábbi négy lépést hajtja végre:

**1. Bemeneti minták kiválasztása.** Normál SMO-ciklusokban a megfigyelő a legfrissebb $\bar{\mathbf i}=\mathbf i_0$ árammintával és az (5.8) szerinti $\bar{\mathbf u}=\bar{\mathbf u}_1=(1-w_u)\mathbf u_2+w_u\mathbf u_1$ intervallumfeszültséggel számol. A nagyfrekvenciás feszültséginjektálásról történő átváltás első ciklusában azonban a mintatár még tartalmazza az utolsó vivőperiódust, ezért a szoftver két, fél vivőperiódussal ($2\,T_s$-sel) eltolt mintát átlagol ($\bar{\mathbf i}=\frac{1}{2}(\mathbf i_0+\mathbf i_2)$ és $\bar{\mathbf u}=\frac{1}{2}(\bar{\mathbf u}_1+\bar{\mathbf u}_3)$), amivel kiejti az ellentétes előjelű vivőimpulzusokat.

**2. A $\mathbf z$ integrátor előforgatása.** Állandósult üzemben a sebességfüggő feszültségvektor ciklusonként $\omega_{\mathrm{int}} T_s$ szöggel forog. Közönséges integrátor fáziskésést okozna [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[105]](https://doi.org/10.1109/TIA.2018.2858753), az explicit Euler-előforgatás pedig $4000\ \text{min}^{-1}$-en ciklusonként $+1{,}4\%$-kal nyújtaná a vektort (F-7. ábra) [[123]](https://doi.org/10.1109/TPEL.2010.2041256). A $\mathrm d\mathbf z/\mathrm dt=\omega_{\mathrm{int}}\mathbf J\mathbf z$ egyenletet a trapézszabállyal közelítve, $\chi=\frac{1}{2}\omega_{\mathrm{int}} T_s$ szög mellett adódik a trigonometrikus függvények nélkül is pontosan normatartó ($\|\mathbf z_r\|=\|\mathbf z\|$) **Cayley-forgatás** [[124]](https://doi.org/10.1007/3-540-30666-8):

$$
\mathbf z_r
=\bigl(\mathbf I-\chi\mathbf J\bigr)^{-1}\bigl(\mathbf I+\chi\mathbf J\bigr)\mathbf z
=\frac{1}{1+\chi^2}
\begin{bmatrix}
1-\chi^2 & -2\chi\\
2\chi & 1-\chi^2
\end{bmatrix}
\mathbf z.
\tag{5.20}
$$

**3. Az $\mathbf e_i$ áramhiba meghatározása implicit feszültségmérlegből.** A $T_s$ lépés végi $\hat{\mathbf i}^+=\bar{\mathbf i}+\mathbf e_i$ helyettesítéssel a trapézszabállyal felírt feszültségmérleg közvetlenül $\mathbf e_i$-re rendezhető, ahol $\Delta\mathbf u$ a nulla hiba melletti feszültségmaradék [[103]](https://doi.org/10.1109/VSS.2018.8460395):

$$
\begin{gathered}
\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I\right)\mathbf e_i+\mathbf f(\mathbf e_i)=\Delta\mathbf u,\\
\Delta\mathbf u=\bar{\mathbf u}-\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}(\bar{\mathbf i}-\hat{\mathbf i})-\frac{1}{2}R_s(\bar{\mathbf i}+\hat{\mathbf i})-\mathbf z_r.
\end{gathered}
\tag{5.21}
$$

A nemlineáris (5.21) egyenletet a megszakítás rögzített műveletszámmal, két $2\times 2$-es lineáris rendszerrel oldja meg: először a zérus hiba körüli $\frac{K_2 T_s}{\varepsilon}$ meredekséggel adja az $\mathbf e_i^{(0)}$ kezdőbecslést, majd egyetlen Newton–Raphson-lépéssel pontosítja (részletes alak: F.3.5. alfejezet, (F.44)). Mivel $f'(e)>0$, mindkét mátrix mindig invertálható marad.

**4. Az állapotok és a $\mathbf v_{\mathrm{obs}}$ feszültség frissítése.** A kapott $\mathbf e_i$ áramhibából közvetlenül frissül az $\hat{\mathbf i}^+$ becsült áram és a $\boldsymbol\phi(\mathbf e_i)=[\phi(e_{i,\alpha}),\ \phi(e_{i,\beta})]^T$ kapcsolóvektorral az (5.19) integrális tagját továbbvivő $\mathbf z^+$ integrátor. A kimeneti $\mathbf v_{\mathrm{obs}}$ nem ohmos feszültségvektor az (5.21) mérleg $\mathbf z_r+\mathbf f(\mathbf e_i)$ sebességfüggő tagjának és az (5.18) szerinti $\mathbf u_{L,\alpha\beta}$ állórészi induktív esésnek az összege, így definíciója megegyezik az (5.17) modellfeszültségével:

$$
\hat{\mathbf i}^+=\bar{\mathbf i}+\mathbf e_i,
\qquad
\mathbf z^+=\mathbf z_r+K_2 T_s\boldsymbol\phi(\mathbf e_i),
\qquad
\mathbf v_{\mathrm{obs}}=\mathbf z_r+\mathbf f(\mathbf e_i)+\mathbf u_{L,\alpha\beta}.
\tag{5.22}
$$

Mivel a simított $\boldsymbol\phi(\mathbf e_i)$ függvény és az implicit megoldás már a visszacsatolásban elnyomja a kapcsolási rezgést, $\mathbf v_{\mathrm{obs}}$ utólagos aluláteresztő szűrés nélkül áll elő, így közvetlenül összevethető a $\mathbf v(\theta_c)$ modellfeszültséggel az 5.4.3. alfejezet fázisdetektorában.

**Folytonos idejű stabilitási feltétel.** Az (5.22) feszültségbecslés akkor marad pontos, ha a $\mathbf z$ integrátor követni tudja a sebességfüggő feszültség időbeli változását. Mivel az integrátor meredeksége legfeljebb $K_2=41{,}4\ \text{kV/s}$, a folytonos idejű Super-Twisting modell Lyapunov-feltétele szerint az $L=41\ldots 85\ \mu\text{H}$ induktivitás és a $K_1=4{,}4\ \text{V}/\sqrt{\text{A}}$ erősítés mellett legfeljebb $\rho_{\max} < \frac{K_1}{4L}\bigl(\sqrt{K_1^2+8K_2 L}-K_1\bigr) = 32{,}3\ldots 36{,}0\ \text{kV/s}$ feszültségváltozási sebesség engedhető meg [[77]](https://doi.org/10.1109/TAC.2012.2186179). Előforgatás nélkül már $4000\ \text{min}^{-1}$ állandósult fordulatszámon is $\omega_e^2\Psi_{\mathrm{PM}}\approx 35{,}0\ \text{kV/s}$ sebességgel forogna a belső indukált feszültségvektor, ami elérné ezt a határt. Mivel azonban az (5.20) Cayley-forgatás az állandósult forgást előre kiejti, a $K_1$ és $K_2$ tagoknak csak a tranziensekből (gyorsulás, nyomatéklépcső) és a modellhibákból származó fennmaradó változást kell követniük. A diszkrét megvalósítás tényleges működési tartományát a $\pm 4000\ \text{min}^{-1}$-ig végzett próbapadi követési vizsgálat igazolja (7.3. alfejezet).

### 5.4.3. Fázisdetektor és szögkövető hurok

A fázisdetektor azt határozza meg, mekkora szögkorrekció viszi legközelebb a $\mathbf v(\theta_c)$ modellfeszültséget a megfigyelt $\mathbf v_{\mathrm{obs}}$ feszültséghez. Ehhez a középponti $\theta_c$ szög körül két közeli értéken ($\theta_c\pm\delta_s$, ahol $\delta_s=0{,}33^\circ$) kiértékeli a modellfeszültséget és véges differenciával meghatározza az $\mathbf s=\partial\mathbf v/\partial\theta_c$ szögérzékenységet ($\text{V/rad}$).

Kis szögkorrekció ($\Delta\theta$) mellett a modellfeszültség közelítőleg $\Delta\theta\,\mathbf s$-sel változik, ezért a mért $\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c)$ eltéréshez legjobban illeszkedő lépést ($\mathbf s\,\Delta\theta\approx\mathbf r$) az $\mathbf s$ irányú merőleges vetítés adja radiánban [[104]](https://doi.org/10.1109/TIA.2020.3009641), [[118]](https://doi.org/10.3390/en12071225), a nevezőben kis ($10^{-6}$) osztásvédelemmel:

$$
\mathbf s=\frac{\mathbf v(\theta_c+\delta_s)-\mathbf v(\theta_c-\delta_s)}{2\delta_s},
\qquad
\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c),
\qquad
e_{\mathrm{S}}=\frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2+10^{-6}}.
\tag{5.23}
$$

Az 5-6. ábra (a) panelje az $\alpha\beta$ feszültségsíkban mutatja a $\mathbf v(\theta_c)$ modellfeszültséget és a megfigyelt $\mathbf v_{\mathrm{obs}}$ vektort. A (b) panel azt az $e_{\mathrm{S}}\mathbf s$ feszültségkorrekciót szemlélteti, amelyet az $e_{\mathrm{S}}$ szögkorrekció a modell lineáris közelítésében eredményez. Az (5.23) szerint a detektor önműködően skáláz: érzékeny munkaponton kisebb szögkorrekciót ad ugyanakkora feszültségeltérésre, míg a korrigálás csak érvényes jelöltek és $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység felett engedélyezett (különben $e_{\mathrm{S}}=0$).

![5-6. ábra: A feszültségeltérés vetítése a szögérzékenység irányára](<../abrak/figures/chapter8/fig_8_4b_phase_detector_projection.png>)

*5-6. ábra: Az SMO fázisdetektorának vektorábrája. (a) Modellfeszültség, megfigyelt feszültség és eltérésük az $\alpha\beta$ síkban. (b) Az $e_{\mathrm{S}}\mathbf s$ lineáris feszültségkorrekció nagyítva.*

A radiánban megadott $e_{\mathrm{S}}$ szöghibából a szögkövető fáziszárt hurok (PI-szabályozó és szögintegrátor) állítja elő a frissített $\hat\theta_e^+$ szög- és $\hat\omega_e^+$ sebességbecslést [[78]](https://doi.org/10.1109/41.824128), [[113]](https://doi.org/10.1109/TIE.2024.3423441):

$$
\begin{gathered}
\xi_\omega^+=\operatorname{sat}_{\omega_{\mathrm{S,max}}}\!\bigl(\xi_\omega+K_{I,\mathrm{S}}\,e_{\mathrm{S}} T_s\bigr),\\
\omega_{\mathrm{int}}^+=\operatorname{sat}_{\omega_{\mathrm{S,max}}}\!\bigl(\xi_\omega^++K_{P,\mathrm{S}}\,e_{\mathrm{S}}\bigr),\\
\hat\theta_e^+=W\bigl(\hat\theta_e+\omega_{\mathrm{int}}^+ T_s\bigr).
\end{gathered}
\tag{5.24}
$$

A hangolt paraméterek $K_{P,\mathrm{S}}=209\ \text{s}^{-1}$, $K_{I,\mathrm{S}}=55\,674\ \text{s}^{-2}$ és $\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$ ($6000\ \text{min}^{-1}$). A $\xi_\omega$ integrátort a HFI-hurokéhoz hasonló feltételes telítésgátlás védi: a kimeneti $\omega_{\mathrm{int}}^+$ telítésekor az integrátor csak akkor frissül, ha $e_{\mathrm{S}}$ visszafelé hajtja a korlátról. Míg a $\hat\theta_e^+$ szöget a gyors $\omega_{\mathrm{int}}^+$ lépteti tovább, a koordinátorhoz továbbított sebességjel maga az $\hat\omega_e^+=\xi_\omega^+$ integrátorállapot, így az arányos $K_{P,\mathrm{S}}\,e_{\mathrm{S}}$ tag nem visz át zajt a publikált sebességjelbe.

## 5.5. Hibrid állapotgép, inaktív ági előtöltés és tranziens védelem

### 5.5.1. A nyolcállapotú koordinátor és a sebességhiszterézis

Az 5-7. ábrán látható koordinátor egyetlen $100\ \mu\text{s}$-os ciklusban csak az aktív megfigyelőág keresőtáblás számítását futtatja, míg az inaktív ág kizárólag a belső állapotait frissíti, így a processzorterhelés és az átváltási tranziens is kicsi marad [[79]](https://doi.org/10.1109/TIE.2006.870867), [[87]](https://doi.org/10.3390/electronics15163526), [[96]](https://doi.org/10.1109/TPEL.2022.3151769). A két ág közötti váltást $p=4$ póluspár mellett $300\ \text{min}^{-1}$ és $400\ \text{min}^{-1}$ fordulatszámnak megfelelő villamos szögsebesség-hiszterézis vezérli:

$$
\begin{gathered}
\omega_{\mathrm{low}}=125{,}66\ \text{rad/s}\ (300\ \text{min}^{-1}),\\
\omega_{\mathrm{high}}=167{,}55\ \text{rad/s}\ (400\ \text{min}^{-1}).
\end{gathered}
\tag{5.25}
$$

Állóhelyzeti induláskor a HFI befogja a tengelyt, megerősíti a polaritást, majd feloldja a nyomatékzárat. Gyorsításkor $\omega_{\mathrm{high}}$ felett az előtöltött SMO veszi át a becslést: a belépéshez $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység, $|e_{\mathrm{S}}|\le10^\circ$ hibajel és telítetlen PLL-sebesség szükséges, míg a követés megtartásához már csak az érzékenységi és a sebességfeltételnek kell teljesülnie, így rövid nyomatéktranziensek nem okoznak felesleges újrabefogást. Lassításkor $\omega_{\mathrm{low}}$ alatt a HFI a 4-es (Átváltási előtöltés) állapoton keresztül veszi vissza a követést, a gyorsításkori és lassításkori előtöltés részleteit az 5.5.2. alfejezet adja meg. A kis sebességű ág gyenge irányérzékenysége vagy romló illesztése a 6-os (Újrazárás) állapotba lépteti a koordinátort, amely belső újrakeresést indít és önmagában még nem jelent szinkronvesztést (5-1. táblázat, 5-7. ábra).

**5-1. táblázat: A hibrid koordinátor nyolc állapota és működési szerepe.**

| Kód | Állapot | Aktív számítás | Belépési feltétel és műszaki szerep |
|:---:|:---|:---|:---|
| 0 | Inicializálás | Kezdeti állapotok felvétele | Belépés kikapcsolt állapotból áramszabályozott vagy nyílt hurkú működés kérésekor |
| 1 | HFI-befogás | HFI-becslés és SMO-előtöltés | Kezdeti tengelykövetés, $q$-tengelyi nyeregpont-kiléptetés és $1{,}6\ \text{ms}$-os $\pm\hat d$ pólusazonosítás, nyomatékzárral ($i_{dq,\mathrm{ref}}=\mathbf 0$) a polaritás megerősítéséig |
| 2 | SMO-befogás | SMO-becslés és HFI-előtöltés | Az SMO kiválasztva ($\lvert\hat\omega_e\rvert\ge\omega_{\mathrm{high}}$), de kezdeti konvergenciája még nem igazolt, vagy $1200\ \text{min}^{-1}$ feletti szögugrás utáni ismételt előtöltés |
| 3 | HFI-követés | HFI-becslés és SMO-előtöltés | Megerősített polaritás, befogott és konvergált kis sebességű becslő |
| 4 | Átváltási előtöltés | HFI-becslés és SMO-előtöltés | SMO-ról HFI-re visszaváltáskor az előzménytárak és a válaszpuffer feltöltése $8$ cikluson ($0{,}8\ \text{ms}$) át |
| 5 | SMO-követés | SMO-becslés és HFI-előtöltés | Konvergált nagy sebességű becslő ($\|\mathbf s\|>0{,}1\ \text{V/rad}$ és telítetlen sebesség mellett megtartva) |
| 6 | Újrazárás | Aktív ág és előtöltés | HFI-konvergencia elvesztése vagy $1200\ \text{min}^{-1}$-ig fellépő $>30^\circ$-os SMO-szögugrás |
| 7 | Kikapcsolt megfigyelő | Nincs önálló becslés | Inaktív hajtás, közvetlen PWM-vezérlés, illetve a második tekercsrendszer külön megfigyelőpéldánya |

![5-7. ábra: A nyolcállapotú hibrid koordinátor állapotgépe](<../abrak/figures/chapter8/fig_8_5_state_machine.png>)

*5-7. ábra: A hibrid koordinátor nyolc állapotának átmeneti gráfja.*

### 5.5.2. Inaktív ági előtöltés és ugrásvédelem

A 4.7. alfejezetben feltárt átváltási tranziensek elkerülésére az inaktív megfigyelőág belső állapota folyamatosan követi az aktív ág elfogadott $(\hat\theta_e^+,\hat\omega_e^+)$ becslését [[87]](https://doi.org/10.3390/electronics15163526), [[95]](https://doi.org/10.1109/TTE.2021.3131860), [[96]](https://doi.org/10.1109/TPEL.2022.3151769). Az átváltáskori szögugrást az előtöltés és az ugrásvédelem mérsékli.

**1. SMO-előtöltés HFI üzemben.** A nagyfrekvenciás gerjesztés alatt a koordinátor keresőtábla-kiolvasás és Newton-lépés nélkül, a legutóbbi négy minta átlagával (kiejtve a forgó vivőt) tölti fel az SMO áramát és $\mathbf z$ integrátorát, a négymintás átlag $1{,}5\,T_s$-os középponti késleltetését pedig a $\chi_{\mathrm{init}}=0{,}75\,\hat\omega_e^+ T_s$ szögű (5.20) Cayley-előforgatással kompenzálja (F.3.5. alfejezet, (F.45)).

**2. HFI-előtöltés SMO üzemben és visszaváltás.** Nagy sebességen a vivőinjektálás szünetel, miközben a HFI követi az SMO szög- és sebességbecslését, megőrizve a polaritást és a követő erősítéseket. $\omega_{\mathrm{low}}$ ($300\ \text{min}^{-1}$) alá lassításkor a $8$ ciklusos ($0{,}8\ \text{ms}$) előtöltés során előbb a mintatár, majd a válaszpuffer telik meg, miközben a kimenet az (5.26) $\theta_{\mathrm{pred}}$ pályán halad tovább.

**3. Az SMO ugrásvédelme.** Minden SMO-lépés után a koordinátor összeveti a $\theta_{\mathrm{SMO}}^+$ szöget az előrebecsült $\theta_{\mathrm{pred}}$ értékkel:

$$
\theta_{\mathrm{pred}}=W(\hat\theta_e+\hat\omega_e T_s),
\qquad
\Delta\theta_{\mathrm{jump}}=\bigl|W_\pi(\theta_{\mathrm{SMO}}^+-\theta_{\mathrm{pred}})\bigr|.
\tag{5.26}
$$

Ha $\Delta\theta_{\mathrm{jump}}>30^\circ$ (vagy a becslés érvénytelen), a koordinátor elveti a lépést és $\theta_{\mathrm{pred}}$-del viszi tovább a kimenetet. $1200\ \text{min}^{-1}$-ig ($|\hat\omega_e|\le 3\omega_{\mathrm{high}}$) $7$ ciklusos HFI-újrazárást indít, nagyobb sebességen viszont az átlagolt előtöltéssel újraindítja az SMO-befogást.

## 5.6. Tervezési válaszok a kiinduló korlátokra

Az 5-2. táblázat összefoglalja, hogyan válaszol a kidolgozott architektúra a 4.7. alfejezetben feltárt tizenkét korlátra, és jelzi, hol történik az egyes megoldások szimulációs és próbapadi ellenőrzése.

**5-2. táblázat: A kiinduló korlátokra adott tervezési válaszok és az ellenőrzésük helye.**

| Kiinduló korlát (4.7. alfejezet) | Tervezési válasz (5. fejezet) | Részletezés és ellenőrzés |
|:---|:---|:---|
| 1. Diagonális HFI-detektor előjelváltása és izotróp zárása | Háromintervallumos áramválasz-predikció a teljes $2\times 2$-es differenciális induktivitásmátrixszal és kétjelöltes LS-illesztéssel | 5.1.1., 5.3.2–5.3.3., 6.6.2. és 7.2–7.4. alfejezet |
| 2. Nagyfrekvenciás főirány-eltérés és érzéketlen tartományok | Áramnorma-függő ortogonális hasonlósági forgatás ($\alpha_{\mathrm{kal}}$) és explicit érzékenységi kapu ($\mathcal C:\ S>0{,}12\ \text{rad}^{-1}$) | 5.1.2., 5.3.3., 6.6.2. és 7.2. alfejezet |
| 3. Durva utólagos szögtábla és hiányzó 6. felharmonikus | Kalibrált $\mathbf H_{A6,\mathrm{kal}}$, $\mathbf H_{B6,\mathrm{kal}}$ keresőtáblák közös középszögű és középponti kiértékeléssel | 5.1.3., 5.3.2., 6.6.5. és 7.7. alfejezet |
| 4. Lassú, nyomatékzár nélküli pólusteszt és $q$ tengelyi nyeregpont | $\pm 45^\circ$-os nyeregpont-kiléptetés, nyomatékzár ($i_{dq,\mathrm{ref}}=\mathbf 0$) alatti $1{,}6\ \text{ms}$-os bipoláris pólusteszt és fésűszűrt energiaarány | 5.3.4–5.3.5., 6.6.2. és 7.5. alfejezet |
| 5. Összehangolatlan $L_{dq}=0$ EEMF-modell és aktívfluxus-szög | Szögátlagolt teljes fluxus- és induktivitástáblák az árammegfigyelőben és a fázisdetektorban | 5.1.1–5.1.2., 5.4.1., 6.6.3–6.6.4. és 7.3. alfejezet |
| 6. Alulbecsült ellenállás és holtidő-kompenzálatlan feszültség | Eredő modell-ellenállás ($R_s=8{,}0\ \text{m}\Omega$) és közvetlen $\alpha\beta$ feszültségút holtidő-kompenzált SVPWM előtt | 5.1.1., 5.2.3., 6.6.3. és 7.8. alfejezet |
| 7. Véges különbségi áramderivált nagyfrekvenciás zaja | A $\gamma_{\mathrm{SMO}}=0{,}25$ csillapítás kizárólag a forgórendszerbeli $\mathrm d\mathbf i_{dq}/\mathrm dt$ tagon, terhelésfüggő fáziseltolás nélkül | 5.4.1., 6.6.4. és 7.3–7.4. alfejezet |
| 8. Explicit SMO-lépés kapcsolási rezgése és skálahibája | Kétlépéses implicit Super-Twisting árammegfigyelő simított $\phi(e)$ kapcsolófüggvénnyel és $2\pi$-periodikus vetítő fázisdetektorral | 5.4.2–5.4.3., 6.6.3. és 7.3. alfejezet |
| 9. Explicit Euler-integrálás nagy sebességű fázis- és normahibája | Normatartó Cayley-előforgatás a $\mathbf z$ integrátoron, trigonometrikus függvényhívás nélkül | 5.4.2., F.3.5. és 7.3. alfejezet |
| 10. Időzítőre épülő átváltás minőségkapu nélkül | Nyolcállapotú hibrid koordinátor ($300/400\ \text{min}^{-1}$ hiszterézis) érzékenységi és illesztési feltételekkel | 5.3.4., 5.5.1., 6.6.3. és 7.2–7.4. alfejezet |
| 11. Átváltási szögugrás, vivőtorzítás és előtöltés hiánya | Folyamatos inaktív ági előtöltés, átadási vivőkioltás, $8$ ciklusos visszatöltés és $30^\circ$-os SMO-ugrásvédelem | 5.4.2., 5.5.2., 6.6.3. és 7.4. alfejezet |
| 12. Az ADC-mintavétel és az SVPWM-élesítés időzítési eltérése | Cikluskezdeti pillanatkép, rögzített végrehajtási sorrend és $w_u=0{,}568$ intervallumon belüli feszültségsúlyozás | 5.2.1–5.2.3. és 7.1–7.2. alfejezet |

**Tervezési határok és továbblépés.** A főirány-forgatás, a $g_6$ és $\phi_6$ harmonikus korrekció, valamint a kalibrációs küszöbök és erősítések mérési adatokon alapulnak. A mögöttes örvényáramú és telítési részfolyamatok különválasztása, illetve a teljes diszkrét tartományra kiterjedő analitikus stabilitásbizonyítás nem része a dolgozatnak. A kidolgozott architektúra zárt hurkú működését először a 6. fejezet szimulációs (MIL) vizsgálatai, majd a 7. fejezet próbapadi és célhardveres mérései ellenőrzik.

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, Hoboken, NJ, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[21]](https://doi.org/10.1109/TPEL.2008.2002394)** I. Boldea, M. C. Paicu és G.-D. Andreescu: „Active Flux Concept for Motion-Sensorless Unified AC Drives”. *IEEE Transactions on Power Electronics*, 23(5), 2612–2618, 2008, doi: [10.1109/TPEL.2008.2002394](https://doi.org/10.1109/TPEL.2008.2002394).
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki és S. Okuma: „An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors”. *IEEE Transactions on Industrial Electronics*, 50(2), 288–295, 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarrón és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[46]](https://doi.org/10.1109/TPEL.2019.2900599)** G. Feng, C. Lai, W. Li, J. Tjong és N. C. Kar: „Open-Phase Fault Modeling and Optimized Fault-Tolerant Control of Dual Three-Phase Permanent Magnet Synchronous Machines”. *IEEE Transactions on Power Electronics*, 34(11), 11116–11127, 2019, doi: [10.1109/TPEL.2019.2900599](https://doi.org/10.1109/TPEL.2019.2900599).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[68]](https://doi.org/10.1007/978-0-387-40065-5_10)** J. Nocedal és S. J. Wright: „Least-Squares Problems”. *Numerical Optimization*, 2. kiadás, 10. fejezet, 245–269, Springer, 2006, doi: [10.1007/978-0-387-40065-5_10](https://doi.org/10.1007/978-0-387-40065-5_10).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[73]](https://doi.org/10.1109/TIA.2004.840978)** Y.-S. Jeong, R. D. Lorenz, T. M. Jahns és S.-K. Sul: „Initial rotor position estimation of an interior permanent-magnet synchronous machine using carrier-frequency injection methods”. *IEEE Transactions on Industry Applications*, 41(1), 38–45, 2005, doi: [10.1109/TIA.2004.840978](https://doi.org/10.1109/TIA.2004.840978).
* **[[75]](https://doi.org/10.1109/41.184818)** V. I. Utkin: „Sliding mode control design principles and applications to electric drives”. *IEEE Transactions on Industrial Electronics*, 40(1), 23–36, 1993, doi: [10.1109/41.184818](https://doi.org/10.1109/41.184818).
* **[[76]](https://doi.org/10.1080/00207179308923053)** A. Levant: „Sliding order and sliding accuracy in sliding mode control”. *International Journal of Control*, 58(6), 1247–1263, 1993, doi: [10.1080/00207179308923053](https://doi.org/10.1080/00207179308923053).
* **[[77]](https://doi.org/10.1109/TAC.2012.2186179)** J. A. Moreno és M. Osorio: „Strict Lyapunov Functions for the Super-Twisting Algorithm”. *IEEE Transactions on Automatic Control*, 57(4), 1035–1040, 2012, doi: [10.1109/TAC.2012.2186179](https://doi.org/10.1109/TAC.2012.2186179).
* **[[78]](https://doi.org/10.1109/41.824128)** L. Harnefors és H.-P. Nee: „A general algorithm for speed and position estimation of AC motors”. *IEEE Transactions on Industrial Electronics*, 47(1), 77–83, 2000, doi: [10.1109/41.824128](https://doi.org/10.1109/41.824128).
* **[[79]](https://doi.org/10.1109/TIE.2006.870867)** C. Silva, G. M. Asher és M. Sumner: „Hybrid rotor position observer for wide speed-range sensorless PM motor drives including zero speed”. *IEEE Transactions on Industrial Electronics*, 53(2), 373–378, 2006, doi: [10.1109/TIE.2006.870867](https://doi.org/10.1109/TIE.2006.870867).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu és S. Vazquez: „Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”. *Electronics*, 15(16), 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).
* **[[88]](https://doi.org/10.1109/TIA.2008.921418)** J. Holtz: „Acquisition of Position Error and Magnet Polarity for Sensorless Control of PM Synchronous Machines”. *IEEE Transactions on Industry Applications*, 44(4), 1172–1180, 2008, doi: [10.1109/TIA.2008.921418](https://doi.org/10.1109/TIA.2008.921418).
* **[[90]](https://doi.org/10.1109/TPEL.2020.3048922)** A. Varatharajan, G. Pellegrino, E. Armando és M. Hinkkanen: „Sensorless Synchronous Motor Drives: A Review of Flux Observer-Based Position Estimation Schemes Using the Projection Vector Framework”. *IEEE Transactions on Power Electronics*, 36(7), 8171–8180, 2021, doi: [10.1109/TPEL.2020.3048922](https://doi.org/10.1109/TPEL.2020.3048922).
* **[[91]](https://doi.org/10.3390/en16031326)** V. Teymoori, M. Kamper, R.-J. Wang és R. Kennel: „Sensorless Control of Dual Three-Phase Permanent Magnet Synchronous Machines: A Review”. *Energies*, 16(3), 1326, 2023, doi: [10.3390/en16031326](https://doi.org/10.3390/en16031326).
* **[[94]](https://doi.org/10.1109/ACCESS.2021.3136917)** I. Szalay, D. Fodor, K. Enisz és H. Medve: „Saliency Model Extension for Sensorless Initial Position and Polarity Detection of Permanent Magnet Synchronous Motors”. *IEEE Access*, 9, 168292–168314, 2021, doi: [10.1109/ACCESS.2021.3136917](https://doi.org/10.1109/ACCESS.2021.3136917).
* **[[95]](https://doi.org/10.1109/TTE.2021.3131860)** C. Wang, L. Gou, S. Dong, M. Zhou és X. You: „Sensorless Control of IPMSM Based on Super-Twisting Sliding Mode Observer With CVGI Considering Flying Start”. *IEEE Transactions on Transportation Electrification*, 8(2), 2106–2117, 2022, doi: [10.1109/TTE.2021.3131860](https://doi.org/10.1109/TTE.2021.3131860).
* **[[96]](https://doi.org/10.1109/TPEL.2022.3151769)** X. Wu, T. Wu, S. Huang, W. Pan, M. Lyu, Y. He és H. Cui: „Hybrid Position Estimation Strategy With a Smooth Transition for IPMSM Sensorless Drives in the Wide Speed Range”. *IEEE Transactions on Power Electronics*, 37(7), 7916–7927, 2022, doi: [10.1109/TPEL.2022.3151769](https://doi.org/10.1109/TPEL.2022.3151769).
* **[[103]](https://doi.org/10.1109/VSS.2018.8460395)** B. Brogliato, A. Polyakov és D. Efimov: „The implicit discretization of the super-twisting sliding-mode control algorithm”. *2018 15th International Workshop on Variable Structure Systems (VSS)*, 267–272, 2018, doi: [10.1109/VSS.2018.8460395](https://doi.org/10.1109/VSS.2018.8460395).
* **[[104]](https://doi.org/10.1109/TIA.2020.3009641)** A. Varatharajan és G. Pellegrino: „Sensorless Synchronous Reluctance Motor Drives: A Projection Vector Approach for Stator Resistance Immunity and Parameter Adaptation”. *IEEE Transactions on Industry Applications*, 56(5), 5003–5012, 2020, doi: [10.1109/TIA.2020.3009641](https://doi.org/10.1109/TIA.2020.3009641).
* **[[105]](https://doi.org/10.1109/TIA.2018.2858753)** M. Hinkkanen, S. E. Saarakkala, H. A. A. Awan, E. Mölsä és T. Tuovinen: „Observers for Sensorless Synchronous Motor Drives: Framework for Design and Analysis”. *IEEE Transactions on Industry Applications*, 54(6), 6090–6100, 2018, doi: [10.1109/TIA.2018.2858753](https://doi.org/10.1109/TIA.2018.2858753).
* **[[106]](https://doi.org/10.3390/en15031131)** I. Szalay, D. Fodor, K. Enisz és H. Medve: „Permanent Magnet Synchronous Motor Model Extension for High-Frequency Signal Injection-Based Sensorless Magnet Polarity Detection”. *Energies*, 15(3), 1131, 2022, doi: [10.3390/en15031131](https://doi.org/10.3390/en15031131).
* **[[111]](https://doi.org/10.1109/ECCE53617.2023.10362674)** A. Varatharajan, P. Pescetto, S. Ferrari és G. Pellegrino: „Flux Maps Spatial Harmonic Modeling and Measurement in Synchronous Reluctance Motors”. *2023 IEEE Energy Conversion Congress and Exposition (ECCE)*, 2023, doi: [10.1109/ECCE53617.2023.10362674](https://doi.org/10.1109/ECCE53617.2023.10362674).
* **[[112]](https://doi.org/10.1109/ICEM60801.2024.10700160)** A. Bojoi, P. Pescetto, S. Ferrari és G. Pellegrino: „Experimental Identification of the dqθ Flux Maps of Synchronous Machines”. *2024 International Conference on Electrical Machines (ICEM)*, 1–7, 2024, doi: [10.1109/ICEM60801.2024.10700160](https://doi.org/10.1109/ICEM60801.2024.10700160).
* **[[113]](https://doi.org/10.1109/TIE.2024.3423441)** C. Wu, C. Wu, L. Zheng és Z. Dai: „A General Phase-Locked Loop to Enhance Sensorless Control of PMSM Based on Back Electromotive Force”. *IEEE Transactions on Industrial Electronics*, 72(3), 2285–2296, 2025, doi: [10.1109/TIE.2024.3423441](https://doi.org/10.1109/TIE.2024.3423441).
* **[[115]](https://doi.org/10.1109/TIA.2013.2293000)** J. M. Liu és Z. Q. Zhu: „Novel Sensorless Control Strategy With Injection of High-Frequency Pulsating Carrier Signal Into Stationary Reference Frame”. *IEEE Transactions on Industry Applications*, 50(4), 2574–2583, 2014, doi: [10.1109/TIA.2013.2293000](https://doi.org/10.1109/TIA.2013.2293000).
* **[[118]](https://doi.org/10.3390/en12071225)** S. Chen, X. Zhang, X. Wu, G. Tan és X. Chen: „Sensorless Control for IPMSM Based on Adaptive Super-Twisting Sliding-Mode Observer and Improved Phase-Locked Loop”. *Energies*, 12(7), 1225, 2019, doi: [10.3390/en12071225](https://doi.org/10.3390/en12071225).
* **[[120]](https://doi.org/10.1109/ISIE45552.2021.9576246)** W. Li, M. Wu, X. Huang és Z. Li: „Improved High Frequency Signal Injection Method Based on Fundamental Current Extraction”. *2021 IEEE 30th International Symposium on Industrial Electronics (ISIE)*, 1–6, 2021, doi: [10.1109/ISIE45552.2021.9576246](https://doi.org/10.1109/ISIE45552.2021.9576246).
* **[[121]](https://doi.org/10.1109/TIE.2014.2327590)** F. Gabriel: „High-Frequency Effects in Modeling AC Permanent-Magnet Machines”. *IEEE Transactions on Industrial Electronics*, 62(1), 62–69, 2015, doi: [10.1109/TIE.2014.2327590](https://doi.org/10.1109/TIE.2014.2327590).
* **[[122]](https://doi.org/10.1201/9781420036114)** J. C. Mason és D. C. Handscomb: *Chebyshev Polynomials*. Chapman and Hall/CRC, Boca Raton, FL, 2002, doi: [10.1201/9781420036114](https://doi.org/10.1201/9781420036114).
* **[[123]](https://doi.org/10.1109/TPEL.2010.2041256)** A. G. Yepes, F. D. Freijedo, J. Doval-Gandoy, Ó. López, J. Malvar és P. Fernandez-Comesaña: „Effects of Discretization Methods on the Performance of Resonant Controllers”. *IEEE Transactions on Power Electronics*, 25(7), 1692–1712, 2010, doi: [10.1109/TPEL.2010.2041256](https://doi.org/10.1109/TPEL.2010.2041256).
* **[[124]](https://doi.org/10.1007/3-540-30666-8)** E. Hairer, C. Lubich és G. Wanner: *Geometric Numerical Integration: Structure-Preserving Algorithms for Ordinary Differential Equations*. 2. kiadás, Springer-Verlag, Berlin, Heidelberg, 2006, doi: [10.1007/3-540-30666-8](https://doi.org/10.1007/3-540-30666-8).
