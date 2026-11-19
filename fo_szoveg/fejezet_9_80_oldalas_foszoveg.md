# 9. Szimulációs modellezés és MIL vizsgálatok

Az 5–6. fejezet a motor mágneses leírását és a mezőorientált szabályozást (FOC), a 7–8. fejezet pedig a kiinduló és a teljes fluxustérképes hibrid helyzetbecslőt vezette le. A becslő nagyfrekvenciás feszültséginjektálásos (HFI) és csúszómód-megfigyelős (SMO) ágat kombinál. E fejezet azt vizsgálja, hogyan működik együtt a motor, a szabályozás és a becslő a többsebességű modell a hurokban (MIL) szimulációban.

## 9.1. A szimuláció szerepe és a teljes hajtáskörnyezet

### 9.1.1. Vizsgálati cél és a saját fejlesztés határa

A szenzor nélküli hajtásban a becsült rotorhelyzet határozza meg az áramok és feszültségek koordináta-transzformációját, így a becslési hiba az áramszabályozáson keresztül közvetlenül visszahat a következő árammintákra és a tengelynyomatékra. A nyílt hurkú pontosság tehát önmagában nem garantálja a zárt hurkú stabilitást: egy polaritástévesztés vagy átváltási tranziens valós hajtáson nagy féknyomaték-lökést okozhat. A MIL-vizsgálat célja ezért az eljárások próbapad előtti, kockázatmentes zárt hurkú ellenőrzése, valamint a fizikai rotorszög és össznyomaték pontos ismeretében a becslői, a mágneses modellbeli és a mérőláncbeli hibaforrások szétválasztása.

A kiinduló szimulációs környezet tartalmazta az aktív terheléses hajtásmodellt, az 5. fejezet szerinti referencia-generátort, a C-alapú motorvezérlő illesztését és a 7. fejezet kiinduló helyzetbecslőjét. A saját fejlesztés a 6. fejezet mérési tábláit használó motorreprezentációk és az inverter-holtidő modelljének kiépítésére, a 8. fejezet teljes fluxustérképes helyzetbecslőjének integrálására, valamint az egységes nyílt és zárt hurkú vizsgálati és párosított kontrollkeret létrehozására irányult.

### 9.1.2. A teljes jelút

A felső szintű szimulációs modell a fizikai próbapadot képezi le (9-1. ábra): a vizsgált villamos szervokormány (EPS) hajtása nyomatékszabályozott üzemben dolgozik, a közös tengelyre kapcsolt terhelőgépet pedig sebességszabályozott aktív mechanikai terhelés helyettesíti (5.2.5. alfejezet). A jelútban a referencia-generátor a nyomatékkérésből állítja elő az áramreferenciákat, a C-alapú FOC a mért áramokból és a visszacsatolt rotorhelyzetből számítja a feszültségparancsot, majd a moduláció és az invertermodell kapocsfeszültségei a motormodellt hajtják meg. A visszacsatolt szöget nyílt hurokban a motormodell valódi rotorhelyzete, zárt hurokban a helyzetbecslő adja.

Az előírt fordulatszámot az aktív terhelés diszkrét arányos–integráló–differenciáló szabályozója kényszeríti ki a tengelyen. Emiatt a fordulatszám akkor is az alapjel közelében marad, ha a motor hibás becsült szög következtében ellentétes irányú nyomatékot fejt ki.

A redundáns EPS-motor két háromfázisú tekercsrendszere közös forgórészhez kapcsolódik, és külön szabályozási, illetve inverterágon a nyomatékkérés felét-felét állítja elő. A vizsgált össznyomaték a két tekercsrendszer együttes elektromágneses nyomatéka.

![A kéttekercselésű hajtás és az aktív mechanikai terhelés](<../abrak/figures/chapter9/fig_9_1_mil_dual_winding_architecture.png>)

**9-1. ábra: A kéttekercselésű EPS MIL-környezet fő jelútja és aktív mechanikai terhelése. Saját elvi ábra a tényleges Simulink-modell hierarchiája és kapcsolatai alapján.**

### 9.1.3. Inverter, mérési jelek és visszacsatolás

A valós hajtásban a moduláció késleltetése és az inverter holtideje miatt a motor kapcsaira jutó feszültség eltér a szabályozó feszültségparancsától (7.7. alfejezet). A szimuláció ezért külön kezeli a két jelet. Az átlagolt invertermodell a közbenső köri $U_{\mathrm{DC}}$ egyenfeszültségből és az előző ciklus $d_x\in[0;1]$ kitöltési tényezőiből számítja ki az egyes fázisok ($x\in\{a,b,c\}$) középponthoz viszonyított feszültségét:

$$
u_{x,k}
=\bigl(d_{x,k-1}-0{,}5\bigr)\,U_{\mathrm{DC}},
\qquad x\in\{a,b,c\}.
\tag{9.1}
$$

A $k-1$ index azt jelzi, hogy a módosított feszültségparancs csak egy $T_s$ szabályozási ciklusnyi késleltetéssel jelenik meg a motor kapcsain. Az így kapott három fázisfeszültségből az 5.1.2. alfejezet szerinti Clarke- és Park-transzformáció adja meg a motormodell $\mathbf u_{dq}$ bemenetét.

A kiinduló vizsgálatok az invertert ideálisnak, holtidő-mentesnek tekintik, a félvezető-hidak holtidejét csak a 9.6.1. alfejezet kapcsolja be. A visszacsatoló mérési ágban áramkorlátozás működik, továbbá vizsgálattól függően áram- és szögkvantálás, valamint áramzaj is beállítható (9.4. és 9.6.4. alfejezet).

## 9.2. A motor szimulációs modellváltozatai

A szimulációban három, egyre részletesebb fizikai hűségű motormodell szerepel az örökölt állandó paraméteres modelltől a kísérletileg azonosított mágneses felületekig (9-2. ábra). Mindhárom változat ugyanarra a szerkezetre épül: a feszültségegyenlet integrálásával frissíti a forgórészhez kötött fluxusállapotot, majd abból számítja vissza az állórészáramot.

![A három motorreprezentáció elvi összevetése](<../abrak/figures/chapter9/fig_9_2_motor_model_representations.png>)

**9-2. ábra: A paraméteres motor, a külön kis- és nagyfrekvenciás leírás és a közös harmonikus fluxusmodell elvi összevetése. Saját ábra az azonosított modellváltozatok és mérési adatforrások alapján.**

### 9.2.1. A paraméteres kiinduló motor

Az örökölt hajtásmodell az (5.26) és (5.17) szerinti forgó rendszerű feszültségegyenletet használja állandó $L_d, L_q$ induktivitásokkal, állandó $R_s$ állórész-ellenállással és $\Psi_{\mathrm{PM}}$ permanensmágnes-fluxussal (5.1.3. alfejezet):

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
i_d=\frac{\lambda_d-\Psi_{\mathrm{PM}}}{L_d},
\qquad
i_q=\frac{\lambda_q}{L_q}.
\tag{9.2}
$$

Az első egyenlet integrálása adja az új $\boldsymbol\lambda_{dq}$ fluxusvektort, a másik két összefüggés pedig lineárisan számítja vissza belőle a $(i_d,i_q)$ áramokat. Ez a leírás csak az ideális alapdinamikát adja vissza, a főfluxus-telítődés, a kereszttelítődés és a főtengely-elfordulás vizsgálatához mérési felületekre épülő motormodell szükséges.

### 9.2.2. Külön kis- és nagyfrekvenciás modellág

A második motorreprezentáció az alapharmonikus (LF) viselkedést és a nagyfrekvenciás (HF) injektálási választ két párhuzamos ágra bontja (9-2. ábra, részletesebben 12-1. ábra). A $\mathbf u_{dq}$ kapocsfeszültséget egy $f_c=500\ \text{Hz}$ ($\omega_c=2\pi f_c$) törésponti frekvenciájú elsőrendű szűrőpár választja szét alapharmonikus ($\mathbf u_{dq}^{\mathrm{LF}}$) és nagyfrekvenciás ($\mathbf u_{dq}^{\mathrm{HF}}=\mathbf u_{dq}-\mathbf u_{dq}^{\mathrm{LF}}$) összetevőre.

Az LF-ág továbbra is az (5.26) forgó rendszerű fluxusegyenletet integrálja, az áramot viszont a mért fluxusfelületből képzett kétdimenziós inverz keresőtáblával ($\mathbf g_{\mathrm{LF}}$) adja vissza. A HF-ág egyenletéhez az (5.48) gerjesztett és gerjesztés nélküli feszültségegyenletének különbségéből az induktív és az ohmos tag marad meg, mivel a sebességfüggő tag injektálás okozta változása elhanyagolható. Ez az (5.84) impulzusválaszának ellenállást is figyelembe vevő kiterjesztése:

$$
\begin{aligned}
\dot{\boldsymbol\lambda}_{dq}^{\mathrm{LF}}
&=\mathbf u_{dq}^{\mathrm{LF}}-R_s\mathbf i_{dq}^{\mathrm{LF}}-\omega_e\mathbf J\boldsymbol\lambda_{dq}^{\mathrm{LF}}, &
\mathbf i_{dq}^{\mathrm{LF}}
&=\mathbf g_{\mathrm{LF}}\!\left(\boldsymbol\lambda_{dq}^{\mathrm{LF}}\right),\\[4pt]
\dot{\mathbf i}_{dq}^{\mathrm{HF}}
&=\left[\mathbf L_{dq}^{\mathrm{HF}}\!\left(\mathbf i_{dq}^{\mathrm{LF}}\right)\right]^{-1}
\!\left(\mathbf u_{dq}^{\mathrm{HF}}-R_s\mathbf i_{dq}^{\mathrm{HF}}\right), &
\mathbf i_{dq}
&=\mathbf i_{dq}^{\mathrm{LF}}+\mathbf i_{dq}^{\mathrm{HF}}.
\end{aligned}
\tag{9.3}
$$

A modell teljes árama a két párhuzamos ág áramának összege. A HF-ágban szereplő, szimmetrikus $\mathbf L_{dq}^{\mathrm{HF}}(\mathbf i_{dq}^{\mathrm{LF}})$ differenciális induktivitásmátrix $1850\ \text{Hz}$-es próbapadi mérésből származik (eltér a $2{,}5\ \text{kHz}$-es injektálási frekvenciától, a frekvenciafüggést a MIL nem vizsgálja). Mindkét táblacsalád a $12\times 21$-es áramrácson ($i_d \in [-200; +20]\ \text{A}$, $i_q \in [-200; +200]\ \text{A}$) érhető el, eltérő mérési maszkkal és interpolációval.

### 9.2.3. Közös fluxusállapotú, harmonikus motor

A harmadik motorreprezentáció külön frekvenciaszétválasztás nélkül, egyetlen közös fluxusállapotban egyesíti a főfluxus-telítődést, a szögfüggő ($\mathcal H=\{2,4,6\}$) térbeli felharmonikusokat és a nagyfrekvenciás áramválaszt. A modell a 6. fejezet (6.1)–(6.2) összefüggései szerinti átlagos és harmonikus fluxustáblákra épül: a fluxusállapot egyenlete továbbra is az (5.26) forgó rendszerű alakja, a (9.2) lineáris áram-visszaszámítása helyébe azonban a (6.1) szögfüggő fluxustérkép numerikus inverze, $\mathbf g_\lambda$ lép (9-3. ábra):

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
\mathbf i_{dq}
=\mathbf g_\lambda\!\left(\boldsymbol\lambda_{dq},\theta_e\right).
\tag{9.4}
$$

![A közös harmonikus fluxusmodell áramrekonstrukciója](<../abrak/figures/chapter9/fig_9_4_common_harmonic_flux_plant.png>)

**9-3. ábra: A közös fluxusállapotú motor áramrekonstrukciójának fő jelútja. Saját elvi ábra a tényleges Simulink-blokkok és kapcsolataik alapján.**

