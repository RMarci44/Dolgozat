# 9. Szimulációs modellezés és MIL vizsgálatok

Az 5–6. fejezet a motor mágneses leírását és a mezőorientált szabályozást (FOC), a 7–8. fejezet pedig a kiinduló és a teljes fluxustérképes hibrid helyzetbecslőt vezette le. A becslő nagyfrekvenciás feszültséginjektálásos (HFI) és csúszómód megfigyelős (SMO) ágat kombinál. E fejezet azt vizsgálja, hogyan működik együtt a motor, a szabályozás és a becslő a többsebességű modell a hurokban (MIL) szimulációban.

## 9.1. A szimuláció szerepe és a teljes hajtáskörnyezet

### 9.1.1. Vizsgálati cél és a saját fejlesztés határa

A szenzor nélküli hajtásban a becsült rotorhelyzet határozza meg az áramok és feszültségek koordináta-transzformációját, így a becslési hiba az áramszabályozáson keresztül visszahat a következő árammintákra.

A kiinduló környezet tartalmazta az aktív terheléses hajtásmodellt, az 5. fejezet szerinti referencia-generátort és a C-alapú motorvezérlő illesztését. A saját fejlesztés a 7–8. fejezet helyzetbecslőinek beépítésére, a 6. fejezet mérési tábláit használó motorreprezentációkra és a belső állapotok naplózására irányult.

### 9.1.2. A teljes jelút

A felső szintű szimulációs modell a fizikai próbapadot képezi le: a vizsgált elektromos szervokormány (EPS) hajtása nyomatékszabályozott üzemben dolgozik, a közös tengelyre kapcsolt terhelőgépet sebességszabályozott aktív mechanikai terhelés helyettesíti. A referencia-generátor a nyomatékkérésből állítja elő az áramreferenciákat, a C-alapú FOC a mért áramokból és a visszacsatolt rotorhelyzetből számítja a feszültségparancsot, a moduláció és az invertermodell pedig a kapocsfeszültségeket.

A nyomatékkérés az áramszabályozást vezérli, míg az előírt fordulatszámot az aktív terhelés diszkrét arányos–integráló–differenciáló (PID) szabályozója kényszeríti ki, ezért az aktív terhelés akkor is az előírt fordulatszám közelében tartja a tengelyt, ha a motor hibás becsült szög miatt ellentétes irányú nyomatékot fejt ki.

A redundáns EPS-motor két háromfázisú tekercsrendszere közös forgórészhez kapcsolódik, és külön szabályozási, illetve inverterágon a nyomatékkérés felét-felét állítja elő. A vizsgált össznyomaték a két tekercsrendszer együttes elektromágneses nyomatéka (9-1. ábra).

![A kéttekercselésű hajtás és az aktív mechanikai terhelés](<../abrak/figures/chapter9/fig_9_1_mil_dual_winding_architecture.png>)

**9-1. ábra: A kéttekercselésű EPS MIL-környezet fő jelútja és aktív mechanikai terhelése. Saját elvi ábra a tényleges Simulink-modell hierarchiája és kapcsolatai alapján.**

### 9.1.3. Inverter, mérési jelek és visszacsatolás

A 7.5. és 7.7. alfejezetben bemutatott feszültségmodell-eltérés miatt a szimulációban külön szerepel a szabályozó feszültségparancsa és az inverter kimeneti feszültsége. Az átlagolt invertermodell a közbenső köri $U_{\mathrm{DC}}$ egyenfeszültségből és az egy szabályozási periódussal ($T_{ctrl}$) késleltetett $d_x\in[0;1]$ ($x\in\{a,b,c\}$) fázisonkénti kitöltési tényezőből számítja a felezőponthoz viszonyított feszültséget:

$$
u_{x,k}
=\bigl(d_{x,k-1}-0{,}5\bigr)\,U_{\mathrm{DC}},
\qquad x\in\{a,b,c\}.
\tag{9.1}
$$

A kiinduló vizsgálat az inverterlinearizációt ideálisnak tekinti, míg a 9.6.1. alfejezet külön holtidő-modellt vezet be. A mérési jelút áram- és szögkvantálást, áramkorlátozást és zajforrásokat tartalmaz (9.4.4. alfejezet).

## 9.2. A motor szimulációs modellváltozatai

A 9-2. ábra a három modellváltozatot szemlélteti a mágneses leírás és az áramrekonstrukció összevetésével.

![A három motorreprezentáció elvi összevetése](<../abrak/figures/chapter9/fig_9_2_motor_model_representations.png>)

**9-2. ábra: A paraméteres motor, a külön kis- és nagyfrekvenciás leírás és a közös harmonikus fluxusmodell elvi összevetése. Saját ábra az azonosított modellváltozatok és mérési adatforrások alapján.**

### 9.2.1. A paraméteres kiinduló motor

Az (5.26) feszültségegyenletet az (5.17) szerint a forgó rendszerbe transzformálva $\dot{\boldsymbol\lambda}_{dq}=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq}$ adódik, amelyet a szimuláció a fluxusállapot frissítéséhez integrál. Az örökölt környezet állandó $L_d, L_q$ induktivitásokra, $R_s$ állórész-ellenállásra és $\Psi_{\mathrm{PM}}$ permanensmágnes-fluxusra épült (5.1.3. alfejezet):

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
i_d=\frac{\lambda_d-\Psi_{\mathrm{PM}}}{L_d},
\qquad
i_q=\frac{\lambda_q}{L_q}.
\tag{9.2}
$$

Az állandó paraméteres leírás csak az ideális alapdinamikát adja vissza, a főfluxus-telítődés, a kereszttelítődés és a főtengely-elfordulás vizsgálatához mérési felületekre épülő motormodell szükséges.

### 9.2.2. Külön kis- és nagyfrekvenciás modellág

A második motorreprezentáció az alapharmonikus (LF) viselkedést és a nagyfrekvenciás (HF) injektálási választ két párhuzamos ágra bontja (9-2. ábra, részletesebben 12-1. ábra). Az $\mathbf u_{dq}$ kapocsfeszültséget egy $\omega_c=2\pi\cdot 500\ \text{rad/s}$ sarokfrekvenciájú elsőrendű szűrőpár választja szét $\mathbf u_{dq}^{\mathrm{LF}}$ és $\mathbf u_{dq}^{\mathrm{HF}}=\mathbf u_{dq}-\mathbf u_{dq}^{\mathrm{LF}}$ összetevőre. Az LF-ág a fluxusállapotból kétdimenziós inverz táblákkal ($\mathbf g_{\mathrm{LF}}$) számítja az alapharmonikus áramot, a HF-ág pedig az $1850\ \text{Hz}$-en mért szimmetrikus $\mathbf L_{dq}^{\mathrm{HF}}(\mathbf i_{dq}^{\mathrm{LF}})$ differenciális induktivitásmátrixból a nagyfrekvenciás áramválaszt (a mérési frekvencia eltér a $2{,}5\ \text{kHz}$-es injektálási frekvenciától, a frekvenciafüggést a MIL nem vizsgálja): A kisfrekvenciás állapot az (5.26) forgó rendszerű alakját követi. A nagyfrekvenciás ághoz az (5.48) gerjesztett és gerjesztés nélküli egyenletének különbségéből az induktív és az ohmos tag marad, a sebességfüggő tag injektálás okozta változása elhanyagolható közelítésként. Ez az (5.84) impulzusválaszának ellenállást is figyelembe vevő megfelelője.

