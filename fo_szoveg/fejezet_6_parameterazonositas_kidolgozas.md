# 3. Automatikus motorparaméter- és fluxusazonosítás

A kiinduló helyzetbecslő egyszerűsített mágneses modellje (4. fejezet) kis áramoknál használható. A fejezet a nagyáramú telítődés és kereszttelítődés leírásához szükséges áram- és szögfüggő fluxustérkép kísérleti azonosítását mutatja be. A mért adatokra az áramszabályozás feszültség-előrecsatolása (2.2.3. alfejezet) és a továbbfejlesztett helyzetbecslő (5. fejezet) egyaránt épít.

## 3.1. Mérési elv és feltételek

A 2.1.3. alfejezetben bevezetett motorleírásban a forgórészhez kötött fluxuskapcsolódás a szögátlagolt alapfelületből és a $\mathcal H=\{2,4,6\}$ rendű térbeli felharmonikusokból épül fel:

$$
\begin{gathered}
\boldsymbol\lambda_{dq}(\mathbf i_{dq},\theta_e)
=\bar{\boldsymbol\lambda}(\mathbf i_{dq})
\\
{}+\sum_{h\in\mathcal H}
\left[
\mathbf a_h(\mathbf i_{dq})\cos(h\theta_e)
+\mathbf b_h(\mathbf i_{dq})\sin(h\theta_e)
\right],
\qquad \mathcal H=\{2,4,6\},
\end{gathered}
\tag{3.1}
$$

amelyből a kisjelű áramválaszt meghatározó differenciális induktivitásmátrix a fluxustérkép áram szerinti Jacobi-mátrixaként adódik:

$$
\mathbf L_{dq}
=\left.\frac{\partial\boldsymbol\lambda_{dq}}
{\partial\mathbf i_{dq}}\right|_{\theta_e}
=\begin{bmatrix}L_{dd}&L_{dq}\\L_{qd}&L_{qq}\end{bmatrix}.
\tag{3.2}
$$

Egy adott $(i_d,i_q)$ munkapontban tehát két átlagfluxus-komponenst ($\bar\lambda_d,\bar\lambda_q$) és rendenként négy felharmonikus Fourier-együtthatót kell kísérletileg meghatározni. Az állórészhez rögzített koordinátarendszerben a kapocsfeszültség és az ohmos feszültségesés különbsége a fluxus időderiváltja. A forgó rendszerben a (2.3) egyenlet $\omega_e\mathbf J\boldsymbol\lambda_{dq}$ forgási tagja is része a feszültségmérlegnek. Az azonosítás ezt a mérleget használja az előrecsatolt feszültség számításához, majd a mért áramhibából iteratívan módosítja a fluxustérképet. Ezért az első lépés a fázisellenállás és hőmérsékletfüggésének klímakamrás mérése. Ezután a külső hajtással forgatott motor üresjárási feszültségéből ellenőrizhető a zérus áramhoz tartozó $\Psi_{\mathrm{PM}}$ alapfluxus (3.2. alfejezet). Végül a terhelésfüggő átlagos és harmonikus fluxustáblákat állandó fordulatszámon végzett próbapadi mérésekből lehet azonosítani (3.3–3.4. alfejezet).