Azonos fluxustérképet használó motormodell és becslő esetén a szimuláció az algoritmus belső konzisztenciáját, eltérített táblákkal pedig a modellérzékenységet ellenőrzi (9.6.4. és 9.6.6. alfejezet). A $\mathbf g_\lambda$ numerikus fluxusinverzió egyértelműségéhez a szimmetrizált Jacobi-mátrixnak pozitív definitnek kell lennie, ami a $200\ \text{A}$-es üzemi körön belül mindenütt teljesül. A teljes szimulációs átlagfluxustábla ($20\ \text{A}$-es cellák, $i_q=\pm 260\ \text{A}$-ig, $442$ cella) bilineáris cellaközépponti Jacobi-mátrixának szimmetrikus része kizárólag az üzemi körön kívüli két szélső cellában ($i_d=-60\ldots-40\ \text{A}$, $i_q=\pm(240\ldots260)\ \text{A}$) ad nem pozitív sajátértéket (minimuma $-0{,}774\ \mu\text{H}$), a kereszttagok aszimmetriája pedig az egész rácson $\lvert L_{dq}-L_{qd}\rvert\le 57{,}7\ \mu\text{H}$ marad.

A három motormodell közül a paraméteres leírás az örökölt alapdinamika és a referencia-generátor állandó paraméteres közelítésének alapjaként szerepel, míg a 7. fejezet kiinduló hibrid becslőjéhez a külön LF/HF motormodell (9.4–9.5. alfejezet), a 8. fejezet eljárásához pedig a közös harmonikus fluxusmodell (9.6. alfejezet) tartozik.

## 9.3. A C-alapú vezérlés integrációja és időzítése

A hajtáskörnyezet a kézzel kezelt motorvezérlő C-függvényeket Simulink `C Function` blokkokon keresztül hívja, így a szimulációs (MIL) és a célhardveres (elektronikus vezérlőegység, ECU) megvalósítás közös matematikai magra épül. A hajtásmodell három időléptékben fut: a referencia-generátor hívási periódusa $1\ \text{ms}$, a C-alapú gyors szabályozás, a megfigyelő és a diagnosztikai mintavétel periódusa $100\ \mu\text{s}$, a motormodell integrálási lépésköze pedig $10\ \mu\text{s}$ harmadrendű, rögzített lépésközű megoldóval.

A célhardveres ECU-szoftver a szimulációs C-kódból kiindulva fejlődött tovább. A teljes fluxustérképes HFI-előrejelzés, a Super-Twisting SMO és a hiszterézises, állapotgépes átváltás a két megvalósítás közös alapja. A valós idejű futtatás követelményei és a próbapadi tapasztalatok három fő területen vezettek eltérésekhez. A 9-1. táblázat az ütemezés és az erőforrás-kezelés, az indítás és a kalibráció, valamint a feszültségkezelés és a nagy sebességű becslés eltéréseit foglalja össze.

**9-1. táblázat: A szimulációs és a célhardveres motorvezérlő C-kód összevetése.**

| Szempont | Szimuláció (MIL) | Célhardver (ECU) |
|---|---|---|
| **A két tekercsrendszer helyzetbecslése** | Mindkét tekercsrendszeren önállóan fut a helyzetbecslő, így az SMO egy szabályozási ciklusban kétszer is lefuthat. | A megszakítási időkeret és a veremkeret miatt csak az első tekercsrendszer számít becsült szöget, a ciklus elején rögzített adatokból. A második átveszi ezt a szöget, és szinkronizálja a saját nagyfrekvenciás vivőjét (8.2.1. alfejezet). |
| **Futásidő és veremmemória** | A lebegőpontos PC-szimuláció futását nem korlátozza az ECU megszakítási időkerete és veremkerete. | A vezérlés $100\ \mu\text{s}$ periódusú megszakításban fut, és a hardveres memóriavédelemmel határolt veremkeret $1024\ \text{B}$. |
| **Kezdeti tengelykeresés és behúzás** | A becslő álló helyzetben több szögjelölt vizsgálatával keresi a forgórész mágneses tengelyét. | A becslő segédszenzoros előtöltés nélkül, nulla kezdőszögből és kezdősebességből indul. A nyeregpontból való kilépést szögkorrekció segíti. A behúzás végén a sebességintegrátor nullázódik (8.3.4–8.3.5. alfejezet). |
| **Indulási pólusazonosítás** | A vizsgált módszer az ellentétes pólus illesztési költségét ellenőrzi, és passzív másodharmonikus korrelációt használ. | Nullán tartott áramreferencia mellett a vezérlő bipoláris feszültségimpulzust ad a becsült $d$ tengely mentén, majd az áramválaszból számított energiaarány alapján dönt (8.3.4–8.3.5. alfejezet). |
| **Induktivitási keresőtáblák** | A becslő a 6. fejezet forgó méréséből származó nyers referenciatáblákat használja. | A becslő a próbapadi áramválaszhoz kalibrált $\bar{\mathbf L}_{dq,\mathrm{obs}}$ keresőtáblát használja, súlyozott kereszttag-korrekcióval és $2{,}5\ \text{kHz}$-re elforgatott induktivitási adatokkal (8.1.2–8.1.3. alfejezet). |
| **Hatodik térbeli felharmonikus** | A felharmonikus az SMO-ágban is bekapcsolható diagnosztikai vizsgálathoz. | A felharmonikust kizárólag a HFI-prediktor használja, közös középponti árammal és középszöggel (8.1.2–8.1.3. alfejezet). |
| **Feszültségút és árammintavétel** | A feszültségkiadás, a PWM-tartás és az árammintavétel szinkron, szögelőretartás nélkül (5.2.4. alfejezet). A becslő feszültségbemenetét a modell a térvektor-moduláció utáni kitöltési tényezőkből, az inverter-holtidő hatását figyelembe véve számítja vissza. | A modulátor végzi a holtidő-kompenzációt. A vezérlő a vivőt közvetlenül az $\alpha\beta$ feszültségparancshoz adja, és eltárolja a parancsot. A PWM-perióduson belüli $51{,}8\ \mu\text{s}$-os árammintavételi eltolást $w_u=0{,}568$ időbeli feszültségsúlyozás veszi figyelembe (8.2.3. alfejezet). |
| **Nagy sebességű SMO és átváltás** | Az alapváltozat előrelépő Euler-integrálást használ. | A nagy sebességű pontosság és stabilitás érdekében az SMO felharmonikus-lekérdezés nélküli középponti, nem ohmos feszültségmodellt, $0{,}25$-ös forgórendszerbeli áramderivált-csillapítást és normamegőrző Cayley-integrátort használ. A HFI–SMO átadáskor a vivő kioltása is megtörténik (8.4. és 8.5.2. alfejezet). |

## 9.4. A szimulációs vizsgálatok módszertana

**Vizsgálati alapok és mérési beállítások.** A MIL-vizsgálatok alapbeállításait és kiértékelési ablakait a 9-2. táblázat foglalja össze. A motormodell névleges állórész-ellenállása eltér a 6. fejezetben mért $6{,}43\ \text{m}\Omega$-os értéktől.

A 9.5. alfejezetben tárgyalt kiinduló helyzetbecslő (7. fejezet) a külön kis- és nagyfrekvenciás motorreprezentáción (9.2.2. alfejezet), holtidő-mentes inverterrel fut. A kiinduló becslő alapfutásaiban az áramkvantálás lépésköze $0{,}1554\ \text{A}$, a szögkvantálásé $0{,}000767\ \text{rad}$. A szimuláció áramkvantálási lépésköze eltér a próbapadi ADC közel $0{,}125\ \text{A/LSB}$ felbontásától. A továbbfejlesztett teljes fluxustérképes becslő vizsgálatai a közös harmonikus fluxusmodellen (9.2.3. alfejezet), inverter-holtidővel futnak.

**9-2. táblázat: A MIL-vizsgálatok alapbeállításai és kiértékelési ablakai.**

| Beállítás vagy próbatípus | Érték és alkalmazás |
|:---|:---|
| **Villamos alapbeállítások** | |
| Névleges közbenső köri feszültség | $28\ \text{V}$ |
| Állórész-ellenállás a motormodellben | $8{,}0\ \text{m}\Omega$, állandó |
| Az impulzusszélesség-moduláció (PWM) frekvenciája | $10\ \text{kHz}$ |
| HFI-injektálás | $5\ \text{V}$ amplitúdó, $2{,}5\ \text{kHz}$ vivőfrekvencia |
| A teljes hajtás nyomatékkorlátja | $24\ \text{N}\,\text{m}$ |
| Hozzáadott áramzaj az alapfutásokban | nulla |
| **Futási idő és kiértékelési ablak** | |
| Állandó alapjelű próba a kiinduló becslővel | $0{,}5\ \text{s}$ futás, kiértékelés a $0{,}4\ldots0{,}5\ \text{s}$ közötti ablakban |
| HFI–SMO átváltási próba a kiinduló becslővel, $500\ \text{min}^{-1}/\text{s}$ rámpameredekséggel | $2{,}2\ \text{s}$ futás, kiértékelés a teljes futásra |

**Nyílt hurkú és zárt hurkú próbák.** A nyílt hurkú és zárt hurkú megnevezés a helyzetbecslő FOC-ba történő visszacsatolására vonatkozik, az áramszabályozás mindkét esetben zárt hurkú, és az összetartozó próbák között kizárólag a FOC szögvisszacsatolásának forrása változik:

- **Nyílt hurkú próba:** a FOC a motormodell valódi rotorhelyzetét és sebességét használja, a becslő a háttérben fut.
- **Zárt hurkú próba:** a FOC a becsült szöget és sebességet kapja, így a becslési vagy polaritáshiba közvetlenül visszahat a nyomatékra.

A polaritáshiba okainak elkülönítésére a 9.5.4. alfejezet e két fő elrendezés mellett egy célzott szimulációs hibaizoláló (valódi sebességgel segített) kontrollpróbát is alkalmaz.

**Kiértékelési mennyiségek.** A teljes villamos szöghibát ($\tilde\theta_e$) a tényleges és a becsült villamos szög különbségéből az 5.1.2. alfejezetben definiált $W_\pi$ operátor képezi, míg a szalienciaalapú HFI $\pi$ ($180^\circ$) periodicitása miatt a tengelykövetést és a mágneses polaritást szétválasztó mágneses tengelyhiba ($\tilde\theta_{\mathrm{axis}}$) ugyanennek a $[-\pi/2;\pi/2)$ tartományba visszahajtott változata:

$$
\tilde\theta_e(t)=W_\pi\bigl(\theta_e(t)-\hat\theta_e(t)\bigr),
\qquad
\tilde\theta_{\mathrm{axis}}(t)=W_{\pi/2}\bigl(\tilde\theta_e(t)\bigr).
\tag{9.5}
$$

Az idődiagramok a szöghibát visszahajtás nélkül, folytonos görbével ábrázolják, a hibamutatók pedig a (9.5) szerinti körszöghelyes mennyiségekből készülnek. Egy $N$ mintás értékelési ablakban a teljes villamos szöghiba (és hasonlóan a $\tilde\theta_{\mathrm{axis}}$ tengelyhiba) négyzetes középértéke (RMS):

$$
\theta_{\mathrm{RMS}}
=\sqrt{\frac{1}{N}\sum_{k=1}^{N}\tilde\theta_{e,k}^{\,2}}.
\tag{9.6}
$$

Ha a $\theta_{\mathrm{RMS}}$ megközelíti a $180^\circ$-ot, miközben $\tilde\theta_{\mathrm{axis}}$ kicsi marad, a tengelykövetés pontos, és kizárólag a mágneses polaritás fordult meg.

## 9.5. A kiinduló helyzetbecslő MIL-vizsgálata és hibadiagnosztikája

A vizsgálat célja a 7. fejezetben levezetett kiinduló helyzetbecslő elméleti korlátainak (7.7. alfejezet, 12-4. táblázat) számszerű ellenőrzése volt a teljes fordulatszám- és nyomatéktartományban, valamint annak igazolása, hogy a feltárt meghibásodási módok kiküszöböléséhez mely szerkezeti fejlesztések szükségesek a 8. fejezetben. A 9-3. táblázat mind a $111$ munkaponti és átváltási esetéhez egy nyílt és egy zárt hurkú futás tartozott. A nyílt hurkú futásban a mezőorientált áramszabályozás a motormodellből ismert valódi rotorhelyzetet kapta, így a becslő hibája tisztán megfigyelői tulajdonságként jelent meg. A zárt hurkú futásban a becsült szög került vissza az áramszabályozóba, ezáltal közvetlenül mérhetővé vált, hogy a 7.4–7.6. alfejezet modell- és paraméterezési közelítései mely tartományokban vezetnek tengelyvesztéshez, nyomatékmegforduláshoz vagy numerikus szétfutáshoz. A munkaponti és átváltási mátrixot nyolc eredeti üzemi profil és egy célzott polaritásdiagnosztikai kontrollsorozat egészítette ki.