$$
\begin{aligned}
\dot{\boldsymbol\lambda}_{dq}^{\mathrm{LF}}
&=\mathbf u_{dq}^{\mathrm{LF}}-R_s\mathbf i_{dq}^{\mathrm{LF}}-\omega_e\mathbf J\boldsymbol\lambda_{dq}^{\mathrm{LF}}, &
\mathbf i_{dq}^{\mathrm{LF}}
&=\mathbf g_{\mathrm{LF}}\!\left(\boldsymbol\lambda_{dq}^{\mathrm{LF}}\right),\\[4pt]
\frac{\mathrm d\mathbf i_{dq}^{\mathrm{HF}}}{\mathrm dt}
&=\left[\mathbf L_{dq}^{\mathrm{HF}}\!\left(\mathbf i_{dq}^{\mathrm{LF}}\right)\right]^{-1}
\!\left(\mathbf u_{dq}^{\mathrm{HF}}-R_s\mathbf i_{dq}^{\mathrm{HF}}\right), &
\mathbf i_{dq}
&=\mathbf i_{dq}^{\mathrm{LF}}+\mathbf i_{dq}^{\mathrm{HF}}.
\end{aligned}
\tag{9.3}
$$

Mindkét táblacsalád a $12\times 21$-es áramrácson ($i_d \in [-200; +20]\ \text{A}$, $i_q \in [-200; +200]\ \text{A}$) szerepel, eltérő mérési maszkkal és interpolációval.

### 9.2.3. Közös fluxusállapotú, harmonikus motor

A harmadik motorreprezentáció a 6. fejezet (6.1)–(6.2) összefüggései szerinti, átlagos és szögfüggő ($\mathcal H=\{2,4,6\}$) fluxustáblákra épül. A fluxusállapot egyenlete továbbra is az (5.26) forgó rendszerű alakja. A (9.2) lineáris áram-visszaszámítása helyébe a (6.1) szögfüggő fluxustérkép numerikus inverze, $\mathbf g_\lambda$ lép. Az explicit szögfüggést így az áramrekonstrukció értékeli ki a közös fluxusállapotból (9-3. ábra):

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

Azonos fluxustérképet használó motormodell és becslő esetén a szimuláció az algoritmus belső konzisztenciáját ellenőrzi. A szimulációs átlagfluxustábla ($20\ \text{A}$-es cellák, $i_q=\pm 260\ \text{A}$-ig, $442$ cella) bilineáris cellaközépponti Jacobi-mátrixának szimmetrikus része a $200\ \text{A}$-es üzemi körön kívül két cellában ($i_d=-60\ldots-40\ \text{A}$, $i_q=\pm(240\ldots260)\ \text{A}$) nem pozitív sajátértéket ad (minimuma $-0{,}774\ \mu\text{H}$), a legnagyobb keresztdifferencia pedig $57{,}7\ \mu\text{H}$.

### 9.2.4. Modellváltozatok és mérési adatforrások

**9-1. táblázat: A motorreprezentációk szerepe és vizsgálati kerete.**

| Motorreprezentáció | Mágneses leírás | Vizsgálható jelenség | Vizsgálati keret |
|:---|:---|:---|:---|
| Paraméteres motor | Állandó induktivitások és mágnesfluxus | Szabályozási alapdinamika, ideális anizotrópia | Állandó mágneses paraméterek |
| Külön LF/HF ág | LF-fluxusraszter és külön HF-induktivitásmérés | Telítődéshez kötött alapharmonikus viselkedés, mért HF-válasz | Külön mérési eredményekre épülő LF- és HF-leírás |
| Közös harmonikus fluxusmodell | Autotune-alapú átlagos és szögfüggő fluxus | Közös állapotú motorválasz és rotorhelyzethez kötött harmonikusok | Közös adatforrásra épülő konzisztenciavizsgálat |

A 7. fejezet kiinduló hibrid becslőjéhez a külön LF/HF motormodell (9.4–9.5. alfejezet), a 8. fejezet eljárásához a közös harmonikus fluxusmodell (9.6. alfejezet) tartozik (9-1. táblázat).

## 9.3. A C-alapú vezérlés integrációja és időzítése

### 9.3.1. Modell, kézzel kezelt C-kód és a célhardveres megvalósítás eltérései

A MIL-vizsgálat a becslési elvet, a terhelés alatti követést és az átváltási logikát ellenőrzi szabályozott körülmények között. A 10. fejezet külön értékeli a célhardveren megvalósított indulást, a fizikai szögreferenciához viszonyított hibát és a gyorshívás futásidejét. Az állóhelyzeti pólusazonosítás mindkét környezetben vizsgálható, a megvalósított eljárás azonban eltér.

A hajtáskörnyezet a kézzel kezelt motorvezérlő C-függvényeket Simulink C Function blokkokon keresztül hívja. Noha a szimulációs (MIL) és a célhardveres (elektronikus vezérlőegység, ECU) C-kód közös matematikai magra épül, a két implementáció a futtatókörnyezeti kényszerek és a próbapadi tapasztalatok miatt több szerkezeti ponton eltér (12-6. táblázat a 12.3. függelékben):

- **Kéttekercselésű ütemezés és memóriavédelem:** a MIL-környezet a két tekercsrendszert szimmetrikusan futtatja, míg az ECU-n az $1024\ \text{B}$-os memóriavédelmi veremkeret ($240\ \text{B}$ HFI és $224\ \text{B}$ SMO részlánc) és az első tekercsrendszer gyorshívásán naplózott $39\ldots42\ \mu\text{s}$-os csúcs miatt csak az első tekercsrendszer futtat teljes megfigyelőt, a második követő módban szinkronizálja a vivőlépést (8.2.1. alfejezet, 12-3. táblázat).
- **Indulási pólusazonosítás és táblakorrekció:** a MIL C-kód $24$ jelöltes ($15^\circ$-os) indulási pásztázást, ellentétes pólusú költségellenőrzést ($C_{\mathrm o}<0{,}5\,C_{\mathrm p}$, javítási jelölt, 9.6.2. alfejezet) és passzív másodharmonikus korrelációt használ nyers táblákon, míg az ECU C-kód fizikai szenzor nélküli $(0\ \text{rad}, 0\ \text{rad/s})$ kezdőállapotból, $\pm 45^\circ$-os $q$-tengelyi nyeregpont-kiléptetéssel, behúzás végi integrátor-nullázással és zárolt nulla áramreferencia mellett aktív, $16$ ciklusos ($\pm 1{,}75\ \text{V}$, $1{,}6\ \text{ms}$) bipoláris $\pm\hat d$ feszültségimpulzust, fésűszűrt energiaarányt ($\eta_{\mathrm{pol}}$) és szimmetrizált, $2{,}5\ \text{kHz}$-re forgatott induktivitástáblákat, valamint közös középponti áramú és középszögű hatodik harmonikus korrekciót alkalmaz (8.1.2–8.1.3., 8.3.1–8.3.5. alfejezet).
- **Feszültségút, mintavételi fázis és nagy sebességű integrátor:** a MIL-modell szinkron mintavételt, SVPWM utáni kitöltésvisszaszámítást és az SMO-ágban is bekapcsolható hatodik felharmonikus korrekciót használ, míg az ECU-n a HFI-vivő és a pólusimpulzus közvetlenül az $\alpha\beta$ feszültségvektorhoz adódik, az $51{,}8\ \mu\text{s}$-os mintavételi eltolást a $w_u=0{,}568$ feszültségsúlyozás kompenzálja, az SMO pedig felharmonikus-lekérdezés nélkül, $0{,}25$-ös forgórendszerbeli áramderivált-csillapítással, HFI → SMO átadási vivőkioltással és normamegőrző Cayley-forgatással fut. A MIL- és az ECU-szoftververzió egyezése nincs azonosítóval rögzítve, ezért a MIL-eredmények csak a 12-6. táblázat eltéréseivel együtt vihetők át az ECU-ra.