A fluxustérképes kísérleti módszerekben a munkapont-előállítás és a kiértékelés feszültségmodellje egyaránt meghatározó [[60]](https://doi.org/10.1109/TPEL.2018.2856589). Az állórész-ellenállás bizonytalansága és az inverter nemlinearitása közvetlenül torzítja a visszaszámított fluxust [[65]](https://doi.org/10.1109/TII.2017.2722470), ezért az IPMSM-azonosítási eljárások a telítődés és a térbeli felharmonikusok mellett az inverter feszültséghibáját is kompenzálják [[98]](https://doi.org/10.1109/TPEL.2021.3084558), vagy a géppel együtt azonosítják [[99]](https://doi.org/10.1109/TEC.2023.3263353). Szabadon forgó tengelynél a térkép gyorsítási–fékezési sorozattal is felvehető [[64]](https://doi.org/10.1109/TEC.2017.2704114), [[97]](https://doi.org/10.1109/TIA.2022.3151039), próbapadon azonban a külső terhelőgéppel állandó fordulatszámon tartott mérés [[63]](https://doi.org/10.1109/TIA.2013.2258876) az egyes $(i_d^*,i_q^*)$ rácspontok stacionárius kiértékelésére ad módot.

A vizsgált próbapadon a terhelőgép tartja a méréshez előírt fordulatszámot [[63]](https://doi.org/10.1109/TIA.2013.2258876). Az azonosítás a fluxustérkép aktuális becsléséből ($\hat{\boldsymbol\lambda}_{dq}$) számítja a feszültségparancsot. A parancs tisztán előrecsatolt. Az algoritmus az így kialakuló árameltérés alapján módosítja a fluxusbecslést minden iterációban. Először az átlagáramot igazítja a céláramhoz, majd a periodikus hibából a felharmonikus együtthatókat korrigálja a leállási feltételig.

A tárolórács az egyik háromfázisú tekercsrendszer amplitúdóinvariáns $dq$ koordinátáiban $18\times27$ ($486$) rácspontból áll ($i_d=-260\ldots80\ \text{A}$ és $i_q=-260\ldots260\ \text{A}$, $20\ \text{A}$ lépésközzel), amelyből az áramkorláton belülre eső üzemi tartomány $246$ mért munkapontot tartalmaz. Minden kijelölt rácspontban áramrámpa, állandósult beállás, átlagfluxus-korrekció, majd a térbeli felharmonikusok azonosítása fut le, automatikus hűtési szakaszokkal. A $T_s=100\ \mu\text{s}$-os mintavételi periódus és $1000\ \text{min}^{-1}$ fordulatszám mellett a három villamos periódust átfogó harmonikus kiértékelési ablak hossza $45\ \text{ms}$.

## 3.2. Ellenállás és permanensmágneses alapfluxus

**Klímakamrás ellenállásmérés és hőmérsékletfüggés.** A motor fázisellenállása mindössze néhány milliohm, ezért a négyvezetékes (Kelvin) vonali ellenállásmérés Gossen Metrawatt METRAHIT IM XTRA műszerrel ($200\ \text{mA}$, $30\ \text{m}\Omega$ tartomány, elrendezés: F-2. ábra, F.3.2. alfejezet) készült [[15]](https://doi.org/10.1002/9781118524336), [[60]](https://doi.org/10.1109/TPEL.2018.2856589). Két motor mindkét tekercsrendszerén ($12$ fázis) $-40\,{}^\circ\text{C}$, $22\,{}^\circ\text{C}$ és $85\,{}^\circ\text{C}$ hőmérsékleten rögzített vonali adatokból (F-3. táblázat) lineáris illesztéssel adódik a szoftverben használt névleges fázisellenállás ($R^2=0{,}9985$, 3-1. ábra):

$$
\begin{gathered}
R_s(T)=R_{s,22}+\beta_s(T-22\,{}^\circ\text{C}),\\
R_{s,22}=6{,}43\ \text{m}\Omega,\\
\beta_s=22{,}4\ \mu\Omega/\text{K}.
\end{gathered}
\tag{3.3}
$$

A fázisellenállás $-40\,{}^\circ\text{C}$ és $85\,{}^\circ\text{C}$ között mintegy $57\%$-kal nő. Mivel az inverter és a motor között a kábelcsatlakozások ($R_{\mathrm{csatl}}=0{,}60\ \text{m}\Omega$, $0{,}78\ \mu\Omega/\text{K}$) és a félvezető-híd ($R_{\mathrm{FET}}=0{,}80\ \text{m}\Omega$, $3{,}0\ \mu\Omega/\text{K}$) ellenállása is feszültségesést okoz, a modell az $R_\Sigma(T)=R_s(T)+R_{\mathrm{csatl}}(T)+R_{\mathrm{FET}}(T)$ eredő ellenállást alkalmazza, amelynek $22\,{}^\circ\text{C}$-os értéke $7{,}82\ \text{m}\Omega$.

![3-1. ábra: Az állórész-ellenállás hőmérsékletfüggése a klímakamrás mérésből](<../abrak/figures/chapter6/fig_6_resistance_temperature.png>)

*3-1. ábra: Az állórész-ellenállás hőmérsékletfüggése. A pontok 12 fázisérték átlagát, a hibasávok a mintaszórást jelölik. Az egyenes lineáris illesztés.*

**Üresjárási feszültségmérés és permanensmágneses alapfluxus.** Nyitott kapcsú ($i_d=i_q=0$), külső hajtással forgatott motor esetén a (2.5) egyenlet alapharmonikus összetevőjéből a permanensmágneses alapfluxus közvetlenül számítható [[15]](https://doi.org/10.1002/9781118524336), [[60]](https://doi.org/10.1109/TPEL.2018.2856589):

$$
\Psi_{\mathrm{PM}}
=\frac{E_{1,\mathrm{LL,pk}}}{\sqrt3|\omega_e|}
=\frac{\sqrt2E_{1,\mathrm{LL,rms}}}{\sqrt3|\omega_e|},
\qquad \omega_e=\frac{2\pi pn}{60}.
\tag{3.4}
$$

Itt $E_{1,\mathrm{LL,pk}}$ és $E_{1,\mathrm{LL,rms}}$ a mért vonali üresjárási feszültség alapharmonikusának csúcs-, illetve effektív értéke, $n$ pedig a mechanikai fordulatszám ($\text{min}^{-1}$). Két oszcilloszkópos üresjárási sorozat készült: az első differenciálszondás vonali mérése ($250\ldots4500\ \text{min}^{-1}$) $12{,}521\ldots12{,}646\ \text{mWb}$, míg a külön szondaskálázási bizonylat hiányában kiegészítő konzisztencia-ellenőrzésként értékelt második, kis fordulatszámig terjedő sorozat ($8\ldots4400\ \text{min}^{-1}$) $12{,}457\ldots12{,}682\ \text{mWb}$ értéket adott (3-2. ábra). Az automatikus azonosítás zérus áramú referenciaértéke ($\bar\lambda_d=12{,}482\ \text{mWb}$, $\bar\lambda_q=0{,}065\ \text{mWb}$) hőmérsékletkorrekció nélkül is $0{,}43\%$ és $1{,}53\%$ távolságon belül esik a két sorozat $1000\ \text{min}^{-1}$-ig vett átlagától, valamint $1{,}1\%$-ra a gyártói adatlap $12{,}62\ \text{mWb}$-es értékétől.

![3-2. ábra: Az üresjárási mérésekből számított alapfluxus](<../abrak/figures/chapter6/fig_6_pm_flux_speed.png>)

*3-2. ábra: A két üresjárási sorozatból számított alapfluxus, az automatikus azonosítás zérus áramú referenciaértékével.*

## 3.3. Az átlagfluxus korrekciója

Állandó fordulatszámon a (2.5) egyenlet periódusátlaga $\overline{\mathbf u}_{dq}-R_\Sigma\overline{\mathbf i}_{dq}=\omega_e\mathbf J\bar{\boldsymbol\lambda}$. Rögzített $\mathbf i_{dq}^{*}$ céláramnál az előrecsatolt feszültségparancs:

$$
\bar{\mathbf u}_{dq}^{*}
=R_\Sigma\mathbf i_{dq}^{*}
+\omega_e\mathbf J\hat{\bar{\boldsymbol\lambda}}.
\tag{3.5}
$$

A céláram és a mért áramátlag különbsége $\mathbf e_I=\mathbf i_{dq}^{*}-\bar{\mathbf i}_{dq}$. Az egyes fluxuskomponensek kis változtatásával meghatározható az $\mathbf S=\partial\bar{\mathbf i}_{dq}/\partial\bar{\boldsymbol\lambda}$ érzékenységi mátrix. Az algoritmus ebből és az áramhibából regularizált Gauss–Newton-lépést számít [[68]](https://doi.org/10.1007/978-0-387-40065-5_10), majd a korrekció nagyságát az irány megtartásával $\Delta\lambda_{\max}$ szerint korlátozza ($\gamma=0{,}05$, $\eta=0{,}5$, $\Delta\lambda_{\max}\approx 1{,}26\ \text{mWb}$ az adatlapi alapfluxus tizedeként, $0{,}25\ \text{A}$ elfogadási küszöbbel, legfeljebb $200$ iteráción át):

$$
(\mathbf S^T\mathbf S+\gamma\mathbf I)
\Delta\boldsymbol\lambda_{\mathrm{GN}}
=\mathbf S^T\mathbf e_I,\qquad \gamma>0,
\tag{3.6}
$$

$$
\begin{aligned}
\Delta\boldsymbol\lambda&=
\begin{cases}
\mathbf0,&\|\eta\Delta\boldsymbol\lambda_{\mathrm{GN}}\|=0,\\
\eta\Delta\boldsymbol\lambda_{\mathrm{GN}}\cdot
\min\left(1,\frac{\Delta\lambda_{\max}}{\|\eta\Delta\boldsymbol\lambda_{\mathrm{GN}}\|}\right),
&\|\eta\Delta\boldsymbol\lambda_{\mathrm{GN}}\|>0,
\end{cases}\\
\hat{\bar{\boldsymbol\lambda}}^{+}
&=\hat{\bar{\boldsymbol\lambda}}+\Delta\boldsymbol\lambda.
\end{aligned}
\tag{3.7}
$$

Az ellenállásmodell $\delta R=R_{\text{valós}}-R_{\mathrm{modell}}$ hibája arányos fluxuseltérést okoz a visszaszámított táblában. Itt $\delta\boldsymbol\lambda=\boldsymbol\lambda-\hat{\boldsymbol\lambda}$ a tényleges és az azonosított fluxus különbsége:

$$
\delta\boldsymbol\lambda
\approx\frac{\delta R}{\omega_e}\mathbf J\mathbf i_{dq}^{*}.
\tag{3.8}
$$

**Mérési bizonytalanság.** B típusú becsléssel ($U=2u=2a/\sqrt3$, részletes táblázat: F-4. táblázat) [[110]](https://doi.org/10.6028/NIST.tn.1297) az ellenállásmérő ($\pm 113\ \mu\Omega$, $u(R_s)=65{,}3\ \mu\Omega$, $U(R_s)=0{,}131\ \text{m}\Omega$) és a $12$ bites árammérés ($\pm 0{,}062\ \text{A}$, $u=0{,}036\ \text{A}$) együttes, korrelálatlannak tekintett standard fluxusbizonytalansága $1000\ \text{min}^{-1}$-en és $260\ \text{A}$-nél $u(\Psi)=40{,}7\ \mu\text{Wb}$, kiterjesztett értéke $U(\Psi)=81{,}4\ \mu\text{Wb}$ (a $12{,}482\ \text{mWb}$ alapfluxus $0{,}65\%$-a).

## 3.4. Szögfüggő fluxuskomponensek

A $12$ hornyú, $8$ pólusú motornál az állórész-fogazás és a pólusgeometria miatt a fluxus egy villamos perióduson belül is ingadozik: korrekció nélkül a domináns hatodik rendű hullámzás közel $\pm 6^\circ$-os periodikus szöghibát visz a kis sebességű HFI-becslésbe (5.1.3. alfejezet). Az átlagfluxus beállítása után a forgó $dq$ rendszerben fennmaradó, $\theta_e$-hez kötött periodikus áramhiba hordozza e térbeli felharmonikusok ($h\in\{2,4,6\}$) információját a (2.5) egyenlet $\partial\boldsymbol\lambda_{dq}/\partial\theta_e+\mathbf J\boldsymbol\lambda_{dq}$ tagján keresztül [[57]](https://doi.org/10.1109/CDC.2014.7040330), [[98]](https://doi.org/10.1109/TPEL.2021.3084558), [[111]](https://doi.org/10.1109/ECCE53617.2023.10362674), [[112]](https://doi.org/10.1109/ICEM60801.2024.10700160). A harmonikus azonosítás minden páros renden három lépésben hajtja végre a korrekciót (teljes levezetés: F.3.2. alfejezet):

1. **Harmonikus áramhiba-bontás:** a mintaátlag leválasztása után központosított $2\times2$-es legkisebb négyzetes illesztéssel határozza meg a $\cos(h\theta_e)$ és $\sin(h\theta_e)$ áramegyütthatókat ($\mathbf e_{c,h}, \mathbf e_{s,h}$) [[68]](https://doi.org/10.1007/978-0-387-40065-5_10).
2. **Feszültség- és érzékenységalapú átképzés:** a (2.5) linearizált feszültségegyenletéből és a mért $\mathbf S$ érzékenységből ($\mathbf S^{-1}=\mathbf L_{dq}-(R_\Sigma/\omega_e)\mathbf J$, $\mathbf M=-\mathbf J\mathbf L_{dq}$) előállítja a köztes $\mathbf U_{c,h},\mathbf U_{s,h}$ fluxusamplitúdókat [[15]](https://doi.org/10.1002/9781118524336), [[63]](https://doi.org/10.1109/TIA.2013.2258876).
3. **Fluxusegyütthatók frissítése:** a szögderiváltat és a forgási tagot összevonó $\Delta\mathbf a_h=(\mathbf U_{c,h}+h\mathbf J\mathbf U_{s,h})/(1-h^2)$ és $\Delta\mathbf b_h=(\mathbf U_{s,h}-h\mathbf J\mathbf U_{c,h})/(1-h^2)$ leképezés minden páros $h\in\{2,4,6\}$ renden nem szinguláris [[98]](https://doi.org/10.1109/TPEL.2021.3084558). A lépésnagyságot $0{,}20\ \text{mWb}$-os megbízhatósági tartomány korlátozza, az iteráció legfeljebb $8$ ablakon át fut $0{,}075\ \text{A}$ elfogadási küszöbbel [[68]](https://doi.org/10.1007/978-0-387-40065-5_10).

## 3.5. Adatérvényesség és táblaképzés

A 3.3. és 3.4. alfejezet eljárása minden kijelölt rácsponton megadja az átlagfluxust és a három páros rend együtthatóit a $20\ \text{A}$ lépésközű áramrácson. A két mérési sorozat egymásra épülő bejárásokat tartalmaz: az I. sorozat pozitív és ellenkező forgásirányokat ($-1000$, $-1750\ \text{min}^{-1}$), a II. sorozat $1000\ \text{min}^{-1}$-en öt, $1500\ \text{min}^{-1}$-en négy bejárást. A $246$ mért pontból a négy sarokpontú cellákban bilineáris interpolációval adódik a fluxus, míg a központi differenciával számított $\mathbf L_{dq}$ mátrix a két tengelyirányban mért szomszéddal rendelkező $196$ belső pontban értelmezett. A két kereszttag ($L_{dq}, L_{qd}$) mesterséges átlagolás nélkül tárolódik diagnosztikai célból.

## 3.6. Eredmények és a modell használhatósága

**Egy munkapont kétlépcsős azonosításának mérési igazolása.** Az $(i_d^*,i_q^*)=(0,+20)\ \text{A}$ munkapontban ($1000\ \text{min}^{-1}$, $31{,}6\,{}^\circ\text{C}$, idősor: F-3. ábra) az átlagfluxus korrekciója hat Gauss–Newton-lépésben $15{,}91\ \text{A}$-ről $3{,}80\ \text{A}$-re csökkentette az áramhibát ($\hat{\bar{\boldsymbol\lambda}}=(12{,}67,\ 2{,}16)\ \text{mWb}$). A következő nyolc harmonikus iterációban a 2., 4. és 6. rendű együtthatók normája rendre $0{,}216$, $0{,}043$ és $0{,}230\ \text{mWb}$ volt. Ezzel az illesztett áramhibák a $0{,}075\ \text{A}$-es elfogadási küszöb alá estek ($0{,}07$, $0{,}02$ és $0{,}04\ \text{A}$), a periodikus áramhullámzás pedig $0{,}33$ és $0{,}22\ \text{A}$ értékre csökkent.

**Teljes rácsbejárás konvergenciája.** A $246$ üzemi rácspontból két külön, egyenként $220$ pontra korlátozott átlagfluxus-futás mutatta meg a teljes rács konvergenciáját (F.3.3. alfejezet, F-5. táblázat és F-4. ábra). A medián áramhiba $1000\ \text{min}^{-1}$-en $8{,}72\ \text{A}$-ről $6{,}50\ \text{A}$-re, $1500\ \text{min}^{-1}$-en $8{,}14\ \text{A}$-ről $5{,}17\ \text{A}$-re csökkent, és mindkét futásban a pontok $97\%$-a ($214/220$) a hibacsökkenési leállási feltétellel zárult. A fennmaradó áramhiba a későbbi próbapadi vizsgálatok alapján az egy villamos periódusú kiértékelési ablakból adódik, amely a teljes mechanikai perióduson vett átlagolással tovább mérsékelhető.

**A teljes fluxustáblák eredményei.** A referencia a II. sorozat $1000\ \text{min}^{-1}$ fordulatszámú ötödik bejárása. A szögátlagolt fluxus $d$ komponense $-6{,}103\ldots15{,}513\ \text{mWb}$, $q$ komponense $-14{,}154\ldots14{,}579\ \text{mWb}$ tartományt fog át (3-3. ábra). A térbeli felharmonikusok közül a $d$ tengelyen a második rend amplitúdója a legnagyobb ($0{,}746\ \text{mWb}$), míg a $q$ tengelyen a hatodik rend dominál ($0{,}902\ \text{mWb}$, 3-4. ábra), amely a nyomatékképző árammal együtt erősödik.

![3-3. ábra: Az azonosított szögátlagolt fluxusfelületek](<../abrak/figures/chapter6/fig_6_mean_flux.png>)

*3-3. ábra: A referencia-bejárás szögátlagolt hossz- ($\bar\lambda_d$) és keresztirányú ($\bar\lambda_q$) fluxuskapcsolódási felületei az $(i_d,i_q)$ áramsíkon.*

![3-4. ábra, felső panelek](<../abrak/figures/chapter6/fig_6_harmonic_amplitudes_q_felso.png>)

*3-4. ábra: A keresztirányú fluxuskapcsolódás ($\lambda_q$) felharmonikusai. A 2. és 4. villamos szögrend amplitúdója az $(i_d,i_q)$ áramsíkon.*

![3-4. ábra, alsó panelek](<../abrak/figures/chapter6/fig_6_harmonic_amplitudes_q_also.png>)

*3-4. ábra (folytatás): A 6. villamos szögrend amplitúdója az áramsíkon (balra) és a három felharmonikus az $i_d=0\ \text{A}$ metszetben (jobbra), a $(0\ \text{A},0\ \text{A})$ pontban nem készült harmonikus azonosítás.*

Az azonosítás ismételhetőségét a II. sorozat két utolsó, $1000\ \text{min}^{-1}$-es bejárásának összehasonlítása mutatja. A két futás között a szögátlagolt fluxus átlagosan mindössze $51\ \mu\text{Wb}$-rel, a tizenkét harmonikus együttható $18\ \mu\text{Wb}$-rel tér el, a legnagyobb helyi eltérés pedig $284\ \mu\text{Wb}$. Az eredmények eltérő üzemállapotok között is jól reprodukálhatók: a referencia-tábla közös pontjain számított effektív értékhez ($8{,}7\ \text{mWb}$ $d$, $8{,}1\ \text{mWb}$ $q$ tengelyen) viszonyítva az ellentétes forgásirányok ($\pm 1000\ \text{min}^{-1}$, I. sorozat) eltérése $1{,}63\%$ ($d$) és $1{,}79\%$ ($q$). A két különböző fordulatszám ($1500$ és $1000\ \text{min}^{-1}$, II. sorozat, 4. bejárás) között ugyanez az eltérés $1{,}73\%$ ($d$) és $2{,}37\%$ ($q$). A fennmaradó különbséget a tekercshőmérséklet, az ohmos ellenállás és az inverteres feszültségesés munkapontfüggő változása okozza.

![3-5. ábra: Az azonosított differenciális induktivitások](<../abrak/figures/chapter6/fig_6_differential_inductance_shared_scales.png>)

*3-5. ábra: A referencia-bejárás differenciális induktivitásai a $\pm 20\ \text{A}$-es szomszédokkal rendelkező rácspontokban.*

A szögátlagolt fluxusfelületekből számított differenciális induktivitások a 3-5. ábrán $L_{dd}=28\ldots97\ \mu\text{H}$ és $L_{qq}=35\ldots108\ \mu\text{H}$ között változnak. A négy mátrixelem közös, $196$ pontos belső tartományában a determináns mindenütt pozitív, így az $\mathbf L_{dq}$ mátrix invertálható.

A konzervatív mágneses modell szimmetrikus kereszttagokat ($L_{dq}=L_{qd}$) ad, amelyek a referencia-bejárásban átlagosan $5{,}6\ \mu\text{H}$-val térnek el egymástól. A (3.8) összefüggés alapján az ohmos ellenállás $\delta R=R_{\text{valós}}-R_{\mathrm{modell}}$ eltérése az azonosított fluxust $\hat{\boldsymbol\lambda}=\boldsymbol\lambda-(\delta R/\omega_e)\mathbf J\mathbf i$, a számított induktivitásmátrixot pedig $\hat{\mathbf L}=\mathbf L-(\delta R/\omega_e)\mathbf J$ alakban módosítja, így $\hat L_{dq}-\hat L_{qd}=(L_{dq}-L_{qd})+2\delta R/\omega_e$. Reciprok mágneses modellt ($L_{dq}=L_{qd}$) feltételezve a kereszttagok különbségéből egyenértékű ellenállás-eltérés becsülhető az $\mathcal M$ közös pontkészleten:

$$
\delta R_{\mathrm{eq}}
=\frac{\omega_e}{2}
\frac1{|\mathcal M|}
\sum_{\mathbf i\in\mathcal M}
[\bar L_{dq}(\mathbf i)-\bar L_{qd}(\mathbf i)].
\tag{3.9}
$$

A referencia-bejárásban ($\omega_e=419\ \text{rad/s}$) kapott $\delta R_{\mathrm{eq}}=+1{,}18\ \text{m}\Omega$ a két kereszttag eltérésének ellenálláshibára átszámított értéke. A II. sorozat másik fordulatszámán ez a diagnosztikai mutató közel $30\%$-kal eltér, mivel az ellenálláshiba mellett a numerikus deriválás és az inverter nemlinearitása is megjelenik benne. A kétlépcsős azonosítás az ismételt mérésekben is kimutatta a mágneses telítődést, a keresztcsatolást és a domináns térbeli felharmonikusokat. Az így nyert alap- és harmonikus fluxustáblák, valamint az invertálható differenciális induktivitásmező alapján a 4. fejezet a kiinduló becslő korlátait vizsgálja. Az 5–7. fejezet ugyanezekre az adatokra építi a helyzetbecslést és a felharmonikusok kompenzációját.

## Irodalomjegyzék

* **[[15]](https://doi.org/10.1002/9781118524336)** P. C. Krause, O. Wasynczuk, S. D. Sudhoff és S. Pekarek: *Analysis of Electric Machinery and Drive Systems*. 3. kiadás, IEEE Press / Wiley, Hoboken, NJ, 2013, doi: [10.1002/9781118524336](https://doi.org/10.1002/9781118524336).
* **[[57]](https://doi.org/10.1109/CDC.2014.7040330)** A. K. Jebai, P. Combes, F. Malrait, P. Martin és P. Rouchon: „Energy-based modeling of electric motors”. *53rd IEEE Conference on Decision and Control (CDC)*, 6009–6016, 2014, doi: [10.1109/CDC.2014.7040330](https://doi.org/10.1109/CDC.2014.7040330).
* **[[60]](https://doi.org/10.1109/TPEL.2018.2856589)** S. A. Odhano, P. Pescetto, H. A. A. Awan, M. Hinkkanen, G. Pellegrino és R. Bojoi: „Parameter Identification and Self-Commissioning in AC Motor Drives: A Technology Status Review”. *IEEE Transactions on Power Electronics*, 34(4), 3603–3614, 2019, doi: [10.1109/TPEL.2018.2856589](https://doi.org/10.1109/TPEL.2018.2856589).
* **[[63]](https://doi.org/10.1109/TIA.2013.2258876)** E. Armando, R. I. Bojoi, P. Guglielmi, G. Pellegrino és M. Pastorelli: „Experimental Identification of the Magnetic Model of Synchronous Machines”. *IEEE Transactions on Industry Applications*, 49(5), 2116–2125, 2013, doi: [10.1109/TIA.2013.2258876](https://doi.org/10.1109/TIA.2013.2258876).
* **[[64]](https://doi.org/10.1109/TEC.2017.2704114)** S. Hall, F. J. Márquez-Fernández és M. Alaküla: „Dynamic Magnetic Model Identification of Permanent Magnet Synchronous Machines”. *IEEE Transactions on Energy Conversion*, 32(4), 1367–1375, 2017, doi: [10.1109/TEC.2017.2704114](https://doi.org/10.1109/TEC.2017.2704114).
* **[[65]](https://doi.org/10.1109/TII.2017.2722470)** K. Liu, J. Feng, S. Guo, L. Xiao és Z.-Q. Zhu: „Identification of Flux Linkage Map of Permanent Magnet Synchronous Machines Under Uncertain Circuit Resistance and Inverter Nonlinearity”. *IEEE Transactions on Industrial Informatics*, 14(2), 556–568, 2018, doi: [10.1109/TII.2017.2722470](https://doi.org/10.1109/TII.2017.2722470).
* **[[68]](https://doi.org/10.1007/978-0-387-40065-5_10)** J. Nocedal és S. J. Wright: „Least-Squares Problems”. *Numerical Optimization*, 2. kiadás, 10. fejezet, 245–269, Springer, 2006, doi: [10.1007/978-0-387-40065-5_10](https://doi.org/10.1007/978-0-387-40065-5_10).
* **[[97]](https://doi.org/10.1109/TIA.2022.3151039)** A. Varatharajan, G. Pellegrino és E. Armando: „Kinetic-Rotor Self-Commissioning of Synchronous Machines for Magnetic Model Identification With Online Adaptation”. *IEEE Transactions on Industry Applications*, 58(3), 3578–3588, 2022, doi: [10.1109/TIA.2022.3151039](https://doi.org/10.1109/TIA.2022.3151039).
* **[[98]](https://doi.org/10.1109/TPEL.2021.3084558)** J. Lee, Y.-C. Kwon és S.-K. Sul: „Identification of IPMSM Flux-Linkage Map for High-Accuracy Simulation of IPMSM Drives”. *IEEE Transactions on Power Electronics*, 36(12), 14257–14266, 2021, doi: [10.1109/TPEL.2021.3084558](https://doi.org/10.1109/TPEL.2021.3084558).
* **[[99]](https://doi.org/10.1109/TEC.2023.3263353)** S. Wiedemann és C. M. Hackl: „Simultaneous Identification of Inverter and Machine Nonlinearities for Self-Commissioning of Electrical Synchronous Machine Drives”. *IEEE Transactions on Energy Conversion*, 38(3), 1767–1780, 2023, doi: [10.1109/TEC.2023.3263353](https://doi.org/10.1109/TEC.2023.3263353).
* **[[110]](https://doi.org/10.6028/NIST.tn.1297)** B. N. Taylor és C. E. Kuyatt: *Guidelines for Evaluating and Expressing the Uncertainty of NIST Measurement Results*. NIST Technical Note 1297, 1994. évi kiadás, National Institute of Standards and Technology, 4–6. szakasz és A. függelék, doi: [10.6028/NIST.tn.1297](https://doi.org/10.6028/NIST.tn.1297).
* **[[111]](https://doi.org/10.1109/ECCE53617.2023.10362674)** A. Varatharajan, P. Pescetto, S. Ferrari és G. Pellegrino: „Flux Maps Spatial Harmonic Modeling and Measurement in Synchronous Reluctance Motors”. *2023 IEEE Energy Conversion Congress and Exposition (ECCE)*, 2023, doi: [10.1109/ECCE53617.2023.10362674](https://doi.org/10.1109/ECCE53617.2023.10362674).
* **[[112]](https://doi.org/10.1109/ICEM60801.2024.10700160)** A. Bojoi, P. Pescetto, S. Ferrari és G. Pellegrino: „Experimental Identification of the dqθ Flux Maps of Synchronous Machines”. *2024 International Conference on Electrical Machines (ICEM)*, 1–7, 2024, doi: [10.1109/ICEM60801.2024.10700160](https://doi.org/10.1109/ICEM60801.2024.10700160).