**9-3. táblázat: A kiinduló becslő egyeztetett vizsgálati tartománya.**

| Vizsgálat | Mechanikai fordulatszám | Teljes EPS-nyomatékkérés | Vizsgált hatás |
|:---|:---|:---|:---|
| HFI-munkapontok | $0$, $\pm100$, $\pm300\ \text{min}^{-1}$ ($5$ érték) | $0$, $\pm5$, $\pm10$, $\pm15$, $\pm20\ \text{N}\,\text{m}$ ($9$ érték) | Terhelés, sebesség és forgásirány hatása |
| SMO-munkapontok | $\pm500$, $\pm1000$, $\pm2000\ \text{min}^{-1}$ ($6$ érték) | A HFI-munkapontokkal azonos $9$ nyomatékérték | Nagyobb sebességű követés és munkapontfüggés |
| Hibrid átváltás | $200\to600\to200\ \text{min}^{-1}$, $2$ forgásirány, $2$ rámpameredekség ($50$ és $500\ \text{min}^{-1}/\text{s}$) | $3$ állandó nyomatékérték ($0$, $+20$, $-20\ \text{N}\,\text{m}$) | Átadás gyorsítás és lassítás alatt |
| Öt kormányzási profil és három terhelési próba | A próbához tartozó fordulatszám-idősor | A próbához tartozó nyomatékkérés-idősor | Szöghiba és nyomatékkövetési hiba a teljes futásra (9-7. ábra) |

A fordulatszám- és nyomatékértékek párosításából $5\times9=45$ HFI-munkapont és $6\times9=54$ SMO-munkapont adódik, a két forgásirány, a két rámpameredekség és a három nyomatékérték pedig $2\times2\times3=12$ átváltási esetet ad. A kiértékelés a becslő $100\ \mu\text{s}$-os időrácsán történt, a motormodell $10\ \mu\text{s}$-os lépésközzel számított állapotainak illesztése után, a 9-2. táblázat szerinti kiértékelési ablakokban.

### 9.5.1. Előzetes HFI-, SMO- és átváltási próbák

A munkaponti mátrix előtt négy próba adott viszonyítási alapot, pontos kezdeti szög- és sebességértékekkel (12-5. táblázat). Az állóhelyzeti és a terhelt HFI-próba az injektálás és az indulási pólusdöntés hatását tárta fel, a terhelt SMO-próba a mérsékelt terhelésű nagy sebességű követést, a terheletlen sebességrámpa pedig a két ág közötti átadást ellenőrizte.

**Kis sebességű HFI és a polaritásdöntés hatása.**

Az állóhelyzeti, terheletlen próbában a becsült sebesség a rotor nyugalmi helyzetében is ingadozott ($\theta_{\mathrm{RMS}}=3{,}34^\circ$, 12-5. táblázat). A $100\ \text{min}^{-1}$ fordulatszám-referenciájú, $+5\ \text{N}\,\text{m}$ nyomatékkérésű próbában (9-4. ábra) az $52\ \text{ms}$-os indulási impulzusteszt az ellenkező mágneses pólust választotta ki. Mivel a (7.17) szerinti $\pi$-periodikus HFI-detektor a $\hat\theta_H$ és a $\hat\theta_H+\pi$ irányban azonos hibajelet ad, követés közben a hibás pólus tartósan fennmaradt. Nyílt hurokban ezért egyszerre jelentkezett pontos mágneses tengelykövetés ($\tilde\theta_{\mathrm{axis,RMS}}=1{,}00^\circ$) és közel félfordulatos teljes szöghiba ($\theta_{\mathrm{RMS}}=179{,}21^\circ$). A valódi rotorhelyzetet használó áramszabályozás eközben $+5{,}532\ \text{N}\,\text{m}$ átlagnyomatékot állított elő, ahol a $+0{,}532\ \text{N}\,\text{m}$ többlet a referencia-generátor állandó paraméteres MTPA-közelítése és a nemlineáris alapharmonikus (LF) fluxus-keresőtábla különbségéből származott ((5.89), 5-1. táblázat). Zárt hurokban a közel $180^\circ$-kal elforgatott koordinátarendszerben szabályozott $i_q$ áram már fékezőnyomatékot termelt ($\bar T=-4{,}643\ \text{N}\,\text{m}$), a tengelyhiba pedig $27{,}08^\circ$-ra nőtt, miközben a fordulatszámot az aktív terhelés tartotta fenn. Ez a nyomatékmegfordulás indokolta a forgás közbeni pólusdöntés célzott vizsgálatát (9.5.4. alfejezet).

![A terhelt HFI-próba nyílt és zárt hurkú futásának összehasonlítása](<../abrak/figures/chapter9/pilot/pilot_hfi_open_closed_100rpm_5nm.png>)

**9-4. ábra: A nyílt és zárt hurkú HFI-próba összevetése $100\ \text{min}^{-1}$ fordulatszám-referencián és $+5\ \text{N}\,\text{m}$ össznyomatékkérésnél. Balra a visszahajtás nélküli villamos szöghiba, jobbra az össznyomaték látható. Az árnyékolás az RMS-kiértékelés ablakát jelöli.**

**Nagyobb sebességű SMO.**

Az $1000\ \text{min}^{-1}$ sebességreferenciájú és $+5\ \text{N}\,\text{m}$ nyomatékkérésű SMO-próbában (12-5. táblázat) mind a nyílt hurkú ($\theta_{\mathrm{RMS}}=0{,}383^\circ$, $\bar T=5{,}505\ \text{N}\,\text{m}$), mind a zárt hurkú ($\theta_{\mathrm{RMS}}=0{,}472^\circ$, $\bar T=5{,}485\ \text{N}\,\text{m}$) futás kis szöghibát és helyes nyomatékirányt adott. Ebben a mérsékelt terhelésű munkapontban ($i_q^*\approx 35{,}1\ \text{A}$ csatornánként) mind a kereszttelítődés, mind az ellenálláshibából származó $0{,}15\ \text{V}$-os ohmos feszültségeltérés kicsi az $5{,}23\ \text{V}$-os mozgási indukált feszültséghez képest, így a (7.27) skalár megfigyelő stabilan zárható vissza az áramszabályozásba.

**HFI–SMO átváltás.**

A terheletlen, $200\to600\to200\ \text{min}^{-1}$ sebességrámpa ($500\ \text{min}^{-1}/\text{s}$) a 7.6. alfejezetben ismertetett $450$ és $350\ \text{min}^{-1}$-es hiszterézisküszöböt is átlépi (12-5. táblázat, 9-5. ábra). A teljes $2{,}2\ \text{s}$-os futásra számított hibák nyílt ($\theta_{\mathrm{RMS}}=10{,}791^\circ$, nyomatékkövetési RMS-hiba $1{,}129\ \text{N}\,\text{m}$) és zárt hurokban ($\theta_{\mathrm{RMS}}=10{,}838^\circ$, nyomatékkövetési RMS-hiba $1{,}047\ \text{N}\,\text{m}$) közel azonosak, a 9-5. ábrán gyorsításkor a zárt hurkú keverési súly változása mintegy $12\ \text{ms}$-mal korábban indul. Az időablakos kiértékelés azonban már terhelés nélkül is kimutatja a (7.44) egyenletben levezetett áttűnési tranziens hatását: a $350\ \text{min}^{-1}$-es lassításkori visszaváltás elején fennálló $\Delta\theta_{HS}=-1{,}63^\circ$ ágeltérés az $5\ \text{ms}$-os lineáris súlyváltozás alatt $13{,}6\ \text{min}^{-1}$ kinematikai sebességugrást, a PLL-lengéssel együtt pedig $63{,}8\ \text{min}^{-1}$ csúcs-sebességhibát és $8{,}72^\circ$ csúcs-szöghibát kelt. Ez előrevetíti, hogy a terhelés okozta nagyobb $\Delta\theta_{HS}$ ágeltérések minőségi kapu híján megbontják az átváltás stabilitását.

![A kiinduló helyzetbecslő nyílt és zárt hurkú átváltása gyorsításkor és lassításkor](<../abrak/figures/chapter9/pilot/pilot_hybrid_handover_open_closed.png>)

**9-5. ábra: A terheletlen sebességrámpa átváltási időablakai a kiinduló helyzetbecslő nyílt és zárt hurkú futásában. Balra a gyorsításkori HFI $\to$ SMO, jobbra a lassításkori SMO $\to$ HFI átváltás látható. Az árnyékolás futásonként a HFI-keverési súly két végértéke közötti átmenetet jelöli. A zárt hurkú vonalak a korábban exportált vektorábra görbéiből származnak.**

### 9.5.2. A teljes munkaponti mátrix eredményei

A $111$ munkaponti és átváltási próbapár szétválasztja a kiinduló HFI-ág, az SMO-ág és a hiszterézises átváltás egymástól független korlátait, és közvetlenül visszavezeti azokat a 7.4–7.7. alfejezet közelítéseire.

**A HFI-rács két eltérő meghibásodási mechanizmusa.** A $45$ nyílt hurkú HFI-próbából $27$ esetben $0{,}48^\circ\ldots6{,}05^\circ$, $18$ esetben pedig $175{,}43^\circ\ldots179{,}47^\circ$ teljes RMS-szöghiba adódott, miközben a $\tilde\theta_{\mathrm{axis}}$ tengelyhiba mind a $45$ pontban $6{,}05^\circ$ alatt maradt (9-6. ábra felső sora). A $18$ nyílt hurkú pólustévesztés eloszlása igazolja a rögzített próbatengelyű impulzusteszt mozgásérzékenységét: álló helyzetben ($0\ \text{min}^{-1}$) kilencből csak egyetlen pontban ($+10\ \text{N}\,\text{m}$), forgó rotor mellett ($\pm100$ és $\pm300\ \text{min}^{-1}$) viszont $36$-ból $17$ esetben — ezen belül kis terhelésen, $|T|\le 5\ \text{N}\,\text{m}$ mellett mind a $12$ forgó munkapontban — téves pólusra állt be a becslés.

Zárt hurokban $41$ HFI-próba futott végig ($4$ próba $\pm20\ \text{N}\,\text{m}$ terhelésen, $t=0{,}240\ldots0{,}255\ \text{s}$ között numerikus túlcsordulással megállt), a $36$ végigfutó terhelt pontból pedig $19$-ben megfordult az átlagnyomaték iránya. A párosított összevetés bizonyítja, hogy nagy nyomatékon a kudarcot már nem az indulási pólushiba, hanem a (7.18) diagonális szalienciamodell összeomlása okozza: a nyílt hurokban helyes pólusú és kis hibájú $27$ munkapont közül zárt hurokban $19$ működésképtelenné vált, kivétel nélkül $|T|\ge 10\ \text{N}\,\text{m}$ kérésnél ($\pm10\ \text{N}\,\text{m}$-en $5$-ből $3$, $\pm15\ \text{N}\,\text{m}$-en $9$-ből $6$, $\pm20\ \text{N}\,\text{m}$-en pedig mind a $10$ nyílt hurokban helyes pont, $4$ numerikus leállással és $6$ esetben $\tilde\theta_{\mathrm{axis,RMS}}=39{,}4^\circ\ldots88{,}1^\circ$ tengelyvesztéssel). Ennek fizikai háttere közvetlenül kiolvasható a 9.2.2. alfejezet $\mathbf L_{dq}^{\mathrm{HF}}$ differenciális induktivitásmátrixából, összhangban a 7.7. alfejezet 7-3. ábrájával: $0$ és $\pm20\ \text{N}\,\text{m}$ között a valódi relatív anizotrópia végig erős marad ($\rho_L=0{,}263\to0{,}344$), ám $\pm20\ \text{N}\,\text{m}$-nél ($i_d^*=-14{,}4\ \text{A}$, $i_q^*=\pm138{,}8\ \text{A}$ csatornánként) a keresztirányú telítődés miatt $L_{qq}=63{,}5\ \mu\text{H}$ a $L_{dd}=67{,}2\ \mu\text{H}$ érték alá csökken. Emiatt a csak főátlót látó (7.18) detektormeredekség $k_H=+0{,}416$-ról $-0{,}058$-ra esik és előjelet vált, miközben a kereszttelítődés ($L_{dq}=\mp22{,}4\ \mu\text{H}$) a főtengelyt $\varphi_\Delta=\mp47{,}4^\circ$-kal elforgatja (7.19). Nyílt hurokban a valódi szöggel vezérelt áramszabályozás az MTPA-pályán tartja a munkapontot, zárt hurokban viszont a becsült szöggel elforduló áramvektor és az előjelet váltó diagonális detektor pozitív visszacsatolást alkot, amelyet a $30\ \text{A}$-es rácsú utólagos $\varphi_\Delta$ keresőtábla nem képes stabilizálni. Ez kényszeríti ki a 8.3.2. és 8.3.3. alfejezet teljes $2\times2$-es differenciális induktivitásmátrixra épülő áramválasz-előrejelzését és explicit irány-érzékenységi kapuját.