### 9.3.2. Többsebességű végrehajtás

A referencia-generátor hívási periódusa $1\ \text{ms}$, a C-alapú gyors szabályozásé $100\ \mu\text{s}$, a kiinduló motormodell lépésköze pedig $10\ \mu\text{s}$ harmadrendű, rögzített lépésközű megoldóval (12-2. ábra), rögzített fázisviszonnyal a feszültségkiadás, a PWM-tartás és az árammintavétel között.

## 9.4. A szimulációs vizsgálatok módszertana

### 9.4.1. Rögzített vizsgálati alap

A vizsgálatok alapja a 7. fejezetben tárgyalt hibrid eljárás a külön LF/HF motorreprezentációval, változatlan C-források, mágneses táblák és megoldóbeállítások mellett. A numerikus és villamos alapbeállításokat a 12-7. táblázat (12.3. függelék) rögzíti ($10\ \mu\text{s}$-os motorlépésköz Bogacki–Shampine harmadrendű, rögzített lépésközű megoldóval): $U_{\mathrm{DC}}=28\ \text{V}$, $R_s=8{,}0\ \text{m}\Omega$, $10\ \text{kHz}$-es impulzusszélesség-moduláció (PWM, $D_{\mathrm{dead}}=0{,}02425$ a 9.6.1. alfejezetben), $5\ \text{V}$-os, $2{,}5\ \text{kHz}$-es HFI-injektálás, $24\ \text{N}\,\text{m}$ nyomatékkorlát, $0{,}5\ \text{s}$-os állandósult futáshossz és $2{,}2\ \text{s}$-os átváltási rámpa.

### 9.4.2. Nyílt hurkú és zárt hurkú próbák

A nyílt hurkú és zárt hurkú megnevezés a helyzetbecslő FOC-ba történő visszacsatolására vonatkozik, az áramszabályozás mindkét esetben zárt hurkú, és az összetartozó próbák között kizárólag a FOC szögvisszacsatolásának forrása változik:

- **Nyílt hurkú próba:** a FOC a motormodell valódi rotorhelyzetét és sebességét használja, a becslő a háttérben fut.
- **Zárt hurkú próba:** a FOC a becsült szöget és sebességet kapja, így a becslési vagy polaritáshiba közvetlenül visszahat a nyomatékra.
- **Valódi sebességgel segített diagnosztikai kontroll:** a FOC becsült helyzettel működik, a polaritáspróba alatt azonban a próbatengelyt a valódi sebesség integrálásával forgatja tovább (9.5.6. alfejezet).

### 9.4.3. Kiértékelési mennyiségek

A teljes villamos szöghiba a tényleges és a becsült villamos szög különbsége, a 8.1.1. alfejezetben definiált $W_\pi$ operátorral körszöghelyesen visszahajtva:

$$
\tilde\theta_e(t)
=W_\pi
\bigl(\theta_e(t)-\hat\theta_e(t)\bigr).
\tag{9.5}
$$

Az idődiagramok a szöghibát visszahajtás nélkül, folytonos görbével ábrázolják, a hibamutatók pedig a (9.5) szerinti körszöghelyes hibából készülnek. Mivel a szalienciaalapú HFI hibajele a $2\tilde\theta_e$-függés miatt $\pi$ ($180^\circ$) periódusú, a tengelykövetés pontosságát és a mágneses polaritás helyességét a $\pi$ szerint visszahajtott mágneses tengelyhiba különíti el:

$$
\tilde\theta_{\mathrm{axis}}(t)
=\operatorname{wrap}_{[-\pi/2,\pi/2)}
\bigl(\theta_e(t)-\hat\theta_e(t)\bigr).
\tag{9.6}
$$

Egy $N$ mintás értékelési ablakban a teljes villamos szöghiba (és hasonlóan a mintánként visszahajtott $\tilde\theta_{\mathrm{axis}}$ tengelyhiba) négyzetes középértéke (RMS):

$$
\theta_{\mathrm{RMS}}
=\sqrt{\frac{1}{N}\sum_{k=1}^{N}\tilde\theta_{e,k}^{\,2}}.
\tag{9.7}
$$

### 9.4.4. Az előzetes vizsgálatok összeállítása

A munkaponti mátrix előtt négy nyílt hurkú előzetes próba készült pontos kezdeti szög- és sebesség-inicializálással: álló helyzeti HFI ($\theta_{\mathrm{RMS}}=3{,}336^\circ$), terhelt HFI ($100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$), terhelt SMO ($1000\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$) és terheletlen hibrid rámpa (12-8. táblázat a 12.3. függelékben). Az alapfutásokban a fázisáram-zaj nulla, a kvantálás $0{,}1554\ \text{A}$ és $0{,}000767\ \text{rad}$ lépésközű (modellparaméter, a próbapadi, kb. $0{,}125\ \text{A/LSB}$ ADC-felbontástól eltérő). Az idődiagramok narancssárga sávja az indulási polaritásvizsgálatot, a zöld sáv az RMS értékelési ablakát jelöli.

## 9.5. Munkaponti, profil- és diagnosztikai vizsgálatok

A vizsgálati tartományt a 12-9. táblázat foglalja össze a 12.3. függelékben: négy nyílt hurkú előzetes próba, $111$ munkaponti és átváltási próba nyílt és zárt hurkú párja, valamint nyolc eredeti üzemi profil.

### 9.5.1. Kis sebességű HFI és terhelésváltozás

Az álló helyzeti, terheletlen HFI-próbában a fizikai sebesség nulla maradt, miközben a becsült sebesség ingadozott (12-3. ábra). A $100\ \text{min}^{-1}$ és $+5\ \text{N}\,\text{m}$ munkapontú terhelt összehasonlításban (12-4–12-5. ábra, 12-10. táblázat) a nyílt hurkú próba kis tengelyhibával ($0{,}995^\circ$), de ellentétes polaritással ($\theta_{\mathrm{RMS}}=179{,}205^\circ$) követte a rotort $+5{,}532\ \text{N}\,\text{m}$ átlagnyomaték mellett. Zárt hurokban a visszacsatolt polaritáshiba miatt az előírt $i_q$ áram fékezőnyomatékot ($\bar T=-4{,}643\ \text{N}\,\text{m}$) hozott létre, a tengelyhiba $27{,}079^\circ$-ra nőtt. A félfordulatos eltérés az indulási polaritásdöntésre vezethető vissza (9.5.6. alfejezet), míg a nyílt hurkú átlagnyomaték $+0{,}532\ \text{N}\,\text{m}$-es többletét a referencia-generátor állandó paraméteres MTPA-közelítése (5-2. táblázat) és a nemlineáris LF-fluxustábla különbsége okozza.

