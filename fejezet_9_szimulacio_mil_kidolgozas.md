# 9. Szimulációs modellezés és MIL vizsgálatok

Az 5. fejezet a motor és a mezőorientált szabályozás elméleti alapját, a 6. fejezet pedig a mágneses motorleírás mérési meghatározását tárgyalta. A 7. fejezet a kiinduló hibrid helyzetbecslő működését és elvi korlátait mutatta be, a 8. fejezet pedig a teljes fluxustérképre épülő továbbfejlesztést vezette le. A szimulációs fejezet feladata annak vizsgálata, hogyan működik együtt a motor, a szabályozás és a helyzetbecslő a közös, többsebességű szimulációs hurokban, változó fordulatszám és terhelés mellett.

A fejezet első része (9.1–9.3. szakasz) a teljes MATLAB/Simulink hajtáskörnyezetet mutatja be, beleértve a kiinduló környezet referencia-generátorát, az aktív mechanikai terhelést, a három egymásra épülő motormodellt és a C-alapú szabályozás illesztését. A második rész (9.4–9.5. szakasz) a 7. fejezetben bemutatott kiinduló hibrid becslőt vizsgálja a külön kis- és nagyfrekvenciás ágakat tartalmazó motormodellen, a belső állapotok naplózásával. A harmadik rész (9.6. szakasz) a 8. fejezetben levezetett, teljes fluxustérképre épülő továbbfejlesztett eljárás zárt hurkú MIL-validációját, dinamikus átváltási és zavarelhárítási próbáit, kilenc forgatókönyvből álló paraméter-érzékenységi vizsgálatát, valamint a kiinduló eljárás eredményeivel való, eltérő vizsgálati mátrixokra korlátozott összevetését mutatja be.

A vizsgálatok először a becslő pontosságát, majd a becslési hiba szabályozásra gyakorolt hatását elemzik. A munkaponti mátrix és a vezetési ciklusok nyílt hurkú próbái teszik lehetővé a becslő hibájának elkülönített vizsgálatát. A zárt hurkú próbák mutatják meg, hogyan hat vissza a helyzethiba a nyomatékképzésre. Mivel a terhelt kis sebességű HFI-próbában a nyomaték előjele megfordult, a teljes zárt hurkú vezetésiciklus-sorozat helyett egymásra épülő kontrollkísérletek vizsgálták a polaritáshiba okait. A fejezet a feltárt korlátok és a tesztpadi ellenőrzéshez szükséges következtetések összegzésével zárul.

## 9.1. A szimuláció szerepe és a teljes hajtáskörnyezet

### 9.1.1. Vizsgálati cél és a saját fejlesztés határa

A szenzor nélküli hajtásban a becsült rotorhelyzet határozza meg a mért áramok és a kiadott feszültségek koordináta-transzformációját, így a becslési hiba az áramszabályozáson keresztül közvetlenül visszahat a következő árammintákra. A szimulációban először a nyílt hurkú próba különíti el a megfigyelő saját hibáját, majd a zárt hurkú próba tárja fel annak szabályozási hatását.

A kiinduló környezet tartalmazta az aktív terheléses hajtásmodellt, az 5. fejezetben tárgyalt referencia-generátort és a C-alapú motorvezérlő illesztését. A saját munka a 7. és 8. fejezet szerinti helyzetbecslők beépítésére, a 6. fejezet mérési tábláit használó nemlineáris motorreprezentációk kialakítására, valamint a belső állapotokat feltáró diagnosztikai jelnaplózás kiépítésére irányult. Ehhez olyan motormodellt kellett létrehozni, amely a munkapontfüggő mágneses telítődést, a nagyfrekvenciás differenciális induktivitást és a térbeli fluxus felharmonikusokat a feszültségkiadás és a mintavétel tényleges ütemezése szerint írja le.

### 9.1.2. A teljes jelút

A felső szintű szimulációs modell a fizikai próbapad elrendezését képezi le: a vizsgált EPS-hajtás nyomatékszabályozott üzemben dolgozik, míg a közös tengelyre kapcsolt terhelőgép szerepét egy sebességszabályozott aktív mechanikai terhelés látja el. A referencia-generátor a nyomatékkérésből és az üzemi bemenetekből állítja elő az áramszabályozás célértékeit és paramétereit, a C-alapú mezőorientált szabályozás pedig a mért áramokból és a visszacsatolt rotorhelyzetből számítja a feszültségparancsot. A moduláció és az invertermodell ebből állítja elő a kapocsfeszültségeket a villamos motormodell számára, amely kiszámítja a fázisáramokat, a fizikai rotorhelyzetet és a fordulatszámot.

A nyomatékkérés és a sebességreferencia így két független jelúton hat. A nyomatékkérés a referencia-generátoron keresztül a vizsgált motor áramszabályozását vezérli, míg az előírt fordulatszámot az aktív terhelési kör diszkrét PID-szabályozója kényszeríti ki a közös forgórészre ható mechanikai ellennyomatékkal. Emiatt az aktív terhelés akkor is képes a kívánt fordulatszám közelében tartani a tengelyt, ha a vizsgált motor hibás becsült szög miatt ellentétes irányú elektromágneses nyomatékot fejt ki.

A redundáns felépítésű EPS-motor két független háromfázisú tekercsrendszere közös forgórészhez kapcsolódik, és külön szabályozási, illetve inverterágon keresztül a nyomatékkérés felét-felét állítja elő. A vizsgálatokban szereplő össznyomaték a két tekercsrendszer együttes elektromágneses nyomatéka, amelyet a teljes nyomatékkéréssel azonos előjellel kell összevetni. A 9-1. ábra a teljes jelút fő egységeit foglalja össze.

![A kéttekercselésű hajtás és az aktív mechanikai terhelés](<abrak/figures/chapter9/fig_9_1_mil_dual_winding_architecture.png>)

**9-1. ábra: A kéttekercselésű EPS MIL-környezet fő jelútja és aktív mechanikai terhelése. Saját elvi ábra a tényleges Simulink-modell hierarchiája és kapcsolatai alapján.**

### 9.1.3. Inverter, mérési jelek és visszacsatolás

A 7.5.1. és 7.7.3. alfejezetben bemutatott feszültségmodell-eltérés miatt a szimulációban is külön kell kezelni a szabályozó feszültségparancsát és az inverter kimeneti feszültségét. A vizsgált átlagolt invertermodell a közbenső köri $U_{dc}$ egyenfeszültségből és a $d_x\in[0,1]$ ($x\in\{a,b,c\}$) fázisonkénti kitöltési tényezőből számítja a kimeneti feszültséget. A kitöltési tényezőt egy szabályozási periódussal ($T_{ctrl}$) késlelteti. A közbenső kör felezőpontjához viszonyított feszültség:

$$
u_{x,k}
=\bigl(d_{x,k-1}-0{,}5\bigr)\,U_{dc},
\qquad x\in\{a,b,c\}.
\tag{9.1}
$$

A valós hajtáson elvégzett inverterlinearizáció alapján a szimuláció a kapcsolási holtidő és a félvezetők feszültségesésének hatását ideálisan kompenzáltnak tekinti. A mérési jelút áram- és szögkvantálást, áramkorlátozást és fázisáram-zajforrásokat tartalmaz. A vizsgált futások beállításait a 9.4.4. alfejezet rögzíti.

A motormodell fizikai rotorhelyzete a nyílt hurkú próbában a FOC visszacsatolási jele, a zárt hurkú próbában pedig a becslő egyszeri inicializálásának és kiértékelésének referenciája. A nyílt hurkú és zárt hurkú próbát, valamint a diagnosztikai kontrollt a 9.4.2. alfejezet különíti el.

## 9.2. A motor szimulációs modellváltozatai

A 9-2. ábra a három modellváltozatot szemlélteti a mágneses leírás és az áramrekonstrukció összevetésével. A reprezentációk részletes állapotegyenleteit a 9.2.1–9.2.3. alfejezetek tárgyalják.

![A három motorreprezentáció elvi összevetése](<abrak/figures/chapter9/fig_9_2_motor_model_representations.png>)

**9-2. ábra: A paraméteres motor, a külön LF/HF leírás és a közös harmonikus fluxusmodell elvi összevetése. Saját ábra az azonosított modellváltozatok és mérési adatforrások alapján.**

### 9.2.1. A paraméteres kiinduló motor

Az örökölt környezet villamos motorleírása állandó $L_d, L_q$ induktivitásokra, $R_s$ állórész-ellenállásra és $\Psi_{PM}$ permanensmágnes-fluxusra épült, közvetlenül követve az 5.1.3. alfejezet lineáris alapmodelljét. A szinkron forgó $d\text{--}q$ koordinátarendszerben az állórész-fluxus időbeli megváltozását és az abból algebrailag kifejezett áramkomponenseket az alábbi összefüggések adják meg:

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
i_d=\frac{\lambda_d-\Psi_{PM}}{L_d},
\qquad
i_q=\frac{\lambda_q}{L_q}.
\tag{9.2}
$$

Az állandó mágneses jellemzőkre épülő reprezentáció a motor ideális alapdinamikáját írja le. A 6. fejezetben azonosított főfluxus-telítődés és kereszttelítődés, valamint a 7.7.1. alfejezetben elemzett induktivitásmátrix főtengely-elfordulásának vizsgálatát a mérési felületekre épülő motormodell teszi lehetővé.

### 9.2.2. Külön kis- és nagyfrekvenciás modellág

A második motorreprezentáció a kisfrekvenciás (LF) alapharmonikus viselkedést és a nagyfrekvenciás (HF) injektálási választ két párhuzamos ágra bontja, amelyek kimeneti áramait a modell összegzi. A modell a teljes $\mathbf u_{dq}$ kapocsfeszültséget egy $\omega_c=2\pi\cdot 500\ \text{rad/s}$ sarokfrekvenciájú elsőrendű szűrőpárral választja szét kisfrekvenciás $\mathbf u_{dq}^{\mathrm{LF}}$ és nagyfrekvenciás $\mathbf u_{dq}^{\mathrm{HF}}=\mathbf u_{dq}-\mathbf u_{dq}^{\mathrm{LF}}$ összetevőre. Az LF-ág a kisfrekvenciás feszültségegyenlet integrálásával határozza meg a fluxusállapotot, majd az állandósult sebességraszter-mérésekből származó kétdimenziós inverz táblákkal ($\mathbf g_{\mathrm{LF}}$) számítja ki az alapharmonikus áramot. A HF-ág a külön, $1850\ \text{Hz}$ gerjesztéssel mért differenciális induktivitástáblákból állítja elő a nagyfrekvenciás áramösszetevőt:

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

Itt $\mathbf g_{\mathrm{LF}}(\boldsymbol\lambda_{dq}^{\mathrm{LF}})$ a mért kisfrekvenciás fluxustérkép kétdimenziós inverz keresőtábla-párja, amely a pillanatnyi $(\lambda_d^{\mathrm{LF}},\lambda_q^{\mathrm{LF}})$ fluxusállapothoz rendeli az alapharmonikus $(i_d^{\mathrm{LF}},i_q^{\mathrm{LF}})$ árammunkapontot. A nagyfrekvenciás ágban $\mathbf L_{dq}^{\mathrm{HF}}(\mathbf i_{dq}^{\mathrm{LF}})=\begin{bmatrix}L_{dd}&L_{dq}\\L_{dq}&L_{qq}\end{bmatrix}$ a kisfrekvenciás árammunkapontban kiértékelt szimmetrikus differenciális induktivitásmátrix. Ennek $2\times 2$-es inverze határozza meg a hordozófrekvenciás feszültségre adott $\mathbf i_{dq}^{\mathrm{HF}}$ áramválasz időbeli változását. A nagyfrekvenciás ág a mozgási feszültségtagot elhanyagolja. A két eltérő mérési adatút felépítését a 9-3. ábra szemlélteti.

![A kis- és nagyfrekvenciás mérési adatok eredete](<abrak/figures/chapter9/fig_9_3_lf_hf_measurement_origins.png>)

**9-3. ábra: A nagyfrekvenciás induktivitásmérés és a kisfrekvenciás fluxusraszter külön adatútja. Saját elvi ábra a mérési és adatfeldolgozási folyamat alapján.**

A kiinduló állapotban mindkét táblacsalád ugyanazon a $12\times 21$-es áramrácson ($i_d \in [-200, +20]\ \text{A}$, $i_q \in [-200, +200]\ \text{A}$) szerepel, a mérési maszk és az interpolációs beállítások azonban eltérnek. Az alapharmonikus fluxusválasz és a HFI-áramválasz így a saját mérési tartományára támaszkodik, külön mágneses leírással.

