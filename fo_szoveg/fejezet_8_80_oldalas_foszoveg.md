# 8. A teljes fluxustérképre épülő szenzor nélküli helyzetbecslő

A 7-3. ábrán látható, hogy az $i_d=0\ \text{A}$, $i_q=140\ \text{A}$ munkapontban a két főátlóbeli differenciális induktivitás már csaknem egyenlő, a kereszttag azonban továbbra is jelentős. A teljes induktivitásmátrix így erős telítődésben is hordozza azt az irányfüggést, amelyből a kis sebességű becslő szöginformációt nyerhet. Nagyobb fordulatszámon a redukált feszültségmodell mellett fellépő terhelésfüggő szögeltolás indokolja a teljes mágneses karakterisztika beépítését. A fejezetben bemutatott hibrid megfigyelő mindkét ága az 5. fejezet nemlineáris motorleírására és a 6. fejezetben azonosított keresőtáblákra épül [[23]](https://doi.org/10.1109/TIA.2006.882646), [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[63]](https://doi.org/10.1109/TIA.2013.2258876).

A fejezet felépítése a jelfeldolgozási lánc sorrendjét követi:
1. **Közös mágneses modell és keresőtáblák (8.1. alfejezet):** a forgási fluxusvektor és a differenciális induktivitásmátrix definíciója, az átlagos induktivitástábla szimmetrizálása és nagyfrekvenciás főirány-kalibrációja, valamint a hatodik térbeli felharmonikus táblák illesztése.
2. **Végrehajtási keret és jelút (8.2. alfejezet):** a két tekercsrendszer $100\ \mu\text{s}$-os szinkronizációja, az áramszabályozó előtti vivőkioltó szűrés, valamint az effektív állórészfeszültség előállítása.
3. **Kis sebességű HFI-becslő (8.3. alfejezet):** a $2{,}5\ \text{kHz}$-es forgó vivőinjektálás, a két szögjelölt háromintervallumos áramválasz-predikciója, a skálafüggetlen fáziszárt hurok és az indulási pólusmegerősítés.
4. **Nagy sebességű SMO-becslő (8.4. alfejezet):** a keresőtáblás nem ohmos modellfeszültség, a Cayley-forgatású implicit Super-Twisting árammegfigyelő és a véges differenciás fázisdetektor.
5. **Hibrid koordinátor és tervezési összegzés (8.5–8.6. alfejezet):** a két megfigyelőág közötti hiszterézises átváltás, az inaktív ág előtöltése, az ugrásvédelem és a 7. fejezet korlátaira adott válaszok összefoglalása.

**Saját hozzájárulás.** A fluxustérképre épülő HFI és implicit SMO megfigyelőág, az indulási pólusazonosítás, a hibrid koordinátor, az inaktív ági előtöltés és a ciklusszintű feszültségsúlyozás a szerző saját kidolgozása (a szakirodalmi alapokat hivatkozások jelölik). A szoftveres modell a hurokban (MIL) szimulációs környezet és az elektronikus vezérlőegység (ECU) célhardveres kódja közötti szerkezeti eltéréseket a 9-1. táblázat (9.3. alfejezet), a $100\ \mu\text{s}$-os gyors megszakítás lépéseit pedig a 12-3. táblázat foglalja össze.

---

## 8.1. Motorleírás és keresőtáblák

### 8.1.1. Forgási fluxusvektor és differenciális induktivitás

Az álló $\alpha\beta$ és a forgó $dq$ koordináta-rendszer között az (5.17) szerinti $\mathbf P(\theta)$ forgatómátrix teremt kapcsolatot. A motor tényleges villamos szöge és szögsebessége $\theta_e$ és $\omega_e$, becsült értékük $\hat\theta_e$ és $\hat\omega_e$, a keresőtábla kiértékeléséhez választott villamos szöget pedig $\theta$ jelöli:

$$
\mathbf x_{\alpha\beta}=\mathbf P(\theta)\mathbf x_{dq},
\qquad
\mathbf x_{dq}=\mathbf P^T(\theta)\mathbf x_{\alpha\beta}.
\tag{8.1}
$$

A $T_s=100\ \mu\text{s}$ lépésközű megvalósítás az 5.1.2. alfejezet $W$ és $W_\pi$ szögvisszahajtását, valamint a $\operatorname{sat}_b(x)=\min(b,\max(-b,x))$ szimmetrikus telítési korlátozást használja.

Az (5.26) és (5.36) állórészi feszültségegyenletben a fluxuskapcsolódás forgási tagja $\omega_e\mathbf J\boldsymbol\lambda_{dq}$. A megfigyelő ezt a $90^\circ$-kal elforgatott fluxusvektort $\boldsymbol\lambda^\perp=\mathbf J\boldsymbol\lambda_{dq}$ alakban tárolja. A 6. fejezetben azonosított keresőtáblák az $\mathbf i_{dq}=[i_d,i_q]^T$ áramvektor függvényében, $18\times27$ rácsponton ($i_d\in[-260;+80]\ \text{A}$, $i_q\in[-260;+260]\ \text{A}$, $20\ \text{A}$ lépésközzel) adják meg a forgási fluxuskomponenseket és a differenciális induktivitásmátrix elemeit:

$$
\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta)=
\begin{bmatrix}
\lambda^\perp_d\\
\lambda^\perp_q
\end{bmatrix}
=
\begin{bmatrix}
-\lambda_q(\mathbf i_{dq},\theta)\\
\lambda_d(\mathbf i_{dq},\theta)
\end{bmatrix},
\qquad
\mathbf L_{dq}(\mathbf i_{dq},\theta)=
\begin{bmatrix}
L_{dd} & L_{dq}\\
L_{qd} & L_{qq}
\end{bmatrix}
=\frac{\partial(\lambda_d,\lambda_q)}{\partial(i_d,i_q)}.
\tag{8.2}
$$

A megfigyelőben az áramderivált számításához használt differenciális induktivitásmátrixot $\mathbf L_{dq,\mathrm{obs}}$ jelöli. A tábla kiolvasása előtt a szoftver ellenőrzi, hogy az elforgatott áramkomponensek a $|i_d|,|i_q|\le350\ \text{A}$ fizikai tartományba esnek, az $L_{dd}, L_{dq}, L_{qd}, L_{qq}$ elemekből képzett mátrix invertálhatóságát pedig a determináns alsó korlátja biztosítja:

$$
D=\det\mathbf L_{dq,\mathrm{obs}}=L_{dd}L_{qq}-L_{dq}L_{qd},
\qquad
D > D_{\min}=10^{-10}\ \text{H}^2.
\tag{8.3}
$$

Ha a (8.3) feltétel vagy a $\pm 350\ \text{A}$-es áramhatár sérül, a szoftver a kiértékelést érvénytelennek minősíti. Az érvényes tartományon belül az indexelő a $[-260;+80]\ \text{A}$, illetve $[-260;+260]\ \text{A}$ táblaperemre telít, így átmeneti szöghiba közben sem mutathat érvénytelen memóriaterületre.

### 8.1.2. Szimmetrizálás és hasonlósági forgatás

A 6. fejezetben azonosított nyers induktivitástábla a forgó motor állandósult feszültségmérlegéből, szomszédos áramrácspontok fluxuskülönbségéből készült, míg a kis sebességű szögbecslés a $2{,}5\ \text{kHz}$-es vivőfeszültségre adott áramválasz irányát követi. A nyers táblával végzett próbapadi mérésekben az állandósult villamos szöghiba kis pozitív áramnál negatív volt (közel $-8{,}4^\circ$ csúccsal), közepes terhelésen megszűnt, nagy áramon pedig pozitív előjelet vett fel (8-2. ábra (b) panel). A megfigyelőben használt, villamos szög szerint átlagolt $\bar{\mathbf L}_{dq,\mathrm{obs}}$ keresőtábla ezért két lépésben, a kereszttagok szimmetrizálásával és ortogonális hasonlósági forgatással igazítja a modellt a nagyfrekvenciás áramválaszhoz.