### 9.5.2. Nagyobb sebességű SMO

Az $1000\ \text{min}^{-1}$ sebességreferenciájú és $+5\ \text{N}\,\text{m}$ nyomatékkérésű SMO-próbában (12-6–12-7. ábra, 12-11. táblázat) mind a nyílt hurkú ($\theta_{\mathrm{RMS}}=0{,}383^\circ$, $\bar T=5{,}505\ \text{N}\,\text{m}$), mind a zárt hurkú ($\theta_{\mathrm{RMS}}=0{,}472^\circ$, $\bar T=5{,}485\ \text{N}\,\text{m}$) futás kis szöghibát és helyes nyomatékirányt adott.

### 9.5.3. HFI–SMO átváltás

A terheletlen, $200\to600\to200\ \text{min}^{-1}$ sebességrámpa ($500\ \text{min}^{-1}/\text{s}$) átlépi a kiinduló becslő $350$ és $450\ \text{min}^{-1}$-es hiszterézises küszöbét (12-8–12-9. ábra, 12-12. táblázat). A teljes $2{,}2\ \text{s}$-os futásra számított hibák nyílt ($\theta_{\mathrm{RMS}}=10{,}791^\circ$, nyomatékhiba $1{,}129\ \text{N}\,\text{m}$) és zárt hurokban ($\theta_{\mathrm{RMS}}=10{,}838^\circ$, nyomatékhiba $1{,}047\ \text{N}\,\text{m}$) közel azonosak. A (7.41) szerinti állapotátadás tehát zárt hurokban nem rontotta az eredményt, de az RMS a teljes futásra vonatkozik, az átváltási tranziens külön nem különül el.

### 9.5.4. A teljes munkaponti mátrix eredményei

A 12-9. táblázat szerinti $45$ HFI- és $54$ SMO-munkapontban (12-10–12-12. ábra) a nyílt hurkú HFI-próbák közül $27$ esetben $0{,}481^\circ\ldots6{,}050^\circ$, $18$ esetben $175{,}434^\circ\ldots179{,}468^\circ$ teljes RMS-szöghiba adódott, miközben a tengelyhiba mind a $45$ pontban kis értékű maradt. Zárt hurkú HFI-ben $41$ próba futott végig ($4$ numerikusan leállt), a $36$ végigfutott terhelt pontból $19$-ben a nyomaték előjele megfordult.

Az SMO-rács nyílt hurkú RMS-szöghibája $0{,}383^\circ\ldots13{,}838^\circ$ közé esett ($2000\ \text{min}^{-1}$-en és $-20\ \text{N}\,\text{m}$ kérésnél $1{,}85\ \text{N}\,\text{m}$ nyomatékeltérés). Zárt hurokban mind az $54$ SMO-pont végigfutott, de a $48$ terhelt pontból $10$-ben ellentétes előjelű nyomaték alakult ki. Összesítve a $95$ végigfutott pontból $84$ volt terhelt, ebből $29$ pontban fordult meg a nyomaték előjele ($29/95$ a $11$ terheletlen ponttal együtt). Ezek rögzített rács darabszámai, értékük rácsfüggő, nem véletlen minta gyakoriságai.

A $12$ átváltási rámpapárból zárt hurokban $10$ futott végig és $2$ állt le, a $+20\ \text{N}\,\text{m}$-es pozitív rámpák félfordulatos nyílt hurkú hibája a kezdeti HFI-polaritásdöntésből származott.

### 9.5.5. Az eredeti vezetési ciklusok

A nyolc eredeti profil (öt kormánymozdulati adatsor és három terhelési próba, összesen $133{,}51\ \text{s}$, 12-14. táblázat) zárt hurkú futásaiból $7$ végigfutott és $1$ leállt. A $350\ \text{min}^{-1}$-ről induló nagy sebességű profil nyílt hurkú félfordulatos hibája az indulási HFI-polaritás SMO-ra való átörökítéséből adódott. A $120\ ^\circ/\text{s}$-os parkolási profilban (12-13–12-14. ábra) a nyílt és zárt hurkú RMS-szöghiba $2{,}738^\circ$, illetve $4{,}561^\circ$, a nyomatékkövetési RMS-hiba $0{,}972\ \text{N}\,\text{m}$ és $1{,}439\ \text{N}\,\text{m}$ volt.

### 9.5.6. A polaritáshiba célzott diagnosztikája

A $100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ munkapontú zárt hurkú HFI-próba nyomatékmegfordulásának okait célzott kontrollpróbák különítették el (12-15–12-16. ábra, 12-15. táblázat a 12.3. függelékben). A próbatengely becsült sebességgel történő továbbvezetése ($\bar T=-4{,}637\ \text{N}\,\text{m}$) és a $100\ \text{ms}$-os előzetes várakozás ($\bar T=-4{,}643\ \text{N}\,\text{m}$) nem szüntette meg a polaritáshibát, míg a valódi sebességgel segített kontrollban helyreállt a követés ($\theta_{\mathrm{RMS}}=0{,}602^\circ$, $\bar T=5{,}533\ \text{N}\,\text{m}$). Emellett a pozitív próbafeszültség-impulzus túllépte az LF-inverztábla $i_d=+20\ \text{A}$-es felső érvényességi határát (9.2.2. alfejezet), így a kiinduló polaritásdöntés telített modellválaszra és tranziens sebességbecslésre támaszkodott, ami a 8. fejezet teljes fluxustérképes továbbfejlesztésének egyik indoka volt.

## 9.6. A teljes fluxustérképes helyzetbecslő MIL-vizsgálata

A teljes fluxustérképes eljárás MIL-vizsgálata hat egymásra épülő lépésből áll (12-16. táblázat, 12.3. függelék).

### 9.6.1. Szimulációs illesztés, diagnosztika és inverter-holtidő

