# 7. A kiinduló szenzor nélküli helyzetbecslő és korlátai

A mezőorientált szabályozáshoz a forgórész villamos szöghelyzetének ismerete szükséges. A **szenzor nélküli (sensorless) helyzetbecslés** a mért villamos mennyiségek és a motormodell alapján, külön rotorhelyzet-érzékelő nélkül becsüli meg a rotorhelyzetet és a fordulatszámot. A „szenzor nélküli” megnevezés tehát a rotorhelyzet-érzékelő elhagyására utal, nem a villamos mérések megszüntetésére.

Az 5. fejezet a becsléshez szükséges motormodellt, a 6. fejezet pedig a munkapontfüggő mágneses jellemzők azonosítását tárgyalta. Ezekre építve a jelen fejezet először áttekinti a helyzetbecslési módszereket és a módszerválasztás szempontjait, majd bemutatja a fejlesztés kiindulópontját jelentő, két becslési eljárást összekapcsoló **hibrid helyzetbecslőt**. A működési elv és a korlátok elemzése a 8. fejezetben tárgyalt továbbfejlesztés követelményeit alapozza meg. A szimulációs és próbapadi eredmények értékelése a 9. és 10. fejezethez tartozik.

## 7.1. A szenzor nélküli helyzetbecslés szakirodalmi áttekintése

### 7.1.1. A helyzetinformáció forrásai és a sebességtartományok