Konzervatív koenergiafüggvény ($W_{\mathrm{co}}(i_d,i_q)$) esetén a Schwarz-tétel szerint a két kereszttag egyenlő ($L_{dq}=\partial^2 W_{\mathrm{co}}/\partial i_d\partial i_q=L_{qd}$) [[39]](https://doi.org/10.1109/TIA.2003.816538), [[57]](https://doi.org/10.1109/CDC.2014.7040330), a forgó méréssel azonosított nyers táblákban azonban az ohmos és inverteres feszültségmodell maradó hibája miatt eltértek egymástól (6.6. alfejezet). Az első lépés ezért az üzemi tartományban mindkét nyers kereszttagot a számtani átlagukkal helyettesíti:

$$
\bar L_{dq,\mathrm{sym}}=\frac{L_{dq,0}+L_{qd,0}}{2},
\qquad
\mathbf L_{\mathrm{sym}}=
\begin{bmatrix}
L_{dd,0} & \bar L_{dq,\mathrm{sym}}\\
\bar L_{dq,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}.
\tag{8.4}
$$

Egy szimmetrikus $2\times 2$-es differenciális induktivitásmátrix sajátvektorai kijelölik a legkisebb és a legnagyobb differenciális induktivitás egymásra merőleges tengelyeit, amelyek mentén a nagyfrekvenciás feszültséggerjesztés és az áramválasz egy irányba esik. Ha a kereszttelítődési tag nem zérus ($\bar L_{dq,\mathrm{sym}}\ne 0$), ezek a tengelyek elfordulnak a rotor $d$ és $q$ tengelyéhez képest [[23]](https://doi.org/10.1109/TIA.2006.882646). A mátrix **főirányán** ($\theta_{\mathrm{p}}$) a nagyobb sajátértékhez (a kisebb nagyfrekvenciás áramválaszhoz) tartozó sajátvektor $d$ tengelytől mért szögét értjük ($i_q=0\ \text{A}$ és $L_{dd}<L_{qq}$ esetén $\theta_{\mathrm{p}}=\pm 90^\circ$, vagyis a $q$ tengely iránya):

$$
\theta_{\mathrm{p}}(\mathbf L)
=\frac{1}{2}\operatorname{atan2}\bigl(L_{dq}+L_{qd},\ L_{dd}-L_{qq}\bigr),
\qquad
\alpha_{\mathrm{kal}}(i_d,i_q)
=\alpha_{\mathrm{kis}}\bigl(I_{\mathrm{mag}},i_q\bigr)
+\alpha_{\mathrm{nagy}}\bigl(I_{\mathrm{mag}},i_q\bigr).
\tag{8.5}
$$

A $10\ \text{kHz}$-es feszültség- és árammintákból meghatározott $2{,}5\ \text{kHz}$-es próbapadi induktivitásmátrix két fizikai okot mutatott ki, amelyek miatt a nyers tábla főiránya eltért a mérttől. Kis áramon a nyers $d$ irányú fluxustáblában az $i_d=i_q=0\ \text{A}$ pontnál egy lokális csúcs jelent meg a szomszédos rácspontokhoz képest, ami megnövelte a számított $L_{dq,0}$ kereszttagot, és kis terhelésen elferdítette a tábla főirányát. Nagy áramon a $2{,}5\ \text{kHz}$-es örvényáramú árnyékolás az alapfrekvenciás mérésnél erősebben csökkentette az $L_{qq}$ induktivitást [[39]](https://doi.org/10.1109/TIA.2003.816538), [[121]](https://doi.org/10.1109/TIE.2014.2327590), ami ellenkező irányba tolta el a főirányt és az állandósult szöghibát (8-2. ábra (b) panel).

![8-2. ábra: Táblázati főiránykorrekció és nagyfrekvenciás mérési ellenőrzés](<../abrak/figures/chapter8/fig_8_2_inductance_axis_calibration.png>)

*8-2. ábra: Az átlagos induktivitástábla főiránykorrekciója és próbapadi ellenőrzése. Az (a) panel a (8.5) két tagját és összegét, valamint az eltárolt táblákból számított elfordulást mutatja az $i_d=0\ \text{A}$ metszeten. A (b) panel a $2{,}5\ \text{kHz}$-es próbapadi mérések állandósult villamos szöghibáját hasonlítja össze a nyers és a kalibrált keresőtáblával, valamint az MTPA-pályán kiértékelt (8.5) illesztéssel.*

Ha a keresőtábla főiránya $\Delta\theta_{\mathrm{p}}$-vel eltér a motor tényleges főirányától, a nagyfrekvenciás szögbecslő közel azonos nagyságú, ellentétes irányú szöghibára ($\Delta\theta_e\approx-\Delta\theta_{\mathrm{p}}$) áll be. Ennek kompenzálására a második lépésben a (8.6) szerinti ortogonális hasonlósági transzformáció $\alpha_{\mathrm{kal}}$ szöggel forgatja el a szimmetrizált mátrix főirányát ($\theta_{\mathrm{p,kal}}=\theta_{\mathrm{p},0}+\alpha_{\mathrm{kal}}$). Ha a táblázatot rácspontonként közvetlenül a mért induktivitásokra írnánk felül, a szomszédos szögjelöltekhez tartozó, elforgatott áramvektorok eltérő szögkorrekciót kapnának a rácson, ami nagy áramon lerontaná a szögbecslő érzékenységét. Mivel az áramvektor forgatása megőrzi annak $I_{\mathrm{mag}}=\sqrt{i_d^2+i_q^2}$ normáját, a kizárólag $I_{\mathrm{mag}}$-tól és $i_q$ előjelétől függő $\alpha_{\mathrm{kis}}$ és $\alpha_{\mathrm{nagy}}$ tagok minden szomszédos szögjelöltet azonos szöggel forgatnak el, így a szögérzékenység sértetlen marad. A 8-2. ábra (a) és (b) paneljén látható, hogy a (8.5) szerinti görbe közvetlenül a mért állandósult szöghibára illeszkedik: a kisáramú tag csúcsa $-8{,}5^\circ$, a nagyáramú tag pedig $\pm 6{,}5^\circ$-hoz tart:

$$
\bar{\mathbf L}_{dq,\mathrm{obs}}(\mathbf i_{dq})
=\mathbf P\bigl(\alpha_{\mathrm{kal}}\bigr)
\begin{bmatrix}
L_{dd,0} & \bar L_{dq,\mathrm{sym}}\\
\bar L_{dq,\mathrm{sym}} & L_{qq,0}
\end{bmatrix}
\mathbf P^T\bigl(\alpha_{\mathrm{kal}}\bigr).
\tag{8.6}
$$

A hasonlósági forgatás megőrzi a szimmetrizált mátrix sajátértékeit, vagyis a főirányok menti differenciális induktivitásokat, nyomát és determinánsát (7.7. alfejezet). A 8-2. ábra (b) panelje igazolja, hogy a táblaforgatás beégetése után a nyers keresőtábla $\pm 8{,}4^\circ$-os szisztematikus szöghibája a teljes vizsgált áramtartományban $\pm 2{,}3^\circ$ sávon belülre ($1{,}3^\circ$ RMS-re) csökkent.

### 8.1.3. A hatodik térbeli felharmonikus tábla és kalibrációja

A 6.4. alfejezetben azonosított $h\in\{2,4,6\}$ térbeli felharmonikus rendek közül szimmetrikus, csillagba kötött háromfázisú állandómágneses szinkronmotorban az állórész ötödik és hetedik térbeli mezőfelharmonikusa a forgó $dq$ rendszerben a fluxus és az induktivitás hatodik rendű ($6\theta_e$) ingadozásaként jelenik meg [[15]](https://doi.org/10.1002/9781118524336), [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160). A 12 állórészhoronnyal és 8 pólussal ($p=4$, villamos periódusonként $6$ horonyperiódus) rendelkező vizsgált gépben a próbapadi amplitúdóösszesítésben is a hatodik rend dominál a második és a negyedik rend felett (12.11. függelék). Ha a megfigyelő csak a villamos szög szerint átlagolt $\bar{\mathbf L}_{dq,\mathrm{obs}}$ táblát használja, a horonyperiódusokból eredő induktivitás-ingadozás minden villamos periódusban hat ciklusú ($6\theta_e$) szöghiba-hullámot kelt (8-2b. ábra (a) panel) [[94]](https://doi.org/10.1109/ACCESS.2021.3136917).

A hatodik rendű differenciális induktivitásjárulékok ($\mathbf H_{A6},\mathbf H_{B6}$) kereszttagjainak szimmetrizálása és a (8.6) szerinti hasonlósági előforgatása ($\tilde{\mathbf H}_{A6},\tilde{\mathbf H}_{B6}$) után a $2{,}5\ \text{kHz}$-es vivőfrekvencián jelentkező terhelésfüggő harmonikus fáziseltolást ($\phi_6$, legfeljebb $-30^\circ$) és a mezőgyengítéstől függő amplitúdóskálázást ($g_6\in[0{,}65;1{,}20]$) a próbapadi maradék induktivitáshullámokra illesztett forgatás veszi figyelembe [[121]](https://doi.org/10.1109/TIE.2014.2327590):

$$
\mathbf H_{A6,\mathrm{kal}}
=g_6(i_d)\bigl(\tilde{\mathbf H}_{A6}\cos\phi_6-\tilde{\mathbf H}_{B6}\sin\phi_6\bigr),
\qquad
\mathbf H_{B6,\mathrm{kal}}
=g_6(i_d)\bigl(\tilde{\mathbf H}_{A6}\sin\phi_6+\tilde{\mathbf H}_{B6}\cos\phi_6\bigr).
\tag{8.7}
$$

Az átlagos és a hatodik rendű tagok összegéből a megfigyelő szögfüggő differenciális induktivitásmátrixa bármely $\theta_e$ villamos szögnél:

$$
\mathbf L_{dq,\mathrm{obs}}(\mathbf i_{dq},\theta_e)
=\bar{\mathbf L}_{dq,\mathrm{obs}}(\mathbf i_{dq})
+\mathbf H_{A6,\mathrm{kal}}(\mathbf i_{dq})\cos(6\theta_e)
+\mathbf H_{B6,\mathrm{kal}}(\mathbf i_{dq})\sin(6\theta_e),
\tag{8.8}
$$

és ugyanezzel a szerkezettel egészül ki a forgási feszültséghez tartozó $\boldsymbol\lambda^\perp(\mathbf i_{dq},\theta_e)$ fluxusvektor is. A $\cos(6\theta_e)$ és $\sin(6\theta_e)$ tényezőket a szoftver közvetlenül az alapharmonikus $\cos\theta_e,\sin\theta_e$ értékeiből, hatodrendű Csebisev-polinom-rekurzióval állítja elő, külön trigonometrikus függvényhívás nélkül [[122]](https://doi.org/10.1201/9781420036114). A 8-2b. ábra igazolja, hogy míg üresjáratban ($\phi_6=0^\circ$) már a nyers hatodik felharmonikus tábla is közel tizedére csökkenti a $6\theta_e$ szöghiba-hullámot, terhelés alatt a $2{,}5\ \text{kHz}$-es örvényáramú fáziseltolódás miatt a (8.7) szerinti fázis- és amplitúdókalibráció szükséges a harmonikus szöghiba érdemi elnyomásához. A kalibrált átlagos és hatodik rendű táblák összege a teljes áram- és szögtartományban pozitív definit marad ($\lambda_{\min}=8{,}46\ \mu\text{H}>0$, 12.2. függelék), így a (8.3) invertálhatósági feltétel minden munkapontban teljesül.

![8-2b. ábra: A hatodik térbeli felharmonikus kompenzáció próbapadi hatása](<../abrak/figures/chapter8/fig_8_2b_sixth_harmonic_compensation.png>)

*8-2b. ábra: A hatodik térbeli felharmonikus ($6\theta_e$) kompenzáció próbapadi ellenőrzése $50\ \text{min}^{-1}$ fordulatszámon. Az (a) panel egy teljes villamos periódus ($\theta_e\in[0^\circ;360^\circ]$) mentén mutatja a hat ciklusú szöghiba-ingadozás elnyomását üresjáratban ($5{,}9^\circ$-ról $0{,}6^\circ$ amplitúdóra). A (b) panel a $6\theta_e$ szöghiba-amplitúdót hasonlítja össze öt terhelési lépcsőn kompenzáció nélkül, a nyers hatodik felharmonikussal és a (8.7) szerint kalibrált táblával.*

---

## 8.2. A végrehajtási keret, jelút és feszültségrekonstrukció

A 8.1. alfejezetben felépített keresőtáblás mágneses modellt a kis sebességű (8.3. alfejezet) és a nagy sebességű (8.4. alfejezet) becslőág közös, $T_s=100\ \mu\text{s}$ lépésközű megszakítási keretben értékeli ki. Ehhez rögzíteni kell a két tekercsrendszer szinkronizációját, a közös áram- és feszültség-előzménytárak frissítési rendjét, a vivőáram leválasztását az áramszabályozó előtt, valamint a mintavételi ablakra jutó effektív állórészfeszültség rekonstrukcióját.

### 8.2.1. Kéttekercselésű szinkronizáció és cikluskezdeti pillanatkép

A két háromfázisú tekercsrendszer ($H1$ és $H2$) mezőorientált szabályozása egymás után fut le minden $T_s=100\ \mu\text{s}$-os gyors megszakítási ciklusban, a félbeszakított operációsrendszer-taszk $1024\ \text{B}$-os, memóriavédelmi egységgel (MPU) őrzött vermén (12-3. táblázat) [[46]](https://doi.org/10.1109/TPEL.2019.2900599), [[91]](https://doi.org/10.3390/en16031326). A futásidő- és veremkorlát betartására a helyzetbecslőt kizárólag az első tekercsrendszer ($H1$) futtatja: a közös állapotot, villamos szöget, szögsebességet és nyomatékengedélyt egyetlen koordinátor frissíti, a második tekercsrendszer ($H2$) pedig követőként veszi át az eredményt. Mivel a megfigyelő frissítése az első tekercsrendszer áramszabályozása előtt zajlik le, a koordinátor még a ciklus elején atomi pillanatképben rögzíti az előző ciklus végén előállított $\theta_{H1}=\theta_{\mathrm{ctrl}}$ szabályozói szöget, $\omega_{H1}$ sebességet és nyomatékengedélyt (az aktuális ciklusban számított új becslés pedig a következő cikluskezdeti pillanatképpel lép életbe). Így mindkét áramszabályozó garantáltan azonos időponthoz tartozó állapotból dolgozik, a második tekercsrendszer szögét pedig a rögzített $\Delta\theta_{\mathrm{winding}}$ tekercseltolás adja:

$$
\theta_{H2}=W\bigl(\theta_{H1}+\Delta\theta_{\mathrm{winding}}\bigr),
\qquad
\omega_{H2}=\omega_{H1}.
\tag{8.9}
$$

Kikapcsolt vagy hibaállapotból áramszabályozott üzembe lépve a koordinátor még a pillanatkép rögzítése előtt alaphelyzetbe állítja a megfigyelőt, és fizikai szögszenzor kiolvasása nélkül $(\hat\theta_e=0\ \text{rad},\ \hat\omega_e=0\ \text{rad/s})$ kezdőállapotból indítja a becslést. Amíg a kezdeti szög- és pólusazonosítás le nem zárul, a nyomatékengedély hamis marad: ez idő alatt a gyors szabályozási hurok $\mathbf i_{\mathrm{ref}}=\mathbf 0$ áramreferenciát és $\omega_{\mathrm{ctrl}}=0\ \text{rad/s}$ előrecsatolási sebességet ír elő, miközben a megfigyelő belső sebességbecslése zavartalanul fut.

A két becslőág időablakos számításaihoz a koordinátor az első tekercsrendszer álló $\alpha\beta$ rendszerbeli áram- és feszültségmintáit két ötelemű előzménytárban ($\mathbf i_0,\dots,\mathbf i_4$ és $\mathbf u_0,\dots,\mathbf u_4$, ahol $j=0$ a legfrissebb elem) tartja, a második tekercsrendszer pedig csak saját áramtárat vezet a vivőszűréshez (12-3. táblázat).

### 8.2.2. Kétpontos vivőkioltó szűrő az áramszabályozó előtt

Kis fordulatszámon a helyzetbecsléshez injektált, (8.14) szerinti $f_c=2{,}5\ \text{kHz}$ frekvenciájú ($T_c=4T_s=400\ \mu\text{s}$ periódusidejű) négylépéses forgó feszültségvivő nagyfrekvenciás áramválaszt kelt a mért fázisáramokban. Ha ez közvetlenül bekerül az arányos–integráló (PI) áramszabályozókba, $2{,}5\ \text{kHz}$-es feszültséghullámosságot okoz az $\mathbf u_{dq}^*$ parancsban, nagy terhelésen ($25\ \text{N}\,\text{m}$, $\approx 210\ \text{A}$ alapharmonikus áram mellett) pedig téves túláramvédelmi leoldást válthat ki [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246). Mivel a $4T_s$ periódusú vivő két mintával ($2T_s=200\ \mu\text{s}=\frac{1}{2}T_c$) eltolt értékei ellentétes előjelűek, egy kétpontos, véges impulzusválaszú (FIR) fésűszűrő távolítja el a vivőáramot (aktív injektálás és legalább 3 egymást követő vivőlépés után):

$$
\mathbf i_{\mathrm{clean}}=\frac{\mathbf i_0+\mathbf i_2}{2},
\qquad
H_1(z)=\frac{1+z^{-2}}{2}.
\tag{8.10}
$$

A $H_1(z)$ szűrő átvitele $f_c=2{,}5\ \text{kHz}$-en ($2\pi f_c T_s=\pi/2$) pontosan zérus ($|H_1(e^{j\pi/2})|=|\cos(\pi/2)|=0$), így az állandósult vivőt kioltja, változó amplitúdójú vagy fázisú áramválaszból azonban maradhat tranziens összetevő. A PI áramszabályozók és a túláramvédelem a teljes áramtartományban ezt a vivőmentes $\mathbf i_{\mathrm{clean}}$ áramot használják, inaktív injektálásnál pedig közvetlenül a már előállított nyers $\mathbf i_0$ áramot tartják meg, így nincs szükség a szűrt áram külön Park-transzformációjára.

### 8.2.3. Közvetlen feszültséginjektálás és súlyozás

A 7.7. alfejezetben feltárt modellhiba kiküszöböléséhez az első tekercsrendszer $\mathbf u_0$ feszültségtárába a nagyfrekvenciás gerjesztéssel növelt, moduláció előtti állórész-feszültségparancsnak kell kerülnie [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[26]](https://doi.org/10.1109/63.486169). Az áramszabályozóban a feszültségút négy egymást követő lépésből áll:
1. Az inverz Park-transzformáció a PI-szabályozó és a keresőtáblás előrecsatolás $\mathbf u_{dq}^*$ kimenetéből az (5.108) szerinti, $\tau_u=300\ \mu\text{s}$-mal előretartott $\theta_{e,u}$ szöggel előállítja az álló rendszerbeli $\mathbf u_{\alpha\beta,\mathrm{ctrl}}=\mathbf P(\theta_{e,u})\mathbf u_{dq}^*$ szabályozói feszültségvektort (míg a Park-transzformáció a $\tau_i=89\ \mu\text{s}$-mal előretartott $\theta_{e,i}$ szöget használja, 5.2.4. alfejezet, 5-6. ábra).
2. Aktív nagyfrekvenciás gerjesztés esetén az injektáló eljárás **közvetlenül az $\alpha\beta$ feszültségvektorhoz adja hozzá** az $\mathbf u_{\mathrm{inj}}$ gerjesztőfeszültséget (8.3.1. alfejezet), majd az első tekercsrendszeren ezt a teljes $\mathbf u[k]$ vektort belépteti az előzménytár $\mathbf u_0$ helyére:

   $$
   \mathbf u[k]=\mathbf u_{\alpha\beta,\mathrm{ctrl}}+\mathbf u_{\mathrm{inj}},
   \qquad
   \mathbf u_{\mathrm{inj},H2}=\mathbf P\bigl(\Delta\theta_{\mathrm{winding}}\bigr)\mathbf u_{\mathrm{inj},H1}.
   \tag{8.11}
   $$

3. A második tekercsrendszer szinkronban veszi át az első tekercsrendszer vivőlépését, és a (8.11) szerint $\Delta\theta_{\mathrm{winding}}$ szöggel elforgatva adja hozzá saját $\mathbf u_{\alpha\beta,\mathrm{ctrl}}$ feszültségéhez, így mindkét tekercsrendszer ugyanazt a fizikai rotortengelyt gerjeszti.
4. Az inverz Clarke-transzformáció és a térvektormoduláció (SVPWM) már erre a vivővel növelt $\mathbf u[k]$ feszültségparancsra alkalmazza a kalibrált holtidő-kompenzációt és a nullsorrendű eltolást (5.2.4. alfejezet) [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411). Mivel a modulátor holtidő-kompenzációja közvetlenül biztosítja, hogy a kapcsokon az előírt parancs jelenjen meg, a célhardveres megfigyelőben nincs szükség a kitöltési tényezőkből történő utólagos holtidő-visszaszámításra.

A valós mikrovezérlőben az általános időzítőmodul (GTM) a fázisáramok analóg–digitális (ADC) átalakítását a $k$-adik $[0;\ 100]\ \mu\text{s}$-os PWM-perióduson belül $51{,}8\ \mu\text{s}$-nál indítja el, ami a $\approx 5{,}0\ \mu\text{s}$ analóg szűrési és átalakítási késleltetéssel együtt $+56{,}8\ \mu\text{s}$ effektív mintavételi időpontot ad az $\mathbf i_0=\mathbf i[k]$ árammintára (az előző $\mathbf i_1=\mathbf i[k-1]$ minta $-43{,}2\ \mu\text{s}$-nál született, 8-2c. ábra felső sávja, 10.1. alfejezet). Az átalakítás lezárultáig ($0\to +56{,}8\ \mu\text{s}$) a processzormagon az alacsonyabb prioritású operációsrendszer-taszkok futnak, majd $+56{,}8\ \mu\text{s}$-nál az ADC-megszakítás elindítja a gyors szabályozási ciklust. Mivel a megfigyelő és a két tekercsrendszer szabályozásának együttes futásideje átlagosan $44\ldots 54\ \mu\text{s}$ (10.4. alfejezet), a számítás átnyúlik a $100\ \mu\text{s}$-os periódushatáron ($\approx 108\ \mu\text{s}$-ig). Az $+56{,}8\ \mu\text{s}$-os árammintából számított $\mathbf u[k]$ feszültségparancsot a GTM árnyékregiszterei ezért a $200\ \mu\text{s}$-os periódushatáron élesítik (effektív középpontja $+267{,}8\ \mu\text{s}$), ami az 5.2.4. alfejezetben (5-6. ábra) bemutatott $T_{d,\mathrm{kal}}=\tau_u-\tau_i=300-89=211\ \mu\text{s}$ ($\approx 2\,T_s$) késleltetést adja (8-2c. ábra alsó sávja).

A gyors megszakításon belül **előbb** fut le a megfigyelő a már beléptetett $\mathbf i_0=\mathbf i[k]$ árammintával, és **csak utána** fut le az első tekercsrendszer áramszabályozója, amely az új $\mathbf u[k]$ parancsot beírja a feszültségtárba (8-2c. ábra középső sávja, 12-3. táblázat). A megfigyelő futásakor a feszültségtár így még egy ciklussal korábbi állapotot tartalmaz: $\mathbf u_0=\mathbf u[k-1]$ (amely csak $+100\ \mu\text{s}$-tól jelenik meg a kapcsokon), $\mathbf u_1=\mathbf u[k-2]$ (a $[0;\ 100]\ \mu\text{s}$ periódus feszültsége) és $\mathbf u_2=\mathbf u[k-3]$ (a $[-100;\ 0]\ \mu\text{s}$ periódus feszültsége). A legfrissebb $\mathbf i_1\to\mathbf i_0$ ($m=1$, $-43{,}2\to +56{,}8\ \mu\text{s}$) intervallum első $43{,}2\%$-át ($-43{,}2\to 0\ \mu\text{s}$) tehát a korábbi $\mathbf u_2$, a fennmaradó $56{,}8\%$-át ($0\to +56{,}8\ \mu\text{s}$) pedig az újabb $\mathbf u_1$ feszültségvektor hajtja meg (általánosan az $\mathbf i_m\to\mathbf i_{m-1}$ intervallumot $\mathbf u_{m+1}$ és $\mathbf u_m$):

$$
\bar{\mathbf u}_m=(1-w_u)\mathbf u_{m+1}+w_u\mathbf u_m,
\qquad
w_u=0{,}568.
\tag{8.12}
$$

![8-2c. ábra: A GTM–ADC mintavételi időzítés, a gyors megszakítás végrehajtási sorrendje és az időbeli feszültségsúlyozás](<../abrak/figures/chapter8/fig_8_2c_isr_timing.png>)

*8-2c. ábra: A $100\ \mu\text{s}$-os végrehajtási és időzítési lánc közös időtengelyen. A felső sáv a motor kapcsain ható PWM-feszültségeket ($\mathbf u_2,\mathbf u_1,\mathbf u_0,\mathbf u[k]$), az $56{,}8\ \mu\text{s}$-os effektív ADC-árammintákat ($\mathbf i_1\to\mathbf i_0$) és a (8.12) szerinti $w_u=0{,}568$ időbeli feszültségsúlyozást, a középső sáv a $+56{,}8\ \mu\text{s}$-nál induló és a $100\ \mu\text{s}$-os periódushatáron átnyúló gyors megszakítás ($\approx 44\ldots 54\ \mu\text{s}$) szakaszait és az előzménytárak eltérő frissítési pontját, az alsó sáv pedig az (5.108) szerinti mezőorientált szabályozási szögelőretartásokat ($\tau_i=89\ \mu\text{s}$, $\tau_u=300\ \mu\text{s}$, $T_{d,\mathrm{kal}}=211\ \mu\text{s}$) mutatja.*

A fizikai referenciaszenzorhoz viszonyított diagnosztikai szöghiba ($\Delta\theta_{\mathrm{diag}}$) képzésekor az aktuális ciklusban frissített $\hat\theta_e^+$ és $\hat\omega_e^+$ becslésből ugyanígy figyelembe kell venni a megfigyelő $0{,}5\,T_s=50\ \mu\text{s}$ predikciós fázissietését (8.3.4. és 8.4.1. alfejezet), valamint a referenciaszenzor $1{,}0\,T_s=100\ \mu\text{s}$-os soros perifériás illesztőn (SPI) keresztüli kiolvasási késleltetését (összesen $1{,}5\,T_s=150\ \mu\text{s}$):

$$
\Delta\theta_{\mathrm{diag}}
=W_\pi\!\left(\hat\theta_e^+-1{,}5\,\hat\omega_e^+ T_s-W(\theta_{\mathrm{sensor}})\right).
\tag{8.13}
$$

---

## 8.3. Nagyfrekvenciás injektálás kis sebességnél

Míg a kiinduló HFI-algoritmus a becsült $\hat q$ tengelyre vetített skalár áramválaszból képezte a szöghibajelet, és a kereszttelítődést csak utólagos szögtáblával korrigálta (7.4. és 7.7. alfejezet), addig a továbbfejlesztett eljárás közvetlenül a teljes, nemlineáris motormodellre épül, amelyet a 8.1. alfejezet keresőtáblái írnak le. Az algoritmus minden ciklusban leválasztja a mért állórészáramból a $2{,}5\ \text{kHz}$-es vivőre adott nagyfrekvenciás áramválaszt (8.3.1. alfejezet), majd a keresőtáblákból meghatározza, mekkora áramválasz adódna a becsült szög körül szimmetrikusan felvett két jelöltszögnél ($\theta_0\pm\delta$, 8.3.2. alfejezet). A mért és a két prediktált válaszvektor legkisebb négyzetes illesztési költsége adja a szöghibajelet: a két jelölt költségének különbsége hajtja a harmadrendű fáziszárt hurkot (8.3.3. és 8.3.4. alfejezet). A hurok csak a szöget határozza meg $180^\circ$-os bizonytalansággal, ezért az állóhelyzeti mágneses polaritást külön egyértelműsíteni kell, amit egy 16 ciklusos bipoláris feszültségimpulzus energia-aszimmetriája végez el (8.3.5. alfejezet).

### 8.3.1. A forgó vivő és az áramválasz leválasztása

A kis sebességű ág az álló $\alpha\beta$ koordináta-rendszerben egy négylépéses, $-2{,}5\ \text{kHz}$ alapfrekvenciájú ($90^\circ$-onként léptetett) forgó feszültségvektort injektál [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552). A $k$-adik ciklusban kiadott vivővektor a négy egymást követő vivőlépésben ($k\bmod 4 = 0,1,2,3$):

$$
\mathbf u_{\mathrm{HFI},k}=
\begin{bmatrix}
u_{\alpha,\mathrm{HFI},k}\\
u_{\beta,\mathrm{HFI},k}
\end{bmatrix}
\in
\left\{
\begin{bmatrix}0\\-U_{\mathrm{inj,eff}}\end{bmatrix},\ 
\begin{bmatrix}-U_{\mathrm{inj,eff}}\\0\end{bmatrix},\ 
\begin{bmatrix}0\\+U_{\mathrm{inj,eff}}\end{bmatrix},\ 
\begin{bmatrix}+U_{\mathrm{inj,eff}}\\0\end{bmatrix}
\right\},
\tag{8.14}
$$

ahol $U_{\mathrm{inj}}=5{,}0\ \text{V}$ a névleges amplitúdó, a ténylegesen kiadott $U_{\mathrm{inj,eff}}$ pedig az indítási szakaszban ($k=0,1$) $U_{\mathrm{inj}}/2=2{,}5\ \text{V}$, utána ($k\ge 2$) $U_{\mathrm{inj}}$. A fél amplitúdójú indítás oka, hogy ha a gerjesztés $0\ \text{A}$-ről rögtön teljes ($\pm 5{,}0\ \text{V}$-os) lépésekkel indulna, az áramválasz a $0\ \text{A}$ körüli szimmetrikus $[-\Delta i/2;\ +\Delta i/2]$ tartomány helyett a $[0;\ -\Delta i]$ tartományban lengene (ahol $\Delta i$ a vivő egy félperiódusa alatti áramváltozás). A két fél amplitúdójú lépés $-\Delta i/2$-ig viszi le az áramot, ezért a $k\ge 2$ lépések teljes amplitúdójú gerjesztése már szimmetrikusan, $0\ \text{A}$ körül leng.

Az indulási pólusazonosításhoz a HFI-ág a mágneses tengely befogása után a becsült $\hat d$ tengely irányában egy 16 ciklusos ($1{,}6\ \text{ms}$-os) bipoláris feszültségimpulzust is a vivőhöz ad [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[106]](https://doi.org/10.3390/en15031131):

$$
u_{d,\mathrm{pol}}[k_{\mathrm{pol}}]=
\begin{cases}
+0{,}35\,U_{\mathrm{inj}}=+1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{0,1,2,3\}\cup\{12,13,14,15\},\\[4pt]
-0{,}35\,U_{\mathrm{inj}}=-1{,}75\ \text{V}, & k_{\mathrm{pol}}\in\{4,5,6,7,8,9,10,11\}.
\end{cases}
\tag{8.15}
$$

A becsült $\hat d$ irányba elforgatott impulzus és a forgó vivő összege adja a (8.11) egyenletben szereplő $\mathbf u_{\mathrm{inj}}=\mathbf u_{\mathrm{HFI},k}+u_{d,\mathrm{pol}}[k_{\mathrm{pol}}][\cos\hat\theta_e,\ \sin\hat\theta_e]^T$ teljes gerjesztővektort (kiértékelését a 8.3.5. alfejezet ismerteti).

A mért fázisáramokból a $2{,}5\ \text{kHz}$-es nagyfrekvenciás áramválaszt ($\mathbf m$) a legutóbbi négy $\alpha\beta$ árammintán ($\mathbf i_0,\mathbf i_1,\mathbf i_2,\mathbf i_3$) működő, harmadrendű véges impulzusválaszú (FIR) differenciaszűrő választja le:

$$
\mathbf m=\frac{\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3}{4},
\qquad
H_{\mathrm{FIR}}(z)=\frac{1-3z^{-1}+3z^{-2}-z^{-3}}{4}=\frac{(1-z^{-1})^3}{4}.
\tag{8.16}
$$

A $z$-tartományban a $z^{-1}$ operátor egyetlen $T_s=100\ \mu\text{s}$-os ciklusnyi késleltetést, az $(1-z^{-1})$ tényező pedig két szomszédos minta különbségét ($\mathbf i_0-\mathbf i_1$) jelenti. Míg a 7.4. alfejezet (7.14) szűrője csak $(1-z^{-1})^2$ tényezőt tartalmazott, addig a (8.16) szűrő három egymást követő különbségképzést ($(1-z^{-1})^3$) valósít meg a $300\ \mu\text{s}$-os négymintás ablakon:
1. az első különbség ($\mathbf i_m-\mathbf i_{m+1}$) kiejti az állandó munkaponti áramot,
2. a szomszédos különbségek kivonása ($(1-z^{-1})^2$, vagyis $(\mathbf i_0-\mathbf i_1)-(\mathbf i_1-\mathbf i_2)$) kiejti a ciklusonként azonos $\Delta\mathbf i_f$ lépéssel változó lineáris áramrámpát,
3. a harmadik különbségképzés ($(1-z^{-1})^3$, vagyis két egymást követő második különbség kivonása) pedig a ciklusról ciklusra változó meredekségű, másodfokú (ívelt) alapáram-változást is pontosan lenullázza ($z=1$-nél háromszoros zérus).

Eközben a $2{,}5\ \text{kHz}$-es vivőre adott nagyfrekvenciás áramválasz félperiódusonként (két mintánként, $200\ \mu\text{s}$-onként) ellentétes előjelű ($\mathbf i_{2,\mathrm{HFI}}=-\mathbf i_{0,\mathrm{HFI}}$ és $\mathbf i_{3,\mathrm{HFI}}=-\mathbf i_{1,\mathrm{HFI}}$). Ezt a (8.16) képletbe írva a nagyfrekvenciás tagok nem kiejtik egymást, hanem előjelhelyesen összegződnek ($\mathbf m_{\mathrm{HFI}}=\frac{1}{4}(\mathbf i_{0,\mathrm{HFI}}-3\mathbf i_{1,\mathrm{HFI}}-3\mathbf i_{0,\mathrm{HFI}}+\mathbf i_{1,\mathrm{HFI}})=-\frac{1}{2}(\mathbf i_{0,\mathrm{HFI}}+\mathbf i_{1,\mathrm{HFI}})$), így a szűrő kimenetén tisztán a nagyfrekvenciás válasz jelenik meg.

### 8.3.2. A két szögjelölt számított áramválasza

A skalár demoduláció helyett a kétjelöltes eljárás közvetlenül előrejelzi, milyen $\mathbf p_-$ és $\mathbf p_+$ szűrt áramválaszt adna a nemlineáris motormodell két, a becsült középszög ($\theta_0$) körül $\pm\delta$ szöggel eltolt jelölt irányban [[62]](https://doi.org/10.1109/TMAG.2008.2001419), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[115]](https://doi.org/10.1109/TIA.2013.2293000):

$$
\theta_0=W\bigl(\theta_{\mathrm{pred}}-1{,}5\,\hat\omega_e T_s\bigr),
\qquad
\theta_-=\theta_0-\delta,
\qquad
\theta_+=\theta_0+\delta,
\qquad
\delta=5{,}0^\circ.
\tag{8.17}
$$

A négy áramminta ($\mathbf i_3\to\mathbf i_2\to\mathbf i_1\to\mathbf i_0$) három $100\ \mu\text{s}$-os lépést, vagyis összesen $3\,T_s=300\ \mu\text{s}$ széles időablakot fog át. Ennek az ablaknak a felezőpontja ($\mathbf i_2$ és $\mathbf i_1$ között félúton) pontosan $1{,}5\,T_s=150\ \mu\text{s}$-mal van a legfrissebb $\mathbf i_0$ minta előtt. A (8.17) képlet ezért a legfrissebb mintához előrebecsült $\theta_{\mathrm{pred}}=W(\hat\theta_e+\hat\omega_e T_s)$ szögből $1{,}5\,\hat\omega_e T_s$-t von le, így kapja a $\theta_0$ ablakközépszöget.

A négy áramminta átlaga ($\bar{\mathbf i}_{\alpha\beta}=\frac{1}{4}\sum_{j=0}^3\mathbf i_j$) kiejti a vivőhullámzást és megadja az ablak alapharmonikus munkaponti áramát. Ebből a két szögjelölt ($\theta_-$ és $\theta_+$) a saját forgó rendszerébe transzformált $\bar{\mathbf i}_{dq,\pm}=\mathbf P^T(\theta_\pm)\bar{\mathbf i}_{\alpha\beta}$ áramon olvassa ki az átlagos (alapharmonikus) keresőtáblákat (8.1. alfejezet). A hatodik térbeli felharmonikusban ($6\theta_e$) viszont a $\pm 5^\circ$-os jelölteltolás hatszorosára, $6\times(\pm 5^\circ)=\pm 30^\circ$-ra nőne, így a két jelölt a horonyharmonikus hullám két eltérő fázisát látná. Ennek elkerülésére a hatodik felharmonikus korrekciót az eljárás csak egyszer, a $\theta_0$ középszögön ($\bar{\mathbf i}_{dq,0}=\mathbf P^T(\theta_0)\bar{\mathbf i}_{\alpha\beta}$ árammal és $6\theta_0$ szöggel) értékeli ki, és mindkét jelölthöz ugyanezt a tagot adja hozzá.

A prediktor mindhárom $100\ \mu\text{s}$-os szakaszon ($\mathbf i_m\to\mathbf i_{m-1}$, időrendben $m=3,2,1$) a szakasz időbeli felezőpontjára írja fel a motormodellt:
* a szakasz átlagárama a kezdő és a végpont számtani közepe: $\bar{\mathbf i}_m=\frac{1}{2}(\mathbf i_m+\mathbf i_{m-1})$,
* a szakaszon ható effektív feszültség a (8.12) szerinti $\bar{\mathbf u}_m$,
* a $\theta_{\mathrm H}\in\{\theta_-,\theta_+\}$ jelölt szöge pedig a forgás miatt szakaszonként $\hat\omega_e T_s$-sel lép tovább: a középső ($m=2$) szakasz közepén $\theta_{\mathrm H}$, a megelőző ($m=3$) szakaszon $\theta_{\mathrm H}-\hat\omega_e T_s$, a legfrissebb ($m=1$) szakaszon pedig $\theta_{\mathrm H}+\hat\omega_e T_s$, vagyis $\theta_{\mathrm{H},m}=\theta_{\mathrm H}+(2-m)\hat\omega_e T_s$:

$$
\begin{aligned}
\mathbf i_{dq,m}&=\mathbf P^T(\theta_{\mathrm{H},m})\bar{\mathbf i}_m,
\qquad
\mathbf u_{dq,m}=\mathbf P^T(\theta_{\mathrm{H},m})\bar{\mathbf u}_m,
\qquad
\Delta\mathbf i_m=\mathbf i_{dq,m}-\bar{\mathbf i}_{dq,\pm},\\
\boldsymbol\lambda^\perp_m
&=\boldsymbol\lambda^\perp+\mathbf J\mathbf L_{dq,\mathrm{obs}}\Delta\mathbf i_m,\\
\dot{\mathbf i}_{dq,m}
&=\mathbf L_{dq,\mathrm{obs}}^{-1}\bigl(\mathbf u_{dq,m}-R_s\mathbf i_{dq,m}-\hat\omega_e\boldsymbol\lambda^\perp_m\bigr),\\
\Delta\mathbf i_{\alpha\beta,m}
&=T_s\mathbf P(\theta_{\mathrm{H},m})\bigl(\dot{\mathbf i}_{dq,m}+\hat\omega_e\mathbf J\mathbf i_{dq,m}\bigr).
\end{aligned}
\tag{8.18}
$$

A (8.18) négy sora sorrendben:
1. a jelölt $\theta_{\mathrm{H},m}$ szögére transzformálja a szakasz középponti áramát és feszültségét, majd képezi a $\Delta\mathbf i_m$ nagyfrekvenciás árameltérést,
2. ahelyett, hogy mindhárom szakaszon újra kiolvasná a 2D keresőtáblát, az átlagáramon már kiolvasott $\boldsymbol\lambda^\perp$ fluxust az ismert $\mathbf L_{dq,\mathrm{obs}}=\partial\boldsymbol\lambda_{dq}/\partial\mathbf i_{dq}$ meredekséggel ($\mathbf J\mathbf L_{dq,\mathrm{obs}}\Delta\mathbf i_m$ lineáris korrekcióval, (8.2) egyenlet) számítja át az adott szakasz áramára,
3. az (5.36) feszültségegyenletből meghatározza a forgó rendszerbeli $\dot{\mathbf i}_{dq,m}$ áramderiváltat,
4. a koordináta-rendszer forgását ($\dot{\mathbf P}(\theta)=\hat\omega_e\mathbf P(\theta)\mathbf J$) is figyelembe véve visszatranszformálja az $\Delta\mathbf i_{\alpha\beta,m}=\mathbf i_{m-1}-\mathbf i_m$ áramnövekményt az álló rendszerbe.

Mivel $\mathbf i_0-3\mathbf i_1+3\mathbf i_2-\mathbf i_3=(\mathbf i_2-\mathbf i_3)-2(\mathbf i_1-\mathbf i_2)+(\mathbf i_0-\mathbf i_1)$, a három intervallum árammegváltozásaiból a (8.16) szűrővel algebrailag egyenértékű súlyozás adja a prediktált nagyfrekvenciás válaszvektort:

$$
\mathbf p_\pm
=\frac{1}{4}\Delta\mathbf i_{\alpha\beta,3}
-\frac{1}{2}\Delta\mathbf i_{\alpha\beta,2}
+\frac{1}{4}\Delta\mathbf i_{\alpha\beta,1}.
\tag{8.19}
$$

### 8.3.3. Illesztés, érzékenységi kapu és hibajel

A legutóbbi négy vivőlépésben ($n\in\{0,1,2,3\}$, minden cikluson frissülő csúszó gyűrűpufferben) a motoron mért nagyfrekvenciás áramválaszt ($\mathbf m_n$) kell összevetni a két szögjelölt ($\theta_-,\theta_+$) számított válaszával ($\mathbf p_{-,n},\mathbf p_{+,n}$) annak eldöntésére, hogy melyik jelölt iránya áll közelebb a méréshez [[68]](https://doi.org/10.1007/978-0-387-40065-5_10):

$$
\begin{aligned}
M&=\sum_{n=0}^3\|\mathbf m_n\|^2,
\qquad
P_\pm=\sum_{n=0}^3\|\mathbf p_{\pm,n}\|^2,
\qquad
C_\pm=\sum_{n=0}^3\mathbf p_{\pm,n}^T\mathbf m_n,\\[4pt]
s_\pm&=\frac{C_\pm}{P_\pm},
\qquad
J_\pm=\frac{1}{2M}\sum_{n=0}^3\bigl\|\mathbf m_n-s_\pm\mathbf p_{\pm,n}\bigr\|^2
=\frac{M-s_\pm C_\pm}{2M}.
\end{aligned}
\tag{8.20}
$$

A (8.20) számítás három egymásra épülő lépése:
1. **Energia- és korrelációösszegek:** a négy lépésen összegzi a mért áramválasz energiáját ($M$), a két jelölt számított válaszenergiáját ($P_\pm$), valamint a mért és a számított válaszok skaláris szorzatát ($C_\pm$), amely azt méri, mennyire mutat azonos irányba a két válasz.
2. **Amplitúdóillesztés ($s_\pm$):** mivel a hőmérséklet vagy az örvényáramok miatt a valódi induktivitás eltérhet a táblázatitól, a mért és a számított válasz nagysága akkor is különbözhet, ha az irányuk megegyezik. Az $s_\pm=C_\pm/P_\pm$ skálatényező a mért válasz amplitúdójához igazítja a számított választ, így kiejti a közös induktivitási skálahibát ($s_\pm\le 0$ pedig ellentétes irányú, érvénytelen választ jelez).
3. **Normált irányhiba ($J_\pm$):** az amplitúdóban egymáshoz igazított ($\mathbf m_n$ és $s_\pm\mathbf p_{\pm,n}$) válaszok maradék különbségéből adódik a $J_\pm\in[0;0{,}5]$ költség, amely már tisztán a szögeltérést méri. Ideális modell és pontos jelöltszög esetén a két válasz fedésbe kerül ($J_\pm=0$). Amelyik jelöltnek kisebb a $J_\pm$ hibája, arra az oldalra kell forgatni a becsült szöget.

A két jelölt $J_-$ és $J_+$ irányhibájából a fáziszárt hurok számára előjeles hibajelet ($e_0$) kell képezni, és ellenőrizni kell, hogy a két jelölt válasza érdemben megkülönböztethető-e egymástól ($S$, 8-3. ábra):

$$
e_0=\frac{J_--J_+}{2\delta},
\qquad
S=\frac{1}{2\delta}\sqrt{\frac{\sum_{n=0}^3\bigl\|s_+\mathbf p_{+,n}-s_-\mathbf p_{-,n}\bigr\|^2}{M}}.
\tag{8.21}
$$

![8-3. ábra: Az 5 V-os HFI érzékenységtérkép és a kétjelöltes költségfüggvény](<../abrak/figures/chapter8/fig_8_3_hfi_sensitivity_and_candidates.png>)

*8-3. ábra: (a) A HFI irányérzékenység-térképe ($S_{\mathrm{med}}$) $5\ \text{V}$ injektálásnál, az MTPA-pályával, az $S_{\mathrm{ref}}=0{,}45\ \text{rad}^{-1}$ és $S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}$ szintvonalakkal, a $(-66\ \text{A},\ \pm 151\ \text{A})$ minimumhellyel és a (b) panel munkapontjával. (b) A (8.20)–(8.21) szerint, a tárolt induktivitástáblából számított $J_-$, $J_+$ irányhibagörbék ($\mp 5^\circ$-nál minimumokkal) és az $e_0=(J_--J_+)/(2\delta)$ hibajel az $i_d=-20\ \text{A}$, $i_q=80\ \text{A}$ munkapontban. Az $e_0$ nullátmenete $-2{,}4^\circ$-nál van.*

A (8.21) két mennyiségének szerepe:
* **Előjeles hibajel ($e_0$, 8-3. ábra (b) panel):** megmutatja, merre kell korrigálni a becsült szöget. Ha a rotor a $\theta_0$ becslésnél előrébb jár, a $+\delta$ jelölt illeszkedik jobban ($J_+<J_-$), így $e_0>0$, és a hurok előre húzza a becslést. Hátrébb járó rotornál $J_-<J_+$, $e_0<0$, a korrekció visszafelé hat. Pontos becslésnél $e_0=0$. Az ábrázolt munkapontban a tárolt tábla modellje szerint a nullátmenet $-2{,}4^\circ$-nál van.
* **Lokális irányérzékenység ($S$, 8-3. ábra (a) panel):** azt méri, mennyire különbözik a két jelölt skálázott áramválasza ($s_+\mathbf p_{+,n}$ és $s_-\mathbf p_{-,n}$) a köztük lévő $2\delta$ szögtávolságra vetítve. Kis szöghibánál $J_\pm\approx\frac{1}{2}S^2(\theta_e-\theta_0\mp\delta)^2$, amiből $e_0\approx S^2(\theta_e-\theta_0)$, vagyis a hibajel meredekségét $S^2$ adja. Ha az anizotrópia lecsökken, a két jelölt válasza alig különbözik ($S\to 0$), és a hibajel használhatatlanná válik. A korrekció ezért csak akkor engedélyezett ($\mathcal C=\mathrm{igaz}$), ha a négy minta összegyűlt, mindkét oldalon $s_\pm>0$, és az érzékenység meghaladja az alsó kapuhatárt:

$$
\mathcal C:\quad S > S_{\min}=0{,}12\ \text{rad}^{-1}.
\tag{8.22}
$$

Ha $S\le S_{\min}$, a két jelölt válasza alig különbözik, vagyis a hibajel nem hordoz használható információt. Ilyenkor a hibajel és a gyorsulásállapot nullázódik, és a hurok a szöget az utolsó ismert sebességgel, vezérlésszerűen (nyílt hurkú sebességtartással) vezeti tovább, amíg el nem hagyja a lokális izotróp zónát.

Az $e_0$ meredeksége $S^2$, ezért nagy érzékenységű munkapontokon a hurokerősítés is megnőne, és a hurok zajérzékenyebb lenne. Ezt úgy kerüljük el, hogy az $S_{\mathrm{lim}}$ feletti érzékenységnél a hibajelet arányosan visszaosztjuk:

$$
e_{\mathrm H}=e_0\min\!\left(1,\frac{S_{\mathrm{lim}}}{S}\right),
\qquad
S_{\mathrm{lim}}=0{,}70\ \text{rad}^{-1}.
\tag{8.23}
$$

A fáziszárt hurok az előjeles $e_{\mathrm H}$ hibajel alapján korrigálja a becsült szöget. Az üzemmódváltáshoz a hurok két mutatót figyel. A $\bar J$ szűrt illesztési költség azt mutatja, mennyire illeszkednek a számított áramválaszok a méréshez. Az $m_{\mathrm H}$ a hibajel négyzetéből képzett normált, szűrt mutató.

$$
\bar J=\overline{\frac{J_-+J_+}{2}},
\qquad
m_{\mathrm H}=q^2\,\overline{e_{\mathrm H}^2}.
\tag{8.23a}
$$

A felülvonás mindkét mutatónál elsőrendű aluláteresztő szűrést jelöl, megközelítőleg $2\ \text{ms}$ időállandóval. Nagy irányérzékenységnél a $q$ tényező csökkenti a hibajel súlyát az $m_{\mathrm H}$ mutatóban. Ha mindkét jelölt rosszul illeszkedik a mért áramválaszhoz, a $\bar J$ akkor is nagy lehet, ha a két költség különbsége és így $e_{\mathrm H}$ is közel nulla. A szűrés és a normálás részletes egyenleteit a 12.10. függelék tartalmazza.

### 8.3.4. Üzemmódváltás és harmadrendű fáziszárt hurok

Befogó üzemmódban a hurok nagyobb erősítéssel gyorsan a rotor mágneses tengelyéhez igazítja a szögbecslést. Ha a becslés már megbízhatóan követi a tengelyt, a hurok követő üzemmódba vált. Ekkor kisebb erősítést használ, így kevesebb zaj jut a becsült sebességjelbe. A hurok akkor vált, ha a váltási feltétel 20 egymást követő cikluson át ($2{,}0\ \text{ms}$-ig) teljesül. Ez kiszűri az elszigetelt zajcsúcsok hatását. A küszöbértékeket a 12-2. táblázat foglalja össze.

* **Befogás $\to$ követés:** a hurok akkor vált követésre, ha a $\mathcal C$ érzékenységi kapu nyitva van, a modell jól illeszkedik a mért áramválaszhoz, és a súlyozott hiba elég kicsi. A két küszöbfeltétel $\bar J<J_{\mathrm{lock}}$ és $m_{\mathrm H}(qb)^2<e_{\mathrm{lock}}^2$, ahol $J_{\mathrm{lock}}=0{,}028$ és $e_{\mathrm{lock}}=0{,}015\ \text{rad}^{-1}$. Az első állóhelyzeti befogás végén a hurok nullázza a behúzás alatt felhalmozott sebesség- és gyorsulásállapotot, majd elindítja a pólustesztet (8.3.5. alfejezet).
* **Követés $\to$ befogás:** a hurok visszavált, ha a kapu bezárul, ha $m_{\mathrm H}>e_{\mathrm{unlock}}^2$, vagy ha $\bar J>4J_{\mathrm{lock}}$. A kilépési küszöbök $e_{\mathrm{unlock}}=0{,}105\ \text{rad}^{-1}$ és $4J_{\mathrm{lock}}=0{,}112$. A belépési és kilépési küszöbértékek közötti hiszterézis csökkenti az ismételt üzemmódváltások esélyét.

Az $m_{\mathrm H}$ mutató már tartalmazza az érzékenység szerinti súlyozást. A befogási feltételben a $q$ másodszor is szerepel, a $b$ pedig az injektálófeszültség amplitúdóját veszi figyelembe. Az alkalmazott $5\ \text{V}$-nál $b=0{,}5$. Kisebb $q$ vagy $b$ mellett nagyobb $m_{\mathrm H}$ érték is teljesítheti a befogási hibafeltételt. A tényezők számítását a 12.10. függelék részletezi.

A küszöbértékek az első próbapadi méréssorozat felvételei alapján alakultak ki. A hangolás során a váltások időpontját az illesztési költség és a hibamutató lefutásával vetették össze. A cél a nyomatéklépcsőknél jelentkező téves visszaváltások csökkentése és a nagy terhelésen elhúzódó befogás rövidítése volt.

A pólusmegerősítés üzemmódváltás után is érvényes marad, amíg a konvergenciaellenőrzés elfogadja a becslést. Az ellenőrzés a szűrt érzékenységet is figyelembe veszi, így a nyomatékengedély rövid érzékenységeséskor fennmaradhat. Ilyen átmeneti esés fordulhat elő, amikor a munkapont áthalad az $i_d\approx-66\ \text{A}$, $i_q\approx151\ \text{A}$ körüli keskeny izotróp völgyön.

**Kilépés a $q$-tengely környezetéből.** Ha induláskor a becsült szög a valódi $q$ tengely közelébe esik ($\Delta\theta_0\approx\pm90^\circ$), mindkét jelölt rosszul illeszkedik a mért áramválaszhoz. A két költség nagy és közel azonos, ezért a különbségükből képzett $e_{\mathrm H}$ hibajel kicsi, és a hurok alig mozdítja a becsült szöget. A nyeregpontból való kilépéshez a hurok a két pillanatnyi költség átlagát figyeli. A polaritás megerősítése előtt, ha $\frac{1}{2}(J_-+J_+)>3{,}5\,J_{\mathrm{lock}}=0{,}098$, a hurok $45^\circ$-kal elmozdítja a becsült szöget az $e_{\mathrm H}$ előjele szerinti irányban. Ekkor nullázza az integrátorokat és újratölti a négymintás válaszablakot (10.5. alfejezet).

A harmadrendű fáziszárt hurok az $e_{\mathrm H}$ hibajel alapján három állapotot frissít. A (8.24) egyenletben az $a$ gyorsulás módosítja a $\xi_\omega$ sebességállapotot, a frissített sebesség pedig továbbvezeti a $\hat\theta_e$ becsült szöget. A $K_P e_{\mathrm H}$ tag közvetlenül a szöget korrigálja.

$$
a^+=a+K_A e_{\mathrm H}T_s,
\qquad
\xi_\omega^+=\xi_\omega+(K_I e_{\mathrm H}+a)T_s,
\qquad
\hat\theta_e^+=W\!\left[\hat\theta_e+(\xi_\omega^++K_P e_{\mathrm H})T_s\right].
\tag{8.24}
$$

Az állapotok korlátozását, a telítésgátlást és a publikált sebesség képzését a 12.10. függelék tartalmazza. A $K_P$, $K_I$ és $K_A$ erősítések három okból változnak:
1. **Érzékenység ($g\in[1;4]$):** ha az érzékenység csúcskövető értéke ($S_*$) $S_{\mathrm{lim}}$ alá csökken, a hibajel meredeksége is csökken. A $g$ erősítési szorzó a felső korlátjáig ellensúlyozza a meredekség csökkenését (8-3b. ábra).
2. **Üzemmód:** a befogó ($K_P=400$, $K_I=35\,000$) és a követő ($K_P=220$, $K_I=15\,000$) alapértékek között $10\ \text{ms}$ alatt, simán vált a hurok. A $K_A$ alapértéke mindkét üzemmódban $10\,000$.
3. **Gyors irányváltás ($w_{\mathrm{dyn}}$):** megerősített polaritás mellett, ha irányváltáskor a hiba megnő, a hurok ideiglenesen megemeli az erősítéseket és a gyorsuláskorlátot.

Kisjelű stabilitásvizsgálatnál az érzékenység és az erősítések rögzítettek. Kis $\tilde\theta_e=\theta_e-\hat\theta_e$ szöghibánál a két jelölt költségkülönbségéből a (8.21) szerint $e_0\approx S^2\tilde\theta_e$ adódik. A (8.23) szerinti korlátozással $e_{\mathrm H}\approx\kappa\tilde\theta_e$, ahol $\kappa=S^2\min(1,S_{\mathrm{lim}}/S)$ a hibajel szöghiba szerinti meredeksége.

A (8.24) telítésmentes, folytonos idejű közelítésében $\dot{\tilde\theta}_e=\omega_e-\xi_\omega-K_P\kappa\tilde\theta_e$. Állandó $\omega_e$ mellett az egyenletet kétszer deriválva és a sebesség-, illetve a gyorsulásfrissítést behelyettesítve a karakterisztikus polinom $s^3+K_P\kappa s^2+K_I\kappa s+K_A\kappa$. A Routh–Hurwitz-feltétel pozitív együtthatóknál $(K_P\kappa)(K_I\kappa)>K_A\kappa$, amiből $K_PK_I\kappa>K_A$ következik.

A csillapítási tényező a komplex póluspár egyik pólusából számítható, $\zeta=-\operatorname{Re}(p)/|p|$, ahol $p$ a pólus. Követő módban, irányváltási rásegítés nélkül $S=0{,}70\ \text{rad}^{-1}$-nél ($g=1$) $\zeta\approx0{,}63$. Az $S_{\min}=0{,}12\ \text{rad}^{-1}$ kapuhatáron ($g=4$) $\zeta\approx0{,}21$. A folytonos közelítés mindkét pontban stabil, a kapuhatáron a lengések lassabban csengenek le. A (8.22) kapu a beállított határ alatt letiltja a szögkorrekciót.

A 8-3b. ábra a csillapítási tényezőt mutatja az irányérzékenység függvényében. Állandósult munkapontban $S_*\approx S$. A $0{,}35$ és $0{,}70\ \text{rad}^{-1}$ közötti tartományban a $g=(S_{\mathrm{lim}}/S)^2$ erősítési szorzó ellensúlyozza a hibajel $\kappa=S^2$ meredekségének változását. Így a karakterisztikus polinom együtthatóit meghatározó $g\kappa$ szorzat állandó. $0{,}35\ \text{rad}^{-1}$ alatt a $g$ már eléri a négyszeres korlátját, miközben a hibajel meredeksége tovább csökken. Ekkor azonos szöghibára kisebb korrekció jut, és a lengések lassabban csengenek le. $S_{\mathrm{lim}}$ felett $g=1$ és $\kappa=S_{\mathrm{lim}}S$, így a csillapítás ismét nő.

![8-3b. ábra: A HFI-hurok csillapítása az irányérzékenység függvényében](<../abrak/figures/chapter8/fig_8_3b_hfi_loop_dynamics.png>)

*8-3b. ábra: A komplex póluspár csillapítása a folytonos idejű kisjelű modellben, követő üzemmódban, irányváltási rásegítés nélkül. A szürke sávban a kapu letiltja a szögkorrekciót. A függőleges szaggatott vonalak az érzékenységi kapuhatárt ($0{,}12\ \text{rad}^{-1}$), a négyszeres erősítési korlát elérését ($0{,}35\ \text{rad}^{-1}$) és az érzékenységi korlátozás kezdetét ($0{,}70\ \text{rad}^{-1}$) jelölik. A nyitott pont a görbe jobb oldali határértékét mutatja a kapuhatárnál.*


### 8.3.5. Fésűszűrős energiaarányon alapuló pólusmegerősítés

A befogás után a rotor mágneses tengelye már ismert. A pólusteszt az egymástól $180^\circ$-kal eltérő két irány közül választja ki az északi pólusnak megfelelőt. A mágnes terével egyező előmágnesezés jobban telíti a vasat. A kisebb differenciális induktivitás miatt ugyanarra a vivőfeszültségre nagyobb nagyfrekvenciás áramválasz adódik.

A pólusteszt a (8.15) szerinti, 16 ciklusos feszültségimpulzust a becsült $\hat d$ tengely irányában adja a vivőhöz. Az első és utolsó négy ciklusban a feszültség $+1{,}75\ \text{V}$, a középső nyolcban $-1{,}75\ \text{V}$. A veszteségmentes induktív közelítésben $50\ \mu\text{H}$ induktivitás mellett az áramkitérés csúcsa $1{,}75\ \text{V}\cdot400\ \mu\text{s}/50\ \mu\text{H}=14\ \text{A}$. A pozitív csúcs a 4., a negatív a 12. ciklusra alakul ki. A pozitív és a negatív feszültség azonos nagyságú és összesen ugyanannyi ideig hat. Az induktív közelítés szerint ezért a 16. ciklus végére visszaáll a kezdeti áramérték.

Az indulási nyomatékzár alatt a szabályozó áramreferenciája nulla. A mért állórészáram lassabban változó részét, az alapáramot ekkor főként a pólusimpulzus alakítja. Ez hozza létre a két ellentétes előmágnesezési állapotot. Az alapáramra rakódik rá a $2{,}5\ \text{kHz}$-es forgó vivő gyors áramválasza. A pólusteszt a mért áramból a (8.16) szerint leválasztott vivőválasz ($\mathbf m_n$) nagyságát hasonlítja össze a két állapotban.

A két áramcsúcshoz két kiértékelési ablak tartozik. A 4–7. mintában a $+d$, a 12–15. mintában a $-d$ előmágnesezés mellett kapott vivőválaszt értékeli ki az algoritmus. A (8.25) egyenletben az ablak első mintájából a harmadikat, a másodikból a negyediket vonja ki ($\mathbf x_n-\mathbf x_{n+2}$). A párok tagjai között a vivő félperiódusa, $200\ \mu\text{s}$ telik el, ezért a vivőtag előjele megfordul. Ha például az egyik komponensben a két vivőtag $+1\ \text{A}$ és $-1\ \text{A}$, a különbségük $2\ \text{A}$. Az esetleg visszamaradt, mindkét mintában azonos lassú áramtag a kivonáskor kiesik.

Az $E$ a mért vivőenergia és a modellből számított vivőenergia aránya. A prediktor nulla munkaponti árammal ($\bar{\mathbf i}_{dq,0}=\bar{\mathbf i}_{dq,\pm}=\mathbf 0$) és a hatodik felharmonikus mellőzésével számol, így a két számított válasz átlaga ($\bar{\mathbf p}_n=(\mathbf p_{-,n}+\mathbf p_{+,n})/2$) az alapszalienciát tükrözi. A két ablakban számított arány $E_{+d}$ és $E_{-d}$. Ezeket az $\eta_{\mathrm{pol}}$ előjeles aszimmetriamutató hasonlítja össze.

$$
\mathcal E(\mathbf x)=\frac{1}{2}\sum_{n=0}^1\bigl\|\mathbf x_n-\mathbf x_{n+2}\bigr\|^2,
\qquad
E=\frac{\mathcal E(\mathbf m)}{\mathcal E(\bar{\mathbf p})},
\qquad
\eta_{\mathrm{pol}}=\frac{E_{+d}-E_{-d}}{E_{+d}+E_{-d}}.
\tag{8.25}
$$

Ha a becsült $+\hat d$ irány az északi pólus felé mutat, a pozitív előmágnesezésnél nagyobb a vivőválasz ($E_{+d}>E_{-d}$, $\eta_{\mathrm{pol}}>0$). Az ellenkező pólusirányra a negatív $\eta_{\mathrm{pol}}$ utal. A hurok akkor fordítja át a becsült szöget, ha az aszimmetriamutató a $b$ amplitúdótényezővel skálázott negatív küszöb alá kerül (8.3.4. alfejezet).

$$
\eta_{\mathrm{pol}} < -0{,}004\,b
\quad\Longrightarrow\quad
\hat\theta_e^+\leftarrow W(\hat\theta_e+\pi).
\tag{8.26}
$$

A 16 ciklusos pólusteszt lezárulta után a rendszer megerősítettnek tekinti a polaritást, és feloldja az indulási nyomatékzárat, külön keresőtábla-hívás nélkül (10.5. alfejezet). Ha a (8.26) feltétel $180^\circ$-os pólusátfordítást hajt végre (vagy a szögbecslés egyetlen ciklus alatt $90^\circ$-nál nagyobb ugrást végez), a keretprogram a $\Delta\theta$ szögkülönbséggel elforgatja az áramszabályozó PI-integrátorait és előző áramreferenciáját is, így az átfordítás nem okoz feszültség- vagy áramlökést.

---

## 8.4. Super-Twisting megfigyelő nagy sebességnél

Nagyobb fordulatszámon a rotor forgása olyan feszültségösszetevőt hoz létre, amelyből követhető a rotorszög. A kapocsfeszültség és a mért állórészáram alapján az árammegfigyelő megbecsüli a feszültség ohmos esésen felüli részét. Ezt veti össze a fázisdetektor azzal a vektorral, amely a motormodell szerint az aktuális szögbecsléshez tartozik, majd az eltérésből meghatározza a szögkorrekció irányát és nagyságát.

A kiinduló megfigyelő tisztán $q$ irányúnak tekintette az indukált feszültséget, a terhelésfüggő szögeltérést pedig külön aktívfluxus-szöggel kezelte (7.5. alfejezet) [[21]](https://doi.org/10.1109/TPEL.2008.2002394), [[22]](https://doi.org/10.1109/TIE.2003.809391). A továbbfejlesztett ágban a várt feszültségvektor a szögátlagolt fluxus- és induktivitástáblákból származik, a méréshez illeszkedő feszültségbecslést pedig az implicit Super-Twisting árammegfigyelő állítja elő [[90]](https://doi.org/10.1109/TPEL.2020.3048922), [[105]](https://doi.org/10.1109/TIA.2018.2858753).

### 8.4.1. A nem ohmos modellfeszültség számítása

A motormodell az állórészhez rögzített $\alpha\beta$ rendszerben határozza meg az aktuális szögbecsléshez tartozó, ohmos esésen felüli $\mathbf v(\theta_c)$ feszültségvektort. A kiértékelés a legfrissebb ($\mathbf i_0$) és az előző ($\mathbf i_1$) áramminta közötti felezőpontban történik, az előző ciklusból ismert $\hat\theta_e$ szögből és $\omega_{\mathrm{int}}$ szögléptetési sebességből képzett $\theta_c=W(\hat\theta_e+0{,}5\,\omega_{\mathrm{int}}T_s)$ középponti szögnél. A két minta átlagát ezzel a szöggel a forgó rendszerbe transzformálva adódik az $\mathbf i_{dq}=\mathbf P^T(\theta_c)(\mathbf i_0+\mathbf i_1)/2$ munkapont, amelynél a szoftver kiolvassa a szögátlagolt keresőtáblákból a (8.2) szerinti $\bar{\boldsymbol\lambda}^\perp$ forgási fluxusvektort és a (8.6) szerinti $\bar{\mathbf L}_{dq,\mathrm{obs}}$ differenciális induktivitásmátrixot [[90]](https://doi.org/10.1109/TPEL.2020.3048922).

Az álló rendszerben az áramvektor állandó $i_d$ és $i_q$ mellett is együtt forog a rotorral, ezért a két áramminta különbségéből képzett $(\mathbf i_0-\mathbf i_1)/T_s$ hányados a munkapont-változáson felül a koordináta-rendszer elfordulását is tartalmazza. Az (5.17) szerinti Park-transzformáció időderiváltja alapján a rotorhoz viszonyított tényleges áramváltozás az elfordulási járulék levonásával adódik: $\dot{\mathbf i}_{dq}=\mathbf P^T(\theta_c)(\mathbf i_0-\mathbf i_1)/T_s-\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}$.

A forgó rendszerbeli (5.36) feszültségegyenlet szerint, szögátlagolt fluxustérképpel ($\partial\bar{\boldsymbol\lambda}_{dq}/\partial\theta_e=\mathbf 0$) az ohmos esésen felüli feszültség a rotorhoz viszonyított áramváltozás induktív tagjából ($\bar{\mathbf L}_{dq,\mathrm{obs}}\dot{\mathbf i}_{dq}$) és a forgási fluxusfeszültségből ($\omega_{\mathrm{int}}\bar{\boldsymbol\lambda}^\perp$) tevődik össze. Mivel a véges különbségből számított $\dot{\mathbf i}_{dq}$ felerősíti a PWM-kapcsolásból és a hatodik térbeli felharmonikusból eredő áramhullámosságot, a modell ezt a tranziens tagot a próbapadi hangoláskor beállított $\gamma_{\mathrm{SMO}}=0{,}25$ tényezővel csillapítja. A szöghelyzetet hordozó forgási tag teljes súllyal szerepel, a $\mathbf P(\theta_c)$ mátrix pedig a két összetevő összegét az álló $\alpha\beta$ rendszerbe forgatja:

$$
\mathbf v(\theta_c)
=\mathbf P(\theta_c)\bigl[
\gamma_{\mathrm{SMO}}\bar{\mathbf L}_{dq,\mathrm{obs}}\dot{\mathbf i}_{dq}
+\omega_{\mathrm{int}}\bar{\boldsymbol\lambda}^{\perp}
\bigr].
\tag{8.27}
$$

A 8.4.2. alfejezet álló rendszerű árammegfigyelője az ohmos és az állórészi induktív esés ($\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}\dot{\mathbf i}_{\alpha\beta}$) levonása után maradó, az (5.48) egyenlet jobb oldalán szereplő sebességfüggő feszültségtagot becsüli meg. Ahhoz, hogy a (8.33) egyenletben előállított $\mathbf v_{\mathrm{obs}}$ megfigyelt feszültség ugyanazt a teljes nem ohmos feszültséget, tranziensben pedig ugyanazzal a $\gamma_{\mathrm{SMO}}$ súlyozással adja meg, mint a (8.27) szerinti $\mathbf v(\theta_c)$, a zavarbecsléshez hozzá kell adni a konzisztens $\mathbf u_{L,\alpha\beta}$ állórészi induktív feszültséget. Ha a $\gamma_{\mathrm{SMO}}$ szorzó közvetlenül a nyers állórészi áramderiváltat csillapítaná, állandósult terhelésen ($\dot{\mathbf i}_{dq}=\mathbf 0$) az elfordulásból eredő $\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}$ összetevő is a negyedére csökkenne, ami terhelésfüggő szöghibát okozna. A szoftver ezért csak a $\dot{\mathbf i}_{dq}$ tagot súlyozza, az elfordulási járulékot pedig teljes súllyal adja vissza az álló rendszerbe történő visszaforgatás előtt:

$$
\begin{aligned}
\dot{\mathbf i}_{\alpha\beta,\mathrm{obs}}
&=\mathbf P(\theta_c)\bigl[\gamma_{\mathrm{SMO}}\dot{\mathbf i}_{dq}
+\omega_{\mathrm{int}}\mathbf J\mathbf i_{dq}\bigr],\\
\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}
&=\mathbf P(\theta_c)\bar{\mathbf L}_{dq,\mathrm{obs}}\mathbf P^T(\theta_c),\\
\mathbf u_{L,\alpha\beta}
&=\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}\dot{\mathbf i}_{\alpha\beta,\mathrm{obs}}.
\end{aligned}
\tag{8.28}
$$

### 8.4.2. Az árammegfigyelő implicit megoldása

A $\mathbf v(\theta_c)$ modellfeszültség mérési párjához, a $\mathbf v_{\mathrm{obs}}$ nem ohmos feszültségvektorhoz az árammegfigyelő először a kapocsfeszültségből és a mért állórészáramból becsüli meg az (5.48) szerinti sebességfüggő feszültségtagot, majd ehhez adja hozzá a (8.28) szerinti $\mathbf u_{L,\alpha\beta}$ állórészi induktív esést. Az áram zajérzékeny deriválása helyett az algoritmus az álló $\alpha\beta$ rendszerben szimulálja a $\hat{\mathbf i}$ állórészáramot, és visszacsatolt korrekciós feszültséggel a mért áramon tartja azt, így követés közben maga a korrekció adja ki a keresett feszültséget (7.5. alfejezet). Ehhez két állapot frissül ciklusról ciklusra: a $\hat{\mathbf i}$ becsült áram és az állandósult feszültségtagot tároló $\mathbf z$ zavarbecslő integrátor.

Ha a visszacsatolás az előző ciklus áramhibájából számolna, a nagy erősítések $T_s=100\ \mu\text{s}$ mintavételi idő mellett túllövést és kapcsolási rezgést okoznának [[103]](https://doi.org/10.1109/VSS.2018.8460395). Az implicit megfogalmazásban ezért a korrekció már a lépés végén kialakuló $\hat{\mathbf i}^+$ becsült áram és a feldolgozott $\bar{\mathbf i}$ áramminta (normál ciklusban $\mathbf i_0$, átváltáskor átlagolt minta) különbségétől, az $\mathbf e_i=\hat{\mathbf i}^+-\bar{\mathbf i}=[e_{i,\alpha},\ e_{i,\beta}]^T$ lépésvégi áramhibától függ. Az ugrásszerű előjelfüggvényt mindkét ($\alpha$ és $\beta$) tengelyen a folytonos $\phi(e)$ kapcsolófüggvény váltja fel [[75]](https://doi.org/10.1109/41.184818), amely nagy hibánál $\pm 1$-hez tart, zérus körül pedig a próbapadon hangolt $\varepsilon=8{,}3\ \text{A}$ szélességű átmenettel elsimítja a kapcsolási rezgést. Mivel az implicit lépésben az integrátor egyciklusos növekménye is az $\mathbf e_i$ hibától függ, a (7.29) szerinti Super-Twisting törvény gyökös arányos tagja és az integrátornövekmény egyetlen $f(e)$ korrekciós feszültségben vonható össze, állandó $K_1=4{,}4\ \text{V}/\sqrt{\text{A}}$ és $K_2=41\,441\ \text{V/s}$ hangolt erősítésekkel [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179):

$$
\phi(e)=\frac{e}{\sqrt{e^2+\varepsilon^2}},
\qquad
f(e)=\bigl(K_1\sqrt{|e|}+K_2 T_s\bigr)\phi(e).
\tag{8.29}
$$

Egy mintavételi ciklusban az árammegfigyelő az alábbi négy lépést hajtja végre:

**1. Bemeneti minták kiválasztása.** Normál SMO-ciklusokban a megfigyelő a legfrissebb $\bar{\mathbf i}=\mathbf i_0$ árammintával és a (8.12) szerinti $\bar{\mathbf u}=\bar{\mathbf u}_1=(1-w_u)\mathbf u_2+w_u\mathbf u_1$ intervallumfeszültséggel számol. A nagyfrekvenciás feszültséginjektálásról történő átváltás első ciklusában azonban a mintatár még tartalmazza az utolsó vivőperiódust, ezért a szoftver két, fél vivőperiódussal ($2\,T_s$-sel) eltolt mintát átlagol ($\bar{\mathbf i}=\frac{1}{2}(\mathbf i_0+\mathbf i_2)$ és $\bar{\mathbf u}=\frac{1}{2}(\bar{\mathbf u}_1+\bar{\mathbf u}_3)$), amivel kiejti az ellentétes előjelű vivőimpulzusokat.

**2. A $\mathbf z$ integrátor előforgatása.** Állandósult üzemben a sebességfüggő feszültségvektor az álló $\alpha\beta$ síkban állandó hosszúságú marad, és ciklusonként $\omega_{\mathrm{int}} T_s$ szöggel elfordul. Egy közönséges integrátor álló zavart feltételez, ezért nagy fordulatszámon fáziskéséssel követi a forgó vektort [[14]](https://doi.org/10.1109/TIE.2019.2952824), [[105]](https://doi.org/10.1109/TIA.2018.2858753). A lemaradás elkerülésére az eltárolt $\mathbf z$ vektort minden ciklus elején tovább kell forgatni a $\dot{\mathbf z}=\omega_{\mathrm{int}}\mathbf J\mathbf z$ egyenlet szerint. Ennek explicit Euler-közelítése ($\mathbf z+\omega_{\mathrm{int}} T_s\mathbf J\mathbf z$) a körív helyett az érintő mentén lép, így ciklusonként $\sqrt{1+(\omega_{\mathrm{int}} T_s)^2}>1$ arányban nyújtja a vektort (8-4. ábra: $4000\ \text{min}^{-1}$ fordulatszámon $+1{,}4\%$), ami nagy fordulatszámon amplitúdónövekedéshez és instabilitáshoz vezet [[123]](https://doi.org/10.1109/TPEL.2010.2041256). Trigonometrikus függvényhívások nélkül is normatartó marad a lépés, ha a mozgásegyenletet a trapézszabály közelíti a kezdő- és végállapot átlagával: $(\mathbf z_r-\mathbf z)/T_s=\omega_{\mathrm{int}}\mathbf J(\mathbf z_r+\mathbf z)/2$ [[123]](https://doi.org/10.1109/TPEL.2010.2041256), [[124]](https://doi.org/10.1007/3-540-30666-8). A $\chi=\frac{1}{2}\omega_{\mathrm{int}} T_s$ félciklus-szöggel átrendezve adódik a **Cayley-forgatás** [[124]](https://doi.org/10.1007/3-540-30666-8):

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

A (8.30) mátrixának második oszlopa az elsőből $90^\circ$-os elforgatással adódik, ezért a két oszlop egymásra merőleges és azonos hosszúságú. A közös hossz négyzete az első oszlop elemeiből számítható:

$$
\frac{(1-\chi^2)^2+(2\chi)^2}{(1+\chi^2)^2}
=\frac{1+2\chi^2+\chi^4}{(1+\chi^2)^2}
=1.
$$

A mátrix két oszlopa tehát merőleges egységvektor. A Cayley-forgatás így megőrzi a vektor hosszát ($\|\mathbf z_r\|=\|\mathbf z\|$, 8-4. ábra) [[124]](https://doi.org/10.1007/3-540-30666-8).

![8-4. ábra: A vektornorma változása egy forgatási lépés alatt](<../abrak/figures/chapter8/fig_8_4_cayley_norm.png>)

*8-4. ábra: A vektornorma számított relatív változása egy $100\ \mu\text{s}$-os forgatási lépés alatt, négy póluspár esetén.*

**3. Az $\mathbf e_i$ áramhiba meghatározása implicit feszültségmérlegből.** A $T_s$ lépés végén a becsült áram $\hat{\mathbf i}^+=\bar{\mathbf i}+\mathbf e_i$, ezért az áramhiba megtalálása egyenértékű az új áramállapot meghatározásával. Az induktív eséssel, a trapézszabállyal közelített ohmos eséssel, az előforgatott $\mathbf z_r$ integrátorral és a visszacsatolt $\mathbf f(\mathbf e_i)=[f(e_{i,\alpha}),\ f(e_{i,\beta})]^T$ korrekcióval a motor feszültségmérlege [[103]](https://doi.org/10.1109/VSS.2018.8460395):

$$
\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}(\hat{\mathbf i}^+-\hat{\mathbf i})
+\frac{1}{2}R_s(\hat{\mathbf i}^++\hat{\mathbf i})
+\mathbf z_r+\mathbf f(\mathbf e_i)
=\bar{\mathbf u}.
$$

Mivel a visszacsatolt $\mathbf f(\mathbf e_i)$ korrekció a lépésvégi $\mathbf e_i=\hat{\mathbf i}^+-\bar{\mathbf i}$ hibától függ, $\hat{\mathbf i}^+$ nem számítható ki külön kivonás előtt, hanem a $\hat{\mathbf i}^+=\bar{\mathbf i}+\mathbf e_i$ helyettesítéssel közvetlenül $\mathbf e_i$-re rendezzük az egyenletet. A jobb oldalra az a $\Delta\mathbf u$ feszültségmaradék kerül, amely akkor lépne fel a kapocsfeszültséghez képest, ha a becsült áram hiba nélkül elérné a mért értéket ($\hat{\mathbf i}^+=\bar{\mathbf i}$, vagyis $\mathbf e_i=\mathbf 0$):

$$
\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I\right)\mathbf e_i+\mathbf f(\mathbf e_i)=\Delta\mathbf u,
\qquad
\Delta\mathbf u=\bar{\mathbf u}-\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}(\bar{\mathbf i}-\hat{\mathbf i})-\frac{1}{2}R_s(\bar{\mathbf i}+\hat{\mathbf i})-\mathbf z_r.
\tag{8.31}
$$

A nemlineáris $\mathbf f(\mathbf e_i)$ tag miatt a (8.31) egyenletnek nincs zárt alakú megoldása, a megszakításban pedig csak rögzített műveletszámú eljárás futtatható. Követő üzemben azonban az áramhiba kicsi, ezért a szoftver két lineáris egyenletrendszer megoldásával kapja meg $\mathbf e_i$-t. Először a zérus hiba körüli meredekséggel ($\mathbf f(\mathbf e_i)\approx\frac{K_2 T_s}{\varepsilon}\mathbf e_i$, mivel a (8.29) gyökös tagjának deriváltja nullában eltűnik) kiszámítja az $\mathbf e_i^{(0)}$ kezdőbecslést, majd erre egyetlen Newton–Raphson-finomító lépést végez:

$$
\begin{aligned}
\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I+\frac{K_2 T_s}{\varepsilon}\mathbf I\right)\mathbf e_i^{(0)}&=\Delta\mathbf u,\\[4pt]
\left[\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I+\operatorname{diag}\!\bigl(f'(e_{i,\alpha}^{(0)}),\ f'(e_{i,\beta}^{(0)})\bigr)\right]\bigl(\mathbf e_i-\mathbf e_i^{(0)}\bigr)&=\Delta\mathbf u-\mathbf f\bigl(\mathbf e_i^{(0)}\bigr)\\
&\quad-\left(\frac{\bar{\mathbf L}_{\alpha\beta,\mathrm{obs}}}{T_s}+\frac{1}{2}R_s\mathbf I\right)\mathbf e_i^{(0)}.
\end{aligned}
\tag{8.32}
$$

A második lépés jobb oldala a (8.31) mérleg $\mathbf e_i^{(0)}$-nál fennmaradó hibája, a bal oldali mátrix pedig az induktív és ohmos tagokon túl a korrekció helyi meredekségét is tartalmazza. Mivel $f'(e)>0$ minden áramhibánál, a pozitív átlós járulék biztosítja, hogy mindkét $2\times 2$-es mátrix mindig invertálható maradjon, és az erős visszacsatolás túllövés nélkül a mért $\bar{\mathbf i}$ áramhoz szorítsa a $\hat{\mathbf i}^+$ becslést.

**4. Az állapotok és a $\mathbf v_{\mathrm{obs}}$ feszültség frissítése.** A kapott $\mathbf e_i$ áramhibából közvetlenül frissül a $\hat{\mathbf i}^+$ becsült áram és a $\boldsymbol\phi(\mathbf e_i)=[\phi(e_{i,\alpha}),\ \phi(e_{i,\beta})]^T$ kapcsolóvektorral a (8.29) integrális tagját továbbvivő $\mathbf z^+$ integrátor. A kimeneti $\mathbf v_{\mathrm{obs}}$ nem ohmos feszültségvektor a (8.31) mérleg $\mathbf z_r+\mathbf f(\mathbf e_i)$ sebességfüggő tagjának és a (8.28) szerinti $\mathbf u_{L,\alpha\beta}$ állórészi induktív esésnek az összege, így definíciója megegyezik a (8.27) modellfeszültségével:

$$
\hat{\mathbf i}^+=\bar{\mathbf i}+\mathbf e_i,
\qquad
\mathbf z^+=\mathbf z_r+K_2 T_s\boldsymbol\phi(\mathbf e_i),
\qquad
\mathbf v_{\mathrm{obs}}=\mathbf z_r+\mathbf f(\mathbf e_i)+\mathbf u_{L,\alpha\beta}.
\tag{8.33}
$$

Mivel a simított $\boldsymbol\phi(\mathbf e_i)$ függvény és az implicit megoldás már a visszacsatolásban elnyomja a kapcsolási rezgést, $\mathbf v_{\mathrm{obs}}$ utólagos aluláteresztő szűrés nélkül áll elő, így közvetlenül összevethető a $\mathbf v(\theta_c)$ modellfeszültséggel a 8.4.3. alfejezet fázisdetektorában.

**Folytonos idejű stabilitási feltétel.** A (8.33) feszültségbecslés akkor marad pontos, ha a $\mathbf z$ integrátor le tudja követni a sebességfüggő feszültség időbeli változását. Mivel az integrátor meredeksége legfeljebb $K_2=41{,}4\ \text{kV/s}$, a folytonos idejű Super-Twisting modell Lyapunov-feltétele szerint az $L=41\ldots 85\ \mu\text{H}$ induktivitás és a $K_1=4{,}4\ \text{V}/\sqrt{\text{A}}$ erősítés mellett legfeljebb $\rho_{\max} < \frac{K_1}{4L}\bigl(\sqrt{K_1^2+8K_2 L}-K_1\bigr) = 32{,}3\ldots 36{,}0\ \text{kV/s}$ feszültségváltozási sebesség engedhető meg [[77]](https://doi.org/10.1109/TAC.2012.2186179). Előforgatás nélkül már $4000\ \text{min}^{-1}$ állandósult fordulatszámon is $\omega_e^2\Psi_{\mathrm{PM}}\approx 35{,}0\ \text{kV/s}$ sebességgel forogna a belső indukált feszültségvektor, ami elérné ezt a határt. Mivel azonban a (8.30) Cayley-forgatás az állandósult forgást előre kiejti, a $K_1$ és $K_2$ tagoknak csak a tranziensekből (gyorsulás, nyomatéklépcső) és a modellhibákból származó maradék változást kell leküzdeniük. A diszkrét megvalósítás tényleges működési tartományát a $\pm 4000\ \text{min}^{-1}$-ig végzett próbapadi követési vizsgálat igazolja (10.3. alfejezet).

### 8.4.3. Fázisdetektor és szögkövető hurok

A fázisdetektor azt határozza meg, mekkora szögkorrekció viszi legközelebb a $\mathbf v(\theta_c)$ modellfeszültséget a megfigyelt $\mathbf v_{\mathrm{obs}}$ feszültséghez. Ehhez a középponti $\theta_c$ szög körül két közeli értéken ($\theta_c\pm\delta_s$, ahol $\delta_s=0{,}33^\circ$) kiértékeli a modellfeszültséget, és véges differenciával meghatározza a $\mathbf s=\partial\mathbf v/\partial\theta_c$ szögérzékenységet ($\text{V/rad}$).

Kis szögkorrekció ($\Delta\theta$) mellett a modellfeszültség közelítőleg $\Delta\theta\,\mathbf s$-sel változik, ezért a mért $\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c)$ eltéréshez legjobban illeszkedő lépést ($\mathbf s\,\Delta\theta\approx\mathbf r$) az $\mathbf s$ irányú merőleges vetítés adja radiánban [[104]](https://doi.org/10.1109/TIA.2020.3009641), [[118]](https://doi.org/10.3390/en12071225), a nevezőben kis ($10^{-6}$) osztásvédelemmel:

$$
\mathbf s=\frac{\mathbf v(\theta_c+\delta_s)-\mathbf v(\theta_c-\delta_s)}{2\delta_s},
\qquad
\mathbf r=\mathbf v_{\mathrm{obs}}-\mathbf v(\theta_c),
\qquad
e_{\mathrm{S}}=\frac{\mathbf s^T\mathbf r}{\|\mathbf s\|^2+10^{-6}}.
\tag{8.34}
$$

A 8-4b. ábra (a) panelje az $\alpha\beta$ feszültségsíkban mutatja a $\mathbf v(\theta_c)$ modellfeszültséget és a megfigyelt $\mathbf v_{\mathrm{obs}}$ vektort. A (b) panel azt az $e_{\mathrm{S}}\mathbf s$ feszültségkorrekciót szemlélteti, amelyet az $e_{\mathrm{S}}$ szögkorrekció a modell lineáris közelítésében eredményez. A (8.34) szerint a detektor önműködően skáláz: érzékeny munkaponton kisebb szögkorrekciót ad ugyanakkora feszültségeltérésre, míg a korrigálás csak érvényes jelöltek és $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység felett engedélyezett (különben $e_{\mathrm{S}}=0$).

![8-4b. ábra: A feszültségeltérés vetítése a szögérzékenység irányára](<../abrak/figures/chapter8/fig_8_4b_phase_detector_projection.png>)

*8-4b. ábra: Szemléltető vektorábra a fázisdetektorhoz. (a) Az $\alpha\beta$ sík origójából induló $\mathbf v(\theta_c)$ és $\mathbf v_{\mathrm{obs}}$ feszültségvektorok, illetve a végpontjaik közötti $\mathbf r$ feszültségeltérés. (b) A két végpont környezete nagyítva, szemléltető $\delta_s$ lépésközzel. A barna $e_{\mathrm{S}}\mathbf s$ nyíl a szöghibajelnek megfelelő lineáris feszültségkorrekciót jelöli.*

A radiánban megadott $e_{\mathrm{S}}$ szöghibából a szögkövető fáziszárt hurok (PI-szabályozó és szögintegrátor) állítja elő a frissített $\hat\theta_e^+$ szög- és $\hat\omega_e^+$ sebességbecslést [[78]](https://doi.org/10.1109/41.824128), [[113]](https://doi.org/10.1109/TIE.2024.3423441):

$$
\xi_\omega^+=\operatorname{sat}_{\omega_{\mathrm{S,max}}}\!\bigl(\xi_\omega+K_{I,\mathrm{S}}\,e_{\mathrm{S}} T_s\bigr),
\qquad
\omega_{\mathrm{int}}^+=\operatorname{sat}_{\omega_{\mathrm{S,max}}}\!\bigl(\xi_\omega^++K_{P,\mathrm{S}}\,e_{\mathrm{S}}\bigr),
\qquad
\hat\theta_e^+=W\bigl(\hat\theta_e+\omega_{\mathrm{int}}^+ T_s\bigr).
\tag{8.35}
$$

A hangolt paraméterek $K_{P,\mathrm{S}}=209\ \text{s}^{-1}$, $K_{I,\mathrm{S}}=55\,674\ \text{s}^{-2}$ és $\omega_{\mathrm{S,max}}=2513{,}27\ \text{rad/s}$ ($6000\ \text{min}^{-1}$). A $\xi_\omega$ integrátort a 12.10. függelékhez hasonló feltételes telítésgátlás védi: a kimeneti $\omega_{\mathrm{int}}^+$ telítésekor az integrátor csak akkor frissül, ha $e_{\mathrm{S}}$ visszafelé hajtja a korlátról. Míg a $\hat\theta_e^+$ szöget a gyors $\omega_{\mathrm{int}}^+$ lépteti tovább, a koordinátorhoz továbbított sebességjel maga a $\hat\omega_e^+=\xi_\omega^+$ integrátorállapot, így az arányos $K_{P,\mathrm{S}}\,e_{\mathrm{S}}$ tag nem visz át zajt a publikált sebességjelbe.

---

## 8.5. Hibrid állapotgép, inaktív ági előtöltés és tranziens védelem

### 8.5.1. A nyolcállapotú koordinátor és a sebességhiszterézis

A 8-5. ábrán látható koordinátor egyetlen $100\ \mu\text{s}$-os ciklusban csak az aktív megfigyelőág keresőtáblás számítását futtatja, míg az inaktív ág kizárólag a belső állapotait frissíti, így a processzorterhelés és az átváltási tranziens is kicsi marad [[79]](https://doi.org/10.1109/TIE.2006.870867), [[87]](https://doi.org/10.3390/electronics15163526), [[96]](https://doi.org/10.1109/TPEL.2022.3151769). A két ág közötti váltást $p=4$ póluspár mellett $300\ \text{min}^{-1}$ és $400\ \text{min}^{-1}$ fordulatszámnak megfelelő villamos szögsebesség-hiszterézis vezérli:

$$
\omega_{\mathrm{low}}=125{,}66\ \text{rad/s}\ (300\ \text{min}^{-1}),
\qquad
\omega_{\mathrm{high}}=167{,}55\ \text{rad/s}\ (400\ \text{min}^{-1}).
\tag{8.36}
$$

Állóhelyzeti induláskor a HFI befogja a mágneses tengelyt, a pólusteszttel meghatározza annak irányát, majd feloldja a nyomatékzárat. Gyorsításkor $\omega_{\mathrm{high}}$ felett az előtöltött SMO veszi át a becslést: az SMO-követésbe lépéshez $\|\mathbf s\|>0{,}1\ \text{V/rad}$ érzékenység, $|e_{\mathrm{S}}|\le10^\circ$ hibajel és telítetlen PLL-sebesség szükséges, míg a követés megtartásához már csak az érzékenységi és a sebességfeltételnek kell teljesülnie, így egy rövid nyomatéktranziens alatti nagyobb szöghiba nem indít felesleges újrabefogást. Lassításkor $\omega_{\mathrm{low}}$ alatt a HFI 8 ciklusos átváltási előtöltéssel veszi vissza a követést, amíg újra feltöltődik a négymintás vivőpuffer. Ha a kis sebességű ágon túl kicsire esik az irányérzékenység vagy romlik a modellillesztés, a koordinátor a 6-os (Újrazárás) állapotba lép. Ez a belső állapot azonban csak a szögújrakeresést indítja el, önmagában még nem jelent szinkronvesztést (8-1. táblázat, 8-5. ábra).

**8-1. táblázat: A hibrid koordinátor nyolc állapota és működési szerepe.**

| Kód | Állapot | Aktív számítás | Belépési feltétel és műszaki szerep |
|:---:|:---|:---|:---|
| 0 | Inicializálás | Kezdeti állapotok felvétele | Belépés kikapcsolt állapotból áramszabályozott vagy nyílt hurkú működés kérésekor |
| 1 | HFI-befogás | HFI-becslés és SMO-előtöltés | Kezdeti tengelykövetés, $q$-tengelyi nyeregpont-kiléptetés és 16 ciklusos ($1{,}6\ \text{ms}$) $\pm\hat d$ pólusazonosítás, nyomatékzárral ($i_{dq,\mathrm{ref}}=\mathbf 0$) a polaritás megerősítéséig |
| 2 | SMO-befogás | SMO-becslés és HFI-előtöltés | Az SMO kiválasztva ($\lvert\hat\omega_e\rvert\ge\omega_{\mathrm{high}}$), de kezdeti konvergenciája még nem igazolt, vagy $1200\ \text{min}^{-1}$ feletti szögugrás utáni ismételt előfeszítés |
| 3 | HFI-követés | HFI-becslés és SMO-előtöltés | Megerősített polaritás, befogott és konvergált kis sebességű becslő |
| 4 | Átváltási előtöltés | HFI-becslés és SMO-előtöltés | SMO-ról HFI-re visszaváltáskor az előzménytárak és a válaszpuffer feltöltése 8 cikluson ($0{,}8\ \text{ms}$) át |
| 5 | SMO-követés | SMO-becslés és HFI-előtöltés | Konvergált nagy sebességű becslő ($\|\mathbf s\|>0{,}1\ \text{V/rad}$ és telítetlen sebesség mellett megtartva) |
| 6 | Újrazárás | Aktív ág és előtöltés | HFI-konvergencia elvesztése vagy $\le 1200\ \text{min}^{-1}$ alatti $>30^\circ$-os SMO-szögugrás |
| 7 | Kikapcsolt megfigyelő | Nincs önálló becslés | Inaktív hajtás, közvetlen PWM-vezérlés, illetve a második tekercsrendszer külön megfigyelőpéldánya |

![8-5. ábra: A nyolcállapotú hibrid koordinátor állapotgépe](<../abrak/figures/chapter8/fig_8_5_state_machine.png>)

*8-5. ábra: A hibrid koordinátor nyolc állapotának átmeneti gráfja a $300 / 400\ \text{min}^{-1}$ sebességhiszterézissel és a 8 ciklusos átváltási előtöltéssel.*

### 8.5.2. Inaktív ági előtöltés és ugrásvédelem

A 7.7. alfejezetben feltárt átváltási tranziensek elkerülésére az inaktív megfigyelőág belső állapota folyamatosan követi az aktív ág elfogadott $(\hat\theta_e^+,\hat\omega_e^+)$ becslését [[87]](https://doi.org/10.3390/electronics15163526), [[95]](https://doi.org/10.1109/TTE.2021.3131860), [[96]](https://doi.org/10.1109/TPEL.2022.3151769), az átmenetek és a tranziensek simaságát pedig célzott előtöltés és ugrásvédelem biztosítja.

**1. SMO-előtöltés HFI üzemben.** A nagyfrekvenciás gerjesztés alatt a koordinátor keresőtábla-kiolvasás és Newton-lépés nélkül, a legutóbbi négy minta átlagával tölti fel az SMO áramát és $\mathbf z$ integrátorát. A teljes vivőperióduson vett átlagolás kiejti a forgó vivőjelet, állandósult közelítésben pedig az átlagolt kapocsfeszültség és az ohmos esés különbsége közvetlenül megadja a sebességfüggő feszültséget. Mivel a négymintás átlag középpontja $1{,}5\,T_s$-sel megelőzi az aktuális intervallumét, a (8.30) szerinti Cayley-forgatás a $\chi_{\mathrm{init}}=0{,}75\,\hat\omega_e^+ T_s$ fél forgatási szöggel előreforgatja a $\mathbf z$ vektort, míg a szög- és sebességállapotot közvetlenül az aktív HFI becslése adja:

$$
\begin{aligned}
\hat{\mathbf i}&=\frac{1}{4}\sum_{j=0}^3\mathbf i_j,
&\qquad
\mathbf z&=\bigl(\mathbf I-\chi_{\mathrm{init}}\mathbf J\bigr)^{-1}\bigl(\mathbf I+\chi_{\mathrm{init}}\mathbf J\bigr)\!\left(\frac{1}{4}\sum_{j=0}^3\mathbf u_j-R_s\hat{\mathbf i}\right),\\
\theta_{\mathrm{SMO}}&=\hat\theta_e^+,
&\qquad
\xi_{\omega,\mathrm{SMO}}&=\operatorname{sat}_{\omega_{\mathrm{S,max}}}(\hat\omega_e^+).
\end{aligned}
\tag{8.37}
$$

**2. HFI-előtöltés SMO üzemben és visszaváltás.** Nagy sebességen a vivőinjektálás szünetel, miközben a HFI-ág szög- és sebességállapota követi az SMO kimenetét, megőrizve a már megerősített polaritást és a követő üzemmódú erősítéseket. Amikor a fordulatszám $\omega_{\mathrm{low}}$ ($300\ \text{min}^{-1}$) alá csökken, $N_{\mathrm{warm}}=8$ ciklusos ($0{,}8\ \text{ms}$) előtöltés indul: az első négy ciklus feltölti az áram- és feszültség-előzménytárat, a második négy pedig a négymintás válaszpuffert. A nyolcadik ciklus végén a fáziszárt hurok szűrői átveszik a frissen mért illesztési költséget és érzékenységet, miközben a kimeneti szög végig a (8.38) szerinti előrebecsült $\theta_{\mathrm{pred}}$ pályán halad tovább.

**3. Az SMO ugrásvédelme.** A hirtelen szögugrások kiszűrésére a koordinátor minden SMO-lépés után összeveti a frissített $\theta_{\mathrm{SMO}}^+$ szöget az előző ciklus állapotaiból várható $\theta_{\mathrm{pred}}$ értékkel:

$$
\theta_{\mathrm{pred}}=W(\hat\theta_e+\hat\omega_e T_s),
\qquad
\Delta\theta_{\mathrm{jump}}=\bigl|W_\pi(\theta_{\mathrm{SMO}}^+-\theta_{\mathrm{pred}})\bigr|.
\tag{8.38}
$$

Ha a $\Delta\theta_{\mathrm{jump}}$ szögeltérés $30^\circ$-nál nagyobb (vagy a becslés érvénytelen), a koordinátor elveti az új lépést, és a $\theta_{\mathrm{pred}}$ szöggel viszi tovább a kimenetet. A HFI $1200\ \text{min}^{-1}$-ig ($|\hat\omega_e|\le 3\omega_{\mathrm{high}}$) még használható, ezért e határ alatt 7 ciklusos HFI-újrazárást indít, nagyobb sebességen viszont a (8.37) szerinti előtöltéssel újból feltölti az SMO-t, és SMO-befogási állapotból indul újra.

A végleges beágyazott konfiguráció paramétereit a 12-2. táblázat, a $100\ \mu\text{s}$-os megszakítási ciklus hívási sorrendjét pedig a 12-3. táblázat rögzíti.

---

## 8.6. Tervezési válaszok a kiinduló korlátokra

A 8-2. táblázat összefoglalja, hogyan válaszol a kidolgozott architektúra a 7. fejezetben feltárt tizenkét korlátra, és jelzi, hol történik az egyes megoldások szimulációs és próbapadi ellenőrzése (a tizenkét tervezési döntés részleteit a 12-4. táblázat tartalmazza).

**8-2. táblázat: A kiinduló korlátokra adott tervezési válaszok és az ellenőrzésük helye.**

| Korlát (12-4. táblázat sorszáma) | Tervezési válasz | Részletezés és ellenőrzés |
|:---|:---|:---|
| 1–3. A HFI-fázishiba diagonális modellje, izotróp zárás, kereszttelítődés | Teljes $2\times2$-es induktivitásmátrix, $I_{\mathrm{mag}}$-alapú főirány-forgatás, érzékenységi kapu, közös középponti hatodik harmonikus | 8.1.2–8.1.3., 8.3.2–8.3.3., 9.6.2., 9.6.6. és 10.2–10.4. alfejezet |
| 4. Póluskétértelműség és $q$ tengelyi nyeregpont | $\pm 45^\circ$-os kiléptetés a nyeregpontból, 16 ciklusos $\pm\hat d$ bipoláris impulzus, fésűszűrt energiaarány | 8.3.4–8.3.5., 9.6.2. és 10.5. alfejezet |
| 5–9. Az SMO modellje, ellenállása, feszültségbemenete és integrátora | Átlagos fluxus- és induktivitástáblák, hőmérséklet-kompenzált ellenállás ($R_s$), $0{,}25$-ös deriváltcsillapítás, közvetlen $\alpha\beta$ feszültségút, Cayley-forgatású implicit megfigyelő | 8.2.3., 8.4.1–8.4.3., 9.6.3–9.6.4. és 10.2–10.4. alfejezet |
| 10–11. Az átváltás időzítőre épülő kialakítása | Nyolcállapotú koordinátor, ági előtöltések, átadási vivőkioltás, ugrásvédelem | 8.5.1–8.5.2., 9.6.3. és 10.2–10.4. alfejezet |
| 12. Időzítési kétértelműség | Cikluskezdeti pillanatkép, rögzített hívási sorrend, $w_u=0{,}568$ feszültségsúlyozás | 8.2.1., 8.2.3., 12-3. táblázat és 10.1–10.2. alfejezet |

**Tervezési határok és továbblépés.** A főirány-forgatás, a $g_6$ és $\phi_6$ harmonikus korrekció, valamint a 12-2. táblázatban összefoglalt küszöbök és erősítések empirikus kalibráción alapulnak, a mögöttes örvényáramú és telítési részfolyamatok különválasztása, illetve a teljes diszkrét tartományra kiterjedő analitikus stabilitásbizonyítás nem része a dolgozatnak. A kidolgozott architektúra zárt hurkú működését először a 9. fejezet szimulációs (MIL) vizsgálatai, majd a 10. fejezet próbapadi és célhardveres mérései ellenőrzik.


---

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang és L. Yan: „An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”. *IEEE Transactions on Industrial Electronics*, 67(7), 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, Hoboken, NJ, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[21]](https://doi.org/10.1109/TPEL.2008.2002394)** I. Boldea, M. C. Paicu és G.-D. Andreescu: „Active Flux Concept for Motion-Sensorless Unified AC Drives”. *IEEE Transactions on Power Electronics*, 23(5), 2612–2618, 2008, doi: [10.1109/TPEL.2008.2002394](https://doi.org/10.1109/TPEL.2008.2002394).
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki és S. Okuma: „An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors”. *IEEE Transactions on Industrial Electronics*, 50(2), 288–295, 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarron és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler és M. Trlep: „Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”. *IEEE Transactions on Industry Applications*, 39(5), 1264–1271, 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[46]](https://doi.org/10.1109/TPEL.2019.2900599)** G. Feng, C. Lai, W. Li, J. Tjong és N. C. Kar: „Open-Phase Fault Modeling and Optimized Fault-Tolerant Control of Dual Three-Phase Permanent Magnet Synchronous Machines”. *IEEE Transactions on Power Electronics*, 34(11), 11116–11127, 2019, doi: [10.1109/TPEL.2019.2900599](https://doi.org/10.1109/TPEL.2019.2900599).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[65]](https://doi.org/10.1109/TII.2017.2722470)** K. Liu, J. Feng, S. Guo, L. Xiao és Z.-Q. Zhu: „Identification of Flux Linkage Map of Permanent Magnet Synchronous Machines Under Uncertain Circuit Resistance and Inverter Nonlinearity”. *IEEE Transactions on Industrial Informatics*, 14(2), 556–568, 2018, doi: [10.1109/TII.2017.2722470](https://doi.org/10.1109/TII.2017.2722470).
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
* **[[104]](https://doi.org/10.1109/TIA.2020.3009641)** A. Varatharajan és G. Pellegrino: „Sensorless Synchronous Reluctance Motor Drives: A Projection Vector Approach for Stator Flux Observer-Based Position Estimation”. *IEEE Transactions on Industry Applications*, 56(5), 5050–5059, 2020, doi: [10.1109/TIA.2020.3009641](https://doi.org/10.1109/TIA.2020.3009641).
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