A 8. fejezetben levezetett, teljes fluxustérképre épülő helyzetbecslő szimulációs ellenőrzése a 9.2.3. alfejezet közös harmonikus fluxusmodelljén [[23]](https://doi.org/10.1109/TIA.2006.882646), [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419) történt (MATLAB/Simulink R2023b Update 5, harmadrendű Bogacki–Shampine fix lépésközű megoldó, $10\ \mu\text{s}$-os MIL-lépésköz és tíziterációs csillapított Newton-inverzió, önálló motorvizsgálatnál $T_{\mathrm{plant}}=2{,}5\ \mu\text{s}$ alaplépés). A beágyazott C-modulok három, $T_s=100\ \mu\text{s}$ periódusidővel ütemezett C-függvényillesztő blokkon keresztül kapcsolódnak a kéttekercselésű hajtásmodellhez (a MIL és az ECU eltéréseit a 9.3.1. alfejezet és a 12-6. táblázat részletezi).

A 9.1.3. alfejezet átlagolt invertermodelljét a MIL-környezet a félvezető-hidak holtidő-feszültségesésével egészíti ki [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411). A $D_{\mathrm{dead}}=0{,}02425$ holtidő-arány és az $I_{\mathrm{slope}}=5{,}0\ \text{A}$ árammeredekségi paraméter mellett az $x\in\{a,b,c\}$ fázis effektív kitöltési tényezője:

$$
d_{x,\mathrm{eff}}
=d_x-\frac{D_{\mathrm{dead}}}{2}\,\operatorname{sat}_{1}\!\left(\frac{\bar i_{x,200\,\mu\mathrm{s}}}{I_{\mathrm{slope}}}\right),
\qquad
x\in\{a,b,c\},
\tag{9.8}
$$

ahol $\bar i_{x,200\,\mu\mathrm{s}}$ a $200\ \mu\text{s}$-os fél vivőperiódusra átlagolt fázisáram, $\operatorname{sat}_{1}$ a $\pm1$ közé telítő függvény, az $a,b,c$ fázisindexek pedig a (8.11) összefüggés $A,B,C$ indexeinek felelnek meg. A (8.11) szerinti rekonstrukció ezt a veszteséget a megfigyelő bemenetén kompenzálja ([[13]](https://doi.org/10.1109/TPEL.2017.2783920) elve szerint), míg az indulási pólusteszt és az előszinkronizált átváltás a [[87]](https://doi.org/10.3390/electronics15163526), [[88]](https://doi.org/10.1109/TIA.2008.921418) elveket követi.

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
\tag{9.9}
$$

Négy póluspár esetén az $5\ \text{rad/s}$-os villamos sebességkorlát $11{,}9366\ \text{min}^{-1}$-nek felel meg, $\Delta M$ pedig a munkaponti átlagnyomaték és a kérés különbsége.

A továbbfejlesztett teljes fluxustérképes HFI-eljárással végzett állóhelyzeti próba $270^\circ$-os kezdeti rotorszögről és $0{,}1\ \text{A}$ RMS áramzaj mellett járta be a $[0\to 5\to 20]\ \text{N}\,\text{m}$ nyomatéklépcsőket (9-4. ábra (a)). Kikapcsolt térbeli felharmonikusoknál a beállt szöghiba maximuma legfeljebb $1{,}50^\circ$ volt ($1/3$ sikeres munkapont: $0$ és $20\ \text{N}\,\text{m}$-nél a villamos sebességhiba-maximum $5{,}36$, illetve $5{,}19\ \text{rad/s}$, kissé az $5{,}0\ \text{rad/s}$ korlát fölött). Három térbeli felharmonikussal $0{,}45^\circ\ldots2{,}21^\circ$ adódott, és mindhárom munkapont teljesült ($3/3$), így az $1/3$ és $3/3$ különbség a sebességkorlát küszöbhatásának tekinthető. Mivel a motormodell felharmonikustartalma is eltért, a becslő kompenzációjának önálló hatását a 9.6.6. alfejezet párosított kontrollja különíti el.

A $34$ munkapontos kis sebességű rámpasorozatban ($\pm 400\ \text{min}^{-1}$, $\pm 20\ \text{N}\,\text{m}$) harmonikusok nélkül $33/34$, három felharmonikussal $32/34$ munkapont teljesítette a (9.9) feltételeit (medián $0{,}51^\circ$, illetve $0{,}68^\circ$, max. $1{,}09^\circ$, illetve $1{,}66^\circ$), a kilencpontos dinamikus profilban $8/9$, illetve $9/9$ (utóbbinál $0{,}34^\circ$ mediánnal és $1{,}48^\circ$ maximummal, 9-4. ábra (b)–(c)).

![Zárt hurkú MIL-eredmények: állóhelyzeti indulás, kilencpontos profil és HFI-rámpák](<../abrak/figures/chapter9/fig_9_20_full_lut_hfi_ramps_and_polarity.png>){width=84%}

**9-4. ábra: A továbbfejlesztett teljes fluxustérképes HFI zárt hurkú MIL-validációja. (a) $270^\circ$-os kezdőszögű állóhelyzeti indulás és $0\to 5\to 20\ \text{N}\,\text{m}$ terheléslépcsők $0{,}1\ \text{A}$ áramzajban. A státuszpárok sorrendje: harmonikusok nélkül / három harmonikussal. A csillag jelzi, ha a sikertelen minősítésen belül a villamos sebességhiba meghaladta az $5\ \text{rad/s}$ korlátot. (b) A kilencpontos dinamikus profil beállt szög- és nyomatékhibái. (c) A 34-munkapontos dinamikus HFI-rámpák ($\pm 400\ \text{min}^{-1},\ \pm 20\ \text{N}\,\text{m}$) szöghibái.**

**Indulás a kezdeti rotorszög függvényében és ablációs elemzés.** A kezdeti villamos szög hatását $16$ állóhelyzeti kezdőszög ($0^\circ\ldots 330^\circ$ között $30^\circ$-onként, valamint $15^\circ$, $45^\circ$, $75^\circ$ és $105^\circ$) vizsgálta $0^\circ$-os becslői kezdőszöggel, zaj nélkül (9-5. ábra, 12-20–12-21. táblázat). A $135^\circ$-os kiegészítő ellenőrző ponthoz ($17$ szög) az ellenőrzés nélküli változatban nincs alapfutás. A MIL-ben az indulási pólusazonosítás a $24$ jelöltes pásztázásból és az ezt követő ellentétes pólusú költségellenőrzésből ($C_\mathrm{p}<1{,}0$ és $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$, 8.3.5. alfejezet) áll, utóbbi javítási jelölt, amely a MIL izolált másolatában futott. Ezzel **mind a 16 kezdőszögön ($16/16$, a $135^\circ$-os ponttal $17/17$) sikeres volt az indulás** ($19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás, $0{,}34^\circ\ldots 2{,}90^\circ$ RMS/medián, $\le 3{,}27^\circ$ csúcshiba) a szöghiba ($\le 30^\circ$) és a pólus megerősítése alapján. A $20\ \text{N}\,\text{m}$-es lépcsőn ($20{,}01\ldots 21{,}92\ \text{N}\,\text{m}$ átlagnyomaték) a referencia-generátor állandó paraméteres MTPA-közelítése (5-2. táblázat) és a nemlineáris, felharmonikusos fluxusmodell különbsége miatt az eltérés öt szögön ($45^\circ$, $60^\circ$, $90^\circ$, $240^\circ$, $270^\circ$) meghaladja a (9.9) szerinti $1{,}5\ \text{N}\,\text{m}$-t (legfeljebb $1{,}92\ \text{N}\,\text{m}$), ezért a $16/16$ a pólus- és szögkövetésre vonatkozik. Az ablációs vizsgálat (9-5. ábra piros keresztjei, 12-19–12-20. ábra) szerint a pásztázás utáni $\pm 90^\circ$-os tengely-visszahajtás önmagában a $90^\circ\ldots 240^\circ$ tartomány hét szögét a fordított pólusra helyezi ($9/16$), míg a $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$ összevetés $3\ \text{ms}$-nál a valós északi pólusra fordítja a becslést (a próbapadi $48/48$ hidegindítási eredmény külön kísérlet az aktív pólusimpulzussal, 10.5. alfejezet).

![Az állóhelyzeti indulás sikeressége a rotor kezdeti villamos szöge szerint](<../abrak/figures/chapter9/fig_9_21_startup_angle_sweep.png>){width=90%}

*9-5. ábra: A beállt szöghiba maximuma az első tekercsrendszeren a rotor kezdeti villamos szögének függvényében (állóhelyzet, becslői kezdőszög $0^\circ$, áramzaj nélkül). A kék kör a továbbfejlesztett becslőt ($16/16$ sikeres indulás, $\le 3{,}27^\circ$), a piros kereszt a költségellenőrzés nélküli ablációs változatot ($90^\circ\ldots 240^\circ$ között sikertelen) jelöli. A második tekercsrendszer azonos eredményt adott.*

### 9.6.3. HFI–SMO átváltási profilok és nagy szöglökésből való helyreállás

A középponti Super-Twisting SMO és a hiszterézises koordinátor együttműködését három vizsgálat értékeli (9-6–9-7. ábra):

1. **Gyors HFI $\to$ SMO átváltás $270^\circ$-os indulási szögről:** a $[0\ \text{min}^{-1},\ 0\ \text{N}\,\text{m}\to 0\ \text{min}^{-1},\ 5\ \text{N}\,\text{m}\to 600\ \text{min}^{-1},\ 0\ \text{N}\,\text{m}]$ profil munkaponti csúcshibája az első tekercsrendszeren harmonikusok nélkül legfeljebb $3{,}63^\circ$, három harmonikussal $3{,}95^\circ$ volt (9-6. ábra (a)). Az indítás engedése utáni tranziens ablak csúcshibája két külön esetben adódott: harmonikusok nélkül $5{,}45^\circ$, három harmonikussal $30{,}45^\circ$. Utóbbi esetben a teljes burkoló-futás rámpa, helyreállás és zajkapuja nem teljesült, a 3. pont zavarelhárítási profilja ettől független vizsgálat.
2. **Számítási idő (9-6. ábra (b)–(c)):** a gyorsítótárazott kiértékelés ideje három harmonikussal $100{,}01\ \text{ms}$-ról $29{,}12\ \text{ms}$-ra, harmonikusok nélkül $15{,}53\ \text{ms}$-ról $7{,}75\ \text{ms}$-ra csökkent.
3. **Zavarelhárítási profil ($15$ munkapont, $9$ zavareset: $6$ db $\pm 90^\circ$-os szöglökés és $3$ vivőkimaradás):** három térbeli felharmonikussal mind a $15$ munkapont és mind a $18$ tekercsrendszer-esemény teljesült ($15{,}6\ldots 127{,}4\ \text{ms}$ újrazárási idő, $0{,}04^\circ\ldots 0{,}82^\circ$ elengedési hiba, 9-7. ábra (a)–(b)), míg harmonikusok nélkül csak $3/15$ munkapont. A $34$ pontos rámpákon a kompenzáció nem javított, így hatása profilfüggő.

![A továbbfejlesztett hibrid HFI–SMO becslő átváltási és futásidő-eredményei](<../abrak/figures/chapter9/fig_9_21_full_lut_smo_ramps_handover.png>){width=82%}

*9-6. ábra: A továbbfejlesztett hibrid HFI–SMO architektúra MIL-vizsgálata. (a) A $270^\circ$-os indulási szögről végzett HFI $\to$ SMO rámpa beállt szöghibái (nem az átváltás teljes tranziense). (b) A számítógépes összehasonlító mérés futásideje, nem célhardveres végrehajtási idő. (c) A kilencpontos dinamikus HFI-profil első tekercsrendszerének fordulatszáma, nyomatéka és szöghibája.*

![Terhelt ±90°-os szöglökésből való helyreállás és pólusmegtartás](<../abrak/figures/chapter9/fig_9_22_full_lut_recovery_and_clean_current.png>){width=82%}

*9-7. ábra: Zavarelhárítási MIL-vizsgálat. (a) A kilenc zavareset újrazárási ideje (bal tengely, ms) és szöghibája (jobb tengely, fok) az első tekercsrendszeren. (b) A 15 munkapont szöghibája. (c) Az (a) panel sikeres futásaitól elkülönített, sikertelen diagnosztikai futás teljes mintasorozata, a saját történeti állapotkódjaival, amelyek nem a 8-1. táblázat aktuális koordinátorkódjai.*

### 9.6.4. Paraméter-érzékenységi és robusztussági vizsgálat

A tekercshőmérséklet, a mágneses szórás, a tápfeszültség és a mérőlánc hatását a névleges eset mellett nyolc perturbációs forgatókönyv (összesen kilenc eset) vizsgálta névleges becslő mellett: $R_{s,\mathrm{plant}}\in\{0{,}7;\ 1{,}3\}R_s$, az összes ($15$ db) fluxus- és induktivitástábla $\times 0{,}9$ és $\times 1{,}1$ skálázása, $U_{\mathrm{DC}}\in\{24;\ 32\}\ \text{V}$, $\sigma_i=0{,}1\ \text{A}$ áramzaj, valamint négyszeres analóg-digitális átalakítói (ADC) kvantálási lépésköz. A kilenc forgatókönyvet állóhelyzeti HFI ($0\to 20\ \text{N}\,\text{m}$) és terhelt HFI $\to$ SMO átváltási ($0\to 600\ \text{min}^{-1}$, $10\ \text{N}\,\text{m}$) üzemben lefuttatva a $18$ zárt hurkú teszt eredményét a 9-8. ábra (a) és a 12-29. táblázat (12.8. függelék) foglalja össze.

A holtidő-feszültségesést a (9.8) modell adja, kompenzációja a szabályozó C-kódjában van, így az eredmények ideálisan kompenzált holtidőre vonatkoznak. A holtidő-kompenzált futásokban a $18$ futásból $16$-ban a beállt szöghiba RMS-értéke $2{,}5^\circ$ alatt maradt. A $\boldsymbol\lambda,\mathbf L\times 0{,}9$ és $\times 1{,}1$ esetben a HFI beállt RMS-hibája $1{,}149^\circ$ és $1{,}302^\circ$ volt, a maximális nyomatékhiba azonban $1{,}693$ és $2{,}343\ \text{N}\,\text{m}$, vagyis mindkettő meghaladja a 9.6.6. alfejezet $1{,}5\ \text{N}\,\text{m}$-es mércéjét. Az SMO-ág RMS-hibája $2{,}437^\circ$ és $1{,}447^\circ$ volt. A $4\times$ durvább ADC-kvantálás mindkét üzemben követésvesztést okozott ($45{,}5\%$ és $53{,}5\%$ mintaarány $30^\circ$ felett). A holtidő-kompenzáció előtti szoftververzión (9-8. ábra (b), 12.8. függelék) a $\times 0{,}9$ eltérés még $39{,}7^\circ$ (HFI) és $73{,}9^\circ$ (SMO) RMS-szöghibát adott. Ez nem kontrollált összevetés, csak ablációs jelzés: a javulás okát a kompenzáció és a többi módosítás között nem választották szét, így a $-10\%$-os fluxuseltérés szoftververzió-függő határeset.

![A 9-forgatókönyves paraméter-perturbációs vizsgálat és a kiinduló és a teljes fluxustérképes MIL-összevetés](<../abrak/figures/chapter9/fig_9_23_perturbation_and_old_vs_new_mil.png>)

*9-8. ábra: Robusztussági vizsgálat és a kiinduló becslő mutatói. (a) Beállt RMS és csúcs szöghiba nyolc perturbációra ($4\times$ ADC-kvantálás nélkül). (b) Fluxusskálázás ($\times 0{,}9$, $\times 1{,}0$, $\times 1{,}1$): aktuális és a holtidő-kompenzáció előtti szoftververzió. (c) A kiinduló becslő mutatói.*

### 9.6.5. A kiinduló és a továbbfejlesztett eljárás MIL-összevetése

A két eljárás mutatóit a 9-2. táblázat, a kiinduló becslő egyes mutatóit a 9-8. ábra (c) panelje foglalja össze.

**9-2. táblázat: A kiinduló (7. fejezet) és a továbbfejlesztett teljes fluxustérképes (8. fejezet) helyzetbecslő MIL-eredményeinek összehasonlítása. A két oszlop eltérő vizsgálati mátrixok párosítás nélküli összevetése.**

| Vizsgálati szempont / mutató | Kiinduló hibrid becslő (9.4–9.5. alfejezet) | Továbbfejlesztett teljes fluxustérképes becslő (9.6. alfejezet) | Megjegyzés / Várható ok (ablációval nem igazolt) |
|:---|:---:|:---:|:---|
| **Vizsgálati mátrix** | $111$ munkaponti és átváltási próbapár ($45$ HFI, $54$ SMO, $12$ átváltás) és $8$ profil ($119$ eset), ebből $95$ végigfutott zárt hurkú állandósult pont ($84$ terhelt) | $3$ zajos pont, $9$ dinamikus pont, $34$ HFI-rámpa, $15$ zavarelhárítási munkapont ($18$ tekercsrendszer-esemény), $18$ perturbációs futás | Külön kísérletek, eltérő trajektóriák és pontkészletek |
| **HFI $180^\circ$-os polaritáshiba** | $18 / 45$ nyílt hurkú pont | Állóhelyzeti kezdőszög-sorozat ($16$ szög, $+135^\circ$): **$16/16$ ($17/17$ a $135^\circ$-kal) sikeres** ($\le 3{,}27^\circ$, illetve $\le 3{,}35^\circ$ csúcshiba, $19{,}5\ldots 30{,}2\ \text{ms}$ póluszárolás). Zajos terhelési sorozat három felharmonikussal: $3/3$ pont teljesült | MIL: $24$ jelöltes pásztázás + $C_\mathrm{o}<0{,}5\,C_\mathrm{p}$ költségellenőrzés (javítási jelölt). ECU: $16$ ciklusos $\pm\hat d$ impulzus, indulási nyomatékzár és $h$ energiaarány, a MIL-ben nincs |
| **Zárt hurkú ellentétes nyomatékirány** | $29 / 84$ terhelt pont, $29 / 95$ a $11$ db $0\ \text{N}\,\text{m}$-es ponttal együtt | A 84 pontos mátrix nem futott, a vizsgált terhelt futásokon ($0/16$ kezdőszög $20\ \text{N}\,\text{m}$-en, $0/34$ rámpa, $0/9$ dinamikus pont, $0/16$ nem-ADC perturbáció) $0$ esetben fordult elő. Rácsfüggő, nem párosított darabszámok, felső korlát nem adható | A kiinduló nevező és a teljes fluxustérképes vizsgálatsorozatok pontkészlete eltér |
| **HFI-rámpa elfogadás (34 pont)** | — | $33/34$ felharmonikusok nélkül, $32/34$ három felharmonikussal. Medián szöghiba rendre $0{,}51^\circ$ és $0{,}68^\circ$ | Teljes $\mathbf L(\mathbf i_{dq})$ induktivitásmátrix + skálafüggetlen $s_\pm$ illesztés |
| **Álló/kis sebességű terhelt HFI szöghiba** | medián RMS $2{,}66^\circ$ (a $40$ terhelt HFI-mátrixfutás mediánja) | kilencpontos dinamikus profil: medián $0{,}34^\circ$, max. $1{,}48^\circ$ | Kereszttelítődés ($L_{dq}$) és közös középszögű hatodik harmonikus korrekció a prediktorban |
| **Nagy sebességű SMO RMS-szöghiba** | $0{,}383^\circ\ldots 13{,}838^\circ$ (nyílt hurkú, teljes SMO-rács, több sebesség) | $0{,}979^\circ\ldots 2{,}437^\circ$ (a perturbációs vizsgálat nyolc, nem ADC-kvantálásos esete, csak $600\ \text{min}^{-1}$), a két tartomány eltérő alapú | Középponti keresőtábla $\mathbf v(\theta_c)$, aluláteresztő szűrő elhagyása, Cayley-forgatás |
| **Zavarelhárítás: szöglökés és vivőkimaradás** | Nem futtatva (a kiinduló becslő nem támogatja) | Három felharmonikussal $15/15$ munkapont, $9/9$ esemény, $18/18$ tekercsrendszer-esemény, $15{,}6\ldots127{,}4\ \text{ms}$ újrazárás. Felharmonikusok nélkül $3/15$ munkapont | $>30^\circ$ ugrásvédelem + szabályozói koordinátakeret-váltás |
| **Paraméter-perturbáció (18 futás)** | Nem futtatva | $16/18$ futás $\mathrm{RMS}<2{,}5^\circ$. A $\boldsymbol\lambda\times 0{,}9$ esetben $1{,}15^\circ$ (HFI) és $2{,}44^\circ$ (SMO). A $4\times$ ADC-kvantálás követésvesztést okozott | A $\pm10\%$-os torzításnál az ADC-kvantálási futásokon kívüli $16$ futásban nem lépett fel pólusvesztés, de a $\times 1{,}1$ HFI-eset nyomatékhibája $2{,}343\ \text{N}\,\text{m}$ ($>1{,}5\ \text{N}\,\text{m}$), a $4\times$ ADC-kvantálás pedig követésvesztést okoz. Szoftververzió-függő |
| **$120\ ^\circ/\text{s}$-os parkolási profil** | Zárt hurkú RMS-szöghiba $4{,}561^\circ$, nyomatékkövetési RMS-hiba $1{,}439\ \text{N}\,\text{m}$ (9.5.5. alfejezet) | RMS-szöghiba $1{,}017^\circ$, átlagos abszolút nyomatékhiba $0{,}482\ \text{N}\,\text{m}$ (9.6.6. alfejezet) | Eltérő motormodell, ablak és nyomatékmutató, csak tájékoztató összevetés |

---

**Azonos kért munkapontú ellenőrzés.** A kiinduló terhelt mátrix és a párosított kontrollok között egy közös, $0\ \text{min}^{-1}$, $+20\ \text{N}\,\text{m}$ HFI-munkapont azonosítható (9-5. táblázat). A kiinduló futásban a nyomaték iránya végig ellentétes volt a kéréssel, az új profil beállt ablakában az átlagos nyomaték előjele helyes. Az új HFI- és hibrid profil azonos kezdeti szakasza ugyanazokat az értékeket adta, ez nem két független ismétlés.

**9-5. táblázat: Leíró összevetés azonos kért munkaponton. A szög-RMS az első tekercsrendszer villamos szöghibája, a nyomaték a teljes hajtás átlaga.**

| Változat | Kiértékelési ablak [s] | Szög-RMS [°] | Átlagos össznyomaték [N m] | Az átlagos nyomaték iránya |
|---|---|---:|---:|---|
| Kiinduló, zárt hurkú HFI | 0,40–0,50 | 106,287 | -13,879 | Ellentétes |
| Fejlesztett, a HFI- és hibrid profil közös szakasza | 1,45–1,60 | 0,592 | 20,148 | Helyes |

A kiinduló futás állandó munkapontja $0{,}5\ \text{s}$ hosszú, az új profil $0{,}8\ \text{s}$-os lépcsőhöz $0{,}25\ \text{s}$ felfutást használ. A gerjesztéstörténet, az értékelési ablak és a szoftver-/modellsorozat eltér, ezért a táblázat azonos kért munkapontú, leíró ellenőrzés, nem kontrollált javulási becslés. A nyomaték négyzetes hibájának eltérő mintavételezésű mutatóiból nem képezhető közvetlen összehasonlítás. Az egyetlen közös pont eredménye nem általánosítható a teljes $84$ pontos terhelt mátrixra.

### 9.6.6. A mágneses modell és a becslő részfolyamatainak párosított vizsgálata

A helyzetbecslés és a nyomatékképzés modellhibájának elkülönítésére párosított kontrollvizsgálatok készültek Hermite-interpolációs mágneses motormodellel ($10\ \mu\text{s}$ motorlépésköz, $100\ \mu\text{s}$ szabályozási periódus, $5\ \text{V}$ HFI, $0^\circ$ kezdeti szög, nulla áramzaj). A szimulációs SMO itt harmonikus modellt is használ, ezért eredményei nem vihetők át közvetlenül a 8. fejezet átlagos táblára épülő ECU-SMO-jára.

**A fluxustábla-eltérés hatása.** Az állóhelyzeti HFI ($0\to20\ \text{N}\,\text{m}$) és a hibrid ($(0,0)\to(0,20)\to(800,20)\to(1400,20)\to(0,0)$) profilon ($0{,}8\ \text{s}$ munkaponthossz, $0{,}25\ \text{s}$ rámpa, utolsó $0{,}15\ \text{s}$ kiértékelési ablak) csak a fizikai motor tábláinak skálája változott névleges becslő mellett (9-3. táblázat).

**9-3. táblázat: Párosított fluxusmodell-eltérítési vizsgálat. A nyomatékhiba a fizikai motormodell $10\ \mu\text{s}$-os időalapján számított átlagos össznyomaték abszolút eltérése a kéréstől.**

| Profil, pont | Motorskála | Szöghiba RMS [°] | Szöghiba max. [°] | Átlagos absz. nyomatékhiba [N m] |
|---|---:|---:|---:|---:|
| HFI, $0\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$ | 1,00 | 0,592 | 1,047 | 0,148 |
| HFI, azonos pont | 0,95 | 0,543 | 0,981 | 0,808 |
| HFI, azonos pont | 0,90 | 0,355 | 0,650 | **1,769** |
| Hibrid, $800\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$ | 1,00 | 0,695 | 0,971 | 0,973 |
| Hibrid, azonos pont | 0,90 | 5,883 | 6,306 | 1,277 |
| Hibrid, $1400\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$ | 1,00 | 0,833 | 0,956 | 1,005 |
| Hibrid, azonos pont | 0,90 | 6,043 | 6,469 | 1,295 |

A munkaponti minősítés ($\le 1{,}5\ \text{N}\,\text{m}$ átlagos nyomatékhiba, $\le 15\ \text{min}^{-1}$ fordulatszám-hiba) a névleges és a $0{,}95$-ös HFI-esetben teljesült. A $0{,}90$-es HFI- és hibrid eset első sikertelen pontja az $[1{,}45;1{,}60]\ \text{s}$ ablak $20\ \text{N}\,\text{m}$-es kérése: a fizikai átlag $18{,}2314\ \text{N}\,\text{m}$, az eltérés $1{,}7686\ \text{N}\,\text{m}$ (mivel a fizikai motor fluxustáblái $0{,}90$-szeresre vannak skálázva, míg a referencia-generátor a névleges fluxushoz tartozó áramot adja ki, az (5.65) mágneses nyomaték arányosan csökken). A helyes pólusazonosítás és az alacsony szöghiba ($\theta_{\mathrm{RMS}}=0{,}355^\circ$) mellett jelentkező nyomatékhiba a mágneses modell eltérését jelzi. A kisebb szöghiba tehát önmagában nem biztosít pontosabb nyomatékképzést. A hibrid profil $0{,}90$-es skálájának sikertelen minősítését a $(0;20)$ pont okozza. A hibrid $5{,}9^\circ$ körüli RMS-szöghibája és a 9.6.4. alfejezet SMO-ágának $2{,}437^\circ$ értéke eltérő üzemállapotban és táblakészleten adódott, ezért nem hasonlítható össze.

**A becslő hatodik harmonikus korrekciójának elkülönítése.** A névleges hibrid futás zárt hurkú kontrolljában csak az SMO hatodik felharmonikus tagja kapcsolódott ki, változatlan motorharmonikusok ($\mathcal H=\{2,4,6\}$) mellett (9-4. táblázat).

**9-4. táblázat: A szimulációs SMO hatodik harmonikus korrekciójának párosított kontrollja, $20\ \text{N}\,\text{m}$ kérésnél. Az amplitúdó villamos fokban értendő, nem csúcstól csúcsig számított érték.**

| Fordulatszám [min⁻¹] | 6. harmonikus korrekció ki [°] | 6. harmonikus korrekció be [°] | Amplitúdócsökkenés [%] | Teljes szög-RMS, ki / be [°] |
|---:|---:|---:|---:|---:|
| 800 | 0,6645 | 0,1378 | 79,26 | 1,212 / 0,695 |
| 1400 | 0,3825 | 0,0649 | 83,03 | 0,960 / 0,833 |

A két mozgó pontban a teljes szög-RMS is csökkent, az átlagos nyomatékhiba eltérése viszont csak $0{,}0065$, illetve $0{,}0060\ \text{N}\,\text{m}$ volt.

**A numerikus áramválasz-prediktor és a dinamikus referenciajel követése.** Az Euler- és a negyedrendű Runge–Kutta- (RK4) alapú prediktor összevont HFI szög-RMS-e $1{,}557^\circ$, illetve $1{,}173^\circ$ lett, a különbség munkapontfüggő. A $120\ ^\circ/\text{s}$-os parkolási profil első $1{,}6\ \text{s}$-án ($[0{,}2;1{,}6]\ \text{s}$ ablak) a szög-RMS $1{,}017^\circ$, az átlagos abszolút nyomatékhiba $0{,}482\ \text{N}\,\text{m}$ volt. Az eredmény nem mért feszültség- és áramjelek megfigyelőalapú újrafeldolgozása, és nem próbapadi eredmény. A reprodukcióhoz szükséges beállításokat a 12.2. függelék rögzíti.

## 9.7. Összegzés és próbapadi folytatás

A MIL-vizsgálat fő eredményei:

1. **A kiinduló eljárás korlátai (9.4–9.5. alfejezet):** a $45$ nyílt hurkú HFI-próbából $18$-ban közel félfordulatos polaritáshiba, a $95$ végigfutott zárt hurkú pontból ($84$ terhelt) $29$-ben ellentétes előjelű átlagnyomaték alakult ki (rögzített rácson számolt darabszámok), $4$ HFI-pont pedig a diagonális induktivitás-feltevés, a sebességtranziensre érzékeny impulzusteszt és az LF-inverztábla határtúllépése miatt leállt (9.5.6. alfejezet).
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