**Az SMO-rács diszkretizációs fáziskésése és motoros negyedbeli átbillenése.** Az SMO-munkapontokon (9-6. ábra alsó sora) már üresjáratban ($0\ \text{N}\,\text{m}$), ohmos és kereszttelítődési hiba nélkül is fordulatszámmal arányos fáziskésés jelentkezett: $\pm500$, $\pm1000$ és $\pm2000\ \text{min}^{-1}$ fordulatszámon az RMS-szöghiba rendre $0{,}57^\circ$, $1{,}96^\circ$ és $4{,}25^\circ$ volt, követve az egy mintavételi lépésre jutó villamos szögelfordulást ($\omega_e T_s=1{,}20^\circ$, $2{,}40^\circ$ és $4{,}80^\circ$). Ez a növekedés a moduláció előtti feszültségparancs időkésését, az explicit Euler-integrálást és a két tekercsrendszer miatti ciklusonként kétszeres megfigyelőfrissítést tükrözi (7.7. alfejezet, 12-4. táblázat 8., 9. és 12. pont), megalapozva a 8.2.1. és 8.2.3. alfejezet cikluskezdeti pillanatképes ütemezését és $w_u=0{,}568$ feszültségsúlyozását, valamint a 8.4.2. alfejezet implicit trapéz-megfigyelőjét és normatartó Cayley-forgatását.

Terhelés alatt a nyílt hurkú SMO RMS-szöghibája $0{,}38^\circ\ldots13{,}84^\circ$ között alakult, a legnagyobb szöghibát és az $1{,}85\ \text{N}\,\text{m}$-es nyomatékeltérést a $\pm2000\ \text{min}^{-1}$, $\pm20\ \text{N}\,\text{m}$ munkapontok adták. Zárt hurokban mind az $54$ SMO-pont végigfutott, a $48$ terhelt pontból azonban $10$-ben ellentétes irányú nyomaték alakult ki ($\theta_{\mathrm{RMS}}=95{,}3^\circ\ldots134{,}9^\circ$). Mind a $10$ nyomatékmegfordulás a motoros üzemi negyedbe ($\operatorname{sgn}(n)=\operatorname{sgn}(T)$, $24$-ből $10$ pont: $\pm500\ \text{min}^{-1}$-en $3$, $\pm1000\ \text{min}^{-1}$-en mind a $6$ darab $|T|\ge10\ \text{N}\,\text{m}$-es pont, $+2000\ \text{min}^{-1}$-en $1$ pont) esett, míg generátoros üzemben egyetlen átbillenés sem történt ($24$-ből $0$). A kvadráns-aszimmetriát a 7.5. alfejezet három modellhibájának azonos előjelű összegződése magyarázza motoros üzemben: (1) az alulbecsült $R_s^r=3{,}75\ \text{m}\Omega$ megfigyelői ellenállás a motormodell $8{,}0\ \text{m}\Omega$ értékéhez képest $20\ \text{N}\,\text{m}$-nél ($\|\mathbf i_{dq}\|\approx139{,}6\ \text{A}$) $\Delta u_R=0{,}59\ \text{V}$ feszültséghibát okoz, ami $500\ \text{min}^{-1}$-en ($\omega_e\Psi_{\mathrm{PM}}=2{,}61\ \text{V}$) $12{,}8^\circ$-kal, $1000\ \text{min}^{-1}$-en $6{,}5^\circ$-kal forgatja el a megfigyelt feszültségvektort, (2) a (7.31) szerinti $k_s=0{,}001\ \text{A}^{-1}$ szigmoid-meredekség ezredére gyengíti az integrátort, így a fennmaradó $\mathbf s\ne\mathbf 0$ áramhiba a (7.28)-ban elhanyagolt $\omega_e(L_d^r-L_q^r)\mathbf J\mathbf s$ csatoláson keresztül további fázistolást okoz, (3) az $L_{dq}=0$-val számoló (7.27) megfigyelő és az utólagos (7.35) $\vartheta_{\mathrm{flux}}$ korrekció ($20\ \text{N}\,\text{m}$-nél $+12{,}5^\circ$) ellentmondása a nyomatékfelfutás alatt átlöki a polaritásvak $2\theta$-detektort a $\pm90^\circ$-os vonzási tartomány határán a $180^\circ$-kal eltolt, fékező egyensúlyba. A két ág $84$ végigfutó terhelt zárt hurkú munkaponti próbájából így összesen $29$-ben ($34{,}5\%$) fordult meg a nyomaték iránya. Ez indokolja a 8.4.1. és 8.4.3. alfejezet közös, teljes fluxustérképes $\mathbf v(\theta_c)$ feszültségmodelljét, a hőmérséklet-kompenzált $R_\Sigma(T)$ ellenállást és a $2\pi$-periodikus véges differenciás keresőtáblás fázisdetektort.

![A HFI- és SMO-munkapontok RMS-szöghibája nyílt és zárt hurokban](<../abrak/figures/chapter9/comparison/comparison_hfi_smo_angle_rms.png>)

**9-6. ábra: A kiinduló helyzetbecslő HFI- és SMO-munkapontjainak villamos RMS-szöghibája a $0{,}4\ldots0{,}5\ \text{s}$ értékelési ablakban. Felül a HFI, alul az SMO eredményei láthatók. Balra a nyílt, jobbra a zárt hurkú próbák szerepelnek. Mind a négy panel közös színskálát használ. A szürke cellák numerikusan leállt próbákat jelölnek.**

**A terhelt HFI–SMO átváltási rámpák összeomlása.** Zárt hurokban mind a négy terheletlen ($0\ \text{N}\,\text{m}$) átváltási rámpa végigfutott, $4{,}16^\circ\ldots11{,}40^\circ$ teljes profilra számított RMS-szöghibával (12-3. ábra). A nyolc terhelt ($\pm20\ \text{N}\,\text{m}$) rámpából nyílt hurokban hat helyes induló pólussal futott le ($4{,}30^\circ\ldots14{,}68^\circ$), és csak a két pozitív forgásirányú, $+20\ \text{N}\,\text{m}$-es futás indult félfordulatos HFI-pólushibával ($175{,}41^\circ$ és $176{,}27^\circ$). Zárt hurokban ezzel szemben mind a nyolc terhelt átváltási próba működésképtelennek bizonyult: a két $50\ \text{min}^{-1}/\text{s}$ meredekségű rámpa közvetlenül az átváltási küszöbök átlépése után — a $+20\ \text{N}\,\text{m}$-es futás a $t=5{,}0\ \text{s}$-os, $450\ \text{min}^{-1}$-es HFI $\to$ SMO felváltást követően $t=5{,}35\ \text{s}$-nál, a $-20\ \text{N}\,\text{m}$-es futás pedig a $t=13{,}0\ \text{s}$-os, $350\ \text{min}^{-1}$-es SMO $\to$ HFI visszaváltást követően $t=13{,}39\ \text{s}$-nál — numerikus túlcsordulással megállt. A hat végigfutó terhelt zárt hurkú rámpán a minőségi kapu nélküli, pusztán sebességküszöbre és $5\ \text{ms}$-os időzítőre épülő váltás (7.6. alfejezet) oda-vissza kapcsolgatást, $237\ldots8788\ \text{min}^{-1}$ RMS sebességbecslési kilengést, $63{,}07^\circ\ldots102{,}53^\circ$ RMS-szöghibát és $16{,}96\ldots34{,}82\ \text{N}\,\text{m}$ nyomatékhibát okozott. Ez bizonyítja a 8.5.1. és 8.5.2. alfejezet minőségkapuzott nyolcállapotú koordinátorának, konvergált inaktív ági előtöltésének, átadási vivőkioltásának és $>30^\circ$-os ugrásvédelmének szükségességét.

### 9.5.3. Az eredeti üzemi profilok

Az öt kormányzási profilból és három terhelési próbából álló, összesen $133{,}51\ \text{s}$ hosszúságú sorozat változó fordulatszám- és nyomatéktrajektóriákon ellenőrizte a mátrixeredményeket (9-7. ábra). A mérsékelt nyomatékigényű öt kormányzási profilon a zárt hurkú RMS-szöghiba $2{,}70^\circ\ldots6{,}74^\circ$ között maradt, igazolva, hogy a kétágú HFI–SMO felépítés dinamikus kormányzási manőverekben életképes, amíg a hajtás nem éri el a nagy telítési vagy a terhelt átváltási tartományt.

A három nagy terhelésű és átváltási profil ezzel szemben valós idősorokon is reprodukálta mindhárom szerkezeti hibát. A kis sebességű terhelési profil nyílt hurokban pontos maradt ($2{,}79^\circ$), zárt hurokban viszont a nagy nyomatékú diagonális HFI-hiba miatt összeomlott ($113{,}62^\circ$ RMS-szöghiba, $16{,}14\ \text{N}\,\text{m}$ nyomatékkövetési RMS-hiba). A $350\ \text{min}^{-1}$-ről induló nagy sebességű terhelési profil nyílt hurkú futásában ($175{,}15^\circ$) az SMO a HFI-től hibás indulási pólust örökölt: mivel a 7.5. alfejezet kétszeres szögű SMO-detektora $\pi$ szerint periodikus, az induláskor elvétett polaritás az átadás után is fennmaradt, zárt hurokban pedig $103{,}91^\circ$ szöghibát és $18{,}28\ \text{N}\,\text{m}$ nyomatékhibát okozott. Az átváltási sávot terhelés alatt ismételten keresztező próba zárt hurokban $t=7{,}13\ \text{s}$-nál numerikus túlcsordulással leállt.

![A nyolc üzemi profil villamos szög- és nyomatékkövetési hibája](<../abrak/figures/chapter9/fig_9_operating_profiles_matrix.png>)

**9-7. ábra: Az eredeti üzemi profilok teljes időablakára számított villamos szöghiba és nyomatékkövetési hiba RMS-értékei. A vízszintes vonal elválasztja az öt kormányzási profilt a három terhelési próbától. A szürke cellák a numerikusan leállt futást jelölik.**

### 9.5.4. A polaritáshiba célzott diagnosztikája

A $100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ munkapontban fellépő nyomatékmegfordulás fizikai okát célzott kontrollpróbák különítették el az indulási terhelés és az impulzusteszt alatti rotormozgás szétválasztásával (9-9. ábra). Álló helyzetben, $+5\ \text{N}\,\text{m}$ kérés mellett a pólusdöntés helyes maradt ($\theta_{\mathrm{RMS}}=1{,}15^\circ$, $\bar T=+5{,}54\ \text{N}\,\text{m}$), forgás közben ($100\ \text{min}^{-1}$) viszont nulla nyomatékkérésnél is kialakult a félfordulatos hiba ($\theta_{\mathrm{RMS}}=178{,}50^\circ$, $\tilde\theta_{\mathrm{axis,RMS}}=1{,}59^\circ$). A forgó, terhelt munkapontban sem a $100\ \text{ms}$-ra növelt előzetes várakozás ($\theta_{\mathrm{RMS}}=152{,}95^\circ$, $\bar T=-4{,}64\ \text{N}\,\text{m}$), sem a még be nem állt PLL-sebességgel továbbvezetett próbatengely ($\theta_{\mathrm{RMS}}=152{,}76^\circ$, $\bar T=-4{,}64\ \text{N}\,\text{m}$) nem szüntette meg a pólustévesztést, míg a szimulációban ismert valódi motorsebesség integrálásával forgatott próbatengely helyreállította a szögkövetést és a nyomatékirányt ($\theta_{\mathrm{RMS}}=0{,}60^\circ$, $\bar T=+5{,}53\ \text{N}\,\text{m}$, 9-8. ábra).