### 9.2.3. Közös fluxusállapotú, harmonikus motor

A harmadik motorreprezentáció a 6. fejezet (6.1)–(6.2) összefüggései szerinti, Autotune-mérésekből származó átlagos és szögfüggő ($\mathcal H=\{2,4,6\}$) fluxustáblákra épül. A teljes $\mathbf u_{dq}$ kapocsfeszültség egyetlen közös $\boldsymbol\lambda_{dq}$ fluxusállapotot hajt meg, és a teljes állórészáram meghatározása ebből a közös fluxusállapotból, szögfüggő inverz leképezéssel történik (9-4. ábra):

$$
\dot{\boldsymbol\lambda}_{dq}
=\mathbf u_{dq}-R_s\mathbf i_{dq}-\omega_e\mathbf J\boldsymbol\lambda_{dq},
\qquad
\mathbf i_{dq}
=\boldsymbol\lambda_{dq}^{-1}\!\left(\boldsymbol\lambda_{dq},\theta_e\right).
\tag{9.4}
$$

Itt $\boldsymbol\lambda_{dq}^{-1}(\boldsymbol\lambda_{dq},\theta_e)$ az átlagos $\boldsymbol\lambda_{dq,\mathrm{m}}(\mathbf i_{dq})$ fluxustérképet és a $\theta_e$ villamos szögtől függő felharmonikus korrekciós tagokat egyesítő $\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)$ karakterisztika numerikus inverze. A modell minden időlépésben a szögfüggetlen inverz táblából vett kezdeti áramközelítésből indulva állítja elő azt az $\mathbf i_{dq}$ áramvektort, amely az adott $\theta_e$ rotorhelyzet mellett reprodukálja az integrált $\boldsymbol\lambda_{dq}$ fluxuskapcsolódást.

![A közös harmonikus fluxusmodell áramrekonstrukciója](<abrak/figures/chapter9/fig_9_4_common_harmonic_flux_plant.png>)

**9-4. ábra: A közös fluxusállapotú motor áramrekonstrukciójának fő jelútja. Saját elvi ábra a tényleges Simulink-blokkok és kapcsolataik alapján.**

Ha a motormodell és a becslő ugyanazt a fluxustérképet használja, a szimuláció elsősorban az algoritmus belső konzisztenciáját ellenőrzi. A valós motor és a táblázatos modell eltéréseinek, valamint az inverteres és mérési zavaroknak a vizsgálata a 10. fejezet tesztpadi méréseinek feladata.

Az aktuálisan rendelkezésre álló szimulációs átlagfluxustábla külön numerikus ellenőrzésében a bilineáris cellaközépponti deriváltakból képzett Jacobi-mátrix szimmetrikus részének legkisebb sajátértéke $442$ cellából kettőben nem pozitív, minimuma $-0{,}774\ \mu\text{H}$. A két cella $i_d=-60\ldots-40\ \text{A}$ és $i_q=\pm(240\ldots260)\ \text{A}$ tartományban található, középpontjuk áramvektora körülbelül $255\ \text{A}$. A teljes rácson számított legnagyobb abszolút keresztdifferencia $57{,}7\ \mu\text{H}$. Ezek az aktuális szimulációs fluxustábla véges differenciás mutatói, nem a 6.6.1. alfejezet $196$ mért pontján szereplő induktivitásmátrix eredményei. A két cella kívül esik a $200\ \text{A}$ nagyságú áramkörön, és az eredmény önmagában nem igazolja sem a megengedett tartomány teljes pozitivitását, sem a fizikai motor passzivitási hibáját. A történeti szimulációk táblaváltozatával való azonosság külön igazolást igényel.

### 9.2.4. Modellváltozatok és mérési adatforrások

**9-1. táblázat: A motorreprezentációk szerepe és vizsgálati kerete.**

| Motorreprezentáció | Mágneses leírás | Vizsgálható jelenség | Vizsgálati keret |
|:---|:---|:---|:---|
| Paraméteres motor | Állandó induktivitások és mágnesfluxus | Szabályozási alapdinamika, ideális anizotrópia | Állandó mágneses paraméterek |
| Külön LF/HF ág | LF-fluxusraszter és külön HF-induktivitásmérés | Telítődéshez kötött alapharmonikus viselkedés, mért HF-válasz | Külön mérési eredményekre épülő LF- és HF-leírás |
| Közös harmonikus fluxusmodell | Autotune-alapú átlagos és szögfüggő fluxus | Közös állapotú motorválasz és rotorhelyzethez kötött harmonikusok | Közös adatforrásra épülő konzisztenciavizsgálat |

A három motorreprezentáció közül a 7. fejezetben tárgyalt kiinduló hibrid becslőhöz a külön LF/HF motormodell (9.2.2. alfejezet) tartozik, ezért a 9.4–9.5. szakaszok valamennyi szimulációs vizsgálata ezen a modellen futott. A közös harmonikus fluxusmodell (9.2.3. alfejezet) a 8. fejezetben levezetett teljes fluxustáblás változathoz készült szimulációs környezet, amelynek szerepét a 9.6. szakasz tárgyalja.

A két becslőváltozat eltérő motormodellre és kalibrációs táblákra támaszkodik, így a modellstruktúra, a mérési adatforrás és a becslőalgoritmus együttesen határozza meg a szimulált viselkedést. A fejezet a kiinduló eljárás hibáinak és azok okainak feltárására összpontosít.

## 9.3. A C-alapú vezérlés integrációja és időzítése

### 9.3.1. Modell és kézzel kezelt C-kód

A hajtáskörnyezet a kézzel kezelt motorvezérlő C-függvényeket Simulink C Function blokkokon keresztül hívja, míg a projekt más részeiben S-Function blokkok is szerepelnek. A közvetlen forráskód-integráció közös algoritmusmegvalósítást biztosít a szimuláció és a beágyazott vezérlés számára. A fordítóprogram, a lebegőpontos számítások és a hardveres ütemezés hatását a célmikrokontrolleren végzett futásiidő-mérés és numerikus ellenőrzés tárja fel.

### 9.3.2. Többsebességű végrehajtás

A kiinduló modellváltozatban a referencia-generátor hívási periódusa $1\ \text{ms}$, a C-alapú gyors szabályozásé $100\ \mu\text{s}$, a motor modelljének lépésköze pedig $10\ \mu\text{s}$, harmadrendű, rögzített lépésközű numerikus megoldóval. Egy referencia-periódusra így tíz gyors szabályozási periódus és száz szimulációs alaplépés jut (9-5. ábra).

![A kiinduló MIL-környezet időléptékei](<abrak/figures/chapter9/fig_9_5_historical_model_time_scales.png>)

**9-5. ábra: A referencia-generátor, a gyors szabályozás és a motor modelljének időléptékei. Saját arányábra a kiinduló konfiguráció alapján.**

A két tekercsrendszer gyors szabályozási feladata minden $100\ \mu\text{s}$-os ciklusban lefut. HFI üzemben a 7.4.3. alfejezet demodulációs összefüggéseinek alkalmazásához rögzített fázisviszony szükséges a feszültségkiadás, az egy periódusnyi PWM-tartás és az árammintavétel között.

## 9.4. A szimulációs vizsgálatok módszertana

### 9.4.1. Rögzített vizsgálati alap

A vizsgálatok alapja a 7. fejezetben tárgyalt hibrid eljárás, amely a külön LF/HF motorreprezentációt, a HFI- és SMO-ágat, valamint a hibrid átváltást együttesen tartalmazza. A vizsgálatok a C-források, a mágneses táblák és a megoldóbeállítások változatlan megőrzésével készültek, a belső állapotokat külön mérőkimenetek naplózták.

A környezet működőképességét egy $100\ \text{min}^{-1}$ sebességreferenciával, nulla nyomatékkéréssel és $0{,}1\ \text{s}$ időtartammal futtatott nyílt hurkú előzetes próba igazolta, a háttérben futó SMO mellett: a naplózott $78$ jel mindegyike végig véges maradt.

### 9.4.2. Nyílt hurkú és zárt hurkú próbák

A fejezetben a nyílt hurkú és zárt hurkú megnevezés a helyzetbecslő kimenetének FOC-ba történő visszacsatolására vonatkozik. Az áramszabályozás mindkét próbában zárt hurkú. A próbák három típusa különül el:

- **Nyílt hurkú próba:** a FOC a motormodell valódi rotorhelyzetét és sebességét használja, miközben a helyzetbecslő ugyanazon feszültség- és áramjelekből a háttérben számítja a becsült szöget és sebességet. A HFI-gerjesztés és a polaritáspróba ekkor is hat a motorra, amint azt a 9.4.4. alfejezet részletezi.
- **Zárt hurkú próba:** a FOC visszacsatolásába a becslő által számított szög és sebesség kerül, így bármilyen becslési vagy polaritáshiba közvetlenül visszahat az áramszabályozásra és a kifejtett elektromágneses nyomatékra. A terhelőgép sebességszabályozása ekkor is a tengely fizikai fordulatszámát használja, amint a valódi próbapadon is a terhelőpad saját jeladója tartja a fordulatszámot.
- **Valódi sebességgel segített diagnosztikai kontroll:** a FOC becsült helyzettel működik, a polaritáspróba alatt pedig a próbatengely szögét a modell valódi sebességének integrálásával számítja a kísérleti változat. Ez a fizikai sebességjelet segédjelként használó elrendezés a sebességbecslési hiba és a motormodell táblahatárának elkülönítését szolgálja (9.5.6. alfejezet).

Az összetartozó nyílt hurkú és zárt hurkú próbák motorparaméterei, kezdeti állapota, sebesség- és nyomatékprofilja, mintavétele, megoldóbeállításai és értékelési időablaka azonosak. A két próba között kizárólag a FOC visszacsatolásának forrása változik. A leálló próbák külön státuszt kapnak, az RMS-összesítés a teljes előírt értékelési ablakkal rendelkező futásokra terjed ki.

A kiinduló megvalósításban a két becslőág együttes engedélyezésekor a hibrid jelút közvetlenül a becsült helyzetet adja a FOC-nak, ezért a teljes HFI–SMO eljárás nyílt hurkú próbájához külön visszacsatolás-választó kapcsolóra volt szükség. A naplózás a nyílt hurkú és zárt hurkú próbákban is rögzítette a fizikai és a becsült rotorhelyzetet, a sebességet, a nyomatékkérést, a tényleges össznyomatékot, az áramokat, a feszültségkorlátozást és a becslő belső állapotait.

### 9.4.3. Kiértékelési mennyiségek

A teljes villamos szöghibát a korábbi fejezetek előjelkonvenciójával, a $[-\pi,\pi)$ tartományra visszahajtva (körszöghelyesen) képezzük:

$$
\tilde\theta_e(t)
=\operatorname{wrap}_{[-\pi,\pi)}
\bigl(\theta_e(t)-\hat\theta_e(t)\bigr).
\tag{9.5}
$$

Az idődiagramok a villamos szöghibát visszahajtás nélkül, a $\pm180^\circ$-os határon át is folytonos görbével ábrázolják. A hibamutatók a (9.5) szerinti körszöghelyes hibából készülnek.

A nagyfrekvenciás szalienciaalapú helyzetbecslés hibajele a 7.4.5. alfejezetben levezetett $2\tilde\theta_e$-függés miatt $\pi$ ($180^\circ$) periódusú. Ez polaritás-kétértelműséget, más néven ambiguitást okoz: a szögkövető hurok a helyes és az azzal ellentétes mágneses irány környezetében egyaránt beállhat ($\tilde\theta_e=0^\circ$ és $\tilde\theta_e=\pm 180^\circ$). A tengelykövetés pontosságának és a mágneses polaritás helyességének külön értékelésére ezért a $\pi$ szerint visszahajtott mágneses tengelyhibát is definiáljuk:

$$
\tilde\theta_{\mathrm{axis}}(t)
=\operatorname{wrap}_{[-\pi/2,\pi/2)}
\bigl(\theta_e(t)-\hat\theta_e(t)\bigr).
\tag{9.6}
$$

Egy előre kijelölt, $N$ mintás időablakban a teljes villamos szöghiba négyzetes középértéke (RMS) az alábbi összefüggéssel számítható. A $\tilde\theta_{\mathrm{axis}}$ tengelyhiba RMS-értéke ugyanígy képezhető:

$$
\theta_{\mathrm{RMS}}
=\sqrt{\frac{1}{N}\sum_{k=1}^{N}\tilde\theta_{e,k}^{\,2}}.
\tag{9.7}
$$

A tengelyhiba visszahajtása mintánként, az RMS számítása előtt történik. A tengelyhiba és a teljes szöghiba együttes értékelése különíti el a tengelykövetés pontosságát és a mágneses polaritás helyességét. A beállási szakaszt és az állandósult működést előre rögzített értékelési ablak választja el. A tényleges munkapontot a nyomaték, a sebesség és a rendelkezésre álló korlátozási jelek jellemzik.

### 9.4.4. Az előzetes vizsgálatok összeállítása

A teljes munkaponti mátrix lefuttatása előtt négy nyílt hurkú előzetes próba készült: álló helyzeti HFI, terhelt kis sebességű HFI, terhelt SMO és pozitív forgásirányú átváltási rámpa. A motormodell az előírt kezdeti sebességgel indul, a becslő pedig a futás kezdetén egyszeri, pontos szög- és sebesség-kezdetiértéket kap. A villamos állapotok és az áramszabályozó indulási tranziense az állandósult állapotot megelőző beállási szakaszban zajlik.

A nyílt hurkú próbában is aktív marad a 7.4.6. alfejezet szerinti nagyfrekvenciás feszültséginjektálás és polaritásvizsgálat. A polaritáspróba impulzusai alatt a szabályozási koordinátarendszer $d$-tengelyű $u_d$ feszültségparancsát a próbafeszültség váltja fel, a $q$-tengelyű $u_q$ feszültségparancs értéke nulla, az áramszabályozó integrátorai pedig alaphelyzetbe kerülnek. A polaritásvizsgálat ezért a nyílt hurkú próbákban is befolyásolja a motor gerjesztését és a becslő állapotát.

Az állandó alapjelű futások hossza $0{,}5\ \text{s}$, a kiértékelési ablak pedig a $0{,}4\ldots0{,}5\ \text{s}$ szakasz, míg a $2{,}2\ \text{s}$-os rámpánál a teljes futásidő szerepel a kiértékelésben. A $10\ \mu\text{s}$ lépésközű fizikai állapotokat a kiértékelés a becslő $100\ \mu\text{s}$-os időrácsára illeszti, a nyomatékkérést pedig mintatartással kezeli.

A vizsgált konfigurációban a fázisáramokhoz hozzáadott véletlen zaj amplitúdója nulla, a mérési jelek kvantálása aktív. A modell kvantálóblokkjai a fázisáramokat $0{,}1554\ \text{A}$, a visszacsatolt villamos rotorhelyzetet pedig $0{,}000767\ \text{rad}$ lépésközű diszkrét értékekre kerekítik. A lépésközöket a modell árammérési átalakítása és szögjeladó-felbontása határozza meg. A futások így kvantálási hibával terhelt, hozzáadott véletlen zaj nélküli jelekkel készültek.

Az idődiagramok narancssárga sávja az indulási polaritásvizsgálatot jelöli az ismételt próbákkal együtt, lezáró szaggatott vonala az első befejezett döntés időpontját adja meg. Ez az álló helyzeti nyílt hurkú próbában $51{,}9\ \text{ms}$, a terhelt, nyílt hurkú HFI-próbában $103{,}9\ \text{ms}$. A zöld sáv az RMS-mutatók értékelési ablaka. A hibrid ábrákon az egységnyi keverési súly a HFI-, a nulla súly az SMO-ág kizárólagos működését jelöli.

**9-2. táblázat: A négy nyílt hurkú előzetes próba hibamutatói.**

| Előzetes eset | Villamos szöghiba RMS | Sebességbecslési hiba RMS | Össznyomaték-követési hiba RMS |
|:---|:---|:---|:---|
| HFI, álló helyzet, nulla nyomatékkérés | $3{,}336^\circ$ | $6{,}420\ \text{min}^{-1}$ | $0{,}014\ \text{N}\,\text{m}$ |
| HFI, $100\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ kérés | $179{,}205^\circ$ | $6{,}339\ \text{min}^{-1}$ | $0{,}532\ \text{N}\,\text{m}$ |
| SMO, $1000\ \text{min}^{-1}$, $+5\ \text{N}\,\text{m}$ kérés | $0{,}383^\circ$ | $1{,}510\ \text{min}^{-1}$ | $0{,}505\ \text{N}\,\text{m}$ |
| Hibrid rámpa, nulla nyomatékkérés | $10{,}791^\circ$ | $13{,}553\ \text{min}^{-1}$ | $1{,}129\ \text{N}\,\text{m}$ |

A sebességbecslési hiba a motor valódi és becsült sebességének különbsége. A négy nyílt hurkú előzetes próba idődiagramjait a 9.5.1–9.5.3. alfejezetek a megfelelő zárt hurkú próbákkal együtt elemzik, a teljes munkaponti összesítést a 9.5.4. alfejezet mutatja be. A három összehasonlító zárt hurkú próba az előzetes próbák egyszeri inicializálását és becslőparamétereit változatlanul tartja.

## 9.5. Munkaponti, profil- és diagnosztikai vizsgálatok

A vizsgálatsorozat négy nyílt hurkú előzetes próbára, $111$ munkaponti és átváltási próba nyílt hurkú és zárt hurkú párjára, valamint nyolc eredeti üzemi profil nyílt hurkú és zárt hurkú próbájára épül. Az összehasonlítások közös alapjelekkel, azonos paraméterezéssel és értékelési ablakkal készültek. A bemutatás először az azonos alapjelű próbák válaszait hasonlítja össze, majd a munkaponti térképeket és a vezetési ciklusokat összesíti. A polaritásdiagnosztika külön záróblokkba kerül.

**9-3. táblázat: A kiinduló becslő egyeztetett vizsgálati tartománya.**

| Vizsgálat | Mechanikai fordulatszám | Teljes EPS-nyomatékkérés | Vizsgált hatás |
|:---|:---|:---|:---|
| HFI-munkapontok | $0$, $\pm100$, $\pm300\ \text{min}^{-1}$ | $0$, $\pm5$, $\pm10$, $\pm15$, $\pm20\ \text{N}\,\text{m}$ | Terhelés, sebesség és forgásirány hatása |
| SMO-munkapontok | $\pm500$, $\pm1000$, $\pm2000\ \text{min}^{-1}$ | Ugyanazon nyomatékpontok | Nagyobb sebességű követés és munkapontfüggés |
| Hibrid átváltás | $200\to600\to200\ \text{min}^{-1}$, mindkét forgásirányban | Állandó $0$, $+20$ vagy $-20\ \text{N}\,\text{m}$ | Átadás gyorsítás és lassítás alatt |
| Vezetési ciklusok | Az eredeti profilvektor szerint | Az eredeti profilvektor szerint | Teljes hajtás változó üzemi feltételek mellett |

### 9.5.1. Kis sebességű HFI és terhelésváltozás

A HFI-vizsgálatok először álló helyzetben, nulla nyomatékkéréssel ellenőrzik a becslő viselkedését, majd ugyanazt a terhelt munkapontot hasonlítják össze nyílt hurkú és zárt hurkú próbában. Az aktív terhelési kör mindkét elrendezésben a fizikai fordulatszámot szabályozza.

![Álló helyzeti nyílt hurkú HFI-próba](<abrak/figures/chapter9/pilot/pilot_hfi_standstill.png>)

**9-6. ábra: Álló helyzeti nyílt hurkú HFI-próba nulla nyomatékkéréssel. A fizikai és becsült sebesség, a villamos szöghiba és az össznyomaték idődiagramja.**

Az álló helyzeti alapvizsgálatban a fizikai sebesség gyakorlatilag nulla maradt, de a becsült sebesség ingadozott (9-6. ábra, 9-2. táblázat). A terhelt összehasonlítás munkapontja $100\ \text{min}^{-1}$ és $+5\ \text{N}\,\text{m}$, közös értékelési ablaka $0{,}4\ldots0{,}5\ \text{s}$ (9-7–9-8. ábra).

![Terhelt kis sebességű nyílt hurkú HFI-próba](<abrak/figures/chapter9/pilot/pilot_hfi_100rpm_5nm.png>)

**9-7. ábra: Nyílt hurkú HFI-próba $100\ \text{min}^{-1}$ sebességreferenciával és $+5\ \text{N}\,\text{m}$ össznyomatékkéréssel. A villamos szöghiba visszahajtás nélküli idődiagramja a félfordulatos polaritáshibát mutatja.**

![Zárt hurkú HFI-próba hibás nyomatékiránya](<abrak/figures/chapter9/closedloop/pilot_closed_hfi_100rpm_5nm.png>)

**9-8. ábra: Ugyanazon HFI-munkapont zárt hurkú próbája. Az aktív terhelés fenntartja a fordulatszámot, miközben a motor nyomatékának előjele helytelen.**

**9-4. táblázat: A nyílt hurkú és zárt hurkú HFI-próba összehasonlítása a közös $0{,}4\ldots0{,}5\ \text{s}$ ablakban.**

| Próba | Teljes szöghiba RMS [°] | Tengelyhiba RMS [°] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|:---|:---|:---|:---|:---|
| Nyílt hurkú | 179,205 | 0,995 | 100,929 | 5,532 |
| Zárt hurkú | 152,941 | 27,079 | 99,234 | −4,643 |

A nyílt hurkú próbában a kis tengelyhiba az ellentétes mágneses irány követésével párosul. A zárt hurkú próbában a visszacsatolt polaritáshiba hatására az előírt $q$-tengelyű $i_q$ áram fékezőnyomatékot hoz létre, és a tengelyhiba is megnő (9-4. táblázat). A fizikai sebességet mindkét próbában az aktív terhelés tartja az előírt érték közelében.

A nyílt hurkú próba jelútjainak és egyszeri inicializálásának ellenőrzése a terhelt esetben az indulási polaritásdöntésre vezette vissza a félfordulatos eltérést. A 9.5.6. alfejezet ennek okait vizsgálja. A nyílt hurkú próbában a kért értéknél nagyobb átlagnyomaték a referencia-generátor előrecsatolt munkaponti táblája és a motormodell LF-fluxustáblája közötti kalibrációs eltérést tükrözi.

### 9.5.2. Nagyobb sebességű SMO

Az SMO összehasonlító próbája $1000\ \text{min}^{-1}$ sebességreferenciával és $+5\ \text{N}\,\text{m}$ nyomatékkéréssel készült. A nyílt hurkú és zárt hurkú próba eredményeit a 9-9–9-10. ábra és a 9-5. táblázat mutatja be.

![Terhelt nyílt hurkú SMO-próba](<abrak/figures/chapter9/pilot/pilot_smo_1000rpm_5nm.png>)

**9-9. ábra: Nyílt hurkú SMO-próba $1000\ \text{min}^{-1}$ sebességreferenciával és $+5\ \text{N}\,\text{m}$ össznyomatékkéréssel.**

![Terhelt zárt hurkú SMO-próba](<abrak/figures/chapter9/closedloop/pilot_closed_smo_1000rpm_5nm.png>)

**9-10. ábra: Ugyanazon SMO-munkapont zárt hurkú próbája.**

**9-5. táblázat: A nyílt hurkú és zárt hurkú SMO-próba összehasonlítása a közös $0{,}4\ldots0{,}5\ \text{s}$ ablakban.**

| Próba | Teljes szöghiba RMS [°] | Átlagsebesség [min⁻¹] | Átlagnyomaték [N m] |
|:---|:---|:---|:---|
| Nyílt hurkú | 0,383 | 1000,884 | 5,505 |
| Zárt hurkú | 0,472 | 1000,881 | 5,485 |

Ebben a munkapontban a zárt hurkú próba is kis szöghibát és helyes nyomatékirányt mutatott. A kért értéknél nagyobb tényleges nyomaték mindkét próbában megjelent. Az SMO teljes vizsgálati tartományát a 9.5.4. alfejezet értékeli.

### 9.5.3. HFI–SMO átváltás

A nulla nyomatékkérésű, $200\to600\to200\ \text{min}^{-1}$ sebességrámpa $500\ \text{min}^{-1}/\text{s}$ meredekséggel lépi át a 7.6. alfejezet szerinti $350$ és $450\ \text{min}^{-1}$ hiszterézises küszöböt. Az összehasonlítás a nyílt hurkú és zárt hurkú próbában is a teljes $2{,}2\ \text{s}$ futásidőt, tehát az indulási tranzienst is tartalmazza (9-11–9-12. ábra).