A helyzetbecslés szempontjából két, egymást kiegészítő fizikai információforrás különösen fontos: a rotor fogásával létrejövő indukált feszültség és a motor mágneses anizotrópiája. Acarnley és Watson áttekintése az állandómágneses gépek szenzor nélküli eljárásait az indukált feszültség, az induktivitás és a fluxuskapcsolódás felhasználása szerint rendszerezi [[70]](https://doi.org/10.1109/TIE.2006.870868). A két fő információforrás elkülönítése nem jelent két kizárólagos algoritmustípust. Egy megfigyelő több modellösszefüggést és gerjesztési jelet is felhasználhat.


Terheletlen, közel szinuszos állandómágneses fluxus esetén az indukált feszültség alapharmonikusának amplitúdója:

$$
E_{PM}=|\omega_e|\Psi_{PM}
=p\,\frac{2\pi|n|}{60}\Psi_{PM}.
\tag{7.1}
$$

Itt $p$ a póluspárok száma, $n$ a mechanikai fordulatszám $\text{min}^{-1}$ egységben, $\omega_e$ a villamos szögsebesség. A 6. fejezetben azonosított $\Psi_{PM}\approx12{,}5\ \text{mWb}$ értékkel és $p=4$ mellett az amplitúdó $100\ \text{min}^{-1}$-en körülbelül $0{,}52\ \text{V}$, $350\ \text{min}^{-1}$-en $1{,}83\ \text{V}$, $450\ \text{min}^{-1}$-en pedig $2{,}36\ \text{V}$. Terhelés alatt a reluktanciához és az áramtranziensekhez kapcsolódó tagok is megjelennek.

Álló rotornál a mozgási indukált feszültség megszűnik. Kis sebességen pedig a feszültségmodell hibája és a mérési zaj az indukált feszültséghez képest nagy relatív zavart okozhat. Ezért a pusztán alapharmonikus feszültség- és árammodellre épülő becslő működése nem terjeszthető ki feltétel nélkül álló helyzetre.

A mágneses anizotrópia ezzel szemben mozgás nélkül is hordozhat helyzetinformációt. Ha a rövid feszültséggerjesztésre adott áramválasz iránya vagy nagysága a rotorhelyzettől függ, az ismert gerjesztés és a mért válasz összevetésével meghatározható egy mágneses tengely helyzete. Ennek motoroldali alapja az (5.78)–(5.84) kisjelű modell. Corley és Lorenz a szalienciát felhasználó helyzet- és sebességbecslést álló helyzetben és nagyobb sebességen is vizsgálták [[20]](https://doi.org/10.1109/28.703973). Az anizotrópia azonban nem feltétlenül állandó, és főtengelye nem szükségszerűen esik egybe a rotor geometriai $d$-tengelyével.

### 7.1.2. Szaliencia-alapú eljárások

A **nagyfrekvenciás feszültséginjektálás** (High-Frequency Injection, HFI) feszültséggerjesztést alkalmaz. A szaliencia-alapú helyzetbecslés a gerjesztésre adott, rotorhelyzettől függő áramválasz kiértékelésére épül.

A becslés négy egymásra épülő műveletből áll. Először a vezérlő az alapfrekvenciás feszültségparancshoz hozzáadja a gerjesztést. A motor erre nagyfrekvenciás áramösszetevővel válaszol, amely az árammérésben a nyomatékképzéshez tartozó árammal együtt jelenik meg. A demoduláció a gerjesztéssel összehangolt kiértékeléssel elkülöníti a helyzetfüggő választ. Végül a szögdetektor és a szögkövető hurok ebből állítja elő a szabályozáshoz használt rotorhelyzetet. E műveletek jelútját a 7-1. ábra szemlélteti.

![7-1. ábra: A nagyfrekvenciás injektálás helyzetbecslő jelhurka](../outputs/figures/chapter7/fig_7_hfi_chain.png)

*7-1. ábra: A HFI elvi jelhurka. A gerjesztés a motor anizotróp áramválaszát hozza létre, a demoduláció ebből választja le a helyzetfüggő összetevőt, a szögdetektor és a PLL pedig szöget és sebességet állít elő. A becsült szög a következő gerjesztés irányát is meghatározza. A rajz a működési elvet szemlélteti, a kiinduló megvalósítás részletes jelútját a 7-3. ábra adja meg.*

A gerjesztés iránya és időbeli jelalakja külön szempont. Az alábbi összefüggésekben $\mathbf u_{\alpha\beta,h}$ az injektált feszültség állórészi vektora, $U_h>0$ az amplitúdója, $\omega_h=2\pi f_h$ a hordozó körfrekvenciája.

**Forgó feszültségvektoros injektálásnál** a nagyfrekvenciás gerjesztés iránya az állórészi koordinátarendszerben folyamatosan változik. Az anizotrópia az áramválaszban helyzetfüggő összetevőt hoz létre. Ennek elkülönítése és demodulációja szolgáltatja a helyzetinformációt [[20]](https://doi.org/10.1109/28.703973). Az eljárás nem igényli, hogy a gerjesztés eleve pontosan a rotor egyik tengelyére mutasson. Ugyanakkor a hasznos és a nem hasznos áramösszetevők szétválasztása a jelfeldolgozás és a szűrés feladata.

Az állandó nagyságú, pozitív irányban forgó gerjesztés például:

$$
\mathbf u_{\alpha\beta,h}(t)
=U_h
\begin{bmatrix}
\cos(\omega_h t+\gamma_0)\\
\sin(\omega_h t+\gamma_0)
\end{bmatrix}.
\tag{7.2}
$$

Itt $\gamma_0$ a kezdőirány szöge az állórészi $\alpha$-tengelyhez képest. A vektor iránya a hordozó frekvenciájával körbefordul, miközben nagysága $U_h$ marad.

A forgó gerjesztés különböző irányokban vizsgálja a motor kisjelű mágneses válaszát. Az áramvektorban a gerjesztéssel együtt és azzal ellentétes irányban forgó összetevők különíthetők el. A szalienciához kapcsolódó, ellentétes irányú összetevő fázisa a mágneses tengely helyzetét hordozza. A jelfeldolgozás ezt az összetevőt választja le, majd fázisából képez szöginformációt [[20]](https://doi.org/10.1109/28.703973).

**Pulzáló injektálásnál** a gerjesztés egy kijelölt tengely mentén váltakozik. Ez lehet állórészi tengely vagy a becsült rotorhelyzethez rendelt tengely. A becsült $d$-tengelyű változatban a keresztirányú áramválasz használható a szöghiba jelzésére. Jeong és munkatársai a kezdeti rotorhelyzet vizsgálatakor forgó állórészi és oszcilláló becsült rotorirányú gerjesztést is alkalmaztak [[73]](https://doi.org/10.1109/TIA.2004.840978). A telítődésből eredő szaliencia felületi mágneses motoron is felhasználható, amire Jang és munkatársai munkája ad példát [[81]](https://doi.org/10.1109/TIA.2003.813734). Ez nem jelenti azt, hogy az így kialakuló szaliencia minden motoron vagy minden terhelésnél azonos erősségű.


Szinuszos jelalak esetén a tengely mentén pulzáló gerjesztés:
$$
\mathbf u_{\alpha\beta,h}(t)
=U_h\cos(\omega_h t)
\begin{bmatrix}
\cos\gamma_h(t)\\
\sin\gamma_h(t)
\end{bmatrix}.
\tag{7.3}
$$

A $\gamma_h(t)$ szög a kijelölt tengely irányát adja meg. Állórészi $\alpha$-tengelyű injektálásnál $\gamma_h=0$, a becsült $d$-tengelyű változatban $\gamma_h(t)=\hat\theta_e(t)$, ahol $\hat\theta_e$ a becsült villamos rotorhelyzet. A hordozó nem forgatja körbe a vektort, hanem a kijelölt tengely két iránya között váltakoztatja. Rotorhoz rendelt gerjesztésnél maga a tengely a becsült rotorhelyzettel együtt mozog.

**Négyszöghullámú injektálásnál** a feszültség néhány mintavételi ütem alatt vált előjelet. A négyszöghullám a jelalakot határozza meg, nem önmagában a gerjesztés irányát. A tengely mentén pulzáló változat diszkrét alakja:

$$
\mathbf u_{\alpha\beta,h,k}
=U_h s_k
\begin{bmatrix}
\cos\gamma_{h,k}\\
\sin\gamma_{h,k}
\end{bmatrix},
\qquad
s_k\in\{-1,+1\}\ \text{periodikusan}.
\tag{7.4}
$$

Itt $k$ a mintavételi index, $\gamma_{h,k}$ a kijelölt tengely szöge, $s_k$ pedig az adott ütem gerjesztési előjele. A becsült $d$-tengelyű változatban $\gamma_{h,k}=\hat\theta_{e,k}$. A később tárgyalt kiinduló megvalósítás a $(+1,+1,-1,-1)$ sorozatot alkalmazza.

A hozzá rendelt árammintákból közvetlenül képezhető demodulált áramnövekmény. Yoon és munkatársai olyan négyszöghullámú eljárást mutattak be, amely a szokásos aluláteresztő szűrők késleltetése nélkül állítja elő a becslési hibajelet [[71]](https://doi.org/10.1109/TIA.2011.2126552). A teljes becslési hurok időzítését a mintavétel, a PWM-frissítés, az árammérés és a hibajel tartása együttesen határozza meg.

Az **INFORM** módszer a kapcsolási állapotokhoz tartozó rövid áramváltozásokból végez valós idejű induktivitás-meghatározást [[72]](https://doi.org/10.1109/IAS.1996.557028). A helyzetinformáció itt is a differenciális mágneses jellemzőkből származik, de a gerjesztés és a kiértékelés nem azonos a külön szinuszos hordozóra épülő demodulációval.

A vizsgált feszültségváltozás irányát a kiválasztott inverterállapotok adják meg. Ideális kétszintű, háromfázisú inverterben, a korábban használt amplitúdóinvariáns Clarke-transzformációval két kapcsolási állapot feszültségkülönbsége:

$$
\Delta\mathbf u_{\alpha\beta}^{(m,n)}
=\frac{2U_{DC}}{3}
\begin{bmatrix}
1&-\frac12&-\frac12\\
0&\frac{\sqrt3}{2}&-\frac{\sqrt3}{2}
\end{bmatrix}
(\mathbf S_m-\mathbf S_n).
\tag{7.5}
$$

Itt $U_{DC}$ a közbenső kör feszültsége, $\mathbf S_m=(S_{a,m},S_{b,m},S_{c,m})^T$ és $\mathbf S_n$ két kiválasztott kapcsolási állapot. Az $S$ változók a fáziságak felső kapcsolóinak állapotát jelölik, értékük $0$ vagy $1$. Például a $(1,0,0)^T$ és $(0,0,0)^T$ állapot különbsége az $\alpha$-tengely pozitív irányába mutató $(2U_{DC}/3,0)^T$ gerjesztést ad. Ez a kapcsolásiállapot-alapú irányválasztást szemlélteti, nem ír elő egyetlen kötelező INFORM-kapcsolási sorozatot.

A hordozó megválasztásának akusztikai következménye is lehet. Wang és munkatársai pszeudovéletlen négyszöghullámú injektálási sémákat hasonlítottak össze, amelyek a gerjesztés spektrumát módosítják [[80]](https://doi.org/10.1109/TPEL.2016.2569418). A zajcsökkenés mértéke azonban a gerjesztési sémától és a motor mechanikai-akusztikai tulajdonságaitól függ.

A szaliencia-alapú módszerek helyzetinformációját a **telítődés és kereszttelítődés** is befolyásolja. A munkapont változásával a differenciális induktivitások és a mágneses főtengelyek is módosulhatnak. Guglielmi, Pastorelli és Vagati a keresztcsatolás helyzetbecslésre gyakorolt hatását vizsgálták [[23]](https://doi.org/10.1109/TIA.2006.882646). Štumberger és munkatársai az IPMSM telítődési és keresztmágnesezési jellemzőit elemezték [[39]](https://doi.org/10.1109/TIA.2003.816538). További korlát a kis amplitúdójú nagyfrekvenciás feszültség inverterrel történő előállítása. Guerrero és munkatársai szerint az inverter nemlinearitása magát a követett helyzetinformációt is torzíthatja [[33]](https://doi.org/10.1109/TIA.2005.844411).

A lineáris anizotrópiából rendszerint csak egy tengely iránya következik, nem annak mágneses polaritása. A $\theta_e$ és $\theta_e+\pi$ helyzet ezért ugyanazt a kisjelű választ adhatja. A polaritás meghatározásához további, például telítődési aszimmetriát felhasználó információ szükséges [[73]](https://doi.org/10.1109/TIA.2004.840978).

### 7.1.3. Indukált feszültség alapú megfigyelők

A 7.1.1. pont az indukált feszültség amplitúdóját és a használható sebességtartományt tárgyalta. A helyzetbecsléshez a vektor **iránya** is szükséges. Ennek kapcsolata a rotorhelyzettel a terheletlen, szinuszos PM-határesetben szemléltethető: az állórészi rendszerben a mágnesek fluxusvektora a rotor $d$-tengelyére mutat, időderiváltja pedig az indukált feszültség. A vektor irányából ezért a rotorhelyzet is kifejezhető:

$$
\begin{aligned}
\mathbf e_{PM,\alpha\beta}
&=\frac{d}{dt}\left(
\Psi_{PM}\begin{bmatrix}\cos\theta_e\\ \sin\theta_e\end{bmatrix}
\right)\\
&=\omega_e\Psi_{PM}
\begin{bmatrix}-\sin\theta_e\\ \cos\theta_e\end{bmatrix},\\
\theta_e&=\operatorname{atan2}\Bigl(-\operatorname{sgn}(\omega_e)\,e_{PM,\alpha},\
\operatorname{sgn}(\omega_e)\,e_{PM,\beta}\Bigr).
\end{aligned}
\tag{7.6}
$$

Itt $\theta_e$ a villamos rotorhelyzet, $\omega_e=\dot\theta_e$ a villamos szögsebesség, $\Psi_{PM}$ pedig a permanensmágnes-fluxuskapcsolódás alapharmonikusának állandónak tekintett amplitúdója. A (7.6) első sora szerint pozitív forgásirányban a feszültségvektor a rotor $q$-tengelyére mutat, vagyis a $d$-tengelyhez képest $90^\circ$-kal előrébb jár. A második sor ezt a vektorirányt fordítja vissza szöggé, az előjelfüggvény pedig a forgásirányt kezeli.

Az indukált feszültség azonban közvetlenül nem mérhető. Mérhető az $\mathbf i_{\alpha\beta}$ áram, az $\mathbf u_{\alpha\beta}$ feszültség pedig ismert vagy rekonstruálható. A motor áramegyenletében az indukált feszültség az egyetlen ismeretlen tag, ezért a **megfigyelő** a motorral párhuzamosan egy számítási modellt futtat. A modell ugyanazt a feszültséget kapja, mint a motor, a becsült (kalappal jelölt) és a mért áram $\mathbf s=\hat{\mathbf i}_{\alpha\beta}-\mathbf i_{\alpha\beta}$ eltéréséből pedig korrigálja önmagát. Ha például egy komponensnél a becsült áram $12\ \text{A}$, a mért $10\ \text{A}$, akkor $s=+2\ \text{A}$: a modell túl nagy áramot jósol, ezért a korrekciónak ezt kell csökkentenie. A módszerek abban térnek el, hogyan képezik ebből a korrekciót. Alkalmasságukat a hajtás követelményeire a 7.2. pont 7-1. táblázata minősíti.

Az $\mathbf e_{\alpha\beta}$ tag felbontása a választott motormodelltől függ. Chen és munkatársai **kiterjesztett indukált feszültségmodellje** a szalienciához tartozó tagokat is a helyzetinformációt hordozó vektorba foglalja [[22]](https://doi.org/10.1109/TIE.2003.809391), az (5.52)–(5.54) szerint. A **Boldea-féle aktív fluxus** a fluxuskapcsolódásból egy induktív tag levonásával képez fluxusvektort [[21]](https://doi.org/10.1109/TPEL.2008.2002394). Ez az (5.55)–(5.58) szerint a lineáris alapmodellben a rotor $d$-tengelyével párhuzamos, nemlineáris térképnél az iránykapcsolatot külön kell meghatározni.

A **Luenberger-típusú megfigyelő** [[82]](https://doi.org/10.1109/TME.1964.4323124) a becsült állapotokat az árameltéréssel arányosan korrigálja. Az indukált feszültség itt külön állapot, amelynek dinamikáját állandó sebességű PM-határesetben $\dot{\mathbf e}_{\alpha\beta}=\omega_e\mathbf J\mathbf e_{\alpha\beta}$ írja le:

$$
\begin{aligned}
\mathbf L_{\alpha\beta}\dot{\mathbf i}_{\alpha\beta}
&=\mathbf u_{\alpha\beta}-R_s\mathbf i_{\alpha\beta}-\mathbf e_{\alpha\beta},
\qquad
\dot{\mathbf e}_{\alpha\beta}=\omega_e\mathbf J\mathbf e_{\alpha\beta},\\
\frac{d}{dt}\begin{bmatrix}\hat{\mathbf i}_{\alpha\beta}\\ \hat{\mathbf e}_{\alpha\beta}\end{bmatrix}
&=\begin{bmatrix}-R_s\mathbf L_{\alpha\beta}^{-1}&-\mathbf L_{\alpha\beta}^{-1}\\ \mathbf 0&\hat\omega_e\mathbf J\end{bmatrix}
\begin{bmatrix}\hat{\mathbf i}_{\alpha\beta}\\ \hat{\mathbf e}_{\alpha\beta}\end{bmatrix}
+\begin{bmatrix}\mathbf L_{\alpha\beta}^{-1}\\ \mathbf 0\end{bmatrix}\mathbf u_{\alpha\beta}
-\begin{bmatrix}\mathbf K_i\\ \mathbf K_e\end{bmatrix}\mathbf s.
\end{aligned}
\tag{7.7}
$$

Az első sor a motor, a második a megfigyelő egyenlete. A $\mathbf K_i$ és $\mathbf K_e$ erősítésmátrix az árameltérést az áram-, illetve a feszültségbecslésbe csatolja vissza. Pontos modell és $\hat\omega_e=\omega_e$ esetén az $\boldsymbol\varepsilon=\hat{\mathbf x}-\mathbf x$ becslési hibára $\dot{\boldsymbol\varepsilon}=(\mathbf A-\mathbf K\mathbf C)\boldsymbol\varepsilon$ adódik, ahol $\mathbf A$ a második sor mátrixa, $\mathbf C=[\mathbf I\ \ \mathbf 0]$ az áramok kiválasztása, $\mathbf K=[\mathbf K_i^T\ \ \mathbf K_e^T]^T$. Az erősítésekkel így a hiba lecsengése hangolható. A szöget a $\hat{\mathbf e}_{\alpha\beta}$ vektorból a (7.6) második sora adja. Luo és munkatársai PMSM-hajtásban Luenberger-megfigyelőt és PLL-t kombináltak [[84]](https://doi.org/10.1155/2022/3328719).

A **kiterjesztett Kálmán-szűrő** (EKF) ugyanilyen előrejelzés–korrekció szerkezetű, de az erősítés időben változik: a becslés bizonytalanságától és a mérési zajtól függ. Bolognani és munkatársai PMSM-hajtásban ezzel becsülték a rotorhelyzetet és a sebességet [[74]](https://doi.org/10.1109/41.744410). Diszkrét lépése:

$$
\begin{aligned}
\hat{\mathbf x}_k^-&=\mathbf f_d(\hat{\mathbf x}_{k-1}^+,\mathbf u_{k-1}),
\qquad
\mathbf s_k=\mathbf h(\hat{\mathbf x}_k^-)-\mathbf i_k,\\
\hat{\mathbf x}_k^+&=\hat{\mathbf x}_k^--\mathbf K_k\mathbf s_k,\\
\mathbf K_k&=\mathbf P_k^-\mathbf H_k^T
(\mathbf H_k\mathbf P_k^-\mathbf H_k^T+\mathbf R_k)^{-1}.
\end{aligned}
\tag{7.8}
$$

Itt $\mathbf f_d$ a motormodell egy mintavételnyi előrelépése, $\mathbf h$ a becsült állapotból számított áram, a $-$ és $+$ a korrekció előtti és utáni értéket jelöli. A $\mathbf P_k^-$ becslésihiba-kovariancia és az $\mathbf R_k$ mérésizaj-kovariancia aránya szabja meg a korrekció súlyát: bizonytalanabb előrejelzésnél vagy kisebb mérési zajnál a mérés nagyobb szerepet kap. A kovarianciát a modell helyi linearizáltja és a $\mathbf Q_k$ modellzaj-kovariancia mintavételenként frissíti. Az állapotvektor az áramok és az indukált feszültség mellett közvetlenül tartalmazhatja a rotorhelyzetet és a sebességet is.

A **modellreferencia-alapú adaptív rendszer** (MRAS) nem az állapotot, hanem a becsült sebességet korrigálja. Az elvet Schauder indukciós gépre dolgozta ki [[85]](https://doi.org/10.1109/28.158829), PMSM-re Xing és munkatársai alkalmazták [[83]](https://doi.org/10.1109/ISCID.2017.17). A referenciamodell az indukált feszültséget a mért jelekből állítja elő, a (7.7) első sorának átrendezésével: $\mathbf e_r=\mathbf u_{\alpha\beta}-R_s\mathbf i_{\alpha\beta}-\mathbf L_{\alpha\beta}\dot{\mathbf i}_{\alpha\beta}$. Az állítható modell ugyanezt a becsült szögből és sebességből számítja a (7.6) alapján. A két vektor irányeltérése adja a hibajelet:

$$
\begin{aligned}
\mathbf e_a&=\hat\omega_e\Psi_{PM}\begin{bmatrix}-\sin\hat\theta_e\\ \cos\hat\theta_e\end{bmatrix},
\qquad
\varepsilon_M=e_{a,\alpha}e_{r,\beta}-e_{a,\beta}e_{r,\alpha},\\
\hat\omega_e&=K_{P,M}\varepsilon_M+\xi_M,
\qquad
\dot\xi_M=K_{I,M}\varepsilon_M,
\qquad
\dot{\hat\theta}_e=\hat\omega_e.
\end{aligned}
\tag{7.9}
$$

Pozitív forgásirányban és a (7.6) szerinti $\mathbf e_r$ mellett $\varepsilon_M=\omega_e\hat\omega_e\Psi_{PM}^2\sin(\theta_e-\hat\theta_e)$, vagyis a szöghibával kis eltérésnél arányos jel. A PI-tag ebből sebességkorrekciót képez, az integrálás pedig új szögbecslést ad. A $\mathbf e_r$ képzése az áram deriváltját igényli, ami zajérzékeny, ezért szűrt vagy fluxusintegrálás alapú alak is használható.

A **csúszómód megfigyelő** (Sliding Mode Observer, SMO) a korrekciót az árameltérés előjeléből képezi [[75]](https://doi.org/10.1109/41.184818). Modellje a (7.7) első sorával azonos, de az ismeretlen $\mathbf e_{\alpha\beta}$ helyett a $\mathbf v_s$ korrekciót tartalmazza:

$$
\begin{aligned}
\hat{\mathbf L}_{\alpha\beta}\dot{\hat{\mathbf i}}_{\alpha\beta}
&=\mathbf u_{\alpha\beta}-R_s\hat{\mathbf i}_{\alpha\beta}-\mathbf v_s,\\
\mathbf L_{\alpha\beta}\dot{\mathbf s}
&=-R_s\mathbf s+\mathbf e_{\alpha\beta}-\mathbf v_s,\\
\mathbf v_s&=K_s\operatorname{sgn}(\mathbf s),
\qquad
\hat{\mathbf e}_{eq}=\operatorname{LPF}(\mathbf v_s).
\end{aligned}
\tag{7.10}
$$

A második sor az első és a (7.7) első sorának különbsége, pontos $\hat{\mathbf L}_{\alpha\beta}=\mathbf L_{\alpha\beta}$ modellt feltételezve. Az előjelfüggvény komponensenként értendő, $K_s>0$ az erősítés. Ha a becsült áram túl nagy ($s>0$), a $v_s$ pozitív, és a modell áramváltozását csökkenti, ellenkező eltérésnél fordítva. Elég nagy $K_s$ mellett az áramhiba nullához közelít és ott gyors kapcsolgatással marad, ezt nevezzük csúszómódnak. Ekkor $\mathbf s\approx\mathbf 0$ és $\dot{\mathbf s}\approx\mathbf 0$ miatt $\mathbf v_s\approx\mathbf e_{\alpha\beta}$. A gyors kapcsolgatás aluláteresztő szűrővel (LPF) képzett átlaga, az ekvivalens korrekció tehát az ismeretlen indukált feszültséget közelíti. Ebből a (7.6) második sora ad rotorhelyzetet. A 7-2. ábra ezt a jelutat mutatja.

![7-2. ábra: Az árammegfigyelő alapú helyzetbecslés szerkezete](../outputs/figures/chapter7/fig_7_smo_chain.png)

*7-2. ábra: Az SMO elvi hatásvázlata. Ugyanaz a feszültség hajtja a motort és az árammodellt. A becsült és a mért áram különbsége, az $\mathbf s=\hat{\mathbf i}-\mathbf i$ áramhiba adja a nemlineáris korrekciót, amelynek $\mathbf v_s$ feszültsége levonódik a modell bemenetéből. A korrekció szűrt értéke szolgáltat indukált feszültséget és szögkövetést.*

A **Super-Twisting algoritmus** ugyanazt az árammodellt és $\mathbf s$ hibát használja, mint a (7.10) SMO, de a $\mathbf v_s$ korrekciót hibafüggő tag és integrátor adja [[76]](https://doi.org/10.1080/00207179308923053):

$$
\mathbf v_s=K_1\sqrt{|\mathbf s|}\odot\operatorname{sgn}(\mathbf s)+\mathbf z,
\qquad
\dot{\mathbf z}=K_2\operatorname{sgn}(\mathbf s).
\tag{7.11}
$$

A gyökös tag a hiba csökkenésével kisebb beavatkozást ad, a $\mathbf z$ integrátor pedig az áramhiba előjelétől függően halmozza a korrekciót. Zérus áramhiba közelében $\mathbf v_s\approx\mathbf z$, vagyis az integrátor állapota maga is az ismeretlen $\mathbf e_{\alpha\beta}$ vektort közelíti. A korrekció folytonos, ezért az ekvivalens feszültség kinyeréséhez kisebb szűrés lehet elegendő, mint az előjelkapcsolásnál. A $K_1,K_2$ pozitív erősítések, a műveletek komponensenkéntiek, $\odot$ szorzást jelöl. Az ideális alak konvergenciafeltételeit Moreno és Osorio elemzik [[77]](https://doi.org/10.1109/TAC.2012.2186179), adaptív PMSM-megfigyelőt Liang és munkatársai mutatnak be [[13]](https://doi.org/10.1109/TPEL.2017.2783920). 

A becsült vektor szöge a (7.6) szerinti kétargumentumú arkusztangenssel vagy dinamikus szögkövető hurokkal nyerhető ki. A fáziszárt hurok (Phase-Locked Loop, PLL) a helyzetinformációt hordozó vektort a saját belső szögéhez viszonyítja. A fázisdetektor ebből hibajelet képez, amelyet a PI-hurokszűrő sebességkorrekcióvá alakít. A sebesség integrálása adja a következő belső szögbecslést. Így a hurok egymással összefüggő szög- és sebességjelet állít elő. Harnefors és Nee általános helyzet- és sebességbecslési megközelítése a különböző helyzetinformációk közös dinamikus feldolgozásának jelentőségét mutatja [[78]](https://doi.org/10.1109/41.824128).

A feszültségvektor normálásával a fázisdetektor a vektor irányát használja fel, és leválasztja a hibajel közvetlen amplitúdófüggését. A HFI szögkövetése ugyanezt a detektor–hurokszűrő–integrátor felépítést alkalmazza, de bemenetét a demodulált áramválasz adja.

A digitális késleltetés és az indukált feszültség szűrése a teljes megfigyelő dinamikájának része. Gong és munkatársai ezért a kapcsolófüggvény és az áram-előkompenzáció módosításával vizsgálták a késleltetés csökkentését [[14]](https://doi.org/10.1109/TIE.2019.2952824). Ez a kérdés különösen akkor fontos, ha a szűrt feszültség nemcsak a szögkinyerést, hanem az árammegfigyelő visszacsatolását is befolyásolja.

### 7.1.4. Hibrid stratégiák

A kis sebességű szaliencia-alapú és a nagyobb sebességű indukált feszültség alapú becslő eltérő üzemi tartományban megbízható. Az indukált feszültség a (7.6) szerint a sebességgel arányos, ezért álló helyzetben eltűnik, kis sebességen pedig elvész a feszültségmodell hibájában és a zajban. A nagyfrekvenciás injektálás ezzel szemben a rotorhelyzettől függő áramválaszt hoz létre mozgás nélkül is, de járulékos feszültséget és áramhullámosságot igényel. A hibrid becslő a két információforrást sebességtartomány szerint osztja meg. Silva, Asher és Sumner fluxusmegfigyelőt és nagyfrekvenciás injektálást kombináló, zérus sebességet is magában foglaló megoldást mutattak be [[79]](https://doi.org/10.1109/TIE.2006.870867). Tervezése három kérdést vet fel: mikor kapcsoljon át a rendszer, hogyan képezze a közös szöget, és hogyan adja át az állapotot az újonnan aktivált ágnak.

Mindkét ág rotorhelyzetet és sebességet szolgáltat, a mezőorientált szabályozás pedig egy közös szöget kap. A tartományválasztás $q$ állapotát a (7.12) első sora írja le. A felső $\omega_\uparrow$ küszöb felett az indukált feszültség alapú, az alsó $\omega_\downarrow$ alatt a szaliencia-alapú ág az aktív. A két küszöb közötti hiszterézissávban az állapot nem változik, így a sebességbecslés ingadozása nem okoz oda-vissza kapcsolgatást.

$$
\begin{aligned}
q_{k+1}&=\begin{cases}
\text{SMO}, & |\hat\omega_{e,k}|>\omega_\uparrow,\\
\text{HFI}, & |\hat\omega_{e,k}|<\omega_\downarrow,\\
q_k, & \text{egyébként,}
\end{cases}
\qquad \omega_\downarrow<\omega_\uparrow,\\
\hat\theta_e&=\hat\theta_H+w\,\operatorname{wrap}\bigl(\hat\theta_S-\hat\theta_H\bigr),
\qquad 0\le w\le1.
\end{aligned}
\tag{7.12}
$$

A (7.12) második sora szerint a közös szög a két becslés súlyozott keveréke. Itt $\hat\theta_H$ és $\hat\theta_S$ a HFI-, illetve az SMO-ág szöge, $w$ pedig a keverési súly. A $\operatorname{wrap}(x)=x-2\pi\operatorname{round}(x/2\pi)$ függvény a különbséget a $(-\pi,\pi]$ tartományba képezi, így az átmenet a körön vett legrövidebb ív mentén halad. Például a $359^\circ$ és $1^\circ$ helyzet közötti keverés a $0^\circ$ környezetén át vezet, nem a $180^\circ$ felé. A súly lehet sebességfüggő. Yang és munkatársai HFI- és SMO-szög keverésére sebességfüggő súlyfüggvényt terveztek [[86]](https://doi.org/10.3390/electronics11223747), Sun és munkatársai szigmoid súlyt alkalmaztak [[87]](https://doi.org/10.3390/electronics15163526). A kiinduló megvalósítás súlya ezzel szemben időalapú.

A keverés előtt a háttérben futó ág szöge eltérhet az éppen használt ágétól, ami szögugrást és sebességingadozást okozhat. Sun és munkatársai ezért az átmenet előtt a HFI szögéből előállított referenciával korrigálták az aktív fluxus megfigyelő állapotát, a súllyal pedig a HFI feszültségamplitúdóját is skálázták [[87]](https://doi.org/10.3390/electronics15163526). Általánosabban a szög és a sebesség mellett a PLL integrátorállapota is átadható, az árammegfigyelő pedig a mért árammal inicializálható. A kiinduló megvalósítás ciklusszámláló alapú áttűnését és állapotátadását a 7.6. pont részletezi.

## 7.2. A módszerválasztás szempontjai és indoklása

A módszerválasztás a villamos szervokormány követelményeiből és a rendelkezésre álló bemenetekből vezethető le. A hajtás a helyzetbecsléssel szemben a következő követelményeket támasztja:

1. **Nyomatékképzés álló helyzetben és kis sebességen.** Az indukált feszültség a (7.6) szerint álló rotornál eltűnik, ezért kizárólag arra épülő becslő itt nem használható.
2. **Gerjesztésmentes üzem nagyobb sebességen.** A járulékos nagyfrekvenciás feszültség áramhullámosságot okoz és feszültségtartalékot köt le.
3. **Polaritás.** A szaliencia-alapú ág önmagában csak tengelyirányt ad, a mágneses polaritáshoz külön információ szükséges [[73]](https://doi.org/10.1109/TIA.2004.840978).
4. **Jelkészlet és időkeret.** A gyors szabályozási ciklus $T_s=100\ \mu\text{s}$. A becslő bemenetei a mért fázisáramok, az egyenfeszültségű közbenső kör feszültsége és a vezérlő feszültségparancsa, ezért a módszernek külön fázisfeszültség-mérés nélkül, ezen az időkereten belül kell működnie.
5. **Közös rotorhelyzet.** A két háromfázisú tekercsrendszer ugyanahhoz a rotorhoz tartozik, ezért a szabályozás egyetlen szöget kap.

A 7-1. táblázat ezen követelmények szerint minősíti a 7.1. pont módszercsaládjait. A jelölések: **igen** a követelményt teljesíti, **részben** feltételekkel vagy többletfeladattal teljesíti, **nem** önmagában nem teljesíti. Az 5. követelmény egyetlen becslőre nem értelmezhető, ezért csak a hibrid sorban szerepel.

**7-1. táblázat: A módszercsaládok alkalmassága a hajtás követelményeire.**

| Módszercsalád | 1. Álló helyzet, kis sebesség | 2. Gerjesztésmentes nagy sebesség | 3. Polaritás | 4. Bemenetek, számítási igény |
|:---|:---|:---|:---|:---|
| Szinuszos injektálás (forgó vagy pulzáló) [[20]](https://doi.org/10.1109/28.703973) | **Igen**: anizotrópiát használ | **Nem**: állandó HF-gerjesztés | **Nem**: csak tengelyirány [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418) | **Részben**: demodulációs szűrő késlelteti a hurkot |
| Négyszöghullámú injektálás [[71]](https://doi.org/10.1109/TIA.2011.2126552) | **Igen**: anizotrópiát használ | **Nem**: állandó HF-gerjesztés | **Nem**: csak tengelyirány [[88]](https://doi.org/10.1109/TIA.2008.921418) | **Igen**: szűrő nélküli differenciaképzés, pontos mintaidőzítéssel |
| INFORM [[72]](https://doi.org/10.1109/IAS.1996.557028) | **Igen**: kapcsolási állapotok áramváltozása | **Nem**: külön mérési szakaszok | **Nem igazolt** | **Részben**: kapcsolásszinkron mintavétel |
| Lineáris (Luenberger) megfigyelő [[82]](https://doi.org/10.1109/TME.1964.4323124), [[84]](https://doi.org/10.1155/2022/3328719) | **Nem**: az indukált feszültség eltűnik | **Igen**: járulékos jel nélkül | **Igen**: ismert forgásirány mellett a vektor irányából [[22]](https://doi.org/10.1109/TIE.2003.809391) | **Igen**: áram és feszültségparancs, hibavisszacsatolás |
| Kiterjesztett Kálmán-szűrő [[74]](https://doi.org/10.1109/41.744410) | **Nem**: indukált feszültség alapú | **Igen** | **Igen**: modellfüggően [[22]](https://doi.org/10.1109/TIE.2003.809391) | **Részben**: kovariancia- és Jacobi-számítás, zajmodell |
| MRAS [[85]](https://doi.org/10.1109/28.158829), [[83]](https://doi.org/10.1109/ISCID.2017.17) | **Nem**: indukált feszültség alapú | **Igen** | **Igen**: modellfüggően | **Részben**: két modell, adaptáció hangolása |
| Csúszómód megfigyelő, Super-Twisting [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053) | **Nem**: indukált feszültség alapú | **Igen** | **Részben**: a kiinduló szögdetektor polaritásvak | **Igen**, de szűrés és digitális késleltetés |
| Hibrid becslő (HFI + SMO) [[79]](https://doi.org/10.1109/TIE.2006.870867), [[86]](https://doi.org/10.3390/electronics11223747), [[87]](https://doi.org/10.3390/electronics15163526) | **Igen**: HFI-ág | **Igen**: SMO-ág | **Részben**: a HFI polaritásteszt eredményét veszi át | **Részben**: két becslő és váltás |

**Kis sebesség: becsült tengelyű négyszöghullámú injektálás.** Az 1. követelmény a szaliencia-alapú módszerekhez vezet, közülük a hordozó alakja és kiértékelése három szempont szerint dönthető el:

- **Szűrőkésleltetés.** A szinuszos hordozó szorzásos demodulációja aluláteresztő szűrőt igényel, amely a szögkövető hurok sávszélességét korlátozza, a munkaponti ofszet kompenzálásához pedig nagy időállandójú szűrő szükséges. Négyszöghullámú gerjesztésnél a pozitív és negatív feszültségszakaszhoz tartozó áramminták különbsége közvetlenül adja a helyzetfüggő áramnövekményt, szűrő nélkül. Yoon és munkatársai ezzel nagy sávszélességű, szűrőkésleltetés nélküli hibajelképzést valósítottak meg [[71]](https://doi.org/10.1109/TIA.2011.2126552). A fejlesztés korábbi, $800\ \text{Hz}$-es pulzáló, $\alpha$-tengelyű szinuszos változatának értékelése is a szűrés dinamikai korlátját mutatta: a demodulációs és az ofszetkompenzáló szűrők miatt lassú volt a dinamikus válasz és nagy a szöghiba, a hordozó alacsony frekvenciája miatt pedig a módszer a névleges sebesség mintegy 5%-áig (kb. $100\ \text{min}^{-1}$) működött, a jelfeldolgozás pedig összetett volt (7.3. pont). Négyszöghullámú gerjesztésnél a feszültségimpulzusok a $10\ \text{kHz}$-es szabályozási ciklushoz kötötten váltanak (a hordozó $2{,}5\ \text{kHz}$, 7.4.1. pont), ami jóval a villamos alapharmonikus fölött van, ezért a nagyfrekvenciás egyszerűsített gépmodell érvényes, és a hordozó frekvenciája nem a szűrők sávszélességén múlik.
- **A gerjesztés iránya.** A becsült $d$-tengely mentén injektálva a $\hat q$-irányú áramválasz a szöghibával arányos, ezért egyetlen skaláris hibajelből PLL-lel zérusra szabályozható [[73]](https://doi.org/10.1109/TIA.2004.840978). A $d$-irányú gerjesztés nyomatékhullámosságot csak a reluktanciatagon keresztül kelt: az (5.57) alapján $\Delta T\approx\tfrac32 p(L_d-L_q)\,i_q\,\Delta i_d$, szemben a $q$-irányú injektálással, amely a mágnesfluxus-tagon is hullámosságot okozna.
- **Polaritás.** A szaliencia-alapú hibajel csak tengelyirányt ad, a mágneses polaritás kiválasztására ezért külön, telítődési aszimmetriát használó teszt szükséges [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), amelyet a 7.4.6. pont ismertet.

A négyszöghullámú injektálás feltétele a gerjesztés és az áramminta egyértelmű összerendelése. A négyszöghullám önmagában nem biztosít helyes hibajel-előjelet vagy munkapontfüggetlen hurokerősítést. Három további gyakorlati korlátot a módszer kidolgozásakor külön kezelni kellett:

- **Terhelésfüggő szöghiba.** A HFI az egyszerűsített, a keresztirányú telítődést elhanyagoló modellre épül, ezért a mágneses tengelyt követi, nem a fizikait. Terhelés alatt a kettő eltér, ezért terhelésfüggő, táblázatból vett szögkorrekció szükséges.
- **Gyenge hasznos jel.** A HFI-áramválasz kicsi, és a nagyobb alapharmonikus áram elfedi. Az alapharmonikus robusztus eltávolítása nélkül a becslés terheléssel instabillá válik, erős szűréssel viszont lassú lesz, ezért a szűrés helyett a mintavételes különbségképzés előnyös.
- **Hallható zaj.** A hordozó hallható zajt kelt, amely az injektálási frekvencia hallhatósági tartomány ($20\ \text{kHz}$) fölé tolásával vagy a kapcsolási frekvencia szétszórásával mérsékelhető.

**Nagyobb sebesség: Super-Twisting jellegű megfigyelő.** A 2. követelmény miatt itt gerjesztés nélküli, indukált feszültségre épülő becslő szükséges. Szaliens IPMSM-ben a konstans induktivitású modell az indukált feszültségbe terheléstől függő hibát visz, ezért a szalienciához tartozó tagokat is tartalmazó kiterjesztett indukált feszültségmodell indokolt [[22]](https://doi.org/10.1109/TIE.2003.809391). A megfigyelő típusát a következő szempontok döntik el:

- **Számítási igény.** Az EKF az erősítést mintavételenként újraszámítja a kovarianciából és a linearizált modellből a (7.8) szerint [[74]](https://doi.org/10.1109/41.744410), ami a $100\ \mu\text{s}$-os ciklusban jelentős többletterhelés. A Luenberger-megfigyelő egyetlen modellszámítást és mátrixszorzást, az SMO modellszámítást és előjelfüggvényt igényel.
- **Paraméterérzékenység.** Az MRAS referenciamodellje rögzített, ezért csak akkor pontos, ha paraméterei a motoréval egyeznek [[85]](https://doi.org/10.1109/28.158829). A Luenberger-megfigyelő állandó erősítése nem alkalmazkodik a munkaponthoz, nagy erősítés mellett pedig a mérési zajt is erősíti [[82]](https://doi.org/10.1109/TME.1964.4323124). Az SMO korrekciója a hiba előjelén alapul, ezért paraméterváltozásra és külső zavarra kevésbé érzékeny [[75]](https://doi.org/10.1109/41.184818). Nagy nyomatéknál azonban a mágneses telítődés megváltoztatja a differenciális induktivitásokat, és a keresztirányú telítődés a számított fluxusvektort eltéríti a valódi rotortengelytől, ami terhelésfüggő szöghibát okoz. A névleges paraméterek ilyenkor pontatlanok, ezért az induktivitások és a szöghiba-korrekció a munkaponttól függő táblázatból (2D LUT, fluxustérkép) frissíthetők.
- **Szűrési igény és rezgés.** A klasszikus előjelfüggvényes SMO korrekciója gyorsan kapcsolgat, az indukált feszültség kinyeréséhez ezért aluláteresztő szűrő kell, amely fáziskésést visz a szögbecslésbe. A Super-Twisting korrekció folytonos, ezért a szűrési igény és a rezgés kisebb [[76]](https://doi.org/10.1080/00207179308923053), [[14]](https://doi.org/10.1109/TIE.2019.2952824). A fejlesztés szimulációs összehasonlításában a Super-Twisting megfigyelő rezgésmentes becslést adott, a teljesrendű megfigyelő a klasszikus SMO-nál jobb, de a Super-Twistingnél gyengébb eredményt. Ára a bonyolultabb hangolás: állandó erősítés mellett nagy sebességen instabillá válhat, ezért erősítésütemezés szükséges (7.5.2. pont).

Ezek együtt a Super-Twisting szerkezetű SMO-t indokolják: alacsony számítási igény, a hiba előjelén alapuló robusztus korrekció és kisebb szűrési igény. Ez nem általános robusztussági állítás: lineáris vagy Kálmán-szűrős változattal az összehasonlítás csak azonos motor, feszültségmodell, mintavétel és hangolási feltételek mellett lenne számszerűen megalapozható. Az ideális algoritmus véges idejű konvergenciája [[77]](https://doi.org/10.1109/TAC.2012.2186179) simított kapcsolófüggvény és szűrt feszültség mellett nem vihető át közvetlenül, a megvalósítás ezért csak közelíti az ideális alakot.

**A nem választott módszerek.** A kiterjesztett Kálmán-szűrő számítási terhelése és nehéz újrahangolása, az MRAS paraméterfüggése és a Luenberger-megfigyelő állandó erősítésének kompromisszuma az előző szempontok szerint a $100\ \mu\text{s}$-os ciklusban és a motorparaméterek munkaponti változása mellett hátrányt jelent. Ez műszaki mérlegelés, nem azt állítja, hogy e módszerek pontossága általában elmarad: az EKF például optimálisan kezeli a zajt, ára a számítási igény. A fejlesztés irodalomáttekintése is ezt a képet mutatta: a nagy sebességű közlemények között az SMO szerepelt a leggyakrabban, az MRAS más algoritmusokkal együtt, az EKF pedig ritkán.

**Hibrid felépítés.** Az 1. és 2. követelmény ellentmond egymásnak egyetlen információforrás esetén, ezért a két ágat a (7.12) szerinti tartományválasztás és szögkeverés kapcsolja össze. A váltás küszöbe a sebességbecslés ingadozása miatt hiszterézises: az alsó sebesség alatt csak a HFI, a felső fölött csak az SMO határozza meg a szöget és a sebességet, a közbenső sávban a két becslés súlyozottan keveredik. A belépő ágat a kilépő ág érvényes állapotaival kell inicializálni, különben az átvételkor szögugrás és sebességingadozás keletkezik. A küszöb helyét az indukált feszültség amplitúdója és a feszültségmodell hibája határozza meg: a (7.1) szerint a $350$ és $450\ \text{min}^{-1}$ küszöb között az amplitúdó $1{,}83$ és $2{,}36\ \text{V}$, vagyis a hiszterézissáv $0{,}52\ \text{V}$ amplitúdókülönbséget fed le. A részleteket a 7.6. pont tárgyalja. A 7-3. ábra a kiinduló megvalósítás teljes jelútját mutatja. A következő pontok ennek a kiinduló megoldásnak a működését vezetik le, nem a 8. fejezet teljes fluxustérképre épülő módszerét.

![7-3. ábra: A kiinduló hibrid helyzetbecslő jelútja](../outputs/figures/chapter7/fig_7_1_old_sensorless_structure.png)

*7-3. ábra: A kiinduló HFI–SMO becslő elvi jelútja. A HFI-ág a demodulált áramnövekményből, az SMO-ág az árammodell korrekciós feszültségéből képez szöginformációt. A külön szögkorrekciók után a hiszterézises, időalapú áttűnés adja a következő szabályozási ciklus rotorhelyzetét. A blokkvázlat a kiinduló algoritmus felépítését, nem mérési eredményt ábrázol.*


## 7.3. A kiinduló megvalósítás fejlődése

A kiinduló becslő nem egyetlen lépésben született: a megoldás egymást követő változatokon keresztül alakult ki, és minden változat az előző mért vagy tapasztalt korlátját oldotta fel. Ez a pont ezt a láncolatot mutatja be, mert a 7.4–7.6. pont már a végső szerkezetet vezeti le, az egyes elemek okát viszont a fejlődés magyarázza. A leírt korlátok a fejlesztés során készült belső összefoglalókon és mérési diákon alapulnak. Ezek fejlesztési tapasztalatok, nem a jelen fejezetben közölt, egységes feltételek között felvett teljesítményadatok.

**1. A pulzáló szinuszos HFI.** Az első kis sebességű változat az állórészi $\alpha$-tengely mentén pulzáló, körülbelül $800\ \text{Hz}$ frekvenciájú szinuszos feszültséget injektált. A válasz amplitúdómodulált áram, amelyben az egyenösszetevő, a hordozó amplitúdója és a helyzetinformáció is megjelenik. Ez utóbbi a villamos szög kétszeresén hordozódik, ezért 180°-os periodicitású. A helyzetjelet szorzásos demodulációval, aluláteresztő szűréssel és PLL-lel kellett kinyerni, a hibákat pedig három kompenzáció kezelte: az $\alpha$-tengelyen megjelenő egyenösszetevő ofszetkorrekciója, a terheléstől függő kereszttelítődési szög offline mérésen alapuló korrekciója és a polaritás-kétértelműség feloldása. A módszer nulla terhelésen és $\pm 6\ \text{N}\,\text{m}$ között, kb. $\pm 100\ \text{min}^{-1}$ sebességen, valamint lépcsős terhelésugrásnál (1 és 3 N m) is használható eredményt adott. Három korlátja azonban nyilvánvalóvá vált: a szűrők miatt lassú volt a dinamikus válasz és nagy a szöghiba, az $800\ \text{Hz}$-es hordozó a névleges sebesség mintegy 5%-án túl már nem volt elég magas, a PLL dinamikája pedig a terheléstől függött, ezért adaptív PI-erősítések kellettek. A szükséges jelfeldolgozás összetettsége is akadályozta a továbbfejlesztést.

**2. Négyszöghullámú injektálás a becsült tengelyben.** A szűrőkésleltetés és a sebességkorlát feloldásához a hordozót a $10\ \text{kHz}$-es szabályozási ciklushoz kötött ütemben (a $100\ \mu\text{s}$-os ciklusok négyes sorozatával, $2{,}5\ \text{kHz}$-es hordozóval) váltó feszültségimpulzusokra cserélték, amelyeket a becsült $d$-tengely mentén adnak ki. Az áramot a pozitív és a negatív szakaszban mintavételezik, a különbségük közvetlenül a szöghibával arányos jel, amelyet a PLL zérusra szabályoz. Így megszűnt a demodulációs szűrő és az ofszetkompenzálás, a hordozó frekvenciája pedig már nem korlátozta a sebességtartományt. Az új változat viszont csak nulla nyomatékon működött megbízhatóan: a hibajel a mágneses tengelyt követi, és terhelés alatt a kereszttelítődés miatt ez eltér a fizikaitól. Emellett a rotorszög differenciálásával és mozgóátlag-szűréssel képzett sebesség is hibás volt: a szögzaj a deriválás miatt felerősödik, a szűrés pedig késleltetést visz a szabályozásba. A kiinduló becslőben a HFI-ág sebessége a PLL integrátorából és arányos tagjából adódik (7.4.5. pont), a FOC sebességjele viszont a kevert szög szűrt időbeli különbségéből készül (7.6. pont), ezért a szűrés késleltetése ott is megmarad.

**3. Nagy sebességű megfigyelő.** Mivel a HFI csak kis sebességig használható és járulékos gerjesztést igényel, a nagyobb sebességekhez indukált feszültségre épülő megfigyelőt fejlesztettek. Az első, előjelfüggvényes csúszómód-korrekció rezgést (chattering) okozott. Ennek csökkentésére két irány adódott: a folytonos, szigmoid kapcsolófüggvény, és a Super-Twisting korrekció, amelynek belső integrálása simábbá teszi a viselkedést és kisebb szűrési igényű. A Super-Twisting megfigyelő hangolása azonban bonyolultabb, és állandó erősítésnél nagy sebességen instabilitás léphet fel, ezért erősítésütemezésre volt szükség. Nagy nyomatéknál a mágneses telítődés megváltoztatja a differenciális induktivitásokat, a névleges paraméterek pontatlanná válnak, ezért az induktivitásokat a munkaponttól függő kétdimenziós táblából frissítik. A kereszttelítődés itt is a számított fluxus és a valódi rotortengely eltéréséhez, tehát terhelésfüggő szöghibához vezet, amelyet a fluxustáblából számított szögkorrekció csökkent.

**4. HFI és SMO összekapcsolása.** Mivel a két becslő tartománya csak együtt fedi le a teljes sebességtartományt, szükség volt a kettőt összekapcsoló átváltásra. A váltás három követelményt támasztott: a küszöbnél a becslések ide-oda kapcsolgatását aszimmetrikus hiszterézissel kellett megakadályozni, a belépő ágat a kilépő ág szögével, sebességével és integrátoraival kellett inicializálni, hogy ne lépjen fel szögugrás, a küszöb környezetében pedig a hirtelen átkapcsolás helyett fokozatos, súlyozott szögkeverés kellett. A váltást kis ($50\ \text{min}^{-1}/\text{s}$) és nagy ($500\ \text{min}^{-1}/\text{s}$) gyorsulásnál is vizsgálták, ami megmutatta, hogy a HFI ki- és bekapcsolásához lágyabb átmenet kell, mint az SMO-hoz.

**5. A HFI gyakorlati hibáinak kezelése.** A nagyobb terhelésű és hosszabb üzem további, a négyszöghullámú injektálásra jellemző korlátokat tárt fel. Terhelés alatt a kis HFI-áramválaszt elfedi a nagy alapharmonikus áram, ami instabilitást okoz, ezért a demodulációt olyan módszerre kellett cserélni, amely az alapharmonikus áramot eltávolítja a nagyfrekvenciás összetevőből. A hordozó hallható zajt kelt, amelyet az injektálási frekvencia hallhatósági határ ($20\ \text{kHz}$) fölé tolása vagy a kapcsolási frekvencia szórása mérsékel. A mágneses polaritás kétértelműségét a becsült $d$-tengelyen kiadott pozitív és negatív feszültségimpulzus csúcsáramának összehasonlítása oldja fel, szükség esetén 180°-os szögkorrekcióval. A differenciális induktivitás mérése lassú forgás mellett a rotorhelyzettel periodikus (2. és 6.) harmonikusokat mutatott, ezért a helyzetfüggő induktivitásváltozás nem tekinthető ideális szinuszosnak.

A fejlődés tehát nem eszközcserék sorozata, hanem a korlátok feloldásának lánca: a szűrőkésleltetés a négyszöghullámú injektálást, a HFI sebességkorlátja a megfigyelőt, a két ág egymást kiegészítő tartománya az átváltást, a terhelésfüggő hibák pedig a táblázatos korrekciókat indokolták. A fejezetben tárgyalt állapot ennek a láncnak a modulokra bontott végeredménye. A kiinduló megvalósításban megmaradt alternatív megfigyelők, gerjesztési sorozatok és hangolási bemenetek puszta jelenléte nem bizonyítja, hogy azok működés közben is használatban voltak, ezért a levezetés csak a dokumentált működésű ágakat követi.

## 7.4. A kis sebességű ág: négyszöghullámú injektálás

A kis sebességű ág a 7.2. pont 1. követelményének megfelelően nem az indukált feszültségből, hanem a rotor mágneses szalienciájából nyeri a szögjelet: nagyfrekvenciás feszültséget ad ki, és az áramválasz irányfüggő amplitúdójából következtet a rotor helyzetére [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[73]](https://doi.org/10.1109/TIA.2004.840978). A jelút hat lépésből áll, amelyek a következő alpontokat adják:

1. a HFI-feszültség kiadása és az áramminták időzítése (7.4.1. pont),
2. a háromminta-demoduláció, amely az alapharmonikus áramot kioltja (7.4.2. pont),
3. a demodulált válaszból a szöghibával arányos hibajel képzése (7.4.3. pont),
4. a kereszttelítődés miatti szögeltérés táblázatos korrekciója (7.4.4. pont),
5. a hibajelet zérusra szabályozó fáziszárt hurok (7.4.5. pont),
6. az induláskori mágneses polaritásteszt (7.4.6. pont).

A pontok a kiinduló algoritmus jelöléseivel vezetik le az egyes lépéseket. Az algoritmus paramétereit a 7.5. pont végén közölt 7-2. táblázat foglalja össze.

### 7.4.1. Injektálás és mintavételi időzítés

A HFI a becsült $\hat d$-tengely mentén ad ki nagyfrekvenciás feszültséget. A becsült szöget jelölje $\hat\theta_H$ (a HFI-PLL belső szöge), az adott ciklus áramtranszformációjához használt szöget pedig $\theta_{\mathrm{FOC}}$. A két szög eltérhet, mert a FOC már a HFI szögkorrekcióval ellátott, illetve az átváltás során összekevert helyzetet használja. A gerjesztés ezért nem egyszerűen a FOC $d$-feszültségéhez hozzáadott skalár: a HFI belső tengelyének irányába mutató feszültséget a FOC koordinátáiba kell vetíteni:

$$
\Delta\mathbf u_{dq,k}^{*}
=V_{\mathrm{inj},k}s_k
\begin{bmatrix}
\cos(\hat\theta_{H,k}-\theta_{\mathrm{FOC},k})\\
\sin(\hat\theta_{H,k}-\theta_{\mathrm{FOC},k})
\end{bmatrix},
\qquad s_k=(+1,+1,-1,-1)\ \text{periodikusan}.
\tag{7.13}
$$

A gerjesztés négy, egyenként $100\ \mu\text{s}$-os ütemből álló sorozat: két ütemig pozitív, két ütemig negatív feszültség (7.13). Ennek periódusideje $400\ \mu\text{s}$, vagyis a hordozó $2{,}5\ \text{kHz}$ frekvenciájú négyszögjel. Mivel a pozitív és negatív szakasz egyforma hosszú, az átlaga nulla, tehát nem ad hozzá egyenfeszültséget a motorhoz.

Az injektált feszültség amplitúdója $V_{\mathrm{inj}}$, a vizsgált szimulációban $2\ \text{V}$. Ezt a feszültséget az inverter ugyanabból a közbenső köri feszültségből adja, amelyből az áramszabályozó is dolgozik, ezért a kettő együtt nem léphet túl a rendelkezésre álló kereten. Az algoritmus ezt úgy biztosítja, hogy az injektálás alatt az áramszabályozó feszültségkeretét $1{,}5V_{\mathrm{inj}}$-vel csökkenti. Teljes amplitúdónál ez $3\ \text{V}$, ami a szimulációban használt $28\ \text{V}$-os közbenső köri feszültséghez képest körülbelül $11\%$. A keretcsökkentés csak a szabályozó számolásában szerepel, a tényleges közbenső köri feszültség nem változik. Ez a gerjesztés ára a 7.2. pont 2. követelménye szerint: a szabályozónak kevesebb feszültség marad a nyomatékképző áram létrehozására.

A (7.13) szerinti feszültséget a szabályozó a FOC $dq$ koordinátáiban adja ki, a PWM-hez viszont az állórészi $\alpha\beta$ rendszerre kell visszaforgatni. Ezt az inverz Park-transzformáció végzi a $\theta_{\mathrm{Inv}}$ szöggel. Ez nem pontosan a $\theta_{\mathrm{FOC}}$, mert a kiadott feszültség a következő ciklusban hat, amikor a rotor már tovább fordult: a $\theta_{\mathrm{Inv}}$ ezért a $\theta_{\mathrm{FOC}}$-nál a sebességből számolt, egyciklusnyi elfordulással nagyobb. Az injektált feszültség tényleges iránya az állórészi rendszerben így $\hat\theta_H+\theta_{\mathrm{Inv}}-\theta_{\mathrm{FOC}}$, vagyis a kívánt $\hat\theta_H$ iránytól az egyciklusnyi elfordulás szögével tér el.

Ez az eltérés kicsi, ezért az alábbi levezetés a gerjesztés irányát $\hat\theta_H$-nak tekinti, és a tengelyeket egy gerjesztési perióduson belül rögzítettnek veszi. A tengelyek közbeni elmozdulása és az előretartás a tényleges időzítési modell része, amelyet a levezetés elhagy.

### 7.4.2. Háromminta-demoduláció

A sorozat $0$, $1$ és $3$ indexű ütemében vett áramminták legyenek rendre $\mathbf i_0$, $\mathbf i_1$ és $\mathbf i_3$. A demodulált állórészi áramnövekmény:

$$
\Delta\mathbf i_{\alpha\beta}
=\frac32\mathbf i_1-\mathbf i_0-\frac12\mathbf i_3.
\tag{7.14}
$$

A képlet szemléletes jelentése: $\Delta\mathbf i_{\alpha\beta}=(\mathbf i_1-\mathbf i_0)-\tfrac12(\mathbf i_3-\mathbf i_1)$, vagyis az első ütem áramváltozásából kivonják a következő két ütem együttes áramváltozásának felét. Ideális időzítésnél az első ütemben pozitív, a következő kettőben egy pozitív és egy negatív feszültségszakasz hat. A második tagban a két ellentétes szakasz nagyfrekvenciás válasza kioltja egymást, így az csak az alapharmonikus áram két ütemnyi változását hordozza. Ennek fele megegyezik az első ütem alapharmonikus változásával, ezért a kivonás után a gerjesztés áramválasza marad meg, az alapharmonikus áram lassú változása pedig kiesik. A demoduláció így aluláteresztő szűrő nélkül képez hibajelet [[71]](https://doi.org/10.1109/TIA.2011.2126552).

A súlyok az aszimmetrikus mintapozíciókhoz tartoznak. Ha az alapharmonikus áram a rövid időablakban $\mathbf i_f(t)=\mathbf a+\mathbf b t$, a $0$, $T_s$ és $3T_s$ időpontok behelyettesítése után a konstans tag együtthatója $3/2-1-1/2=0$, a lineáris tagé pedig $(3/2)T_s-(1/2)3T_s=0$. A demoduláció tehát a konstans és a lineárisan változó fundamentális összetevőt kioltja. Nem távolít el tetszőleges tranzienst. Ha a helyi áramtrajektóriában $(1/2)\mathbf c t^2$ tag is van, ennek maradéka $-(3/2)\mathbf c T_s^2$.

A 7-4. ábra az alkalmazott feszültségparancsot és a mintapozíciókat mutatja. Az áramválasz **előjeléhez a ténylegesen alkalmazott feszültség időzítése is szükséges**. Jelölje $\bar s_0$, $\bar s_1$ és $\bar s_2$ az első három mintaközben kialakuló, amplitúdóra normált átlagos HF-feszültséget. Az (5.84) kisjelű összefüggésből:

$$
\Delta\mathbf i_{\alpha\beta,h}
\approx \kappa_H T_sV_{\mathrm{inj}}
\mathbf L_{\alpha\beta}^{-1}
\begin{bmatrix}\cos\hat\theta_H\\\sin\hat\theta_H\end{bmatrix},
\qquad
\kappa_H=\bar s_0-\frac12(\bar s_1+\bar s_2).
\tag{7.15}
$$

Itt $\mathbf L_{\alpha\beta}$ a rögzített munkapont differenciális tenzora. A $\kappa_H$ együttható a demoduláció és a feszültség-időzítés együttes eredménye. Ideális, késleltetés nélküli alkalmazásnál az első három szakasz $(+1,+1,-1)$, ekkor $\kappa_H=+1$. Egy teljes ütemmel késleltetett, már periodikus alkalmazásnál a szakaszok $(-1,+1,+1)$, így $\kappa_H=-2$. A normálás a nagyságbeli eltérést eltávolítja, az előjelkülönbséget azonban nem.

A kiinduló megvalósításból ellenőrizhető a szabályozó hívása, a mintatárolás és a PWM-parancs kimeneti tartása. Ezekből önmagukban nem következik minden üzemi helyzetre egy rögzített, egész ütemes fizikai késleltetés, ezért a (7.15) nem rendel ilyet a rendszerhez. Az előjel helyességét a PWM-frissítés, a tényleges feszültség és az áramminta összehangolt vizsgálatával kell igazolni a 9. fejezetben.

![7-4. ábra: Négyszöghullámú injektálási parancs és demodulációs mintapozíciók](../outputs/figures/chapter7/fig_7_2_hfi_timing.png)

*7-4. ábra: Az aktív négyszöghullámú feszültségparancs $s_k$ és a háromminta-demoduláció szemléltetése egy példaáramon. Egy ütem egy 100 µs-os szabályozási ciklus, a minták súlya zárójelben szerepel. Az áramgörbe szemléltető, nem mért.*

### 7.4.3. A skaláris szaliencia-modell hibajele

A kiinduló hibajel értelmezéséhez először a teljes kisjelű modell **diagonális, helyileg állandó határesete** vizsgálható. Ez a kiinduló detektor feltevését mutatja meg, nem helyettesíti az 5. fejezet teljes motormodelljét. A skaláris, $\sin(2\tilde\theta_H)$-alakú hibajel a szaliencia-alapú detektorok szokásos formája [[20]](https://doi.org/10.1109/28.703973), [[73]](https://doi.org/10.1109/TIA.2004.840978).

Legyen $\tilde\theta_H=\theta_e-\hat\theta_H$, összhangban az 5-8. ábra szöghiba-konvenciójával. A becsült rendszerbe forgatott válasz az $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$ közelítésben:

$$
\begin{aligned}
\Delta\mathbf i_{\hat d\hat q}
&=\mathbf P^T(\hat\theta_H)\Delta\mathbf i_{\alpha\beta,h}
\approx \kappa_HT_sV_{\mathrm{inj}}
\begin{bmatrix}
\Sigma_Y+\Delta_Y\cos(2\tilde\theta_H)\\
\Delta_Y\sin(2\tilde\theta_H)
\end{bmatrix},\\
\Sigma_Y&=\frac12\left(\frac1{L_d}+\frac1{L_q}\right),
\qquad
\Delta_Y=\frac12\left(\frac1{L_d}-\frac1{L_q}\right).
\end{aligned}
\tag{7.16}
$$

Az alak közvetlenül a $\mathbf P(\tilde\theta_H)\mathbf L_{dq}^{-1}\mathbf P^T(\tilde\theta_H)$ mátrix első oszlopából következik. A hosszanti válaszban állandó és $\cos(2\tilde\theta_H)$ összetevő, a keresztirányú válaszban $\sin(2\tilde\theta_H)$ összetevő jelenik meg.

A megvalósítás a keresztirányú választ a teljes válaszvektor normájával osztja, és negatív előjellel adja a PLL-nek:

$$
\varepsilon_H
=-\frac{\Delta i_{\hat q}}
{\|\Delta\mathbf i_{\hat d\hat q}\|}
=\eta_H\,
\frac{\Delta_Y\sin(2\tilde\theta_H)}
{\sqrt{\Sigma_Y^2+2\Sigma_Y\Delta_Y\cos(2\tilde\theta_H)+\Delta_Y^2}},
\qquad
\eta_H=-\operatorname{sgn}(\kappa_H).
\tag{7.17}
$$

A képlet $\kappa_H\ne0$ és elegendő áramválasz esetén értelmezett. A tényleges megvalósítás $10^{-3}\ \text{A}$ alatti demodulált normánál zérus hibajelet ad. Ez az osztás numerikus védelme, nem a helyzetinformáció érzékenységének vizsgálata.

A (7.17) alapján a detektor előjele nem csupán a kereszttengely definíciójától függ. Az időzítési együttható is megjelenik benne. Az előző pont együtemes késleltetési példájában $\eta_H=+1$, késleltetés nélküli példájában $\eta_H=-1$. E két esetet nem lehet ugyanazzal a hurokstabilitási állítással kezelni.

Kis szöghibánál $\sin(2\tilde\theta_H)\approx2\tilde\theta_H$, a nevező pedig $\Sigma_Y+\Delta_Y=1/L_d$. Ebből:

$$
\varepsilon_H\approx k_H\tilde\theta_H,
\qquad
k_H=\eta_H\left(1-\frac{L_d}{L_q}\right).
\tag{7.18}
$$

A $k_H$ meredekség a helyi szalienciától és a hurok időzítési előjelétől függ. Pozitív PLL-erősítések mellett a $\tilde\theta_H=0$ egyensúlyhoz pozitív $k_H$ szükséges. Ha $\eta_H=+1$, ez a diagonális modellben $L_d<L_q$ mellett teljesül. Az egyenlő induktivitású határesetben a hibajel eltűnik.

A hibajel $\pi$-periodikus. Ezért a $\tilde\theta_H=0$ és $\tilde\theta_H=\pi$ helyzet kisjelű szempontból nem különböztethető meg.

### 7.4.4. Kereszttelítődési szögkorrekció

Szimmetrikus, pozitív definit differenciális tenzor esetén a kisjelű áramválasz főirányai a tenzor sajátvektoraihoz tartoznak. A legkisebb induktivitású tengely mentén az adott feszültség nagyobb áramváltozást hoz létre. A skaláris detektor megfelelő hurokelőjellel ezt a tengelyt követheti, amely kereszttelítődésnél eltér a geometriai $d$-tengelytől. Ennek oka, hogy a $q$-irányú áram a $d$-tengely fluxusát is telíti, ezért a főtengelyek a terheléssel elfordulnak, és a szaliencia-alapú becslés terhelésfüggő szöghibát kap [[23]](https://doi.org/10.1109/TIA.2006.882646), [[39]](https://doi.org/10.1109/TIA.2003.816538).

Jelölje $\psi_{\min}$ a legkisebb induktivitású főtengely geometriai elfordulását a $d$-tengelyhez képest. A tenzor ebbe az irányba forgatott kereszttagjának zérus feltételéből:

$$
\varphi_\Delta=
\frac12\operatorname{atan2}\left(
L_{dq},\frac{L_{qq}-L_{dd}}2\right),
\qquad
\psi_{\min}=-\varphi_\Delta\pmod{\pi}.
\tag{7.19}
$$

A $\varphi_\Delta$ tehát a hozzáadandó **szögkorrekció**, nem a főtengely azonos előjelű geometriai elfordulása. Ha a belső becslő a $\theta_e+\psi_{\min}$ főtengelyszögre zár, a geometriai rotorhelyzet:

$$
\hat\theta_{H,\mathrm{out}}
=\operatorname{wrap}_{2\pi}
\left(\hat\theta_H+\varphi_\Delta\right).
\tag{7.20}
$$

A kiinduló megvalósítás ezt az összefüggést munkapontfüggő induktivitás-táblából számítja. A korrekcióhoz $L_{dd}$, $L_{qq}$ és egy $L_{dq}$ kereszttag tartozik, így az értelmezés a reciprok, szimmetrikus tenzor feltételezésére épül. A tábla $9\times15$ pontból áll, mindkét áramirányban $30\ \text{A}$ lépésközzel. A szögfüggő felharmonikus tagok ki vannak kapcsolva, ezért a korrekció csak az átlagos árammunkaponttól függ.

A tábla a korábbi, $1850\ \text{Hz}$-es injektálásos induktivitásmérésből származik, amely a $d$- és $q$-tengelyi áramtér pontjaiban határozta meg az induktivitásokat. Ez nem azonos a 6. fejezetben közölt, később feldolgozott azonosítással, ezért a további korlátvizsgálat az utóbbi adatokat a diagonális modell feltevéseinek ellenőrzésére használja, nem a kiinduló korrekciós tábla hitelesítésére.

A táblaalapú kiegészítés lényeges különbség a korrekció nélküli skaláris HFI-hez képest. A visszacsatolt hibajel azonban továbbra is a (7.17) egyszerű normált keresztirányú válasza, a teljes tenzor pedig nem jelenik meg a mért válasz előrejelzésében vagy a helyzetjelöltek közvetlen összevetésében. A tábla tehát a becsült szög kimenetét korrigálja, nem magát a detektor modelljét teszi teljessé.

### 7.4.5. A HFI fáziszárt hurka

A PLL a demodulált hibajelből villamos szögsebességet és szöget képez. A szerkezet a szögkövető (PLL-típusú) becslők általános alakját követi [[78]](https://doi.org/10.1109/41.824128): a PI-szabályozó a $\varepsilon_H$ hibajelből sebességet, az integrátor ebből szöget állít elő. A hibajel négy ütemenként frissül, a hurok pedig minden ciklusban a legutóbbi értéket használja.

**PI-szabályozó.** A $k$ az aktuális ciklus indexe, $T_s=100\ \mu\text{s}$. Az $I_{H,k}$ az integrátor állapota, a $K_{P,H}$ és $K_{I,H}$ az arányos és az integráló erősítés. Az integrálás trapézszabályos (Tustin-), a két utolsó hibajel átlagával számol:

$$
I_{H,k}
=I_{H,k-1}
+K_{I,H}\frac{T_s}{2}
(\varepsilon_{H,k}+\varepsilon_{H,k-1}),
\qquad
\omega_{H,k}^{*}=I_{H,k}+K_{P,H}\varepsilon_{H,k}.
\tag{7.21}
$$

Az első egyenlet a hibajel idő szerinti integrálját gyűjti, a második ehhez adja a hibajel pillanatnyi, $K_{P,H}$-szorosát. A névleges erősítések $K_{P,H}=350$ és $K_{I,H}=2\cdot10^5$, az integrátor pedig $\pm300\ \text{rad/s}$-ra korlátozott.

**Sebesség és szög.** A $\omega_{H,k}^{*}$ javasolt sebesség nem kerül közvetlenül felhasználásra. A $\hat\omega_{H,k}$ az előző értékből indulva ennek felé lép, de ciklusonként csak korlátozott mértékben:

$$
\hat\omega_{H,k}
=\hat\omega_{H,k-1}
+\operatorname{lim}\left(\omega_{H,k}^{*}-\hat\omega_{H,k-1}\right).
\tag{7.22}
$$

A $\operatorname{lim}$ a lépés nagyságát korlátozza: $3\ldots8\ \text{rad/s}$ ciklusonként, a hibajel nagyságával növekvő értékkel, a teljes sebesség pedig $\pm1700\ \text{rad/s}$-nál nem lehet nagyobb. Ez $3\cdot10^{4}\ldots8\cdot10^{4}\ \text{rad/s}^2$ megengedett szöggyorsulásnak felel meg, csökkenti az ugrásszerű változásokat, de a nagy gyorsulások követését is korlátozza.

A belső szög a sebesség integrálja. A mechanikai fordulatszám ($n_H$, $\text{min}^{-1}$) a villamos sebesség $p$ póluspárszámmal osztott és szűrt értéke:

$$
\hat\theta_{H,k+1}=\hat\theta_{H,k}+T_s\hat\omega_{H,k},
\qquad
n_{H,k}=\operatorname{LPF}\left\{\frac{60}{2\pi p}\hat\omega_{H,k}\right\}.
\tag{7.23}
$$

Az $\operatorname{LPF}$ elsőrendű aluláteresztő szűrő, $0{,}05$ együtthatóval. A HFI belső szöge a normál követési lépésben nincs visszacsatolva, a kiadott szög viszont a (7.20) szerint igen.

**Munkaponti hatás.** A detektor meredeksége a munkaponttal változik, ezért ugyanaz a PI-szabályozó más dinamikát ad. Ez egy korlátozás nélküli, folytonos közelítésen látható: a (7.18) szerinti $\varepsilon_H\approx k_H\tilde\theta_H$ mellett a PI-hurok a szöghibára másodrendű lengőrendszert ad, amelynek sajátfrekvenciája ($\omega_n$) és csillapítási tényezője ($\zeta$):

$$
\ddot{\tilde\theta}_H
+K_{P,H}k_H\dot{\tilde\theta}_H
+K_{I,H}k_H\tilde\theta_H=0,
\qquad
\omega_n=\sqrt{K_{I,H}k_H},
\qquad
\zeta=\frac{K_{P,H}}2\sqrt{\frac{k_H}{K_{I,H}}}.
\tag{7.24}
$$

Az $\omega_n$ és $\zeta$ alak csak $k_H>0$ esetén ad stabil másodrendű közelítést. A négyütemes hibajeltartást, a sebességkorlátokat és a mérőlánc késleltetését nem tartalmazza. Ezért nem bizonyítja a tényleges diszkrét megvalósítás stabilitását. Arra viszont rámutat, hogy rögzített PI-erősítések mellett is változik a hurok dinamikája a munkaponttal. Szemléltetésül $K_{P,H}=350$, $K_{I,H}=2\cdot10^5$ és $\eta_H=+1$ mellett $L_d/L_q=0{,}6$ esetén $k_H=0{,}4$, ebből $\omega_n\approx283\ \text{rad/s}$ és $\zeta\approx0{,}25$. Gyengébb szalienciánál, $L_d/L_q=0{,}8$ mellett $k_H=0{,}2$, ezért $\omega_n=200\ \text{rad/s}$ és $\zeta\approx0{,}18$: a sávszélesség és a csillapítás is a $k_H$ gyökével csökken. A példa illusztratív arányokat használ, nem a 6. fejezet mért induktivitásait.

### 7.4.6. Kezdeti mágneses polaritásteszt

A $\pi$-periodikus HFI-detektor a mágneses tengelyt megadja, az északi–déli polaritást nem. A polaritás különbségét a mágnes fluxusa teszi mérhetővé: a mágnes északi pólusa felé mutató, pozitív $d$-irányú feszültség a fluxust erősíti, ezért a vasmag telítődik, az induktivitás csökken, és az azonos feszültségimpulzus nagyobb áramnövekményt hoz létre. A negatív impulzus a fluxust gyengíti, ezért kisebb növekményt ad. Ha a becsült tengely a valódi déli pólus felé mutat, a viszony megfordul [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418). Az induláskori teszt ezt a telítődési aszimmetriát használja. A HFI stabilizálása után a vezérlő a becsült FOC $d$-tengely mentén pozitív, majd negatív feszültségimpulzust alkalmaz.

A válasz nem egyetlen áramcsúcsból készül. A $40$ ütemes impulzus utolsó $10$ árammintájának átlaga és az impulzus eleji áram adja a két növekményt:

$$
\Delta i^+
=\langle i_d^+\rangle_{\text{utolsó}\ 10}-i_{d,\mathrm{kezdet}}^+,
\qquad
\Delta i^-
=i_{d,\mathrm{kezdet}}^--\langle i_d^-\rangle_{\text{utolsó}\ 10}.
\tag{7.25}
$$

A döntés az abszolút növekményeket hasonlítja össze. Ha a negatív impulzus ad nagyobb növekményt, a becsült $d$-tengely a déli pólus felé mutat, ezért a szöget $\pi$-vel el kell forgatni:

$$
c_P=
\frac{\big||\Delta i^+|-|\Delta i^-|\big|}
{|\Delta i^+|+|\Delta i^-|},
\qquad
\hat\theta_H\leftarrow
\begin{cases}
\hat\theta_H+\pi,&|\Delta i^-|>|\Delta i^+|,\\
\hat\theta_H,&|\Delta i^-|\le|\Delta i^+|.
\end{cases}
\tag{7.26}
$$

Az összeg közel zérus értékénél a megvalósítás $c_P=0$ értéket használ. A $c_P$ relatív különbséget mér, nem statisztikai valószínűséget. A döntési előjel a vizsgált motor telítődési válaszának feltételezésére épül.

Az állapotgép $20\ \text{ms}$ stabilizálást, $+2\ \text{V}$ amplitúdójú $4\ \text{ms}$ pozitív impulzust, $12\ \text{ms}$ várakozást, $-2\ \text{V}$ amplitúdójú $4\ \text{ms}$ negatív impulzust, majd $12\ \text{ms}$ kiértékelési várakozást használ. A rögzített időablakok összege egy kísérletre $52\ \text{ms}$. Ezt követően a HFI-PLL erősítései $12\ \text{ms}$ alatt állnak vissza. A pozitív és negatív teszt alatt az áram-PI-k alaphelyzetbe állnak.

Ha $c_P<0{,}05$, legfeljebb három ismétlés történik, $\pi/2$ szögeltolással és új stabilizálással. Az ismétlések elfogytával a legnagyobb relatív különbséget adó korábbi jelölt kerül kiválasztásra. Ez akkor sem jelent igazolt polaritást, ha a legjobb kísérlet mutatója a küszöb alatt maradt.

A teszt induláskori, illetve letiltás utáni újraengedélyezési eljárás. A már működő SMO-ágból HFI-re visszatérés az átadott polaritást használja, és nem indít új impulzustesztet. A teszt lezárása és a PLL-erősítések visszaállítása nem jelent futás közbeni folyamatos polaritásellenőrzést.

## 7.5. A nagy sebességű ág: Super-Twisting csúszómód megfigyelő

A nagy sebességű ág a motor áramának modelljét futtatja párhuzamosan a valódi motorral, és az áramhibából becsli az indukált feszültséget. Az ágat négy egymás utáni lépés alkotja: az árammodell (7.5.1), a Super-Twisting korrekció (7.5.2), a rotorszöget az indukált feszültség irányából kinyerő PLL (7.5.3), végül a fluxustáblából számított szögkompenzáció (7.5.4).

### 7.5.1. A megfigyelő árammodellje

A nagyobb sebességű ág az (5.53) kiterjesztett indukált feszültségmodelljének árammegfigyelői alakját használja. A kiinduló paramétereket $L_d^r$, $L_q^r$ és $R_s^r$ jelöli, hogy elkülönüljenek a motor teljes differenciális tenzorától. A megfigyelő egyenlete:

$$
L_d^r\dot{\hat{\mathbf i}}_{\alpha\beta}
=\mathbf u_{\alpha\beta}^{*}
-R_s^r\hat{\mathbf i}_{\alpha\beta}
+\omega_U(L_d^r-L_q^r)\mathbf J\hat{\mathbf i}_{\alpha\beta}
-\hat{\mathbf e}_{\alpha\beta}.
\tag{7.27}
$$

A jobb oldal tagjai sorban: az SVM előtti feszültségparancs, az ohmos feszültségesés, a $d$- és $q$-induktivitás eltéréséből adódó reluktanciatag, végül a visszacsatolt indukált feszültség becslése. A modell a $T_s$ lépésközű Euler-módszerrel diszkretizált, az $r$ index egy **megfigyelőhívást** jelöl. A $\omega_U$ az SMO-PLL belső sebességállapota.

A feszültségbemenet az SVM előtti állórészi feszültségparancs, nem a motor kapcsain mért feszültség. Az árammodellt az egyik kijelölt tekercsrendszer mért $\alpha\beta$ árama korrigálja. A bekapcsolt munkaponti paraméterkorrekció $L_d^r$ és $L_q^r$ értékét az átlagos $L_{dd}$ és $L_{qq}$ táblából veszi, és $\mu\text{H}$ egységből $\text{H}$ egységbe alakítja. Az új táblapont a következő megfigyelőhívás modelljében jelenik meg. Kereszttag nincs az áramderivált előtt, az ellenállás pedig állandó $R_s^r=3{,}75\ \text{m}\Omega$.

A (7.27) alapja konstans induktivitású felbontás. Differenciális táblaparaméterek behelyettesítése javíthatja a helyi közelítést, de nem teszi ezt az alakot a telített motor egzakt egyenletévé, mert a fluxusfüggésből adódó további tagok nem állnak elő a két skalár érték cseréjével.

Ez a korlát egyben a tudásbővítés kiindulópontja. A konstans induktivitású modell és a munkaponti táblakorrekció közötti különbség megmutatja, hogy a telítődő motor leírásához a teljes fluxustérkép és a differenciális induktivitástenzor szükséges. Ennek megvalósítása, vagyis a skalár paraméterek helyett a fluxusmodellre épülő megfigyelő a fejlesztés alapja, amelyre az új becslő épül.

### 7.5.2. Super-Twisting korrekció és erősítésütemezés

A csúszóhiba a becsült és a mért áram különbsége:

$$
\mathbf s_r=\hat{\mathbf i}_{\alpha\beta,r}
-\mathbf i_{\alpha\beta,r}.
\tag{7.28}
$$

Egyetlen komponensre az ideális Super-Twisting korrekció szerkezete:

$$
v_s=K_1\sqrt{|s|}\operatorname{sgn}(s)+z,
\qquad
\dot z=K_2\operatorname{sgn}(s).
\tag{7.29}
$$

A (7.27) ezt a korrekciót negatív előjellel vonja le az árammodelltől. A gyökös tag kis áramhibánál is erős korrekciót ad, a $z$ integrátor pedig az állandósult indukált feszültséget tanulja meg, így a korrekció akkor is követi azt, amikor az áramhiba már kicsi. A klasszikus algoritmus konvergenciafeltételei a megfelelő perturbációs korlátokra és erősítésekre vonatkoznak [[77]](https://doi.org/10.1109/TAC.2012.2186179).

A tényleges kiinduló megvalósítás az előjelfüggvény helyett simított kapcsolófüggvényt használ:

$$
\phi(s)=\frac{k_s s}{1+|k_s s|}.
\tag{7.30}
$$

Kis hibánál $\phi$ lineáris, nagy hibánál $\pm1$-hez tart, tehát az $s=0$ körüli határrétegben nincs ugrás. Ez a megoldás a csúszómódos szabályozás klasszikus eszköze a kapcsolgatásból adódó rezgés (chattering) csökkentésére [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053). A meredekséget $k_s=0{,}001\ \text{A}^{-1}$ adja.

Az $\alpha$ és $\beta$ komponensekre egymástól külön a következő lépések történnek:

$$
\begin{aligned}
z_{r+1}&=z_r+T_sK_{2,r}\phi(s_r),\\
e_{\mathrm{raw},r+1}&=K_1\sqrt{|s_r|}\phi(s_r)+z_{r+1},\\
\hat e_{r+1}&=\alpha_Ee_{\mathrm{raw},r+1}
+(1-\alpha_E)\hat e_r.
\end{aligned}
\tag{7.31}
$$

Az $\alpha_E=0{,}5$ szűrési együttható a feszültségbecslést simítja. A frissített, szűrt $\hat{\mathbf e}$ szerepel az árammodell (7.27) visszacsatolásában is, ezért a szűrő nem csupán a PLL előtti zajcsökkentés, hanem belső dinamikát ad a teljes megfigyelőhurokhoz.

A névleges $K_1=10$ mellett a második erősítés a szűrt SMO-fordulatszámmal nő:

$$
K_2=K_{2,\min}+\left(K_{2,\max}-K_{2,\min}\right)\tilde n_S.
\tag{7.32}
$$

Itt $\tilde n_S$ a $|n_S|$ fordulatszám $400\ldots4000\ \text{min}^{-1}$ tartományra korlátozott és $0\ldots1$-re normált értéke, $K_{2,\min}=10^4$ és $K_{2,\max}=2\cdot10^5$. Az indoklás az, hogy az indukált feszültség a sebességgel arányosan nő, így nagyobb sebességnél az integrátornak gyorsabban kell követnie, kis sebességnél viszont a kisebb erősítés csökkenti a zajérzékenységet. Az erősítés tehát előre megadott, fordulatszámfüggő ütemezéssel változik, a perturbáció nagyságát a megfigyelő nem becsüli.

### 7.5.3. Szögkinyerés a kétszeres szögű PLL-lel

Az ideális kiterjesztett indukált feszültség iránya az (5.53) szerint a rotor $q$-tengelye, az amplitúdó előjelétől függően előre vagy visszafelé. Jelölje $\sigma_E\in\{-1,+1\}$ ezt az előjelet. A normált komponensek $e_\alpha^n=-\sigma_E\sin\theta_e$ és $e_\beta^n=\sigma_E\cos\theta_e$. A kiinduló PLL ezekből képezi a hibajelet:

$$
\begin{aligned}
\varepsilon_S
&=-e_\alpha^ne_\beta^n\cos(2\hat\theta_{\mathrm{PLL}})
+\frac{(e_\alpha^n)^2-(e_\beta^n)^2}{2}
\sin(2\hat\theta_{\mathrm{PLL}})\\
&=\frac12\sin\left[2(\theta_e-\hat\theta_{\mathrm{PLL}})\right].
\end{aligned}
\tag{7.33}
$$

Az azonosság a $q$-irányú vektor feltételezéséből és a kétszeres szög trigonometrikus összefüggéseiből következik. A $\sigma_E$ eltűnik, mert a kifejezésben csak négyzetek és a két komponens szorzata szerepel. A hibajel így független a forgásirányhoz kapcsolódó feszültség-előjeltől, de a mágneses polaritástól is. Az SMO-ág ezért nem látja a polaritást, a helyes $\pi$-ágat az átadott kezdeti szög hordozza. A normált komponensekből képzett, kétszeres szögű detektor a rotorhelyzetet a kiterjesztett indukált feszültség irányából nyeri ki [[22]](https://doi.org/10.1109/TIE.2003.809391), a helyzet- és sebességbecslés közös PLL-es feldolgozása pedig általános módszer [[78]](https://doi.org/10.1109/41.824128).

A PI az áramszabályozóhoz hasonló növekményes alakú. Egy megfigyelőhívásban:

$$
\begin{aligned}
U_{S,r}^{*}
&=U_{S,r-1}
+K_{I,S}^{d}\varepsilon_{S,r}
+K_{P,S}(\varepsilon_{S,r}-\varepsilon_{S,r-1}),\\
\hat\theta_{\mathrm{PLL},r+1}
&=\operatorname{wrap}_{2\pi}
\left(\hat\theta_{\mathrm{PLL},r}+T_sU_{S,r}^{*}\right),\\
U_{S,r}
&=\operatorname{sat}(U_{S,r}^{*}).
\end{aligned}
\tag{7.34}
$$

Az erősítések $K_{P,S}=502$ és $K_{I,S}^{d}=6{,}3$, a sebességállapot korlátja $\pm2000\ \text{rad/s}$. Az utóbbi erősítés **hívásonkénti diszkrét integráló erősítés**, nem a HFI $K_{I,H}$ értékével azonos módon megadott folytonos erősítés. A sebességállapot korlátozása a szög előreléptetése után történik.

Ha $\|\hat{\mathbf e}\|^2<10^{-6}\ \text{V}^2$, a PLL nem képez normált fázishibát, hanem a legutóbbi sebességállapottal előrelépteti a szöget. Ez elkerüli a közel zérus normával történő osztást. A nagyon kis numerikus küszöb azonban nem garantál megfelelő jel–zaj viszonyt vagy helyes feszültségmodellt.

### 7.5.4. Fluxustáblából számított szögkompenzáció

A kiinduló megvalósítás külön kompenzációval próbálta kezelni, hogy a nemlineáris fluxustérképben egy választott aktív fluxusvektor nem feltétlenül párhuzamos a $d$-tengellyel. Az (5.55) definíciójának megfelelően, de állandó $L_q^c=45{,}8\ \mu\text{H}$ értékkel:

$$
\boldsymbol\psi_a^c=
\begin{bmatrix}
\lambda_d-L_q^c i_d\\
\lambda_q-L_q^c i_q
\end{bmatrix},
\qquad
\delta_a=\operatorname{atan2}
\left(\lambda_q-L_q^c i_q,\lambda_d-L_q^c i_d\right).
\tag{7.35}
$$

A kompenzáció az átlagos fluxustáblából származik. A szögkorrekció szűrése és a kiadott SMO-szög:

$$
\delta_{f,r}
=\alpha_\delta\delta_{a,r}
+(1-\alpha_\delta)\delta_{f,r-1},
\qquad
\hat\theta_{S,r}
=\operatorname{wrap}_{2\pi}
(\hat\theta_{\mathrm{PLL},r}-\delta_{f,r}).
\tag{7.36}
$$

A szűrési együttható $\alpha_\delta=0{,}05$.

A kivonás akkor pontos szögkompenzáció, ha a követett feszültségvektor ténylegesen az $\omega_e\mathbf J\boldsymbol\psi_{a,\alpha\beta}^c$ irányt képviseli, és az aktív fluxus munkaponti változásai elhanyagolhatók. Ekkor a feszültség normált iránya a geometriai szög helyett $\theta_e+\delta_a$ szöget ad a (7.33) detektornak.

Ez a feltétel nem következik általánosan a (7.27) EEMF-árammodellből. Az 5. fejezetben is elkülönített EEMF és aktív fluxus eltérő tagfelbontás. Áramtranziens, kereszttelítődés és szögfüggő fluxus esetén a két leírás további tagokat tartalmaz. A külön táblakorrekció ezért munkaponti kompenzációként értelmezhető, nem az elhagyott teljes fluxusmodell egzakt visszaállításaként.

A két ág fő beállításait a 7-2. táblázat összegzi. Ezek a kiinduló algoritmus paraméterei, nem az új becslő ajánlott kalibrációi.

**7-2. táblázat: A kiinduló hibrid becslő fő beállításai.**

| Rész | Paraméter | Kiinduló érték vagy működés |
|:---|:---|:---|
| Gyors ciklus | $T_s$ | $100\ \mu\text{s}$ |
| HFI | Gerjesztés | $(+,+,-,-)$, $2{,}5\ \text{kHz}$ |
| HFI | Célamplitúdó a vizsgált konfigurációban | $2\ \text{V}$, inicializáláskor $1{,}8\ \text{V}$ |
| HFI | Elkülönített feszültségtartalék | $1{,}5V_{\mathrm{inj}}$ |
| HFI | Demodulációs szűrő | $\alpha=1$, nincs külön simítás |
| HFI | $K_{P,H}$, $K_{I,H}$ | $350$, $200000$ |
| HFI | Integrátor- és sebességkorlát | $\pm300\ \text{rad/s}$, $\pm1700\ \text{rad/s}$ |
| HFI | Sebességlépés és fordulatszám-szűrés | $3\ldots8\ \text{rad/s}$ ciklusonként, $\alpha_H=0{,}05$ |
| HFI | Szögkorrekciós tábla | $9\times15$ pont, $30\ \text{A}$ lépés, átlagos tagok |
| Polaritásteszt | Stabilizálás, impulzus, várakozás | $20\ \text{ms}$, $4\ \text{ms}$, $12\ \text{ms}$ |
| Polaritásteszt | Feszültség, küszöb, ismétlés | $\pm2\ \text{V}$, $c_P=0{,}05$, legfeljebb három ismétlés |
| SMO | Paraméterek | $L_d^r$, $L_q^r$ munkapontfüggő, $R_s^r=3{,}75\ \text{m}\Omega$ |
| SMO | Korrekció | Super-Twisting szerkezet, $K_1=10$, simított kapcsolófüggvény |
| SMO | $K_2$ ütemezése | $10^4\ldots2\cdot10^5$, $400\ldots4000\ \text{min}^{-1}$ |
| SMO | Kapcsolófüggvény meredeksége | $k_s=0{,}001\ \text{A}^{-1}$ |
| SMO | Feszültség-, szögkorrekció- és fordulatszám-szűrés | $\alpha_E=0{,}5$, $\alpha_\delta=0{,}05$, $\alpha_S=0{,}005$ |
| SMO-PLL | $K_{P,S}$, $K_{I,S}^{d}$ | $502$, $6{,}3$ hívásonként |
| SMO-PLL | Belső sebességállapot korlátja | $\pm2000\ \text{rad/s}$ |
| Átváltás | Alsó és felső küszöb | $350$ és $450\ \text{min}^{-1}$ |
| Átváltás | Áttűnés | $50$ ütem, $5\ \text{ms}$ |
| Átváltás | Inaktív szög közelítésének erősítése | $0{,}1$ ciklusonként |

## 7.6. A kiinduló átváltási logika

### 7.6.1. Hiszterézis és időalapú keverés

A vezérlő induláskor a HFI-ágat használja. HFI-ből SMO-ra a $|n_H|>450\ \text{min}^{-1}$ feltétel indít átváltást, SMO-ból HFI-re pedig a $|n_S|<350\ \text{min}^{-1}$ feltétel. A két döntés tehát nem ugyanannak a fordulatszámjelnek két küszöbére épül, hanem az éppen aktív ág saját, szűrt becslésére.

A váltás első lépése az új ág inicializálása. Ezt követően az $N_w=50$ ütemes számláló határozza meg a HFI súlyát. Ha $m$ az inicializálás után eltelt áttűnési ütemek száma:

$$
w_m=
\begin{cases}
1-\dfrac{m}{N_w},&\mathrm{HFI}\rightarrow\mathrm{SMO},\\[4pt]
\dfrac{m}{N_w},&\mathrm{SMO}\rightarrow\mathrm{HFI},
\end{cases}
\qquad m=0,\ldots,N_w,
\qquad N_wT_s=5\ \text{ms}.
\tag{7.37}
$$

Ez **időalapú** áttűnés. Nem a pillanatnyi fordulatszám $350$ és $450\ \text{min}^{-1}$ közötti lineáris függvénye.

A szögkeverés a legrövidebb körszög-különbséget használja:

$$
\Delta\theta_{HS}
=\operatorname{wrap}_{[-\pi,\pi)}
(\hat\theta_{H,\mathrm{out}}-\hat\theta_S),
\qquad
\hat\theta_M=
\operatorname{wrap}_{2\pi}
(\hat\theta_S+w\Delta\theta_{HS}).
\tag{7.38}
$$

Ez a körön vett rövid ív mentén interpolál. A $\pm\pi$ különbség határhelyzete különösen fontos, mert ekkor a két becslő ellentétes mágneses ágat is képviselhet. Az egyszerű keverés ezt nem minősíti érvényes vagy érvénytelen helyzetként.

A kiinduló sebességállapot és a szűrt mechanikai fordulatszám keverése:

$$
\begin{aligned}
\Omega_M&=w\hat\omega_H+(1-w)U_S,\\
n_M^*&=wn_H+(1-w)n_S,\\
n_{M,k}&=\alpha_M n_{M,k}^*
+(1-\alpha_M)n_{M,k-1},
\qquad \alpha_M=0{,}05.
\end{aligned}
\tag{7.39}
$$

A HFI-amplitúdó ugyanazzal a súllyal változik. Mivel a gyors ciklusban az injektálási számítás megelőzi az összegzést, az új súly a következő ciklus gerjesztésére érvényes:

$$
V_{\mathrm{inj},k+1}=w_kV_{\mathrm{inj}}^*.
\tag{7.40}
$$

A 7-5. ábra az állapotváltás feltételeit és a számláló alapján képzett súlyokat szemlélteti. A megkezdett áttűnés a számláló alapján végigfut, nem a két becslés egyezésének elérése zárja le.

![7-5. ábra: A kiinduló hibrid becslő átváltása és időalapú súlyozása](../outputs/figures/chapter7/fig_7_5_hybrid_transition.png)

*7-5. ábra: A kiinduló átváltás hiszterézises feltételei és $5\ \text{ms}$-os számlálóalapú súlyváltozása. A jobb tengely a $2\ \text{V}$ célamplitúdóhoz rendelt $V_{\mathrm{inj}}=2w$ értéket mutatja, amelyet a következő injektálási lépés használ. A görbék az állapotgép előírt lefutását, nem szimulációs vagy mérési trajektóriát ábrázolják.*

### 7.6.2. Belső állapotok átadása

HFI-ből SMO-ra váltáskor nemcsak a szög kerül átadásra. Az SMO inicializálása:

$$
\begin{aligned}
\hat\theta_{\mathrm{PLL},0}&=\hat\theta_{H,\mathrm{out}},
\qquad \hat\theta_{S,0}=\hat\theta_{H,\mathrm{out}},
\qquad U_{S,0}=I_H,\\
\hat{\mathbf i}_{S,0}&=\mathbf i_{\alpha\beta},\\
\hat{\mathbf e}_{S,0}=\mathbf z_{S,0}
&=\hat\omega_H
(\lambda_d-L_q^c i_d)
\begin{bmatrix}
-\sin\hat\theta_{H,\mathrm{out}}\\
\cos\hat\theta_{H,\mathrm{out}}
\end{bmatrix}.
\end{aligned}
\tag{7.41}
$$

A feszültség- és integrátorállapot ugyanazt a kezdeti vektort kapja. Az inicializálás csak az aktív fluxus hosszanti komponensét használja, és a PLL kezdeti szögéhez nem adja hozzá külön a (7.35) munkaponti fluxusszöget. Ez a kiinduló megvalósítás tényleges állapotátadása, nem egy általánosan egzakt fluxusmodellből számított inicializálás.

SMO-ból HFI-re visszatéréskor a kimeneti szögkorrekciót előbb vissza kell vonni a HFI belső tengelyéből:

$$
\hat\theta_{H,0}
=\operatorname{wrap}_{2\pi}(\hat\theta_S-\varphi_\Delta),
\qquad
\hat\theta_{H,\mathrm{out},0}=\hat\theta_S,
\qquad
I_{H,0}=\hat\omega_{H,0}=U_S.
\tag{7.42}
$$

A korábbi hibák és demodulációs állapotok alaphelyzetbe kerülnek, a polaritásteszt viszont befejezett állapotba kerül. A visszatérő HFI-ág így az SMO-tól örökölt polaritással folytatja a működést.

Teljesen befejezett váltás után az inaktív ág szöge a kiadott közös szöghöz közelít:

$$
\hat\theta_{\text{inaktív}}^{+}
=\operatorname{wrap}_{2\pi}
\left[
\hat\theta_{\text{inaktív}}
+g_{\mathrm{sl}}
\operatorname{wrap}_{[-\pi,\pi)}
(\hat\theta_M-\hat\theta_{\text{inaktív}})
\right],
\qquad g_{\mathrm{sl}}=0{,}1.
\tag{7.43}
$$

A megvalósítás a belső PLL-szöget és a kiadott szöget is eltolja. Ez csökkentheti a következő váltás kezdeti szögkülönbségét, de az inaktív ág így nem jelent folyamatosan független ellenőrző becslést.

### 7.6.3. A kevert szög és sebesség kapcsolata

A szögkeverés folytonossága és a sebességkeverés fizikai konzisztenciája külön kérdés. Olyan rövid időszakban, ahol a körszögkülönbség ága nem változik, a (7.38) deriváltja:

$$
\dot{\hat\theta}_M
=w\dot{\hat\theta}_{H,\mathrm{out}}
+(1-w)\dot{\hat\theta}_S
+\dot w\,\Delta\theta_{HS}.
\tag{7.44}
$$

Az utolsó tag a két szög eltérésének időbeli áthelyezéséből ered. Ez akkor is megjelenik, ha a két ág sebességbecslése külön-külön állandó. A mechanikai fordulatszám egyszerű súlyozott átlaga ezt a tagot nem tartalmazza. Az állapotátadás jelentősége ezért nemcsak a szögugrás elkerülése, hanem a maradó szögkülönbség és az abból képzett sebességtranziens mérséklése is.

## 7.7. A kiinduló eljárás korlátai

A korlátok négy csoportba rendezhetők: a modellfeltevések sérülése az azonosított motoron (7.7.1), a HFI-ág (7.7.2), az SMO-ág (7.7.3) és az átváltás (7.7.4) módszerszintű gyengeségei. A 7.7.5 a megvalósítás tanulságait foglalja össze.

### 7.7.1. A modellfeltevések sérülése az azonosított motoron

A kiinduló HFI-detektor diagonális modellt tételez fel: a nagyfrekvenciás áramválaszt csak az $L_{dd}$ és $L_{qq}$ differenciális induktivitás írja le, kereszttag nélkül. Ez a szakasz azt vizsgálja, mennyire áll meg ez a feltevés az azonosított motoron. A 6. fejezetben a szögátlagolt fluxusfelületek numerikus áramderiváltjából előállt a teljes differenciális induktivitástenzor, amelynek elemei $L_{dd}$, $L_{dq}$, $L_{qd}$ és $L_{qq}$. Az alábbi vizsgálat a II. sorozat $1000\ \text{min}^{-1}$ névleges fordulatszámú ötödik bejárását használja, a négy tenzorelem közös, értelmezhető tartománya $196$ rácspont.

A HF-gerjesztésre adott áramválaszt a tenzor főtengelyei határozzák meg, a legkisebb induktivitású irány mentén a legnagyobb az áramváltozás. Diagonális tenzornál ez az irány a $d$-tengely, kereszttag esetén elfordul. A kereszttagok nem minden pontban reciprokok, ezért a főtengelyek számításához a szimmetrikus részt kell használni, utólagos szemléltetésként, az azonosított adatok átírása nélkül:

$$
\mathbf L_s=\frac12(\mathbf L+\mathbf L^T)
=
\begin{bmatrix}
L_{dd}&L_{dq,s}\\
L_{dq,s}&L_{qq}
\end{bmatrix},
\qquad
L_{dq,s}=\frac{L_{dq}+L_{qd}}2.
\tag{7.45}
$$

A szimmetrizálás nem bizonyítja, hogy a reciprocitáseltérés fizikailag elhanyagolható. Három mennyiség kell a diagonális feltevés ellenőrzéséhez: a sajátinduktivitások, vagyis a legkisebb és legnagyobb induktivitás a főtengelyek mentén ($L_{\min}$, $L_{\max}$), a belőlük képzett relatív anizotrópia $\rho_L$, valamint a diagonális modell meredeksége $k_{\mathrm{diag}}$:

$$
L_{\min,\max}
=\frac{L_{dd}+L_{qq}}2
\mp
\sqrt{\left(\frac{L_{qq}-L_{dd}}2\right)^2+L_{dq,s}^{\,2}},
\qquad
\rho_L=\frac{L_{\max}-L_{\min}}{L_{\max}+L_{\min}},
\qquad
k_{\mathrm{diag}}=1-\frac{L_{dd}}{L_{qq}}.
\tag{7.46}
$$

A $\rho_L$ azt méri, mennyire függ a válasz az iránytól, azaz mennyire kifejezett a szaliencia: $\rho_L=0$ izotróp válasz, amelyből a szög nem olvasható ki. A $k_{\mathrm{diag}}$ a kereszttag nélküli detektor hibajelének meredekségét jellemzi: pozitív értéknél a detektor a $d$-tengelyhez zár, negatívnál a stabil egyensúly a másik főtengelyre kerül. A $\psi_{\min}$ a legkisebb induktivitású főtengely elfordulása a $d$-tengelyhez képest, ez az $L_{dq,s}$ és az $(L_{qq}-L_{dd})/2$ arkusztangensének fele. A közös tartomány szimmetrikus tenzorai pozitív definitek. A $\rho_L$ nem azonos a mérőlánc helyzetbecslési érzékenységével. Közel izotróp pontban a főtengely iránya nagyon érzékeny a paraméterhibára, ezért a 7-6. ábra szögtérképén a $\rho_L<0{,}02$ pontok nem jelennek meg. Ez a határ szemléltetési maszk, nem a kiinduló algoritmus küszöbe.

![7-6. ábra: A diagonális szaliencia-modell feltételei az azonosított áramsíkon](../outputs/figures/chapter7/fig_7_6_tensor_assumptions.png)

*7-6. ábra: A 6. fejezet II. sorozatának ötödik, $1000\ \text{min}^{-1}$-es bejárásából számított modelljellemzők. (a) A szimmetrizált tenzor relatív anizotrópiája a $196$ pontos közös tartományon. (b) A legkisebb induktivitású főtengely elfordulása, $\psi_{\min}=-\varphi_\Delta$, a $\rho_L\ge0{,}02$ feltételt teljesítő $192$ ponton. (c) Az $i_d=0$ metszet diagonális elemei és a szimmetrizált kereszttag. A szürke tartomány nem értelmezett vagy maszkolt. Az ábra utólagos numerikus deriváltat mutat, nem mért helyzethibát.*

A diagonális vetület $k_{\mathrm{diag}}$ meredeksége a $196$ pontból $70$ esetben negatív. A kereszttag nélküli detektor ezekben a pontokban nem ugyanahhoz a főirányhoz rendel stabil egyensúlyt, mint $L_{dd}<L_{qq}$ esetén, a stabil tengely $90^\circ$-kal cserélődne. A relatív anizotrópia mediánja körülbelül $0{,}141$, a szögtérképen szereplő $192$ pontból $134$ esetben pedig a főtengely elfordulása meghaladja a $20^\circ$-ot. Ezek modelljellemzők, a diagonális feltevés sérülését mutatják, nem a szögkorrekcióval kiegészített kiinduló becslő tényleges helyzethibáját.

Az $i_d=0$, $i_q=140\ \text{A}$ pontban $L_{dd}\approx50{,}22\ \mu\text{H}$ és $L_{qq}\approx50{,}34\ \mu\text{H}$, a diagonális modell meredeksége tehát csak körülbelül $0{,}00243$. A szimmetrizált kereszttag viszont $-18{,}37\ \mu\text{H}$, így a teljes tenzor $\rho_L\approx0{,}365$ anizotrópiát mutat, főtengelye körülbelül $+44{,}9^\circ$-kal elfordul. A két diagonális elem közel egyenlő értéke tehát nem jelent izotróp motorválaszt. A kereszttelítődés szaliencia-alapú becslésre gyakorolt hatását a szakirodalom is leírja [[23]](https://doi.org/10.1109/TIA.2006.882646), [[39]](https://doi.org/10.1109/TIA.2003.816538).

A vizsgálat kvázistatikus, szögátlagolt fluxustérkép deriváltját használja. A tényleges nagyfrekvenciás válaszra az (5.80)–(5.84) feltételei, a frekvenciafüggő veszteségek, az inverter és a mérőlánc is hatnak, ezért az adatok a redukált feltevések elégtelenségét szemléltetik, nem helyettesítik a HFI-frekvencián végzett validációt. A differenciális és látszólagos induktivitás elkülönítésének jelentőségét Meessen és munkatársai is hangsúlyozzák [[62]](https://doi.org/10.1109/TMAG.2008.2001419).

### 7.7.2. A HFI-ág módszerszintű korlátai

**A detektor munkapontfüggő.** A (7.18) és (7.24) alapján ugyanaz a PI-hangolás eltérő helyzetérzékenységet és eltérő hurokdinamikát ad különböző árammunkapontokban. A skaláris meredekség csökkenhet, eltűnhet vagy előjelet válthat. A teljes tenzor kereszttagjai ráadásul olyan helyzetinformációt is hordozhatnak, amelyet a diagonális értelmezés nem mutat ki.

**A szögkorrekció nyílt hurkú.** Ha a HFI valóban a legkisebb induktivitású tengelyt követi, és a tényleges korrekció $\varphi_{\Delta,\text{valós}}$, de a tábla $\varphi_{\Delta,\mathrm{LUT}}$ értéket ad, a kimeneti maradó szöghiba:

$$
\theta_e-\hat\theta_{H,\mathrm{out}}
\approx
\varphi_{\Delta,\text{valós}}
-\varphi_{\Delta,\mathrm{LUT}}.
\tag{7.47}
$$

Az összefüggés az elért főtengelyi zárás mellett igaz. A korrekciós tábla hibája közvetlenül megjelenik a kimenetben, és az egyszerű detektor ezt nem ellenőrzi teljes válaszmodell alapján. A durvább rács, a szögfüggő tagok kikapcsolása és a frekvenciafüggés ezért egyaránt maradó eltérés forrása lehet. A kereszttelítődés terhelésfüggő szöghibát okoz [[23]](https://doi.org/10.1109/TIA.2006.882646), ezért a tábla pontossága a HFI-ág egyik kritikus eleme.

**A normálás nem érzékenységi kapu.** A válasz normájával történő osztás csökkenti a gerjesztési amplitúdó szerepét, de nem biztosít nagy szöghiba-meredekséget, mert közel izotróp motorválasz is lehet nagy amplitúdójú. A kiinduló megvalósítás számított szaliencia-mutatót és erősítéskorrekciót, ezeket a PLL-hibajel azonban nem használta.

**A polaritás csak időszakosan dől el.** A $\pi$-periodikus PLL futás közben nem érzékeli a mágneses ág felcserélődését. Az induláskori impulzusteszt eredményét később az állapotátadás őrzi tovább, a polaritás meghatározása pedig külön eljárást igényel [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418). A gyenge különbséget adó teszt és az ismétlések utáni jelöltválasztás ezért külön ellenőrzést kíván.

**Az időzítés a hurok része.** A (7.14) csak rövid időablakban lineáris fundamentális áramot olt ki. Az áramtranziens görbülete, a rotor közbeni elfordulása, az inverz transzformáció előretartása és a PWM-frissítés módosíthatja a választ, az inverter nemlinearitása pedig a demodulált jelbe is belekeveredik [[33]](https://doi.org/10.1109/TIA.2005.844411). A (7.17) előjelét az alkalmazott feszültség és a minták összerendelésével kell validálni, ezt a négyszöghullámú gerjesztés és a külön demodulációs szűrő elhagyása nem teszi szükségtelenné.

**A gerjesztés járulékos terhelés.** Az injektálás a szabályozó feszültségkeretéből foglal el tartalékot ($1{,}5V_{\mathrm{inj}}$), és áramhullámosságot hoz létre. A kiinduló eljárás egyetlen, $2{,}5\ \text{kHz}$-es négyszöghullámú hordozót használ. A hallható zaj a gerjesztés spektrumától függ, amelynek módosítására külön injektálási sémák léteznek [[80]](https://doi.org/10.1109/TPEL.2016.2569418), de ilyen a kiinduló eljárásban nincs.

### 7.7.3. Az SMO-ág módszerszintű korlátai

**A feszültségbemenet nem az alkalmazott feszültség.** Az SVM előtti parancs és a tényleges motorfeszültség közötti eltérést a telítés, a holtidő, a vezetési feszültségesés és a frissítési késleltetés is okozhatja. Az inverter nemlinearitását a csúszómódos megfigyelők irodalma is külön kezeli [[13]](https://doi.org/10.1109/TPEL.2017.2783920). A becslő számára a parancs és a megfelelő időablakhoz tartozó alkalmazott feszültség nem cserélhető fel automatikusan.

**Az ellenállás állandó.** A $3{,}75\ \text{m}\Omega$ kiinduló konstans nem követi a 6. fejezetben azonosított $R_\Sigma(T)$ változását. Az indukált feszültségen alapuló megfigyelőknél ezért az ellenállás online becslése is külön kutatási irány [[89]](https://doi.org/10.1109/ICEMS59686.2023.10345366). A megfigyelő ellenállásának és a feszültségmodell további vezetési tagjainak ugyanahhoz a konvencióhoz kell tartozniuk, ezért a paramétert nem lehet pusztán névleges motoradat alapján helyesnek tekinteni.

**A mágneses modell részleges.** A (7.27) a két diagonális differenciális induktivitást a konstans induktivitású EEMF-felbontásba helyettesíti, a kereszttagokat és a fluxus szögfüggését nem tartalmazza. A külön fluxusszög-korrekció sem állítja elő a hiányzó áram- és sebességi feszültségtagokat, ezért áramtranziensnél nem indokolt a megfigyelt EEMF és az aktív fluxus deriváltjának feltétel nélküli azonosítása (lásd 7.5.1 és 7.5.4).

**A simított korrekció nem az ideális előjelfüggvényes algoritmus.** Kis $|k_s s|$ mellett $\phi(s)\approx k_s s$, tehát a kapcsolófüggvény közel lineáris, a korrekció gyökös tagja viszont megmarad. A hibadinamika ezért nem azonos az ideális Super-Twisting algoritmuséval [[77]](https://doi.org/10.1109/TAC.2012.2186179), és a véges idejű konvergencia, illetve a rezgésmentesség nem jelenthető ki pusztán az algoritmus neve alapján. A határréteg csökkenti a kapcsolgatásból adódó rezgést [[75]](https://doi.org/10.1109/41.184818), de az $\alpha_E=0{,}5$ szűréssel együtt további dinamikát visz a hurokba. Ezt az erősítéshangolásnál és a diszkrét stabilitás vizsgálatánál figyelembe kell venni, a késleltetés hatásával együtt [[14]](https://doi.org/10.1109/TIE.2019.2952824).

A nem modellezett feszültség- és ellenállástagok a megfigyelőben ekvivalens korrekciós feszültségként jelennek meg. Ha egy nem zérus becsült indukált feszültség $\mathbf e$ vektorához $\Delta\mathbf e$ hiba társul, az irányhiba elsőrendű közelítése:

$$
\Delta\theta_E
\approx
\frac{\Delta e_\perp}{\|\mathbf e\|},
\tag{7.48}
$$

ahol $\Delta e_\perp$ a $\Delta\mathbf e$ hiba $\mathbf e$-re merőleges összetevője. A becsült vektor iránya tehát a merőleges feszültséghibára érzékeny, és az érzékenység az amplitúdó csökkenésével nő. Közel zérus amplitúdónál a linearizálás sem használható, ezért a megbízhatóság értékeléséhez több szükséges egy osztási küszöbnél.

Végül a (7.33) detektor **polaritásvak**. Az indukált feszültség előjelének kiesése segíti a két forgásirány azonos detektorral történő kezelését, de nem ad független polaritásellenőrzést, a helyes mágneses ág a HFI-től átvett állapoton múlik.

### 7.7.4. Az átváltás korlátai

**A váltás csak a sebességre épül.** A hiszterézis és az $5\ \text{ms}$-os áttűnés a merev szögkapcsoláshoz képest rendezettebb átmenetet ad. Nincs azonban olyan feltétel, amely a két becslés eltérését, a HFI érzékenységét vagy az SMO feszültségmodelljének megbízhatóságát igazolná.

**Az áttűnés a becslés minőségétől függetlenül lezárul.** A számláló a megkezdés után végigfut, akkor is, ha az új ág az adott idő alatt nem ad megfelelő becslést. A rögzített időablak ezért nem tekinthető minden munkapontra igazolt konvergenciaidőnek.

**A HFI-jel gyengül az átadás közben.** HFI-ből SMO-ra váltáskor az amplitúdó csökken, miközben a HFI-szög még nem zérus súllyal szerepel. A normalizált detektorban az amplitúdó ideálisan kiesik, a jel–zaj viszonyból azonban nem, ezért a gyengülő áramválasz akkor is rontja a megbízhatóságot, ha a hibajel névleges alakja változatlan.

**A keverés nem polaritásvizsgálat.** Két eltérő mágneses ághoz tartozó szög közé képzett átmeneti szögnek nincs szükségszerű fizikai jelentése, a (7.44) szerint pedig a maradó szögkülönbség a kevert szögből képzett sebességben is megjelenik.

**Az állapotátadás elfedi a közös hibát.** Az inaktív ág követése csökkenti a kezdeti eltérést, de részben megszünteti a két becslés függetlenségét. Egy közösen örökölt hibás állapotot az egyszerű szögkülönbség-figyelés sem feltétlenül fedne fel. A kiinduló megoldásban a diagnosztikai szögkülönbség nem vezérelte az átváltást, és nem volt becslőminőség-alapú visszatérési döntés. A sebességfüggő súlyozású HFI–SMO keverésre van irodalmi példa [[86]](https://doi.org/10.3390/electronics11223747), de a súlyfüggvény önmagában nem ad minőségi kaput.

### 7.7.5. Megvalósítási tanulságok

A kiinduló megvalósításban a HFI és az összegzés ciklusonként egyszer, az SMO kétszer frissült, ugyanazzal a lépésidővel, és a két tekercsrendszer szabályozási hívása nem minden modulnál volt azonos módon összerendelve. Számított, de a döntésben nem használt megbízhatósági jelek is megmaradtak. Ezekből nem vezethető le számszerű helyzethiba, de indokolják az egyértelmű mintatulajdonlást, a dokumentált feszültség–áram időbélyegzést és a becslőállapotok ciklusonkénti pontos frissítését.

## 7.8. Követelmények az új architektúrával szemben

A kiinduló becslő két, egymást kiegészítő fizikai információforrásra épül: kis sebességen a mágneses szalienciára, nagyobb sebességen az indukált feszültségre. A feltárt korlátok elsősorban abból származnak, hogy a visszacsatolt detektorok részleges mágneses modellre, a megbízhatósági döntések pedig többnyire sebességre és numerikus minimumokra épülnek.

A 7-3. táblázat ezért minden feltárt korláthoz annak okát és a következő fejezet tervezési követelményét rendeli. A jobb oldali oszlop a 8. fejezetben kifejtendő megoldási irányt jelöli. Nem állítja, hogy annak teljes megvalósítása vagy kísérleti igazolása már megtörtént.

**7-3. táblázat: A kiinduló eljárás korlátai és az új architektúrával szembeni követelmények.**

| Ág | Korlát | Ok | Követelmény | A 8. fejezet megoldási iránya |
|:---|:---|:---|:---|:---|
| HFI | $k_{\mathrm{diag}}$ eltűnik vagy előjelet vált a munkaponttal | Diagonális $\mathbf L_{dq}$: a $L_{dq}$, $L_{qd}$ kereszttagok elhagyása | Teljes $\mathbf L(\mathbf i)$ tenzor használata | Irány-normalizált, teljes fluxus-LUT-alapú jelöltösszevetés |
| HFI | Téves zárás, ha $\rho_L\to 0$ | A $\lVert\Delta\mathbf i_h\rVert$ norma nem azonos az érzékenységgel | A szögjelöltek megkülönböztethetőségének vizsgálata | Érzékenységi mérték és kapuzás |
| HFI | Maradó $\Delta\theta$ kereszttelítődés miatt | Utólagos, átlagos szögkorrekció | Keresztcsatolás és szögfüggés a predikcióban | Teljes tenzor, fluxusfelharmonikusok |
| HFI | A $\hat\theta_H$ és $\hat\theta_H+\pi$ felcserélődése | Induláskori teszt, $\pi$-periodikus PLL | Polaritás csak jól elkülönülő jelöltekből | Amplitúdót megtartó polaritásvizsgálat |
| SMO | $L_d$, $L_q$ vegyes értelmezése | Differenciális értékek konstans induktivitású felbontásban | Egységes állapot- és sebességi feszültségmodell | Fluxus-Jacobi-mátrixra és $\omega_e$-vektorra épülő megfigyelő |
| SMO | Az $\mathbf e$ és az aktív fluxus iránya nem azonos | Külön fluxusszög-korrekció | A követett vektor és a szögdetektor összhangja | A teljes modell feszültségpredikciójából képzett fázishiba |
| SMO | Hőmérsékletfüggő feszültséghiba | Állandó $R_s$ | A 6. fejezet $R_\Sigma(T)$ modelljének használata | Mért és becsült hőmérséklethez rendelt $R_\Sigma(T)$ |
| SMO | A parancsolt és az alkalmazott feszültség eltér | SVM előtti bemenet, inverter-nemlinearitás | A mintához tartozó tényleges feszültség | Végső PWM-ből és invertermodellből képzett feszültség |
| SMO | Nem igazolt konvergencia | A simított, szűrt megfigyelő eltér az ideális Super-Twistingtől | A diszkrét hurok vizsgálata | Dokumentált hangolás, diszkrét stabilitás |
| Átváltás | Az áttűnés a minőségtől függetlenül lezárul | Döntés csak $\lvert\hat\omega_e\rvert$ és időzítő alapján | A tartományválasztás és a becslőérvényesség szétválasztása | Állapotátadás, minőségi kapuk, visszatérési feltétel |
| Átváltás | A kevert $\hat\theta_e$ és $\hat\omega_e$ nem konzisztens | A szögkülönbség és a $w$ súly változásának külön hatása | Egységes szög- és sebességkonvenció | Közös szög–sebesség interfész, körszöghelyes keverés |
| Végrehajtás | Az injektált jel előjelének és az állapotfrissítésnek időzítési kétértelműsége | Nem egységes jel- és hívástulajdonlás | Minden állapot a megfelelő mintával, meghatározott ütemben frissüljön | Eredmény kiolvasása → FOC → injektálás → becslés |

A következő fejezet ennek megfelelően nem a két fizikai információforrást cseréli le, hanem a motoroldali predikciót, a fázishibaképzést, a polaritáskezelést és a végrehajtási szerkezetet fogalmazza újra. Az 5. fejezet teljes fluxusmodellje és a 6. fejezet azonosított térképei így közvetlenül a becslőbe kerülhetnek, nem csupán utólagos szögkorrekciót szolgáltatnak. Az előnyöket és a megmaradó korlátokat a 9. fejezet szimulációs és a 10. fejezet próbapadi vizsgálatai alapján kell értékelni.

## Irodalomjegyzék

* **[[13]](https://doi.org/10.1109/TPEL.2017.2783920)** D. Liang, J. Li, R. Qu, W. Kong, *„Adaptive Second-Order Sliding-Mode Observer for PMSM Sensorless Control Considering VSI Nonlinearity”*, IEEE Transactions on Power Electronics, vol. 33, no. 10, pp. 8994–9004, 2018, doi: [10.1109/TPEL.2017.2783920](https://doi.org/10.1109/TPEL.2017.2783920).
* **[[14]](https://doi.org/10.1109/TIE.2019.2952824)** C. Gong, Y. Hu, J. Gao, Y. Wang, L. Yan, *„An Improved Delay-Suppressed Sliding-Mode Observer for Sensorless Vector-Controlled PMSM”*, IEEE Transactions on Industrial Electronics, vol. 67, no. 7, pp. 5913–5923, 2020, doi: [10.1109/TIE.2019.2952824](https://doi.org/10.1109/TIE.2019.2952824).
* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley, R. D. Lorenz, *„Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”*, IEEE Transactions on Industry Applications, vol. 34, no. 4, pp. 784–789, 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[21]](https://doi.org/10.1109/TPEL.2008.2002394)** I. Boldea, M. C. Paicu, G. D. Andreescu, *„Active Flux Concept for Motion-Sensorless Unified AC Drives”*, IEEE Transactions on Power Electronics, vol. 23, no. 5, pp. 2612–2618, 2008, doi: [10.1109/TPEL.2008.2002394](https://doi.org/10.1109/TPEL.2008.2002394).
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki, S. Okuma, *„An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors”*, IEEE Transactions on Industrial Electronics, vol. 50, no. 2, pp. 288–295, 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[23]](https://doi.org/10.1109/TIA.2006.882646)** P. Guglielmi, M. Pastorelli, A. Vagati, *„Cross-Saturation Effects in IPM Motors and Related Impact on Sensorless Control”*, IEEE Transactions on Industry Applications, vol. 42, no. 6, pp. 1516–1522, 2006, doi: [10.1109/TIA.2006.882646](https://doi.org/10.1109/TIA.2006.882646).
* **[[33]](https://doi.org/10.1109/TIA.2005.844411)** J. M. Guerrero, M. Leetmaa, F. Briz, A. Zamarron, R. D. Lorenz, *„Inverter Nonlinearity Effects in High-Frequency Signal-Injection-Based Sensorless Control Methods”*, IEEE Transactions on Industry Applications, vol. 41, no. 2, pp. 618–626, 2005, doi: [10.1109/TIA.2005.844411](https://doi.org/10.1109/TIA.2005.844411).
* **[[39]](https://doi.org/10.1109/TIA.2003.816538)** B. Štumberger, G. Štumberger, D. Dolinar, A. Hamler, M. Trlep, *„Evaluation of saturation and cross-magnetization effects in interior permanent-magnet synchronous motor”*, IEEE Transactions on Industry Applications, vol. 39, no. 5, pp. 1264–1271, 2003, doi: [10.1109/TIA.2003.816538](https://doi.org/10.1109/TIA.2003.816538).
* **[[62]](https://doi.org/10.1109/TMAG.2008.2001419)** K. J. Meessen, P. Thelin, J. Soulard, E. A. Lomonova, *„Inductance Calculations of Permanent-Magnet Synchronous Machines Including Flux Change and Self- and Cross-Saturations”*, IEEE Transactions on Magnetics, vol. 44, no. 10, pp. 2324–2331, 2008, doi: [10.1109/TMAG.2008.2001419](https://doi.org/10.1109/TMAG.2008.2001419).
* **[[70]](https://doi.org/10.1109/TIE.2006.870868)** P. P. Acarnley, J. F. Watson, *„Review of position-sensorless operation of brushless permanent-magnet machines”*, IEEE Transactions on Industrial Electronics, vol. 53, no. 2, pp. 352–362, 2006, doi: [10.1109/TIE.2006.870868](https://doi.org/10.1109/TIE.2006.870868).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto, K. Ide, *„High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”*, IEEE Transactions on Industry Applications, vol. 47, no. 3, pp. 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[72]](https://doi.org/10.1109/IAS.1996.557028)** M. Schrödl, *„Sensorless control of AC machines at low speed and standstill based on the "INFORM" method”*, IAS '96. Conference Record of the 1996 IEEE Industry Applications Conference Thirty-First IAS Annual Meeting, vol. 1, pp. 270–277, 1996, doi: [10.1109/IAS.1996.557028](https://doi.org/10.1109/IAS.1996.557028).
* **[[73]](https://doi.org/10.1109/TIA.2004.840978)** Y.-S. Jeong, R. D. Lorenz, T. M. Jahns, S.-K. Sul, *„Initial rotor position estimation of an interior permanent-magnet synchronous machine using carrier-frequency injection methods”*, IEEE Transactions on Industry Applications, vol. 41, no. 1, pp. 38–45, 2005, doi: [10.1109/TIA.2004.840978](https://doi.org/10.1109/TIA.2004.840978).
* **[[74]](https://doi.org/10.1109/41.744410)** S. Bolognani, R. Oboe, M. Zigliotto, *„Sensorless full-digital PMSM drive with EKF estimation of speed and rotor position”*, IEEE Transactions on Industrial Electronics, vol. 46, no. 1, pp. 184–191, 1999, doi: [10.1109/41.744410](https://doi.org/10.1109/41.744410).
* **[[75]](https://doi.org/10.1109/41.184818)** V. I. Utkin, *„Sliding mode control design principles and applications to electric drives”*, IEEE Transactions on Industrial Electronics, vol. 40, no. 1, pp. 23–36, 1993, doi: [10.1109/41.184818](https://doi.org/10.1109/41.184818).
* **[[76]](https://doi.org/10.1080/00207179308923053)** A. Levant, *„Sliding order and sliding accuracy in sliding mode control”*, International Journal of Control, vol. 58, no. 6, pp. 1247–1263, 1993, doi: [10.1080/00207179308923053](https://doi.org/10.1080/00207179308923053).
* **[[77]](https://doi.org/10.1109/TAC.2012.2186179)** J. A. Moreno, M. Osorio, *„Strict Lyapunov Functions for the Super-Twisting Algorithm”*, IEEE Transactions on Automatic Control, vol. 57, no. 4, pp. 1035–1040, 2012, doi: [10.1109/TAC.2012.2186179](https://doi.org/10.1109/TAC.2012.2186179).
* **[[78]](https://doi.org/10.1109/41.824128)** L. Harnefors, H.-P. Nee, *„A general algorithm for speed and position estimation of AC motors”*, IEEE Transactions on Industrial Electronics, vol. 47, no. 1, pp. 77–83, 2000, doi: [10.1109/41.824128](https://doi.org/10.1109/41.824128).
* **[[79]](https://doi.org/10.1109/TIE.2006.870867)** C. Silva, G. M. Asher, M. Sumner, *„Hybrid rotor position observer for wide speed-range sensorless PM motor drives including zero speed”*, IEEE Transactions on Industrial Electronics, vol. 53, no. 2, pp. 373–378, 2006, doi: [10.1109/TIE.2006.870867](https://doi.org/10.1109/TIE.2006.870867).
* **[[80]](https://doi.org/10.1109/TPEL.2016.2569418)** G. Wang, L. Yang, G. Zhang, X. Zhang, D. Xu, *„Comparative Investigation of Pseudorandom High-Frequency Signal Injection Schemes for Sensorless IPMSM Drives”*, IEEE Transactions on Power Electronics, vol. 32, no. 3, pp. 2123–2132, 2017, doi: [10.1109/TPEL.2016.2569418](https://doi.org/10.1109/TPEL.2016.2569418).
* **[[81]](https://doi.org/10.1109/TIA.2003.813734)** J.-H. Jang, S.-K. Sul, J.-I. Ha, K. Ide, M. Sawamura, *„Sensorless drive of surface-mounted permanent-magnet motor by high-frequency signal injection based on magnetic saliency”*, IEEE Transactions on Industry Applications, vol. 39, no. 4, pp. 1031–1039, 2003, doi: [10.1109/TIA.2003.813734](https://doi.org/10.1109/TIA.2003.813734).
* **[[82]](https://doi.org/10.1109/TME.1964.4323124)** D. G. Luenberger, *„Observing the State of a Linear System”*, IEEE Transactions on Military Electronics, vol. 8, no. 2, pp. 74–80, 1964, doi: [10.1109/TME.1964.4323124](https://doi.org/10.1109/TME.1964.4323124).
* **[[83]](https://doi.org/10.1109/ISCID.2017.17)** Y. Xing, X. Wang, D. Yang, Z.-M. Zhang, *„Sensorless Control of Permanent Magnet Synchronous Motor Based on Model Reference Adaptive System”*, 2017 10th International Symposium on Computational Intelligence and Design (ISCID), pp. 20–23, 2017, doi: [10.1109/ISCID.2017.17](https://doi.org/10.1109/ISCID.2017.17).
* **[[84]](https://doi.org/10.1155/2022/3328719)** R. Luo, Z. Wang, Y. Sun, *„Optimized Luenberger Observer-Based PMSM Sensorless Control by PSO”*, Modelling and Simulation in Engineering, vol. 2022, pp. 1–17, 2022, doi: [10.1155/2022/3328719](https://doi.org/10.1155/2022/3328719).
* **[[85]](https://doi.org/10.1109/28.158829)** C. Schauder, *„Adaptive speed identification for vector control of induction motors without rotational transducers”*, IEEE Transactions on Industry Applications, vol. 28, no. 5, pp. 1054–1061, 1992, doi: [10.1109/28.158829](https://doi.org/10.1109/28.158829).
* **[[86]](https://doi.org/10.3390/electronics11223747)** W. Yang, H. Guo, X. Sun, Y. Wang, S. Riaz, H. Zaman, *„Wide-Speed-Range Sensorless Control of IPMSM”*, Electronics, vol. 11, no. 22, art. 3747, 2022, doi: [10.3390/electronics11223747](https://doi.org/10.3390/electronics11223747).
* **[[87]](https://doi.org/10.3390/electronics15163526)** Y. Sun, B. Du, S. Cheng, E. Galvan, J. M. Carrasco, P. Zhu, S. Vazquez, *„Observer Pre-Synchronization for Smooth Transition in Wide-Speed-Range Sensorless Control of IPMSM Drives”*, Electronics, vol. 15, no. 16, art. 3526, 2026, doi: [10.3390/electronics15163526](https://doi.org/10.3390/electronics15163526).
* **[[88]](https://doi.org/10.1109/TIA.2008.921418)** J. Holtz, *„Acquisition of Position Error and Magnet Polarity for Sensorless Control of PM Synchronous Machines”*, IEEE Transactions on Industry Applications, vol. 44, no. 4, pp. 1172–1180, 2008, doi: [10.1109/TIA.2008.921418](https://doi.org/10.1109/TIA.2008.921418).
* **[[89]](https://doi.org/10.1109/ICEMS59686.2023.10345366)** Y. Wang, B. Wang, P. Du, D. Xu, *„A Back-EMF Sliding-Mode Observer for PMSM Sensorless Control with Online Stator Resistance Estimation”*, 2023 26th International Conference on Electrical Machines and Systems (ICEMS), pp. 2683–2687, 2023, doi: [10.1109/ICEMS59686.2023.10345366](https://doi.org/10.1109/ICEMS59686.2023.10345366).

<!--
Forrás- és szerkesztési nyomkövetés, nem a dolgozati törzsszöveg része:
- Új saját elvi ábrák: HFI-jelhurok (CoP 7, 17, Reiner EN 3, 5, 7 és Update 3: 14–15),
  SMO-hatásvázlat (CoP 12, 13, Reiner EN 24 és Update 2: 2–4).
  A forrásdiák hash-eit a generátor auditja rögzíti.
- A 7.2. pont módszerválasztási indoklásának belső dokumentációs forrásai
  (My documentation): Reiner EN, 5–6. és 14. dia (szinuszos HFI szűrése),
  15–29. dia (megfigyelőtípusok előnyei és hátrányai), Update 2, 2–4. és 12–14. dia
  (SMO-topológiák és szimulációs összehasonlítás), Update 3, 7., 9. és 15. dia
  (négyszöghullámú HFI, polaritás, hiszterézis és állapotátadás), CoP2026, 17. dia.
  Ezek belső összefoglalók, az eredménygrafikonokat a 9–10. fejezet kezeli.
- Történeti állapot: EPS_CurrentRefGen @ 7805103f9a5a287e50075d4b5a6b297c8f489067.
- HFI: emotor_hfi.c, minták és detektor 314–412, PLL 430–465, polaritás 69–290.
- Korrekció: emotor_lut_func.c 392–455, emotor_lut_data.h, 9×15 / 30 A.
- SMO: emotor_smo.c 55–128, 190–355 és 363–414.
- Átváltás és állapotátadás: emotor_merge.c 38–263.
- Gyorsciklus-sorrend: emotor_control.c 489–533.
- Történeti MIL: current_ctrl_motor_model_mil_active_load, C Function SID 2033,
  árammintabemenetek, kimeneti ZOH SID 493/498, InjectionAmplitude = 2.
- A rögzített fizikai PWM-késleltetés és a megfigyelő stabilitása nincs
  szimulációs eredményként állítva. A (7.15)–(7.18) előjelfüggése feltételesen levezetett.
- Saját előzmények: 2025. 10. 14-i és 2026. 01. 28-i belső prezentáció,
  commitok: 03183cf, de052b9, a12c16b, a42cb68, 7805103f.
- A szakirodalmi bemutatás magyarázó jelútjai a My documentation mappa
  nyolc prezentációjának (219 dia) áttekintésével készültek.
  Fő fogalmi források: Sensorless on EPS (HU), 3–9. dia,
  Sensorless on EPS, Reiner (EN), 3–9. és 15–28. dia,
  Update 2, 2–9. dia, Update 3, 5–7. és 14–15. dia,
  a két CoP2026-változat 7., 12. és 17. diája.
  A 7-1. és 7-2. ábra saját elvi újrarajzolás, forrásfájl-hash-ekkel az ábraauditban.
  A prezentációk eredménygrafikonjai továbbra is a 9–10. fejezethez tartoznak.
- Adatok: ../outputs/parameter_identification/chapter6/chapter6_measurement_summary.json,
  grid, autotune_datasets.genDatav2.spd1004.mean_tensor, közös support 196.
- Ábrák: ../tools/generate_chapter_7_figures.py, 400 dpi PNG és SVG/PDF.
- Reprodukálható ábraaudit: ../outputs/sensorless/chapter7/chapter7_figure_summary.json.
- Irodalom: fejezet_7_regi_sensorless_irodalom.bib, DOI-ellenőrzés 2026. 10. 09.
- A hivatkozásszámok a korábbi Markdown-források azonosítóihoz igazodnak.
  A Word/Zotero élő irodalomjegyzéke beillesztéskor saját végső számozást ad.
- A 8. fejezetre utaló oszlop fejlesztési irányokat rögzít, nem megvalósítási státuszt.
-->