A kontrollsorozat közvetlenül igazolja a 7.4. alfejezet indulási tesztjének két szerkezeti korlátját. Egyrészt $p=4$ póluspár mellett a rotor $100\ \text{min}^{-1}$ fordulatszámon $\omega_e=2400^\circ/\text{s}$, $300\ \text{min}^{-1}$-nél pedig $7200^\circ/\text{s}$ villamos szögsebességgel forog, így az $52\ \text{ms}$-os, rögzített próbatengelyű szekvencia alatt $124{,}8^\circ$-ot, illetve $374{,}4^\circ$-ot (a pozitív és negatív impulzus kezdete közötti $16\ \text{ms}$ alatt is $38{,}4^\circ$-ot, illetve $115{,}2^\circ$-ot) fordul el. A két impulzus ezért forgás közben már nem ellentétes mágneses pólusirányt gerjeszt. Másrészt indulási nyomatékzár hiányában ($\mathbf i_{\mathrm{ref}}\ne\mathbf 0$) az alapáram eltolja az előmágnesezést, a pozitív próbaimpulzus pedig $32$ szabályozói cikluson át túllépte a 9.2.2. alfejezet alapharmonikus inverz keresőtáblájának $i_d=+20\ \text{A}$-es vágási határát. Ez alapozza meg a 8.3.4. és 8.3.5. alfejezet megoldását: az indulási nyomatékzárat ($\mathbf i_{\mathrm{ref}}=\mathbf 0$ a pólus megerősítéséig), a $\pm45^\circ$-os $q$-tengelyi nyeregpont-kiléptetést, valamint az $52\ \text{ms}$ helyett $16$ ciklusos ($1{,}6\ \text{ms}$-os), a követett $\hat d$-tengelyhez mintánként szinkronizált bipoláris pólusimpulzust.

![A valódi sebességet használó diagnosztikai kontroll](<../abrak/figures/chapter9/polarity_truth/pilot_diag_hfi_100rpm_5nm.png>)

**9-8. ábra: Ugyanazon munkapont diagnosztikai kontrollja valódi sebességgel továbbvezetett próbatengellyel.**

![A polaritáskontrollok szöghibája és előjeles átlagnyomatéka](<../abrak/figures/chapter9/fig_9_polarity_control_results.png>)

**9-9. ábra: A polaritásdiagnosztikai kontrollpróbák eredményei a $0{,}4\ldots0{,}5\ \text{s}$ ablakban. A sorok a sebesség- és nyomatékkérést, valamint a próbatengely kezelését adják meg. A zöld pont a kéréssel egyező, a vörös az ellentétes irányú nyomatékot mutatja a terhelt próbákban. Az eredeti változat $100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ munkapontját a 12-5. táblázat közli.**

### 9.5.5. A kiinduló helyzetbecslő MIL-vizsgálatának következtetései

A mérsékelt terhelésű kormányzási profilok ($2{,}70^\circ\ldots6{,}74^\circ$ zárt hurkú RMS), az $1000\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$-es SMO-próba ($0{,}47^\circ$) és a terheletlen átváltások ($4{,}16^\circ\ldots11{,}40^\circ$) eredményei igazolták a kétágú HFI–SMO alapstruktúra megtartását. A teljes munkaponti mátrix és a hibadiagnosztika ugyanakkor bebizonyította, hogy a kiinduló becslő nagy nyomatékú, forgó indítási és terhelt átváltási kudarcai nem küszöbölhetők ki puszta erősítéshangolással, mert mindegyik közvetlenül a 7. fejezet modell-, paraméterezési és ütemezési közelítéseiből fakad (9-4. táblázat).

**9-4. táblázat: A kiinduló helyzetbecslő MIL-vizsgálatában igazolt hibamechanizmusok visszavezetése a 7. fejezet korlátaira és a 8. fejezet fejlesztéseire.**

| Részrendszer és MIL-hibajelenség | Igazolt 7. fejezetbeli ok | A 8. fejezet fejlesztése és ellenőrzése |
|:---|:---|:---|
| **HFI indulási pólustévesztés:** $18/45$ nyílt hurkú pontban $\approx180^\circ$ hiba ($0\ \text{min}^{-1}$-en $1/9$, forgás közben $17/36$, $|T|\le5\ \text{N}\,\text{m}$-en $12/12$), amelyet a $2\theta$-SMO is örököl | Az $52\ \text{ms}$-os rögzített tengelyű teszt alatt $124{,}8^\circ$ ($100\ \text{min}^{-1}$), illetve $374{,}4^\circ$ ($300\ \text{min}^{-1}$) rotor-elfordulás, nyomatékzár hiánya (7.4. alfejezet) | Indulási nyomatékzár ($\mathbf i_{\mathrm{ref}}=\mathbf 0$), $\pm45^\circ$ nyeregpont-kiléptetés, $16$ ciklusos ($1{,}6\ \text{ms}$) szinkron $\pm\hat d$ impulzus és $\eta_{\mathrm{pol}}$ energiaarány (8.3.4., 8.3.5. és 9.6.2. alfejezet) |
| **HFI nagy terhelésű zárt hurkú összeomlás:** a $27$ nyíltan jó pontból $19$ zárt hurokban elbukik $|T|\ge10\ \text{N}\,\text{m}$-en ($\pm20\ \text{N}\,\text{m}$-en $10/10$: $4$ numerikus leállás, $6$ tengelyvesztés $39{,}4^\circ\ldots88{,}1^\circ$ hibával) | $20\ \text{N}\,\text{m}$-nél ($i_q^*\approx138{,}8\ \text{A}$) $\rho_L=0{,}344$ ellenére $L_{qq}<L_{dd}$ miatt $k_H=-0{,}058$ előjelváltás és $\varphi_\Delta=\mp47{,}4^\circ$ elfordulás, durva $30\ \text{A}$-es utólagos szögtábla ((7.18), (7.19), 7.7. alfejezet) | Teljes $2\times2$-es $\mathbf L_{dq,\mathrm{obs}}(\mathbf i_{dq})$ mátrixos és $6\theta_e$ felharmonikusos áramválasz-predikció két szögjelöltre ($\theta_0\pm5^\circ$), explicit $S>S_{\min}$ érzékenységi kapu (8.1.2., 8.1.3., 8.3.2., 8.3.3., 9.6.2. és 9.6.6. alfejezet) |
| **SMO fordulatszámfüggő üresjárati fáziskésés:** $0\ \text{N}\,\text{m}$-en $0{,}57^\circ$ ($\pm500\ \text{min}^{-1}$), $1{,}96^\circ$ ($\pm1000\ \text{min}^{-1}$) és $4{,}25^\circ$ ($\pm2000\ \text{min}^{-1}$) RMS-szöghiba | Moduláció előtti feszültségparancs időkésése, explicit Euler-integrálás és ciklusonként kétszeres megfigyelőfrissítés (7.7. alfejezet, 12-4. táblázat 8., 9., 12. pont) | Cikluskezdeti pillanatkép, $w_u=0{,}568$ időbeli feszültségsúlyozás, aluláteresztő szűrő nélküli implicit trapéz-megfigyelő és normatartó Cayley-forgatás (8.2.1., 8.2.3., 8.4.2. és 9.6.3. alfejezet) |
| **SMO motoros negyedbeli nyomatékmegfordulás:** nyílt hurokban legfeljebb $13{,}84^\circ$ hiba, zárt hurokban $10/24$ motoros pontban átbillenés ($0/24$ generátorosban) | Alulbecsült $R_s^r=3{,}75\ \text{m}\Omega$ ($\Delta u_R=0{,}59\ \text{V}$, $500\ \text{min}^{-1}$-en $12{,}8^\circ$), ezredére gyengített integrátor ($k_s=0{,}001\ \text{A}^{-1}$), $L_{dq}=0$ és $\vartheta_{\mathrm{flux}}$ ellentmondása, polaritásvak $2\theta$-PLL ((7.27)–(7.35)) | Teljes fluxustérképes $\mathbf v(\theta_c)$ nem-ohmos feszültségmodell, hőmérséklet-kompenzált $R_\Sigma(T)$ ellenállás, $\varepsilon=8{,}3\ \text{A}$ határréteg és $2\pi$-periodikus véges differenciás keresőtáblás fázisdetektor (8.4.1., 8.4.3., 9.6.3. és 9.6.4. alfejezet) |
| **Terhelt HFI $\leftrightarrow$ SMO átváltási összeomlás:** $\pm20\ \text{N}\,\text{m}$-en $8/8$ zárt hurkú kudarc ($2$ leállás a $450$ és $350\ \text{min}^{-1}$-es váltás után, $6$ esetben $237\ldots8788\ \text{min}^{-1}$ sebességkilengés) | Minőségi kapu nélküli sebességküszöb és rögzített $5\ \text{ms}$-os áttűnés, csökkenő $U_{\mathrm{inj}}$, valamint a (7.44) szerinti $\dot w\,\Delta\theta_{HS}$ sebességlökés (7.6. és 7.7. alfejezet) | Minőségkapuzott nyolcállapotú koordinátor, Cayley-előforgatású inaktív ági előtöltés ($N_{\mathrm{warm}}=8$ ciklus), átadási vivőkioltás, korlátozott PI-sebesség és $>30^\circ$ ugrásvédelem (8.5.1., 8.5.2. és 9.6.3. alfejezet) |

A 9.6. alfejezet indulási, terhelési, átváltási és paraméter-érzékenységi MIL-vizsgálatai közvetlenül a 9-4. táblázatban összegzett tervezési válaszok hatásosságát ellenőrzik.

## 9.6. A teljes fluxustérképes helyzetbecslő MIL-vizsgálata

A szimulációs modell és a diagnosztika bemutatását az indulási, átváltási és robusztussági próbák, majd a kiinduló becslővel végzett összevetés és a párosított kontrollvizsgálatok követik.

### 9.6.1. Szimulációs illesztés, diagnosztika és inverter-holtidő