A szöghiba felső ábrázolási határa mindkét idődiagramon $30^\circ$. Az indulási csúcs e fölé nyúlik, de az RMS-számítás továbbra is valamennyi mintát tartalmazza.

![A hibrid helyzetbecslő nyílt hurkú átváltási próbája](<abrak/figures/chapter9/pilot/pilot_hybrid_ramp_200_600_200.png>)

**9-11. ábra: A hibrid becslő nyílt hurkú próbája nulla nyomatékkérésű sebességrámpával.**

![A hibrid helyzetbecslő zárt hurkú átváltási próbája](<abrak/figures/chapter9/closedloop/pilot_closed_hybrid_200_600_200.png>)

**9-12. ábra: A hibrid becslő zárt hurkú próbája ugyanazon sebességrámpával.**

**9-6. táblázat: A nyílt hurkú és zárt hurkú próba összehasonlítása a teljes $0\ldots2{,}2\ \text{s}$ átváltási profilra.**

| Próba | Teljes szöghiba RMS [°] | Sebességbecslési hiba RMS [min⁻¹] | Nyomatékkövetési hiba RMS [N m] |
|:---|:---|:---|:---|
| Nyílt hurkú | 10,791 | 13,553 | 1,129 |
| Zárt hurkú | 10,838 | 13,731 | 1,047 |

A két próba teljes profilra számított hibái közeliek. A nyílt hurkú próba legnagyobb szöghibája az indulás alatt jelentkezett. A (7.41)–(7.43) szerinti állapotátadás és inaktív ági szögkövetés összehangolja a két becslő szögét. A terhelt és az ellenkező forgásirányú rámpák összesítése a 9.5.4. alfejezetben szerepel.

### 9.5.4. A teljes munkaponti mátrix eredményei

A 9-3. táblázat valamennyi előírt sebesség–nyomaték kombinációjára elkészült a nyílt hurkú és zárt hurkú próba, összesen $45$ HFI- és $54$ SMO-munkapontban. Az összehasonlításban az alapjelek, a motor- és becslőparaméterek, az egyszeri inicializálás és az értékelési ablak azonosak. Az eredeti becslőalgoritmus, injektálás és polaritásvizsgálat változatlan maradt. A numerikusan leállt próbákat a térképek szürke cellával jelölik.

A HFI-rács két térképe a teljes szöghibát és a polaritástól független tengelyhibát mutatja ugyanazon munkapontokon, a közös $0{,}4\ldots0{,}5\ \text{s}$ értékelési ablakban (9-13–9-14. ábra).

![A teljes HFI-rács nyílt hurkú és zárt hurkú villamos szöghibája](<abrak/figures/chapter9/comparison/comparison_hfi_angle_rms.png>)

**9-13. ábra: A HFI-munkapontok villamos szöghibájának RMS-értékei. Felül a nyílt hurkú, alul a zárt hurkú próba, azonos színskálával. A szürke cellák numerikusan leállt próbát jelölnek.**

![A HFI-rács nyílt hurkú és zárt hurkú mágneses tengelyhibája](<abrak/figures/chapter9/comparison/comparison_hfi_axis_rms.png>)

**9-14. ábra: Ugyanazon HFI-munkapontok mágneses tengelyhibájának RMS-értékei, a (9.6) szerinti, polaritástól független kiértékeléssel. Felül a nyílt hurkú, alul a zárt hurkú próba, azonos színskálával.**

A nyílt hurkú HFI-próbák közül $27$ esetben $0{,}481^\circ\ldots6{,}050^\circ$, a fennmaradó $18$ esetben $175{,}434^\circ\ldots179{,}468^\circ$ teljes RMS-szöghiba adódott. A tengelyhiba RMS-értéke ugyanakkor mind a $45$ pontban az előbbi, kis hibájú tartományban maradt. Ez a 9.4.3. alfejezet szerinti polaritás-kétértelműséget szemlélteti: a hibás polaritású pontokban a becslő kis tengelyhibával követi az ellentétes mágneses irányt.

A zárt hurkú HFI-próbák közül $41$ végigfutott, $4$ numerikusan leállt. A végigfutott próbák teljes RMS-szöghibája $0{,}666^\circ\ldots178{,}496^\circ$, tengelyhibája $0{,}666^\circ\ldots88{,}138^\circ$ közé esett. A nem nulla nyomatékkérésű $36$ végigfutott pont közül $19$ esetben a tényleges átlagnyomaték előjele ellentétes volt a kéréssel. A visszacsatolt helyzethiba így a tengelykövetést és a nyomatékképzést egyaránt befolyásolta.

![A teljes SMO-rács nyílt hurkú és zárt hurkú villamos szöghibája](<abrak/figures/chapter9/comparison/comparison_smo_angle_rms.png>)

**9-15. ábra: Az SMO-munkapontok villamos szöghibájának RMS-értékei a $0{,}4\ldots0{,}5\ \text{s}$ értékelési ablakban. Felül a nyílt hurkú, alul a zárt hurkú próba, azonos színskálával.**

Az SMO-rács nyílt hurkú RMS-szöghibája $0{,}383^\circ\ldots13{,}838^\circ$ közötti, terhelés- és forgásirány-függő értékeket vesz fel (9-15. ábra). A negatív, $20\ \text{N}\,\text{m}$ nagyságú kérés mellett mindkét $2000\ \text{min}^{-1}$ fordulatszámú pontban megközelítőleg $-18{,}15\ \text{N}\,\text{m}$ tényleges átlagnyomaték alakult ki.

A zárt hurkú SMO-próbák mind az $54$ pontban végigfutottak, $0{,}472^\circ\ldots134{,}878^\circ$ RMS-szöghibával. A nem nulla nyomatékkérésű $48$ pont közül $10$ esetben ellentétes előjelű tényleges átlagnyomaték alakult ki. A legnagyobb eltérések az azonos előjelű sebességreferenciájú és nyomatékkérésű, nagyobb terhelésű pontokban jelentkeztek.

Összegezve, a kiinduló becslő zárt hurkú próbáiban $95$ végigfutott állandósult pontból ($41$ HFI + $54$ SMO) $84$ volt terhelt ($36$ HFI + $48$ SMO), és ezek közül $29$ pontban ($19$ HFI + $10$ SMO) alakult ki ellentétes előjelű átlagnyomaték, azaz $29/84 = 34{,}5\%$. A $11$ darab $0\ \text{N}\,\text{m}$ kérésű pontot is a nevezőbe számítva az arány $29/95 = 30{,}5\%$. A terhelt HFI-pontok közül $4$ leállt ($4/40$), ezért a terhelt HFI-pontok nevezője $36$, nem $40$.

Az áramszabályozó injektálás előtti feszültségkorlátozása naplózható volt. Az injektálás utáni PWM-telítés és az áramkorlátozás elkülönítése további állapotjelzéseket igényel.

A két forgásirányban, három nyomatékszinten futtatott $12$ nyílt hurkú és zárt hurkú próbapár eredményeit a 9-7. táblázat foglalja össze. Az $50\ \text{min}^{-1}/\text{s}$ meredekségű profilok $16{,}6\ \text{s}$, az $500\ \text{min}^{-1}/\text{s}$ meredekségűek $2{,}2\ \text{s}$ hosszúak, így a teljes futásra számított RMS eltérő súllyal tartalmazza az indulási tranzienst.

**9-7. táblázat: Az átváltási próbák teljes profilra számított villamos szöghibájának RMS-értékei. A cellák első értéke a nyílt hurkú, második értéke a zárt hurkú próbához tartozik.**

| Forgásirány | Össznyomatékkérés [N m] | RMS, 50 min⁻¹/s rámpa [°] | RMS, 500 min⁻¹/s rámpa [°] |
|:---|:---|:---|:---|
| Pozitív | 0 | 4,130 / 4,157 | 10,791 / 10,838 |
| Pozitív | +20 | 176,267 / Leállt | 175,407 / 63,073 |
| Pozitív | −20 | 7,035 / 101,849 | 14,681 / 102,531 |
| Negatív | 0 | 5,259 / 5,224 | 11,592 / 11,397 |
| Negatív | +20 | 6,663 / 101,394 | 13,757 / 101,674 |
| Negatív | −20 | 4,301 / Leállt | 4,936 / 73,530 |

A zárt hurkú rámpák közül $10$ végigfutott, $2$ leállt. A nulla nyomatékkérésű, végigfutott $4$ próbapárban a nyílt hurkú és zárt hurkú RMS-szöghiba legnagyobb eltérése $0{,}195^\circ$ volt.

A pozitív irányú, $+20\ \text{N}\,\text{m}$ kérésű nyílt hurkú próbák közel félfordulatos hibája ($176{,}267^\circ$ és $175{,}407^\circ$) a kezdeti HFI-polaritásdöntésből és annak az SMO-ágra való átörökítéséből származik. A $\bmod\,180^\circ$ szerinti tengelyhiba ezekben a profilokban $4{,}232^\circ$, illetve $5{,}958^\circ$ maradt.

### 9.5.5. Az eredeti vezetési ciklusok

A nyolc eredeti profil (öt kormánymozdulati adatsor és három kézzel kialakított terhelési próba, összesen $133{,}51\ \text{s}$) a sebesség és a nyomaték együttes változásának hatását vizsgálja. A profilnevek fok/másodperc értékei a kormánykerékre vonatkoznak, a szimuláció bemenete viszont a motor mechanikai fordulatszáma és a teljes EPS-nyomatékkérés. A nyílt hurkú és zárt hurkú próbák összesítését a 9-8. táblázat, a 120 fok/másodperces parkolási profil két próbáját közvetlenül utána a 9-16–9-17. ábra mutatja.

**9-8. táblázat: Az eredeti profilok teljes időablakú villamos szöghibájának és össznyomaték-követési hibájának RMS-értékei. A cellákban a nyílt hurkú / zárt hurkú próba értékei szerepelnek.**

| Profil jellege | Időtartam [s] | Villamos szöghiba RMS [°] | Össznyomaték-követési hiba RMS [N m] |
|:---|:---|:---|:---|
| Parkolási kormányzás, 120 fok/másodperc | 34,20 | 2,738 / 4,561 | 0,972 / 1,439 |
| Parkolási kormányzás, 250 fok/másodperc | 17,20 | 6,172 / 5,398 | 1,147 / 1,016 |
| Parkolási kormányzás, 350 fok/másodperc | 13,20 | 7,016 / 6,736 | 1,115 / 1,635 |
| Kitérő manőver, 540 fok/másodperc | 8,20 | 3,539 / 4,132 | 0,644 / 1,257 |
| Nyolcas alakú profil | 39,20 | 2,407 / 2,699 | 0,607 / 1,430 |
| Kis sebességű, kézzel kialakított terhelési próba | 9,01 | 2,786 / 113,623 | 0,632 / 16,136 |
| Nagy sebességű, kézzel kialakított terhelési próba | 2,50 | 175,152 / 103,909 | 1,153 / 18,275 |
| Átváltási terhelési próba | 10,00 | 3,207 / Leállt | 0,704 / Leállt |

A nyolc zárt hurkú ciklusból $7$ végigfutott, $1$ leállt. A leállt próbák helyén a táblázat a futás kimenetelét jelöli.

A 9-8. táblázat nagy sebességű, kézzel kialakított terhelési próbája $350\ \text{min}^{-1}$ kezdeti motorfordulatszámról, a HFI-ággal indul. Nyílt hurkú próbájának $175{,}152^\circ$-os teljes RMS-szöghibája az induláskori hibás HFI-polaritásból és annak SMO-ra történő állapotátadásából adódik a (7.41) összefüggés szerint.

![A parkolási profil teljes nyílt hurkú próbája](<abrak/figures/chapter9/cycles/pilot_original_park_steer_120deg_s.png>)

**9-16. ábra: A 120 fok/másodperces parkolási profil nyílt hurkú próbája hibrid becslővel. A hosszú futás az egészértékű túlcsordulást figyelmeztetésként kezelő beállítással készült.**

![Ugyanazon parkolási profil teljes zárt hurkú próbája](<abrak/figures/chapter9/closed_cycles/pilot_closed_original_park_steer_120deg_s.png>)

**9-17. ábra: A 120 fok/másodperces parkolási profil zárt hurkú próbája, a 9-16. ábrával azonos sebesség- és nyomatékprofillal.**