A 8. fejezetben levezetett, teljes fluxustérképre épülő helyzetbecslő szimulációs ellenőrzése a 9.2.3. alfejezet közös harmonikus fluxusmodelljén [[23]](https://doi.org/10.1109/TIA.2006.882646), [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419) történt (MATLAB/Simulink R2023b Update 5, harmadrendű Bogacki–Shampine fix lépésközű megoldó, $10\ \mu\text{s}$-os MIL-lépésköz és tíziterációs csillapított Newton-inverzió, önálló motorvizsgálatnál $T_{\mathrm{plant}}=2{,}5\ \mu\text{s}$ alaplépés). A beágyazott C-modulok három, $T_s=100\ \mu\text{s}$ periódusidővel ütemezett C-függvényillesztő blokkon keresztül kapcsolódnak a kéttekercselésű hajtásmodellhez (a MIL és az ECU eltéréseit a 9.3. alfejezet és a 9-1. táblázat részletezi).

A 9.1.3. alfejezet átlagolt invertermodelljét a MIL-környezet a félvezető-hidak holtidő-feszültségesésével egészíti ki [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411). A $D_{\mathrm{dead}}=0{,}02425$ holtidő-arány és az $I_{\mathrm{slope}}=5{,}0\ \text{A}$ árammeredekségi paraméter mellett az $x\in\{a,b,c\}$ fázis effektív kitöltési tényezője:

$$
d_{x,\mathrm{eff}}
=d_x-\frac{D_{\mathrm{dead}}}{2}\,\operatorname{sat}_{1}\!\left(\frac{\bar i_{x,200\,\mu\mathrm{s}}}{I_{\mathrm{slope}}}\right),
\qquad
x\in\{a,b,c\},
\tag{9.7}
$$

ahol $\bar i_{x,200\,\mu\mathrm{s}}$ a $200\ \mu\text{s}$-os fél vivőperiódusra átlagolt fázisáram, $\operatorname{sat}_{1}$ pedig a $\pm1$ közé telítő függvény. A MIL C-kód ezt a feszültségveszteséget a kitöltési tényezőkből végzett racionális rekonstrukcióval kompenzálja a megfigyelő bemenetén (9.3. alfejezet, 9-1. táblázat, [[13]](https://doi.org/10.1109/TPEL.2017.2783920) elve szerint), míg az indulási pólusteszt és az előszinkronizált átváltás a [[87]](https://doi.org/10.3390/electronics15163526), [[88]](https://doi.org/10.1109/TIA.2008.921418) elveket követi.

### 9.6.2. Állóhelyzeti indulás, kezdőszög-függés és dinamikus HFI-rámpák

A zárt hurkú elfogadási kiértékelés mindkét tekercsrendszer szög- és sebességkövetését a rámpa végétől számított $0{,}2\ \text{s}$ türelmi idő után értékeli:

$$
|\Delta\theta_e|\le 10{,}0^\circ,
\qquad
|\Delta\omega_e|\le 5{,}0\ \text{rad/s},
\qquad
|\Delta M|\le 1{,}5\ \text{N}\,\text{m},
\qquad
i_{\mathrm{peak}}\le 200\ \text{A}.
\tag{9.8}
$$

Itt $\Delta\theta_e=\tilde\theta_e$ a (9.5) szerinti villamos szöghiba, $\Delta\omega_e=\omega_e-\hat\omega_e$ a villamos sebességhiba (négy póluspár esetén az $5\ \text{rad/s}$-os korlát $11{,}9\ \text{min}^{-1}$-nek felel meg), $\Delta M=\bar T-T_{\mathrm{ref}}$ a munkaponti átlagnyomaték és a kérés különbsége, $i_{\mathrm{peak}}$ pedig a fázisáram-csúcsérték.

A továbbfejlesztett teljes fluxustérképes HFI-eljárással végzett állóhelyzeti próba $270^\circ$-os kezdeti rotorszögről és $0{,}1\ \text{A}$ RMS áramzaj mellett járta be a $[0\to 5\to 20]\ \text{N}\,\text{m}$ nyomatéklépcsőket (9-10. ábra (a)). Kikapcsolt térbeli felharmonikusoknál a beállt szöghiba maximuma legfeljebb $1{,}50^\circ$ volt ($1/3$ sikeres munkapont: $0$ és $20\ \text{N}\,\text{m}$-nél a villamos sebességhiba-maximum $5{,}36$, illetve $5{,}19\ \text{rad/s}$, kissé az $5{,}0\ \text{rad/s}$ korlát fölött). Három térbeli felharmonikussal $0{,}45^\circ\ldots2{,}21^\circ$ adódott, és mindhárom munkapont teljesült ($3/3$), így az $1/3$ és $3/3$ különbség a sebességkorlát küszöbhatásának tekinthető. Mivel a motormodell felharmonikustartalma is eltért, a becslő kompenzációjának önálló hatását a 9.6.6. alfejezet párosított kontrollja különíti el.

A $34$ munkapontos kis sebességű rámpasorozatban ($\pm 400\ \text{min}^{-1}$, $\pm 20\ \text{N}\,\text{m}$) harmonikusok nélkül $33/34$, három felharmonikussal $32/34$ munkapont teljesítette a (9.8) feltételeit (medián $0{,}51^\circ$, illetve $0{,}68^\circ$, max. $1{,}09^\circ$, illetve $1{,}66^\circ$), a kilencpontos dinamikus profilban $8/9$, illetve $9/9$ (utóbbinál $0{,}34^\circ$ mediánnal és $1{,}48^\circ$ maximummal, 9-10. ábra (b)–(c)). A kilencpontos profil teljes idősorait a 12-2. ábra mutatja.

![Zárt hurkú MIL-eredmények: állóhelyzeti indulás, kilencpontos profil és HFI-rámpák](<../abrak/figures/chapter9/fig_9_20_full_lut_hfi_ramps_and_polarity.png>){width=84%}

**9-10. ábra: A továbbfejlesztett teljes fluxustérképes HFI zárt hurkú MIL-validációja. (a) $270^\circ$-os kezdőszögű állóhelyzeti indulás és $0\to 5\to 20\ \text{N}\,\text{m}$ terheléslépcsők $0{,}1\ \text{A}$ áramzajban. A státuszpárok sorrendje: harmonikusok nélkül / három harmonikussal. A csillag jelzi, ha a sikertelen minősítésen belül a villamos sebességhiba meghaladta az $5\ \text{rad/s}$ korlátot. (b) A kilencpontos dinamikus profil beállt szög- és nyomatékhibái. (c) A 34-munkapontos dinamikus HFI-rámpák ($\pm 400\ \text{min}^{-1},\ \pm 20\ \text{N}\,\text{m}$) szöghibái.**

**Indulás a kezdeti rotorszög függvényében és ablációs elemzés.** A kezdeti villamos szög hatását $16$ állóhelyzeti kezdőszög ($0^\circ\ldots 330^\circ$ között $30^\circ$-onként, valamint $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$) vizsgálta $0^\circ$-os becslői kezdőszöggel, zaj nélkül (9-11. ábra, 12-6. ábra). A $135^\circ$-os kiegészítő ellenőrző pont összesített eredményét a 12.6. függelék közli. Míg a 8.3.5. alfejezet végleges ECU-változata aktív $\pm\hat d$ pólusimpulzussal és nyomatékzárral dönt (melynek próbapadi igazolását a 10.5. alfejezet adja), a MIL-sorozat a passzív, $24$ jelöltes pásztázást vizsgálta egy ezt követő ellentétes pólusú költségellenőrzéssel kiegészítve (amely a kiválasztott szögjelölt $C_\mathrm{p}<1{,}0$ és a $180^\circ$-kal elforgatott ellentétes pólus $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$ illesztési költségét veti össze, javítási jelöltként a MIL izolált másolatában, 9.3. alfejezet). Ezzel **mind a 16 kezdőszögön ($16/16$) sikeres volt az indulás** ($19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás, $0{,}34^\circ\ldots 2{,}90^\circ$ RMS/medián, $\le 3{,}27^\circ$ csúcshiba) a szöghiba ($\le 30^\circ$) és a pólus megerősítése alapján. A $20\ \text{N}\,\text{m}$-es lépcsőn ($20{,}01\ldots 21{,}92\ \text{N}\,\text{m}$ átlagnyomaték) a referencia-generátor állandó paraméteres MTPA-közelítése ((5.89), 5-1. táblázat) és a nemlineáris, felharmonikusos fluxusmodell különbsége miatt az eltérés öt szögön ($45^\circ$, $60^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) meghaladja a (9.8) szerinti $1{,}5\ \text{N}\,\text{m}$-t (legfeljebb $1{,}92\ \text{N}\,\text{m}$), ezért a $16/16$ a pólus- és szögkövetésre vonatkozik. Az ablációs vizsgálat (9-11. ábra piros keresztjei, 12-6. ábra) szerint a pásztázás utáni $\pm 90^\circ$-os tengely-visszahajtás önmagában a $90^\circ\ldots 240^\circ$ tartomány hét szögét a fordított pólusra helyezi ($9/16$), míg a $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$ összevetés $3\ \text{ms}$-nál a valós északi pólusra fordítja a becslést (a próbapadi $48/48$ hidegindítási eredmény külön kísérlet az aktív pólusimpulzussal, 10.5. alfejezet).

![Az állóhelyzeti indulás sikeressége a rotor kezdeti villamos szöge szerint](<../abrak/figures/chapter9/fig_9_21_startup_angle_sweep.png>){width=90%}

**9-11. ábra: A beállt szöghiba maximuma az első tekercsrendszeren a rotor kezdeti villamos szöge függvényében (állóhelyzet, becslői kezdőszög $0^\circ$, áramzaj nélkül). A kék kör a továbbfejlesztett becslőt ($16/16$ sikeres indulás, $\le 3{,}27^\circ$), a piros kereszt a költségellenőrzés nélküli ablációs változatot ($90^\circ\ldots 240^\circ$ között sikertelen) jelöli. A második tekercsrendszer azonos eredményt adott.**

### 9.6.3. HFI–SMO átváltási profilok és nagy szöglökésből való helyreállás

A középponti Super-Twisting SMO és a hiszterézises koordinátor együttműködését három vizsgálat értékeli (9-12–9-13. ábra):

1. **Gyors HFI $\to$ SMO átváltás $270^\circ$-os indulási szögről:** a $[0\ \text{min}^{-1},\ 0\ \text{N}\,\text{m}\to 0\ \text{min}^{-1},\ 5\ \text{N}\,\text{m}\to 600\ \text{min}^{-1},\ 0\ \text{N}\,\text{m}]$ profil munkaponti csúcshibája az első tekercsrendszeren harmonikusok nélkül legfeljebb $3{,}63^\circ$, három harmonikussal $3{,}95^\circ$ volt (9-12. ábra (a)). Az indítás engedése utáni tranziens ablak csúcshibája két külön esetben adódott: harmonikusok nélkül $5{,}45^\circ$, három harmonikussal $30{,}45^\circ$. Utóbbi esetben az $0^\circ \to 270^\circ$-os kezdeti tengelybefogás során jelentkező pillanatnyi csúcs kismértékben meghaladta a $30^\circ$-os elfogadási küszöböt, majd a behúzás után a teljes rámpa és az átváltás alatt $4^\circ$ alatt maradt (a 3. pont zavarelhárítási profilja ettől független vizsgálat).
2. **Számítási idő (9-12. ábra (b)):** a kísérletsorozat a szimulációs motormodell gyorsítótárazott keresőtábla-kiértékelésének PC-s futásidő-csökkenését is rögzítette, amely három harmonikussal $100{,}01\ \text{ms}$-ról $29{,}12\ \text{ms}$-ra, harmonikusok nélkül $15{,}53\ \text{ms}$-ról $7{,}75\ \text{ms}$-ra mérséklődött (ez a szimulátor modelloldali gyorsítását, nem a 10.4. alfejezet célhardveres ECU-futásidejét jellemzi).
3. **Zavarelhárítási profil ($15$ munkapont, $9$ zavareset: $6$ db $\pm 90^\circ$-os szöglökés és $3$ vivőkimaradás):** három térbeli felharmonikussal mind a $15$ munkapont és mind a $18$ tekercsrendszer-esemény teljesült ($15{,}6\ldots 127{,}4\ \text{ms}$ újrazárási idő, $0{,}04^\circ\ldots 0{,}82^\circ$ elengedési hiba, 9-13. ábra (a)–(b)), míg harmonikusok nélkül csak $3/15$ munkapont. A $34$ pontos rámpákon a kompenzáció nem javított, így hatása profilfüggő.

![A továbbfejlesztett hibrid HFI–SMO becslő átváltási és futásidő-eredményei](<../abrak/figures/chapter9/fig_9_21_handover_and_evaluation_time_compact.png>){width=82%}

**9-12. ábra: A továbbfejlesztett hibrid HFI–SMO architektúra MIL-vizsgálata. (a) A $270^\circ$-os indulási szögről végzett HFI $\to$ SMO rámpa beállt szöghibái. (b) A szimulációs futás számítógépes számítási ideje (a célhardveres végrehajtási időt a 10.4. alfejezet vizsgálja).**

![Terhelt ±90°-os szöglökésből való helyreállás és pólusmegtartás](<../abrak/figures/chapter9/fig_9_22_full_lut_recovery_and_clean_current.png>){width=82%}

**9-13. ábra: Zavarelhárítási MIL-vizsgálat. (a) A kilenc zavareset újrazárási ideje (bal tengely, ms) és szöghibája (jobb tengely, fok) az első tekercsrendszeren. (b) A 15 munkapont szöghibája. (c) Az (a) panel sikeres futásaitól elkülönített, sikertelen diagnosztikai futás teljes mintasorozata történeti állapotkódokkal (az aktuális koordinátor-állapotokat a 8-1. táblázat rögzíti).**

### 9.6.4. Paraméter-érzékenységi és robusztussági vizsgálat

A tekercshőmérséklet, a mágneses szórás, a tápfeszültség és a mérőlánc hatását a névleges eset mellett nyolc perturbációs forgatókönyv (összesen kilenc eset) vizsgálta névleges becslő mellett: $R_{s,\mathrm{plant}}\in\{0{,}7;\ 1{,}3\}R_s$, az összes ($15$ db) fluxus- és induktivitástábla $\times 0{,}9$ és $\times 1{,}1$ skálázása, $U_{\mathrm{DC}}\in\{24;\ 32\}\ \text{V}$, $\sigma_i=0{,}1\ \text{A}$ áramzaj, valamint négyszeres analóg-digitális átalakítói (ADC) kvantálási lépésköz. A kilenc forgatókönyvet állóhelyzeti HFI ($0\to 20\ \text{N}\,\text{m}$) és terhelt HFI $\to$ SMO átváltási ($0\to 600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$) üzemben lefuttatva a $18$ zárt hurkú teszt eredményét a 9-14. ábra (a) és a 9-5. táblázat foglalja össze.

A holtidő-feszültségesést a (9.7) modell adja, kompenzációja a szabályozó C-kódjában van, így az eredmények ideálisan kompenzált holtidőre vonatkoznak. A holtidő-kompenzált futásokban a $18$ futásból $16$-ban a beállt szöghiba RMS-értéke $2{,}5^\circ$ alatt maradt. A $\boldsymbol\lambda,\mathbf L\times 0{,}9$ és $\times 1{,}1$ esetben a HFI beállt RMS-hibája $1{,}149^\circ$ és $1{,}302^\circ$ volt, a maximális nyomatékhiba azonban $1{,}693$ és $2{,}343\ \text{N}\,\text{m}$, vagyis mindkettő meghaladja a (9.8) szerinti $1{,}5\ \text{N}\,\text{m}$-es korlátot. Az SMO-ág RMS-hibája $2{,}437^\circ$ és $1{,}447^\circ$ volt. A $4\times$ durvább ADC-kvantálás mindkét üzemben követésvesztést okozott ($45{,}5\%$ és $53{,}5\%$ mintaarány $30^\circ$ felett). A holtidő-kompenzáció előtti szoftververzión (9-14. ábra (b), 12.8. függelék, 12-14. táblázat) a $\times 0{,}9$ eltérés még $39{,}7^\circ$ (HFI) és $73{,}9^\circ$ (SMO) RMS-szöghibát adott. Ez nem kontrollált összevetés, csak ablációs jelzés: a javulás okát a kompenzáció és a többi módosítás között nem választották szét, így a $-10\%$-os fluxuseltérés szoftververzió-függő határeset.

![Robusztussági hőtérkép a két szoftverállapoton és fluxusskála-összevetés](<../abrak/figures/chapter9/fig_9_perturbation_matrix.png>)

**9-14. ábra: A teljes fluxustérképes becslő robusztussági vizsgálata. (a) Beállt villamos RMS-szöghiba kilenc perturbációra, a két próbaüzemben és mindkét szoftverállapoton. A kék árnyalatok félfokos sávokat, a vörös háttér a legalább $2{,}5^\circ$-os értékeket jelöli. (b) A fluxus- és induktivitásskálázás három esetének összevetése. Az aktuális és a korábbi változat eltérő szoftverállapotot jelöl.**

**9-5. táblázat: A kilenc forgatókönyvből álló paraméter-perturbációs vizsgálat részletes eredményei az aktuális MIL-kódállapoton. A két tekercsrendszer értékei azonosak.**

| Profil | Perturbáció | Beállt RMS [°] | Beállt max. [°] | Tranziens RMS [°] | Max. $\Delta M$ [N m] | Max. $\Delta n$ [min⁻¹] | $\lvert\Delta\theta_e\rvert>30^\circ$ [%] |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **HFI (0 min⁻¹, 20 N m)** | Névleges eset | 1,100 | 1,574 | 1,488 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,814 | 1,253 | 1,371 | 0,345 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,066 | 1,508 | 1,561 | 0,356 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ ($-10\%$) | 1,149 | 1,934 | 1,693 | 1,693 | 2,94 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ ($+10\%$) | 1,302 | 1,862 | 1,592 | 2,343 | 3,58 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{DC}}=24\ \text{V}$ | 0,819 | 1,301 | 1,363 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{DC}}=32\ \text{V}$ | 1,067 | 1,532 | 1,551 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,018 | 2,040 | 1,454 | 0,351 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $4\times$ ADC-kvantálás | **46,500** | **111,435** | 81,792 | 20,000 | 0,00 | **45,5** |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Névleges eset | 1,270 | 1,566 | 1,481 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,979 | 1,302 | 1,269 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 1,260 | 1,506 | 1,497 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 0{,}9$ ($-10\%$) | 2,437 | 3,623 | 2,454 | 0,666 | 1,39 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $(\boldsymbol\lambda_{dq},\mathbf L_{dq})\times 1{,}1$ ($+10\%$) | 1,447 | 1,903 | 1,514 | 1,430 | 1,71 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{DC}}=24\ \text{V}$ | 0,987 | 1,319 | 1,228 | 0,390 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{DC}}=32\ \text{V}$ | 1,331 | 1,828 | 1,510 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 1,215 | 2,627 | 1,474 | 0,389 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $4\times$ ADC-kvantálás | **91,468** | **179,998** | 71,815 | 18,712 | 1,22 | **53,5** |