A parkolási profil RMS-szöghibája a nyílt hurkú próbában $2{,}738^\circ$, a zárt hurkú próbában $4{,}561^\circ$. Az össznyomaték-követési RMS-hiba rendre $0{,}972\ \text{N}\,\text{m}$ és $1{,}439\ \text{N}\,\text{m}$. A visszacsatolás zárásával a becslési hiba az áramszabályozásra és a nyomatékra is visszahat, különösen a nulla sebesség körüli átváltásokban. A nyomatékdiagram mindkét próbában a referencia-generátor által korlátozott és továbbadott kérést tartalmazza.

### 9.5.6. A polaritáshiba célzott diagnosztikája

A 9.5.1. alfejezet $100\ \text{min}^{-1}$ sebességreferenciájú, $+5\ \text{N}\,\text{m}$ kérésű zárt hurkú HFI-próbájában ellentétes irányú motornyomaték alakult ki. Az okok elkülönítésére célzott szimulációs kontrollpróbák készültek. A kísérleti változat a polaritáspróba alatt a becsült sebességgel továbbforgatja a próbafeszültség irányát meghatározó próbatengelyt. Az egyik további kontroll a továbbvezetéshez a motormodell valódi sebességét használja, a másik a kísérleti változat várakozási idejét növeli $20\ \text{ms}$-ról $100\ \text{ms}$-ra. A 9-9. táblázat az eredményeket, a 9-18–9-19. ábra a kétféle sebességjellel végzett próbát mutatja.

**9-9. táblázat: A polaritásdiagnosztika összehasonlító eredményei a $0{,}4\ldots0{,}5\ \text{s}$ ablakban. A munkapont az előírt sebességet és nyomatékot, az utolsó oszlop a tényleges átlagnyomatékot adja meg. A kísérleti változat becsült sebességgel vezeti tovább a próbatengelyt.**

| Vizsgálati kérés | Változat | Szöghiba RMS [°] | Átlagnyomaték [N m] |
|:---|:---|:---|:---|
| 100 min⁻¹, +5 N m | Eredeti | 152,941 | −4,643 |
| 100 min⁻¹, +5 N m | Kísérleti | 152,759 | −4,637 |
| 0 min⁻¹, +5 N m | Eredeti | 1,147 | 5,540 |
| 0 min⁻¹, +5 N m | Kísérleti | 1,052 | 5,538 |
| 100 min⁻¹, 0 N m | Eredeti | 178,496 | −0,000100 |
| 100 min⁻¹, 0 N m | Kísérleti | 178,491 | −0,000261 |
| 100 min⁻¹, +5 N m | Valódi sebességgel segített kontroll | 0,602 | 5,533 |
| 100 min⁻¹, +5 N m | Kísérleti, 100 ms előzetes várakozással | 152,945 | −4,643 |

![A kísérleti változat zárt hurkú próbájában fennmaradó nyomatékirányhiba](<abrak/figures/chapter9/polarity_motion/pilot_diag_hfi_100rpm_5nm.png>)

**9-18. ábra: A próbatengelyt becsült sebességgel továbbvezető kísérleti változat zárt hurkú próbája $100\ \text{min}^{-1}$ sebességreferencia és $+5\ \text{N}\,\text{m}$ kérés mellett.**

![A valódi sebességet használó diagnosztikai kontroll](<abrak/figures/chapter9/polarity_truth/pilot_diag_hfi_100rpm_5nm.png>)

**9-19. ábra: Ugyanazon munkapont diagnosztikai kontrollja valódi sebességgel továbbvezetett próbatengellyel.**

A becsült sebességű továbbvezetéssel és a hosszabb várakozással végzett külön próbákban megmaradt a hibás nyomatékirány, míg a valódi sebességgel segített kontrollban helyreállt a követés. Ez a sebességbecslési tranziens szerepét jelzi. Az azonos állapotból, ellentétes előjelű feszültségimpulzussal indított kontrollpróbák emellett feltárták, hogy a pozitív gerjesztés túllépi az LF-inverztábla felső érvényességi határát, így a polaritásdöntés korlátozott modellválaszra támaszkodik.

**Következtetés.** A HFI–SMO rendszer továbbfejlesztésének fő iránya a terhelésfüggő mágneses viselkedés pontosabb leírása és a polaritásbecslés megbízhatóságának növelése. A 8. fejezet teljes fluxustérképes eljárása ezt közös mágneses modellre, munkapontfüggő differenciális induktivitásra, induláskori és újrazáráskori polaritásazonosításra, valamint a megerősített polaritás megőrzésére építve célozza.

## 9.6. A teljes fluxustáblás helyzetbecslő MIL-vizsgálata

### 9.6.1. Szimulációs illesztés, diagnosztika és inverter-holtidő

A 8. fejezetben levezetett, teljes fluxustérképre épülő helyzetbecslő szimulációs ellenőrzése a 9.2.3. alfejezet közös harmonikus fluxusmodelljén ($T_{\mathrm{plant}}=2{,}5\ \mu\text{s}$, azaz $400\ \text{kHz}$ lépésközű tíz-iterációs csillapított Newton-inverzióval működő motormodellen) történt [[23]](https://doi.org/10.1109/TIA.2006.882646), [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[62]](https://doi.org/10.1109/TMAG.2008.2001419). A kézzel írt beágyazott C-modulok a Simulink környezetben három, $T_s=100\ \mu\text{s}$ periódusidővel ütemezett C-függvényillesztő blokkon keresztül kapcsolódnak a kéttekercselésű hajtásmodellhez:

1. **Bemeneti és kalibrációs illesztés:** fogadja a két becslőág engedélyező jeleit és a $20$ kalibrációs paramétert, majd jelzi a szabályozási bemenetek rendelkezésre állását.
2. **Kéttekercselésű mezőorientált szabályozás:** a $21$ fizikai és szabályozási bemenetből a (8.9)–(8.11) szerinti ciklust hajtja végre, majd előállítja a $32$ szabályozási kimenetet és jelzi a számítás befejezését.
3. **Diagnosztikai kiolvasás:** a szabályozási ciklus befejezése után mindkét tekercsrendszer állapotait rögzíti. A koordinátor, a HFI és az SMO állapotait elkülönítő jelcsoportok összesen $58$ diagnosztikai mennyiséget tartalmaznak.

A 9.1.3. alfejezet ideális átlagolt invertermodelljének kiegészítésére a továbbfejlesztett MIL-környezet a fizikai félvezető-hidak holtidő-feszültségesését is modellezi [[26]](https://doi.org/10.1109/63.486169), [[33]](https://doi.org/10.1109/TIA.2005.844411). Bekapcsolt inverter-holtidő mellett az $x\in\{a,b,c\}$ fázis effektív kitöltési tényezője a $D_{\mathrm{dead}}=0{,}02425$ holtidő-aránytól és az $I_{\mathrm{slope}}=5{,}0\ \text{A}$ árammeredekségi paramétertől függ:

$$
d_{x,\mathrm{eff}}
=d_x-\frac{D_{\mathrm{dead}}}{2}\,\operatorname{sat}_{1}\!\left(\frac{\bar i_{x,200\,\mu\mathrm{s}}}{I_{\mathrm{slope}}}\right),
\qquad
x\in\{a,b,c\},
\tag{9.8}
$$

ahol $\bar i_{x,200\,\mu\mathrm{s}}$ a $200\ \mu\text{s}$-os fél vivőperiódusra átlagolt fázisáram. A (8.11) szerinti kapocsfeszültség-rekonstrukció ezt a feszültségveszteséget a megfigyelő bemenetén kompenzálja [[13]](https://doi.org/10.1109/TPEL.2017.2783920), míg az indulási pólusteszt és az előszinkronizált átváltás a [[87]](https://doi.org/10.3390/electronics15163526), [[88]](https://doi.org/10.1109/TIA.2008.921418) elveket követi.

A kétpontos FIR vivőkioltás és a fél amplitúdós első két vivőlépés hatását a bemutatott vizsgálat az összeállított becslő részeként értékeli. Külön-külön vett javulásuk számszerűsítése azonos körülmények között rögzített, párosított idősorokat igényelne.

### 9.6.2. Állóhelyzeti indulás, 180°-os pólusfordítás és dinamikus HFI-rámpák

A zárt hurkú elfogadási kiértékelés mindkét tekercsrendszer szög- és sebességkövetését a rámpa végétől számított $0{,}2\ \text{s}$ türelmi idő után értékeli. A fő korlátok:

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

A sebességfeltétel a becsült és a tényleges villamos szögsebesség különbségére vonatkozik. Négy póluspár esetén az $5\ \text{rad/s}$ korlát mechanikai megfelelője $5\cdot60/(4\cdot2\pi)=11{,}9366\ \text{min}^{-1}$. Ettől külön mennyiség a tényleges és az előírt mechanikai fordulatszám követési hibája, amely az elfogadási feltétel hatókörén kívül esik. Az értékelési szabályok és az adatforrások összerendelése a reprodukciós háttéranyagban szerepel.

A nyomatékfeltételben $\Delta M$ a munkaponti átlagnyomaték és a kérés különbsége; a pillanatnyi csúcseltéréstől külön értelmezendő. Az áramcsúcsot a teljes munkapontablakban ellenőrzik. A zajteszt szög-, sebesség- és beállásiidő-adatai, valamint státuszai egyeznek a két archivált szimuláció mentett elfogadási eredményeivel. Az ellenőrzés a mentett kiértékelések összevetésére korlátozódott; a teljes nyers idősor újrafeldolgozása és a szimuláció ismétlése külön reprodukciós lépés lenne.

Az elfogadási státusz több feltétel együttes eredménye: a kis szöghiba önmagában nem jelent PASS minősítést. Az alábbi zajos vizsgálat három eredménye egy terhelési sorozat három munkapontja, nem három egymástól független indulás; a $3/3$ arányból ezért indulási siker-valószínűség sem becsülhető.

A 9.5.1. és 9.5.6. alfejezetben a kiinduló becslő zárt hurkú HFI-próbája $180^\circ$-os kezdeti pólushiba vagy $+5\ \text{N}\,\text{m}$ terhelés mellett ellentétes irányú átlagnyomatékot ($-4{,}643\ \text{N}\,\text{m}$) fejtett ki.

A továbbfejlesztett teljes fluxustérképes HFI-vel végzett állóhelyzeti próba kifejezetten $180^\circ$-os (fordított mágneses pólusú) kezdeti szögről és $0{,}1\ \text{A}$ effektív értékű fázisáram-zaj mellett indult, majd a $[0\to 5\to 20]\ \text{N}\,\text{m}$ állóhelyzeti nyomatéklépcsőket járta be. A 9-20. ábra (a) panelje az indulási ablak utáni munkaponti hibákat és státuszokat mutatja, nem a pólusfordítás időbeli lefolyását. A teljes $0\to 5\to 20\ \text{N}\,\text{m}$ terhelési sorozat alatt ($0{,}1\ \text{A}$ áramzaj) a beállt szöghiba maximuma tekercsrendszerenként külön megadva, kikapcsolt térbeli felharmonikusoknál $0{,}71^\circ / 0{,}61^\circ$ ($0\ \text{N}\,\text{m}$), $1{,}50^\circ / 1{,}49^\circ$ ($5\ \text{N}\,\text{m}$) és $0{,}93^\circ / 0{,}94^\circ$ ($20\ \text{N}\,\text{m}$) volt (első/második tekercsrendszer). A három munkapontból az $5\ \text{N}\,\text{m}$-es teljesítette az elfogadási feltételeket ($1/3\ \text{PASS}$). A $0\ \text{N}\,\text{m}$-es ponton a második tekercsrendszer villamos sebességhiba-maximuma $5{,}36\ \text{rad/s}$, a $20\ \text{N}\,\text{m}$-es ponton az első tekercsrendszer értéke $5{,}19\ \text{rad/s}$ volt, ezért e két pont a sebességfeltételen bukott el. Három térbeli felharmonikussal $0{,}45^\circ / 0{,}56^\circ$, $2{,}21^\circ / 1{,}62^\circ$ és $0{,}99^\circ / 1{,}00^\circ$ adódott, és mindhárom munkapont teljesült ($3/3\ \text{PASS}$). A két vizsgálatban a szimulált motor felharmonikustartalma is eltért, ezért az elfogadási arány különbsége nem tulajdonítható kizárólag a becslő kompenzációjának. Annak önálló hatását rögzített motor-, zaj-, indulási és terhelési feltételek mellett, csak a becslő korrekciójának ki- és bekapcsolásával lehet elkülöníteni.

A teljes négynegyedes kis sebességű tartományt a $34$ munkapontból álló rámpasorozat ($\pm 400\ \text{min}^{-1}$ fordulatszám-rámpák és $\pm 20\ \text{N}\,\text{m}$ nyomatéklépcsők) és a $9$-pontos dinamikus profil vizsgálta. A rámpasorozatban harmonikusok nélkül $33/34$, három felharmonikussal $32/34$ munkapont teljesítette a (9.9) elfogadási feltételeket; a munkaponti szöghiba mediánja $0{,}51^\circ$ ($\max 1{,}09^\circ$), illetve $0{,}68^\circ$ ($\max 1{,}66^\circ$) volt. A kilencpontos dinamikus profil harmonikusok nélkül $8/9$, három felharmonikussal $9/9$ munkapontot teljesített, utóbbi esetben $0{,}34^\circ$ mediánnal és $1{,}48^\circ$ maximummal. A 9-20. ábra (b) és (c) panelje a szög- és nyomatékhibát mutatja, nem az összes elfogadási feltételt vagy a sikertelen esetek státuszát; a fenti arányok a vizsgálati táblázatokból származnak.

![9-20. ábra: A továbbfejlesztett teljes fluxustérképes HFI zárt hurkú MIL-eredményei](<abrak/figures/chapter9/fig_9_20_full_lut_hfi_ramps_and_polarity.png>)

*9-20. ábra: A továbbfejlesztett teljes fluxustérképes HFI zárt hurkú MIL-validációja. (a) $180^\circ$-os fordított pólusú állóhelyzeti indulás és $0\to 5\to 20\ \text{N}\,\text{m}$ terheléslépcsők $0{,}1\ \text{A}$ áramzajban. A státuszpárok sorrendje: harmonikusok nélkül / három harmonikussal. A csillag jelzi, ha az összesített FAIL státuszon belül a villamos sebességhiba meghaladta az $5\ \text{rad/s}$ korlátot. (b) A 9-pontos dinamikus profil beállt szög- és nyomatékhibái. (c) A 34-munkapontos dinamikus HFI-rámpák ($\pm 400\ \text{min}^{-1},\ \pm 20\ \text{N}\,\text{m}$) szöghibái.*

### 9.6.3. HFI–SMO átváltási profilok és nagy szöglökésből való helyreállás

A középponti Super-Twisting SMO és a hiszterézises koordinátor együttműködését három vizsgálat értékeli: a gyors átváltási rámpa, a kilencpontos dinamikus profil és a zavarelhárítási sorozat (9-21–9-22. ábra).

1. **Gyors HFI $\to$ SMO felváltás $270^\circ$-os indulási szögről:** a $[0\ \text{min}^{-1},\ 0\ \text{N}\,\text{m}\to 0\ \text{min}^{-1},\ 5\ \text{N}\,\text{m}\to 600\ \text{min}^{-1},\ 0\ \text{N}\,\text{m}]$ profil az átváltási vizsgálatban a három vizsgált pontban felharmonikusok nélkül $3{,}63^\circ / 1{,}40^\circ / 0{,}88^\circ$, három felharmonikussal $3{,}95^\circ / 1{,}50^\circ / 1{,}02^\circ$ maximális szöghibát az első tekercsrendszeren adott. A HFI-ág által átadott szög használata utáni maximális szöghiba az első tekercsrendszeren harmonikusok nélkül $5{,}45^\circ$, három térbeli felharmonikussal viszont $30{,}45^\circ$ volt, vagyis a közös középszögű harmonikus korrekció előtti állapotban a felharmonikusos modell az átváltás után számottevő tranziens szöghibát hagyott. Ezek a tranziens maximumok külön, az átváltás utáni ablakra vonatkoznak; a 9-21. ábra (a) panelje munkaponti szöghibákat, nem ezeket a tranziens maximumokat ábrázolja.
2. **Számítási idő (9-21. ábra (b) panel):** a számítógépes összehasonlító mérésben a gyorsítótárazott kiértékelés ideje három harmonikussal $100{,}01\ \text{ms}$-ról $29{,}12\ \text{ms}$-ra, harmonikusok nélkül $15{,}53\ \text{ms}$-ról $7{,}75\ \text{ms}$-ra csökkent. Ez 25 mintára végzett számítógépes mérés, nem a célhardver ciklusideje.
3. **Kilencpontos dinamikus idősor (9-21. ábra (c) panel):** az első tekercsrendszer szöghibája a $0\ldots 5{,}40\ \text{s}$ tartományon látható. A profil harmonikusok nélkül $8/9$, három felharmonikussal $9/9$ munkaponton teljesült.

A zavarelhárítási profil $15$ munkapontot és kilenc zavaresetet tartalmazott: hat $\pm 90^\circ$-os villamos szöglökést és három vivőkimaradást, három fordulatszámon. A kilenc eseményt mindkét tekercsrendszerre külön értékelték. Három térbeli felharmonikussal mind a $15$ munkapont és mind a $18$ tekercsrendszer-esemény teljesült; a 9-22. ábra (a) paneljén ábrázolt első tekercsrendszer újrazárási ideje $15{,}6\ldots 127{,}4\ \text{ms}$, az elengedéskori szöghibája $0{,}04^\circ\ldots 0{,}82^\circ$ volt. Harmonikusok nélkül $3/15$ munkapont teljesült, az első zavareset meghiúsult, a többi nem indult el önállóan. A 9-22. ábra (c) panelje egy külön diagnosztikai futást mutat, nem a sikeres vizsgálatsorozat idősorát. Az elfogadási arányok csak a vizsgált vizsgálatsorozatokra érvényesek; az itt bemutatott zavarelhárítási vizsgálat $15$ munkapontos.

![9-21. ábra: A továbbfejlesztett hibrid HFI–SMO becslő átváltási és futásidő-eredményei](<abrak/figures/chapter9/fig_9_21_full_lut_smo_ramps_handover.png>)

*9-21. ábra: A továbbfejlesztett hibrid HFI–SMO architektúra MIL-vizsgálata. (a) A $270^\circ$-os indulási szögről végzett HFI $\to$ SMO rámpa beállt szöghibái; nem az átváltás teljes tranziense. (b) A számítógépes összehasonlító mérés futásideje (alap és gyorsítótárazott változat), nem célhardveres végrehajtási idő. (c) A külön kilencpontos dinamikus HFI-profil első tekercsrendszerének fordulatszáma, nyomatéka és szöghibája önálló, fizikai mértékegységű tengelyeken. Minden naplózott minta látható, ritkítás és szöghiba-levágás nélkül, az indulási és nagy tranzienseket is beleértve.*

![9-22. ábra: Terhelt ±90°-os szöglökésből való helyreállás és pólusmegtartás](<abrak/figures/chapter9/fig_9_22_full_lut_recovery_and_clean_current.png>)

*9-22. ábra: Zavarelhárítási MIL-vizsgálat. (a) A kilenc zavareset újrazárási ideje a bal oldali milliszekundumos, szöghibája a jobb oldali fokskálán, az első tekercsrendszeren; a kilenc esemény mindkét tekercsrendszeren teljesült. (b) A 15 munkapont szöghibája az első tekercsrendszeren. (c) Az (a) panel sikeres futásaitól elkülönített, sikertelen diagnosztikai futás teljes mintasorozata, a saját történeti állapotkódjaival; e kódok nem a 8-1. táblázat aktuális koordinátorkódjai.*

### 9.6.4. Paraméter-érzékenységi és robusztussági vizsgálat

A valós járműipari üzemben a tekercshőmérséklet változása ($-40\,{}^\circ\text{C}\ldots+120\,{}^\circ\text{C}$), a mágnesek hőmérsékletfüggése és gyártási szórása, a fedélzeti tápfeszültség ingadozása, valamint az árammérő lánc zaja és kvantálása miatt a motor fizikai paraméterei eltérnek a megfigyelőben tárolt névleges táblázatoktól. Ennek szisztematikus vizsgálatára a paraméter-érzékenységi vizsgálat szkript a motormodell paramétereit kilenc különböző forgatókönyv szerint módosította, miközben a C-alapú megfigyelő változatlanul a névleges kalibrációval futott:
* **Ohmos ellenállás-eltérés:** $R_{s,\mathrm{plant}}=0{,}7\,R_s$ és $1{,}3\,R_s$ ($\pm 30\%$, ami hőmérséklet-kompenzáció nélkül körülbelül $-75\ \text{K}$ és $+95\ \text{K}$ hőmérséklet-eltérésnek felel meg).
* **Fluxus- és induktivitástábla-skálázás:** az összes ($15$ darab) átlagos, derivált és felharmonikus motortábla egyidejű szorzása $0{,}9$-cel és $1{,}1$-del ($\pm 10\%$-os mágneses szórás).
* **Közbenső köri tápfeszültség és mérőlánc:** $U_{\mathrm{dc}}=24\ \text{V}$ és $32\ \text{V}$, megnövelt fázisáram-zaj ($\sigma_i=0{,}1\ \text{A}$ RMS), valamint négyszer durvább A/D-kvantálási lépésköz (négyszeres kvantálási lépés).

A kilenc forgatókönyvet mind nagy nyomatékú állóhelyzeti HFI üzemben (0-ról 20 N m nyomatékra álló helyzetben), mind terhelt HFI $\to$ SMO átváltási üzemben (álló helyzetből 600 min⁻¹-re és 10 N m-re) lefuttatva kapott összesen $18$ zárt hurkú teszt eredményét a 9-10. táblázat és a 9-23. ábra (a) panelje foglalja össze.

A $30^\circ$ feletti hibák mintaaránya a teljes futás azon mintáinak arányát jelenti, amelyeknél a körszöghelyesen visszahajtott villamos szöghiba abszolút értéke meghaladja a $30^\circ$-ot. E mutatót a $180^\circ$-os pólustévesztés időarányától külön kell értelmezni. A beállt értékek külön értékelési ablakból származnak.

A perturbációs eredmények két archivált, egyenként kilenc forgatókönyvet és két tekercsrendszert tartalmazó táblázatból származnak. A kiolvasás a rögzített adatszerkezetre és ezekre az ellenőrzött állományokra érvényes; új eredmények feldolgozásához egyértelműen címkézett táblázatos export szükséges. A tekercsrendszerek és a hét kiértékelési mennyiség összerendelését, valamint a $9\times2$ táblák értékeit külön ellenőrzés rögzíti a reprodukciós háttéranyagban.

**9-10. táblázat: A kilenc forgatókönyvből álló paraméter-perturbációs vizsgálat eredményei az archivált szimulációs táblázatok alapján; a két tekercsrendszer értékei azonosak.**

| Profil | Perturbációs forgatókönyv | Beállt szöghiba RMS [°] | Beállt szöghiba max. [°] | Tranziens RMS [°] | Max. nyomatékhiba [N m] | Max. sebességhiba [min⁻¹] | $\lvert\text{hiba}\rvert>30^\circ$ mintaarány [%] |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **HFI (0 min⁻¹, 20 N m)** | Névleges eset | 0,134 | 0,366 | 0,367 | 0,353 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,248 | 0,719 | 25,422 | 0,346 | 3,26 | 1,5 |
| **HFI (0 min⁻¹, 20 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 0,163 | 0,436 | 0,284 | 0,357 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $\boldsymbol\lambda,\mathbf L\times 0{,}9$ ($-10\%$) | **15,113** | **25,655** | 6,426 | 20,000 | 0,00 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $\boldsymbol\lambda,\mathbf L\times 1{,}1$ ($+10\%$) | 0,272 | 0,734 | 0,403 | 2,344 | 3,58 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{dc}}=24\ \text{V}$ | 0,110 | 0,380 | 0,287 | 0,353 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | $U_{\mathrm{dc}}=32\ \text{V}$ | 0,127 | 0,387 | 0,286 | 0,353 | 3,26 | 0 |
| **HFI (0 min⁻¹, 20 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 0,259 | 0,954 | 27,925 | 0,352 | 3,26 | 1,8 |
| **HFI (0 min⁻¹, 20 N m)** | $4\times$ ADC-kvantálás | 0,656 | 2,281 | 0,668 | 0,348 | 3,26 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Névleges eset | 0,146 | 0,347 | 0,554 | 0,391 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 0{,}7$ ($-30\%$) | 0,142 | 0,330 | 21,157 | 0,391 | 1,55 | 1,1 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $R_s\times 1{,}3$ ($+30\%$) | 0,174 | 0,444 | 0,594 | 0,390 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $\boldsymbol\lambda,\mathbf L\times 0{,}9$ ($-10\%$) | **73,677** | **179,978** | 71,824 | 16,918 | 0,93 | **40,4** |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $\boldsymbol\lambda,\mathbf L\times 1{,}1$ ($+10\%$) | 1,083 | 1,950 | 0,992 | 1,427 | 1,71 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{dc}}=24\ \text{V}$ | 0,151 | 0,417 | 0,574 | 0,391 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $U_{\mathrm{dc}}=32\ \text{V}$ | 0,136 | 0,301 | 0,551 | 0,390 | 1,55 | 0 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | Áramzaj $\sigma_i=0{,}1\ \text{A}$ | 0,266 | 0,921 | 23,240 | 0,391 | 1,55 | 1,4 |
| **HFI+SMO (600 min⁻¹, 10 N m)** | $4\times$ ADC-kvantálás | 0,495 | 1,183 | 0,873 | 0,389 | 1,55 | 0 |

A $18$ futás közül $16$ esetben a beállt szöghiba RMS-értéke $1{,}1^\circ$ alatt maradt. A $R_s\times 0{,}7$ és az áramzajos esetben a tranziens RMS-érték $21\ldots 28^\circ$; a teljes futás mintáinak $1{,}1\ldots 1{,}8\%$-ában a szöghiba meghaladta a $30^\circ$-ot, bár a beállt hiba kicsi volt. A $\boldsymbol\lambda,\mathbf L\times 0{,}9$ esetben az állóhelyzeti HFI $15{,}1^\circ$ RMS ($25{,}7^\circ$ max.) beállt szöghibát és $20\ \text{N}\,\text{m}$ maximális nyomatékhibát adott, az SMO üzemben pedig $73{,}7^\circ$ RMS és $179{,}98^\circ$ csúcshiba mellett a minták $40{,}4\%$-ában volt $30^\circ$ feletti a szöghiba. A $\times 1{,}1$ irányú eltérés kedvezőbb ($0{,}272^\circ$ HFI, $1{,}083^\circ$ SMO). Az eredmény aszimmetrikus érzékenységet mutat; a táblaadaptáció és az online autotune további vizsgálatot igényel.

A nagy szöghiba a szabályozott áramvektort is elfordítja a tényleges forgórész-koordinátákhoz képest. Ennek nyomatékhatása az 5. fejezet fluxustérképes nyomatékegyenletével, a tényleges $i_d,i_q$ és az azokhoz tartozó $\lambda_d,\lambda_q$ alapján értékelhető. Telítődő IPMSM esetén nem következik általános, kizárólag a szöghibától függő koszinuszos nyomatékveszteség; a fenti maximális nyomatékhiba a teljes futás mutatója, ezért a beállt szöghiba-maximumhoz sem rendelhető időben egyező értékként.

A perturbációs táblázatok az összesített hibákat jellemzik, az állapotgép, a pólusteszt és az érzékenységi feltételek időbeli lefolyását azonban nem tartalmazzák. Ezekből az adatokból ezért a nagy szöghiba kialakulásának közvetlen oka nem azonosítható. A modellillesztési és követési hibák elkülönítését a 9.6.6. alfejezet közös időalapon értékelt, párosított vizsgálatai szolgálják. A két vizsgálatsorozat modell- és kalibrációváltozata nem azonosítottan egyezik meg, ezért eredményeik külön kísérletekként értelmezendők. A fluxus és az induktivitás együttes skálázása egyik esetben sem választja szét e két mennyiség önálló hatását.

![9-23. ábra: A 9-forgatókönyves paraméter-perturbációs vizsgálat és a kiinduló és a teljes fluxustérképes MIL-összevetés](<abrak/figures/chapter9/fig_9_23_perturbation_and_old_vs_new_mil.png>)

*9-23. ábra: Robusztussági vizsgálat és a kiinduló becslő mutatói. (a) Beállt RMS és csúcs villamos szöghiba a $\boldsymbol\lambda\times 0{,}9$ eseten kívüli 8 perturbációs forgatókönyvben (archivált eredmények, $20\ \text{N}\,\text{m}$ HFI és $600\ \text{min}^{-1}$ HFI+SMO). (b) A fluxusskálázási érzékenység, a $\times 0{,}9$ esettel együtt. (c) A kiinduló becslő mutatói; a teljes fluxustérképes vizsgálatsorozatban e mutatókhoz nem áll rendelkezésre azonos vizsgálati mátrix.*

### 9.6.5. A kiinduló és a továbbfejlesztett eljárás MIL-összevetése

A 9.4–9.5. alfejezetekben vizsgált kiinduló hibrid becslő és a 9.6.1–9.6.4. alfejezetekben vizsgált teljes fluxustérképes architektúra eltérő vizsgálatsorozatokból származó mutatóit a 9-11. táblázat, a kiinduló becslő egyes mutatóit a 9-23. ábra (c) panelje foglalja össze.

**9-11. táblázat: A kiinduló (7. fejezet) és a továbbfejlesztett teljes fluxustérképes (8. fejezet) helyzetbecslő MIL-eredményeinek összehasonlítása. A két oszlop eltérő vizsgálati mátrixok párosítás nélküli összevetése.**

| Vizsgálati szempont / mutató | Kiinduló hibrid becslő (9.4–9.5. szakasz) | Továbbfejlesztett teljes fluxustérképes becslő (9.6. szakasz) | Megjegyzés / Műszaki magyarázat |
|:---|:---:|:---:|:---|
| **Vizsgálati mátrix** | $45$ nyílt hurkú HFI, $95$ végigfutott zárt hurkú állandósult pont ($84$ terhelt), $119$ összesített futás | $3$ zajos pont, $9$ dinamikus pont, $34$ HFI-rámpa, $15$ zavarelhárítási munkapont ($18$ tekercsrendszer-esemény), $18$ perturbációs futás | Külön kísérletek, eltérő trajektóriák és pontkészletek |
| **HFI $180^\circ$-os polaritáshiba** | $18 / 45$ nyílt hurkú pont ($40{,}0\%$) | Zajos indulást követő terhelési sorozat: $3/3$ pont teljesült három felharmonikussal, $1/3$ felharmonikusok nélkül; nem független indulások | 16-tickes $\pm\hat d$ impulzus + indulási nyomatékzár + $h$ energiaarány |
| **Zárt hurkú ellentétes nyomatékirány** | $29 / 84$ terhelt pont ($34{,}5\%$); $29 / 95$ ($30{,}5\%$) a $11$ db $0\ \text{N}\,\text{m}$-es ponttal együtt | Azonos definíciójú mutató külön mérését igényli | A kiinduló nevező és a teljes fluxustérképes vizsgálatsorozatok pontkészlete eltér |
| **HFI-rámpa elfogadás (34 pont)** | — | $33/34$ felharmonikusok nélkül, $32/34$ három felharmonikussal; medián szöghiba rendre $0{,}51^\circ$ és $0{,}68^\circ$ | Teljes $\mathbf L(\mathbf i_{dq})$ mátrix + skálafüggetlen $s_\pm$ illesztés |
| **Álló/kis sebességű terhelt HFI szöghiba** | medián RMS $2{,}66^\circ$ (terhelt HFI) | kilencpontos dinamikus profil: medián $0{,}34^\circ$, max. $1{,}48^\circ$ | Kereszttelítődés ($L_{dq}$) és közös középszögű hatodik harmonikus korrekció a prediktorban |
| **Nagy sebességű SMO RMS-szöghiba** | $0{,}383^\circ\ldots 13{,}838^\circ$ (nyílt hurkú) | $0{,}136^\circ\ldots 1{,}083^\circ$ (perturbációs névleges eset és nem $\boldsymbol\lambda\times 0{,}9$ esetek, $600\ \text{min}^{-1}$) | Középponti LUT $\mathbf v(\theta_c)$, LPF elhagyása, Cayley-forgatás |
| **Zavarelhárítás: szöglökés és vivőkimaradás** | Nem támogatott (pólusvesztés) | Három felharmonikussal $15/15$ munkapont, $9/9$ esemény ($6$ szöglökés, $3$ vivőkimaradás), $18/18$ tekercsrendszer-esemény; első tekercsrendszer újrazárás $15{,}6\ldots127{,}4\ \text{ms}$; felharmonikusok nélkül $3/15$ munkapont | $>30^\circ$ ugrásvédelem + szabályozói koordinátakeret-váltás |
| **Paraméter-perturbáció (18 futás)** | Azonos perturbációs vizsgálatsorozat külön futtatását igényli | $16/18$ futás $\mathrm{RMS}<1{,}1^\circ$; a $\boldsymbol\lambda\times 0{,}9$ esetben $15{,}1^\circ$ (HFI) és $73{,}7^\circ$ (SMO, $40{,}4\%$ időarány $30^\circ$ felett) | A $-10\%$-os fluxus- és induktivitástorzításra érzékeny |

---

### 9.6.6. A mágneses modell és a becslő részfolyamatainak párosított vizsgálata

A mágneses modell eltérése a helyzetbecslés és a nyomatékképzés pontosságát egyaránt befolyásolja. E két hatás elkülönítésére a névleges motorral végzett szimulációk olyan párosított vizsgálatokkal egészültek ki, amelyekben a mechanikai profil és a becslő beállításai változatlanok, a motor fluxus- és induktivitástábláinak skálája viszont eltérő. További kontrollvizsgálatok a becslő hatodik térbeli felharmonikus korrekciójának, valamint a numerikus áramválasz-prediktornak a hatását értékelik.

A vizsgálat Hermite-interpolációs mágneses motormodellt és $5\ \text{V}$ amplitúdójú HFI-t alkalmazott. A villamos motor lépésköze $10\ \mu\text{s}$, a szabályozás és a diagnosztikai mintavétel periódusa $100\ \mu\text{s}$ volt. A kezdeti villamos szög $0^\circ$, a hozzáadott áramzaj nulla. A két tekercsrendszer determinisztikus, azonos paraméterű részmodellje azonos eredményt adott, így ezek nem független statisztikai ismétlések. A szimulációs SMO harmonikus modellt is használ; az itt kapott eredmények ezért nem vihetők át közvetlenül a 8. fejezet átlagos LUT-ra épülő ECU-SMO-jára. A mágneses táblák két cellájában jelzett nempozitív differenciális induktivitás és a keresztderiváltak eltérése további korlátot jelent; a munkaponti működésből a teljes táblatartomány fizikai érvényessége nem következik.

**A fluxustábla-eltérés hatása.** A HFI-profil álló helyzetben $0\to20\ \text{N}\,\text{m}$, a hibrid profil $(0,0)\to(0,20)\to(800,20)\to(1400,20)\to(0,0)$ mechanikai fordulatszám–össznyomaték pontokból állt. Egy pont $0{,}8\ \text{s}$ hosszú, a rámpa $0{,}25\ \text{s}$; a kiértékelés pontonként az utolsó $0{,}15\ \text{s}$-ot használta. Csak a fizikai motor fluxus- és induktivitástábláinak skálája változott, a becslő névleges maradt. Az első tekercsrendszer fontosabb beállt értékeit a 9-12. táblázat adja.

**9-12. táblázat: Párosított fluxusmodell-eltérítési vizsgálat. A nyomatékhiba a fizikai motormodell $10\ \mu\text{s}$-os időalapján számított átlagos össznyomaték abszolút eltérése a kéréstől.**

| Profil, munkapont | Motorskála | Szöghiba RMS [°] | Szöghiba max. [°] | Átlagos össznyomatékhiba absz. értéke [N m] |
|---|---:|---:|---:|---:|
| HFI, $0\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$ | 1,00 | 0,592 | 1,047 | 0,148 |
| HFI, azonos munkapont | 0,95 | 0,543 | 0,981 | 0,808 |
| HFI, azonos munkapont | 0,90 | 0,355 | 0,650 | **1,769** |
| Hibrid, $800\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$ | 1,00 | 0,695 | 0,971 | 0,973 |
| Hibrid, azonos munkapont | 0,90 | 5,883 | 6,306 | 1,277 |
| Hibrid, $1400\ \text{min}^{-1}$, $20\ \text{N}\,\text{m}$ | 1,00 | 0,833 | 0,956 | 1,005 |
| Hibrid, azonos munkapont | 0,90 | 6,043 | 6,469 | 1,295 |

A munkaponti minősítés az átlagos nyomatékhiba $1{,}5\ \text{N}\,\text{m}$-es és az átlagos fizikai fordulatszám-követési hiba $15\ \text{min}^{-1}$-es korlátját, valamint a beállást ellenőrzi. Ez eltér a (9.9) szerinti értékeléstől, amely a becsült villamos sebesség hibájára is feltételt ad. A névleges és a $0{,}95$-ös HFI-eset teljesítette e munkaponti feltételeket. A $0{,}90$-es HFI- és hibrid eset első sikertelen pontja a $[1{,}45;1{,}60]\ \text{s}$ ablak $20\ \text{N}\,\text{m}$-es kérése: a fizikai átlag $18{,}2314\ \text{N}\,\text{m}$, az eltérés $1{,}7686\ \text{N}\,\text{m}$. A pólusazonosítás és a követés fennmaradása mellett ez elsősorban nyomatékmodell-eltérést jelez. A kisebb szöghiba tehát önmagában nem biztosít pontosabb nyomatékképzést. Mivel a feltétel ablakátlagra vonatkozik, az eltérés pillanatnyi kialakulási ideje nem határozható meg belőle. A $0{,}95$-ös skálán elért eredmény a vizsgált profilra érvényes, nem általános $5\%$-os robusztussági határ.

A beállt hibamutatók mellett a tranziens követési minőség is lényeges. A névleges hibrid eset $1{,}6333\ \text{s}$-nál újrazárási állapotba lépett (9-24. ábra). Ezt $1{,}6329\ \text{s}$-nál a szűrt HFI-költség $0{,}020823$ értéke előzte meg, amely meghaladta a $0{,}02$ érvényességi küszöböt. A pólusmegerősítés és a korrekció engedélyezése még fennállt, a jelöltkeret $0{,}64^\circ$-os ugrása pedig nem érte el a $30^\circ$-os védelmi határt. Az állapotváltás négy mintaközzel később következett be. A megfigyelt időbeli sorrend a költségfeltétel szerepét támasztja alá; a belső minősítőszámláló rögzítésének hiányában az összes döntési részfolyamat közvetlen ellenőrzése nem lehetséges. A $0{,}90$-es esetben nem volt újrazárás, miközben a nagy sebességű szöghiba nőtt. Az állapotváltások száma ezért csak a hibamutatókkal együtt jellemzi a becslő minőségét.

![9-24. ábra: A fluxusmodell-eltérés hatása a hibrid becslésre és az újrazárásra](<abrak/figures/chapter9/fig_9_24_current_paired_diagnostics.png>)

*9-24. ábra: (a) A névleges és a $0{,}90$-es motorfluxusú hibrid eset teljes szöghiba-idősora az első tekercsrendszeren. (b) A szűrt HFI-költség az első újrazárás környezetében, logaritmikus skálán. (c) A hozzá tartozó állapotváltás. A részlet időbeli felbontása $100\ \mu\text{s}$. Az állapotkódok a vizsgált szimulációs megvalósítást jelölik, nem a 8-1. táblázat ECU-koordinátorának számait.*

**A becslő H6-korrekciójának elkülönítése.** A névleges hibrid futás kontrolljában csak az SMO által hívott kiértékelés hatodik felharmonikus tagja kapcsolódott ki; a motor mindhárom, $2$, $4$, $6$ rendű harmonikusa, a HFI, a FOC, a profil és az inicializálás változatlan maradt. Ez zárt hurkú szabályozási kontroll, nem pusztán előre rögzített áramokon futó megfigyelő. A szöghibára illesztett konstans, $\cos(6\theta_e)$ és $\sin(6\theta_e)$ tagok amplitúdói a 9-13. táblázatban szerepelnek.

**9-13. táblázat: A szimulációs SMO hatodik harmonikus korrekciójának párosított kontrollja, $20\ \text{N}\,\text{m}$ kérésnél. Az amplitúdó villamos fokban értendő, nem csúcstól csúcsig számított érték.**

| Fordulatszám [min⁻¹] | H6 kikapcsolva [°] | H6 bekapcsolva [°] | Amplitúdócsökkenés [%] | Teljes szög-RMS, ki / be [°] |
|---:|---:|---:|---:|---:|
| 800 | 0,6645 | 0,1378 | 79,26 | 1,212 / 0,695 |
| 1400 | 0,3825 | 0,0649 | 83,03 | 0,960 / 0,833 |

A két mozgó pontban a teljes szög-RMS is csökkent, az átlagos nyomatékhiba eltérése viszont csak $0{,}0065$, illetve $0{,}0060\ \text{N}\,\text{m}$ volt. A HFI-indulási pontok azonosak, és az első újrazárás időpontja sem változott. A kontroll az adott szimulációs SMO-modell H6-tagjának hatását különíti el; nem bizonyítja az ECU HFI-kompenzációjának próbapadi javulását, zajtűrését vagy a fizikai motor harmonikusainak megszüntetését.

**A numerikus áramválasz-prediktor hatása.** Az Euler- és az RK4-alapú prediktor összehasonlítása azonos feszültség-időablakkal és Hermite-interpolációs keresőtáblával történt. Az Euler-változat az eredeti prediktorfüggvény illesztett megvalósítása; a két eset a belső numerikus kezelésben is különbözik, ezért az eredmény nem tulajdonítható kizárólag az integrálás rendjének. A két beállt HFI-ablak összevont szög-RMS-e Euler esetén $1{,}557^\circ$, RK4 esetén $1{,}173^\circ$ lett. Üresjáratban az Euler adott kisebb hibát ($0{,}344^\circ$ a $1{,}550^\circ$ helyett), terhelten az RK4 ($0{,}592^\circ$ a $2{,}175^\circ$ helyett); mindkét változat teljesítette a munkaponti minősítést. Az összesített javulás tehát munkapontfüggő, és nem értelmezhető a teljes kiinduló és továbbfejlesztett becslő közötti különbségként.

**Dinamikus referenciajel követése.** A tárolt *Park Steer 120deg_s* vezetési profil első $1{,}6\ \text{s}$-ának sebesség- és nyomatékreferenciája dinamikus terhelésként szerepelt a MIL-modellben. A megadott és a ténylegesen érvényesülő referencia közötti legnagyobb eltérés $0{,}01985\ \text{min}^{-1}$, illetve $0{,}00100\ \text{N}\,\text{m}$ alatt maradt. Az indulást követő $[0{,}2;1{,}6]\ \text{s}$ ablakban a szög-RMS $1{,}017^\circ$, a szögmaximum $2{,}488^\circ$, a fizikai nyomaték átlagos abszolút követési hibája $0{,}482\ \text{N}\,\text{m}$, a mechanikai sebesség követési RMS-hibája $2{,}035\ \text{min}^{-1}$ volt. A folyamatosan változó referencia miatt itt dinamikus hibamutatók használhatók, nem az állandó munkapontokra meghatározott minősítés. A vizsgálat a referenciák által meghatározott terhelésre adott szimulált választ jellemzi; nem mért feszültség- és áramjelek megfigyelőalapú újrafeldolgozása, és nem próbapadi eredmény.

A nyomatékkérés az egyes vizsgálatokban áramreferenciává alakul, míg a mechanikai sebességet az aktív terhelés szabályozza. A nyomatékhiba ezért nem zárt hurkú nyomatékszabályozó hibája, hanem az elektromágneses modell, az áramkövetés és a helyzetbecslés együttes eredménye. A következtetések a megadott munkapontokra és modellfeltételekre korlátozódnak; a reprodukcióhoz szükséges adatokat és numerikus beállításokat a 12.2. függelék azonosítja.

## 9.7. Összegzés és tesztpadi folytatás

A kétlépcsős Model-in-the-Loop vizsgálat feltárta a 7. fejezet szerinti kiinduló eljárás korlátait, és megvizsgálta a 8. fejezet teljes fluxustérképes architektúráját az alábbi, véges vizsgálatsorozatokban:

1. **A kiinduló eljárás korlátainak számszerűsítése (9.4–9.5. szakasz):** a $45$ nyílt hurkú HFI-próbából $18$ munkaponton közel félfordulatos ($175{,}434^\circ\ldots 179{,}468^\circ$) polaritáshiba alakult ki, a $95$ végigfutott zárt hurkú állandósult pontból ($84$ terhelt) pedig $29$ pontban ellentétes előjelű átlagnyomaték ($29/84 = 34{,}5\%$; a $11$ db $0\ \text{N}\,\text{m}$-es ponttal együtt $29/95 = 30{,}5\%$), továbbá $4$ HFI-pont numerikusan leállt. A célzott diagnosztikai kontrollpróbák arra utalnak, hogy a hibákat a diagonális induktivitás-feltevés, a sebességbecslési tranziensre érzékeny indulási impulzusteszt és a részleges feszültségmodell okozta.
2. **A továbbfejlesztett teljes fluxustérképes architektúra zárt hurkú vizsgálata (9.6. szakasz):** a közös harmonikus fluxusmodellen a becslő $180^\circ$-os kezdeti pólushibából és $0{,}1\ \text{A}$ áramzajban induló terhelési sorozat három munkapontján három térbeli felharmonikussal $3/3$, harmonikusok nélkül $1/3$ esetben teljesítette az elfogadást; ezek nem független indulások. A $34$-munkapontos HFI-rámpasorozaton rendre $33/34$ és $32/34$, a $9$-pontos dinamikus profilon $8/9$ és $9/9$ munkapont teljesült felharmonikusok nélkül, illetve három felharmonikussal; a szöghiba mediánja $0{,}34^\circ\ldots0{,}68^\circ$ között maradt.
3. **Zavarelhárítás és paraméter-érzékenység:** a $15$ zavarelhárítási munkapont és a hat szöglökést, valamint három vivőkimaradást tartalmazó kilenc zavareset mindkét tekercsrendszeren teljesült; az első tekercsrendszer újrazárási ideje $15{,}6\ldots 127{,}4\ \text{ms}$ volt. A $18$ archivált paraméter-perturbációs futásból $16$ maradt $1{,}1^\circ$ beállt RMS alatt, a $\boldsymbol\lambda,\mathbf L\times 0{,}9$ ($-10\%$) eltérés viszont $15{,}1^\circ$ (HFI), illetve $73{,}7^\circ$ (SMO) hibát okozott. Az utóbbi esetben a teljes futás mintáinak $40{,}4\%$-ában a szöghiba meghaladta a $30^\circ$-ot. Ezek a konkrét archivált futások eredményei; a programváltozat-azonosság igazolása nélkül egy újrafuttatás nem tekinthető azonos kísérlet megismétlésének, általános érzéketlenséget pedig egyik eredmény sem bizonyít.

4. **A modellhiba és a becslő részfolyamatainak elkülönítése (9.6.6. szakasz):** a párosított vizsgálatban a $0{,}90$-es motorskála $1{,}769\ \text{N}\,\text{m}$ átlagos nyomatékhibát okozott megfigyelt pólusvesztés nélkül. A szög- és nyomatékpontosság tehát külön értékelendő. Rögzített motor mellett a szimulációs SMO hatodik harmonikus korrekciója két mozgó pontban $79{,}26\%$ és $83{,}03\%$ szögharmonikus-amplitúdócsökkenést eredményezett. A numerikus prediktor összehasonlítása ugyanakkor munkapontfüggő különbséget mutatott, így egyetlen összesített hibamutató alapján nem állítható általános fölény.

**Az összevetés érvényességi köre.** A kiinduló becslő vizsgálata ($45$ nyílt hurkú HFI, $95$ végigfutott / $84$ terhelt zárt hurkú állandósult pont, $119$ összesített futás) és a teljes fluxustérképes vizsgálatsorozatok ($3$ zajos pont, $9$ dinamikus pont, $34$ HFI-rámpapont, $15$ zavarelhárítási munkapont / $18$ tekercsrendszer-esemény, $18$ perturbációs futás) eltérő vizsgálati mátrixokból származnak. A párosítás nélküli, eltérő trajektóriájú kísérletek mutatói a két vizsgálatsorozat tendenciáit szemléltetik; a módszerek szigorú számszerű összehasonlítása azonos vizsgálati mátrixot igényelne.

A 10. fejezet feladata a szimulációban vizsgált teljes fluxustérképes architektúra átültetése a valós kéttekercselésű EPS próbapadra és az Infineon AURIX TriCore TC36x célmikrokontrollerre, beleértve a $100\ \mu\text{s}$-os megszakítási hurok szigorú verem- és futásiidő-korlátainak, a valós GTM–ADC mintavételi fázisnak, valamint a $\pm 4000\ \text{min}^{-1}$-ig és $25\ \text{N}\,\text{m}$-ig terjedő kísérleti méréseknek a részletes elemzését.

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