### 9.6.5. A kiinduló és a továbbfejlesztett eljárás MIL-összevetése

A kiinduló és a továbbfejlesztett becslő MIL-vizsgálatainak eredményeit a 9-6. táblázat foglalja össze. Mivel a szimulációs környezet a C-kód korábbi ágait (passzív jelöltpásztázást, valamint a 9.6.6. alfejezet diagnosztikájában harmonikus és Euler-integrátoros SMO-változatot, 9-1. táblázat) futtatta, a 8.3.5. és 8.4. alfejezet végleges, aktív pólusimpulzusos és harmonikusmentes Cayley-forgatású ECU-változatát közvetlenül a 10. fejezet próbapadi mérései ellenőrzik.

**9-6. táblázat: A kiinduló (7. fejezet) és a továbbfejlesztett teljes fluxustérképes (8. fejezet) helyzetbecslő MIL-eredményeinek összehasonlítása. A két oszlop eltérő vizsgálati mátrixok párosítás nélküli összevetése.**

| Vizsgálati szempont / mutató | Kiinduló hibrid becslő (9.4–9.5. alfejezet) | Továbbfejlesztett teljes fluxustérképes becslő (9.6. alfejezet) | Megjegyzés / Várható ok (ablációval nem igazolt) |
|:---|:---:|:---:|:---|
| **Vizsgálati mátrix** | $111$ munkaponti és átváltási próbapár ($45$ HFI, $54$ SMO, $12$ átváltás) és $8$ profil ($119$ eset), ebből $95$ végigfutott zárt hurkú állandósult pont ($84$ terhelt) | $3$ zajos pont, $9$ dinamikus pont, $34$ HFI-rámpa, $15$ zavarelhárítási munkapont ($18$ tekercsrendszer-esemény), $18$ perturbációs futás | Külön kísérletek, eltérő trajektóriák és pontkészletek |
| **HFI $180^\circ$-os polaritáshiba** | $18 / 45$ nyílt hurkú pont | Állóhelyzeti kezdőszög-sorozat ($16$ szög): **$16/16$ sikeres** ($\le 3{,}27^\circ$ csúcshiba, $19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás). Zajos terhelési sorozat három felharmonikussal: $3/3$ pont teljesült | MIL: $24$ jelöltes pásztázás + $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$ költségellenőrzés (javítási jelölt). ECU: $16$ ciklusos $\pm\hat d$ impulzus, indulási nyomatékzár és $\eta_{\mathrm{pol}}$ energiaarány, a MIL-ben nincs |
| **Zárt hurkú ellentétes nyomatékirány** | $29 / 84$ terhelt pont | A 84 pontos mátrix nem futott, a vizsgált terhelt futásokon ($0/16$ kezdőszög $20\ \text{N}\,\text{m}$-en, $0/34$ rámpa, $0/9$ dinamikus pont, $0/16$ nem-ADC perturbáció) $0$ esetben fordult elő. Rácsfüggő, nem párosított darabszámok, felső korlát nem adható | A kiinduló nevező és a teljes fluxustérképes vizsgálatsorozatok pontkészlete eltér |
| **Nagy zárt hurkú szöghiba és numerikus leállás** | A $95$ végigfutott HFI- és SMO-pontból $29$-ben az RMS-szöghiba meghaladta a $90^\circ$-ot. Négy HFI-próba numerikusan leállt. | — | A kiinduló munkaponti rács összesítése. |
| **HFI-rámpa elfogadás (34 pont)** | — | $33/34$ felharmonikusok nélkül, $32/34$ három felharmonikussal. Medián szöghiba rendre $0{,}51^\circ$ és $0{,}68^\circ$ | Teljes $\mathbf L(\mathbf i_{dq})$ induktivitásmátrix + skálafüggetlen $s_\pm$ illesztés |
| **Álló/kis sebességű terhelt HFI szöghiba** | medián RMS $2{,}66^\circ$ (a $40$ terhelt HFI-mátrixfutás mediánja) | kilencpontos dinamikus profil: medián $0{,}34^\circ$, max. $1{,}48^\circ$ | Kereszttelítődés ($L_{dq}$) és közös középszögű hatodik harmonikus korrekció a prediktorban |
| **Nagy sebességű SMO RMS-szöghiba** | $0{,}383^\circ\ldots 13{,}838^\circ$ (nyílt hurkú, teljes SMO-rács, több sebesség) | $0{,}979^\circ\ldots 2{,}437^\circ$ (a perturbációs vizsgálat nyolc, nem ADC-kvantálásos esete, csak $600\ \text{min}^{-1}$), a két tartomány eltérő alapú | Középponti keresőtábla $\mathbf v(\theta_c)$, aluláteresztő szűrő elhagyása, Cayley-forgatás |
| **Zavarelhárítás: szöglökés és vivőkimaradás** | Nem futtatva (a kiinduló becslő nem támogatja) | Három felharmonikussal $15/15$ munkapont, $9/9$ esemény, $18/18$ tekercsrendszer-esemény, $15{,}6\ldots127{,}4\ \text{ms}$ újrazárás. Felharmonikusok nélkül $3/15$ munkapont | $>30^\circ$ ugrásvédelem + szabályozói koordinátakeret-váltás |
| **Paraméter-perturbáció (18 futás)** | Nem futtatva | $16/18$ futás $\mathrm{RMS}<2{,}5^\circ$. A $\boldsymbol\lambda\times 0{,}9$ esetben $1{,}15^\circ$ (HFI) és $2{,}44^\circ$ (SMO). A $4\times$ ADC-kvantálás követésvesztést okozott | A $\pm10\%$-os torzításnál az ADC-kvantálási futásokon kívüli $16$ futásban nem lépett fel pólusvesztés, de a $\times 1{,}1$ HFI-eset nyomatékhibája $2{,}343\ \text{N}\,\text{m}$ ($>1{,}5\ \text{N}\,\text{m}$), a $4\times$ ADC-kvantálás pedig követésvesztést okoz. Szoftververzió-függő |
| **$120^\circ/\text{s}$-os parkolási profil** | Zárt hurkú RMS-szöghiba $4{,}56^\circ$, nyomatékkövetési RMS-hiba $1{,}439\ \text{N}\,\text{m}$ (9.5.3. alfejezet) | RMS-szöghiba $1{,}017^\circ$, átlagos abszolút nyomatékhiba $0{,}482\ \text{N}\,\text{m}$ (9.6.6. alfejezet) | Eltérő motormodell, ablak és nyomatékmutató, csak tájékoztató összevetés |

### 9.6.6. A mágneses modell és a becslő részfolyamatainak párosított vizsgálata

A helyzetbecslés és a nyomatékképzés modellhibájának elkülönítésére párosított kontrollvizsgálatok készültek Hermite-interpolációs mágneses motormodellel ($10\ \mu\text{s}$ motorlépésköz, $100\ \mu\text{s}$ szabályozási periódus, $5\ \text{V}$ HFI, $0^\circ$ kezdeti szög, nulla áramzaj). A szimulációs SMO itt harmonikus modellt is használ, ezért eredményei nem vihetők át közvetlenül a 8. fejezet átlagos táblára épülő ECU-SMO-jára.

**A fluxustábla-eltérés hatása.** Az állóhelyzeti HFI ($0\to20\ \text{N}\,\text{m}$) és a hibrid ($(0,0)\to(0,20)\to(800,20)\to(1400,20)\to(0,0)$) profilon ($0{,}8\ \text{s}$ munkaponthossz, $0{,}25\ \text{s}$ rámpa, utolsó $0{,}15\ \text{s}$ kiértékelési ablak) csak a fizikai motor tábláinak skálája változott névleges becslő mellett (9-15. ábra).

![A fluxusmodell skálázásának hatása a villamos szög- és nyomatékhibára](<../abrak/figures/chapter9/fig_9_flux_model_error_comparison.png>)

**9-15. ábra: A párosított fluxusmodell-eltérítési vizsgálat munkaponti eredményei $20\ \text{N}\,\text{m}$ nyomatékkérésnél. A motorskála a fizikai motormodell tábláira vonatkozik. A nyomatékhiba a $10\ \mu\text{s}$-os időalapon számított átlagos össznyomaték abszolút eltérése a kéréstől. A vörös szaggatott vonal az $1{,}5\ \text{N}\,\text{m}$-es határt jelöli.**

A munkaponti minősítés ($\le 1{,}5\ \text{N}\,\text{m}$ átlagos nyomatékhiba, $\le 15\ \text{min}^{-1}$ fordulatszám-hiba) a névleges és a $0{,}95$-ös HFI-esetben teljesült. A $0{,}90$-es HFI- és hibrid eset első sikertelen pontja az $[1{,}45;1{,}60]\ \text{s}$ ablak $20\ \text{N}\,\text{m}$-es kérése: a fizikai átlag $18{,}2314\ \text{N}\,\text{m}$, az eltérés $1{,}7686\ \text{N}\,\text{m}$ (mivel a fizikai motor fluxustáblái $0{,}90$-szeresre vannak skálázva, míg a referencia-generátor a névleges fluxushoz tartozó áramot adja ki, az (5.65) mágneses nyomaték arányosan csökken). A helyes pólusazonosítás és az alacsony szöghiba ($\theta_{\mathrm{RMS}}=0{,}355^\circ$) mellett jelentkező nyomatékhiba a mágneses modell eltérését jelzi. A kisebb szöghiba tehát önmagában nem biztosít pontosabb nyomatékképzést. A hibrid profil $0{,}90$-es skálájának sikertelen minősítését a $(0;20)$ pont okozza. A hibrid $5{,}9^\circ$ körüli RMS-szöghibája és a 9.6.4. alfejezet SMO-ágának $2{,}437^\circ$ értéke eltérő üzemállapotban és táblakészleten adódott, ezért nem hasonlítható össze. A névleges és a $0{,}90$-es hibrid eset teljes szöghiba-idősorát, szűrt HFI-költségét és állapotváltásait a 9-16. ábra mutatja.

![Fluxusmodell-eltérés hatása](<../abrak/figures/chapter9/fig_9_24_current_paired_diagnostics_linked_zoom.png>)

**9-16. ábra: (a) A névleges és a $0{,}90$-es motorfluxusú hibrid eset teljes szöghiba-idősora az első tekercsrendszeren. Az árnyékolt sáv a (b) és (c) panel közös időablakát jelöli. (b) A szűrt HFI-költség az első újrazárás környezetében, logaritmikus skálán. (c) A hozzá tartozó állapotváltás. A nagyított panelek időtengelyének nullpontja a névleges futás első helyreállítási állapotba lépése. A részlet időbeli felbontása $100\ \mu\text{s}$. Az állapotkódok a vizsgált szimulációs megvalósítást jelölik, nem a 8-1. táblázat ECU-koordinátorának számait.**

**A becslő hatodik harmonikus korrekciójának elkülönítése.** A névleges hibrid futás zárt hurkú kontrolljában csak az SMO hatodik felharmonikus tagja kapcsolódott ki, változatlan motorharmonikusok ($\mathcal H=\{2,4,6\}$) mellett (9-7. táblázat).

**9-7. táblázat: A szimulációs SMO hatodik harmonikus korrekciójának párosított kontrollja, $20\ \text{N}\,\text{m}$ kérésnél. Az amplitúdó villamos fokban értendő, nem csúcstól csúcsig számított érték.**

| Fordulatszám [min⁻¹] | 6. harmonikus korrekció ki [°] | 6. harmonikus korrekció be [°] | Amplitúdócsökkenés [%] | Teljes szög-RMS, ki / be [°] |
|---:|---:|---:|---:|---:|
| 800 | 0,6645 | 0,1378 | 79,26 | 1,212 / 0,695 |
| 1400 | 0,3825 | 0,0649 | 83,03 | 0,960 / 0,833 |

A két mozgó pontban a teljes szög-RMS is csökkent, az átlagos nyomatékhiba eltérése viszont csak $0{,}0065$, illetve $0{,}0060\ \text{N}\,\text{m}$ volt.

**Azonos kért munkapontú ellenőrzés.** A kiinduló terhelt mátrix (9.5.2. alfejezet) és a fenti párosított profil közös $0\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$ HFI-munkapontja azonos kérés melletti leíró összevetést ad (9-8. táblázat). A kiinduló futásban a nyomaték iránya végig ellentétes volt a kéréssel, az új profil beállt ablakában az átlagos nyomaték előjele helyes. Az új HFI- és hibrid profil azonos kezdeti szakasza ugyanazokat az értékeket adta, ez nem két független ismétlés.

**9-8. táblázat: Leíró összevetés azonos kért munkaponton. A szög-RMS az első tekercsrendszer villamos szöghibája, a nyomaték a teljes hajtás átlaga.**

| Változat | Kiértékelési ablak [s] | Szög-RMS [°] | Átlagos össznyomaték [N m] | Az átlagos nyomaték iránya |
|---|---|---:|---:|---|
| Kiinduló, zárt hurkú HFI | 0,40–0,50 | 106,287 | -13,879 | Ellentétes |
| Fejlesztett, a HFI- és hibrid profil közös szakasza | 1,45–1,60 | 0,592 | 20,148 | Helyes |

A kiinduló futás állandó munkapontja $0{,}5\ \text{s}$ hosszú, az új profil $0{,}8\ \text{s}$-os lépcsőhöz $0{,}25\ \text{s}$ felfutást használ. A gerjesztéstörténet, az értékelési ablak és a szoftver-/modellsorozat eltér, ezért a táblázat azonos kért munkapontú, leíró ellenőrzés, nem kontrollált javulási becslés. A nyomaték négyzetes hibájának eltérő mintavételezésű mutatóiból nem képezhető közvetlen összehasonlítás, és az egyetlen közös pont eredménye nem általánosítható a teljes $84$ pontos terhelt mátrixra.

**A numerikus áramválasz-prediktor és a dinamikus referenciajel követése.** Az Euler- és a negyedrendű Runge–Kutta- (RK4) alapú prediktor összevont HFI szög-RMS-e $1{,}557^\circ$, illetve $1{,}173^\circ$ lett, a különbség munkapontfüggő. A $120^\circ/\text{s}$-os parkolási profil első $1{,}6\ \text{s}$-ának $[0{,}2;\ 1{,}6]\ \text{s}$-os kiértékelési ablakában a szög-RMS $1{,}017^\circ$, az átlagos abszolút nyomatékhiba $0{,}482\ \text{N}\,\text{m}$ volt. Az eredmény nem mért feszültség- és áramjelek megfigyelőalapú újrafeldolgozása, és nem próbapadi eredmény. A reprodukcióhoz szükséges beállításokat a 12.2. függelék rögzíti.

## 9.7. Összegzés és próbapadi folytatás

A MIL-vizsgálat fő eredményei:

1. **A kiinduló eljárás igazolt korlátai (9.4–9.5. alfejezet, 9-4. táblázat):** a $45$ nyílt hurkú HFI-próbából $18$-ban ($40{,}0\%$) a rögzített próbatengelyű, $52\ \text{ms}$-os teszt alatti rotormozgás és az LF-inverztábla határtúllépése miatt közel félfordulatos polaritáshiba alakult ki (amelyet a $2\theta$-SMO is átvett). Nagy terhelésen ($\lvert T\rvert\ge 10\ \text{N}\,\text{m}$) a nyílt hurokban helyes pólusú $27$ HFI-pontból $19$ zárt hurokban összeomlott ($\pm 20\ \text{N}\,\text{m}$-en $10/10$, köztük a $4$ numerikus leállás, mert $L_{qq}<L_{dd}$ mellett $k_H$ előjelet vált). Az SMO-ágban az üresjárati $\omega_e T_s$-arányos fáziskésés mellett a $48$ terhelt pontból $10$ motoros negyedbeli nyomatékmegfordulás lépett fel ($10/24$ motoros vs. $0/24$ generátoros pont, összesen $29/84$ zárt hurkú nyomatékfordulás), a terhelt átváltási rámpákon pedig mind a $8/8$ zárt hurkú futás működésképtelenné vált, közvetlenül alátámasztva a 8. fejezet szerkezeti fejlesztéseit.
2. **A teljes fluxustérképes eljárás zárt hurkú eredményei (9.6. alfejezet):** a közös harmonikus fluxusmodellen a becslő a zajos terhelési sorozat ($3/3$), a kilencpontos dinamikus profil ($9/9$) és a $34$ HFI-rámpa ($32/34$) próbáin teljesített, az állóhelyzeti indulás pedig a $24$ jelöltes pásztázással és a $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$ költségellenőrzéssel mind a $16$ kezdőszögön ($16/16$, nélküle $9/16$, 9.6.2. alfejezet és 12.6. függelék) sikeres volt.
3. **Zavarelhárítás és paraméter-érzékenység:** három felharmonikussal a becslő mind a $15$ zavarelhárítási munkapontban helyreállította a követést, $15{,}6\ldots127{,}4\ \text{ms}$ újrazárási idővel. A $18$ paraméter-eltérítési futásból $16$-ban a beállt szöghiba $2{,}5^\circ$ RMS alatt maradt. A négyszer durvább ADC-kvantálás viszont mindkét vizsgált üzemmódban követésvesztést okozott (9.6.4. alfejezet). A párosított kontrollokban a motor fluxustáblájának $0{,}90$-es skálázása mellett a HFI szögkövetése megmaradt, de az átlagos abszolút nyomatékhiba $1{,}769\ \text{N}\,\text{m}$ lett. A hatodik harmonikus korrekciója $800$ és $1400\ \text{min}^{-1}$ fordulatszámon rendre $79{,}26\%$-kal és $83{,}03\%$-kal csökkentette a szöghiba hatodik harmonikusának amplitúdóját (9.6.6. alfejezet).
4. **A vizsgálatok terjedelme és folytatása:** a párosított kontrollok hozzáadott áramzaj nélkül készültek, a zaj hatását a külön, háromfutásos terhelési sorozat vizsgálta. A további szimulációk feladata az új becslő ellenőrzése a kiinduló $84$ terhelt munkaponton, az egyes algoritmuselemek hatásának külön vizsgálata, valamint a zajos próbák ismétlése több zajsorozattal és együttes paramétereltérésekkel.

A 10. fejezet az eljárás kéttekercselésű próbapadi és Infineon AURIX TriCore TC36x mikrokontrolleres validációját mutatja be.

---

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu és W. Kong: „Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”. *IEEE Transactions on Power Electronics*, 33(10), 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli és A. Vagati: „Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”. *IEEE Transactions on Industry Applications*, 42(6), 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[26]](https://doi.org/10.1109/63.486169)** J.-W. Choi és S.-K. Sul: „Inverter output voltage synthesis using novel dead time compensation”. *IEEE Transactions on Power Electronics*, 11(2), 221–227, 1996, doi: [10.1109/63.486169](https://doi.org/10.1109/63.486169).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarron és R. D. Lorenz: „Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”. *IEEE Transactions on Industry Applications*, 41(2), 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard és E. A. Lomonova: „Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”. *IEEE Transactions on Magnetics*, 44(10), 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu és S. Vazquez: „Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”. *Electronics*, 15(16), 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).
* **[[88]](https://doi.org/10.1109/TIA.2008.921418)** J. Holtz: „Acquisition of Position Error and Magnet Polarity for Sensorless Control of PM Synchronous Machines”. *IEEE Transactions on Industry Applications*, 44(4), 1172–1180, 2008, doi: [10.1109/TIA.2008.921418](https://doi.org/10.1109/TIA.2008.921418).
