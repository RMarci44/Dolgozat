# 4. A kiinduló szenzor nélküli helyzetbecslő és korlátai

Ez a fejezet a feladatkiírás 2. és 3. pontjának megfelelően áttekinti a szenzor nélküli helyzetbecslési stratégiákat (4.1. alfejezet), majd a villamos szervokormány (EPS) követelményei és az előzetes összehasonlító vizsgálatok alapján megindokolja a hibrid alaparchitektúra és az egyes részmegoldások kiválasztását (4.2. alfejezet). A kiinduló hibrid becslő kis sebességen nagyfrekvenciás feszültséginjektálást (HFI), nagyobb sebességen csúszómód-megfigyelőt (SMO) használ. A két ág működését és a köztük végzett hiszterézises átváltást a 4.3–4.6. alfejezet írja le. A mért motoradatokból az is megállapítható, hol veszít pontosságából a kiinduló modell (4.7. alfejezet), és milyen követelményeket kell teljesítenie az 5. fejezetben tárgyalt becslőnek (4.8. alfejezet).

## 4.1. Szenzor nélküli helyzetbecslési stratégiák szakirodalmi áttekintése

A szenzor nélküli helyzetbecslés két, egymást kiegészítő fizikai jelenségre támaszkodik: a forgórész mozgásával arányos indukált feszültségre és a mágneses kör irányfüggő vezetőképességére (anizotrópiájára) [[70]](https://doi.org/10.1109/TIE.2006.870868), [[90]](https://doi.org/10.1109/TPEL.2020.3048922). A (2.7) lineáris határesetben a forgó $q$ tengelyen megjelenő üresjárási mozgási feszültség csúcsértéke:

$$
E_{\mathrm{PM}}=|\omega_e|\Psi_{\mathrm{PM}}
=p\,\frac{2\pi|n|}{60}\Psi_{\mathrm{PM}}.
\tag{4.1}
$$

A 2-1. táblázatban és a 3.2. alfejezetben azonosított $\Psi_{\mathrm{PM}}=12{,}482\ \text{mWb}$ alapfluxussal és $p=4$ póluspárszámmal a (4.1) szerinti amplitúdó $100\ \text{min}^{-1}$ fordulatszámon mindössze $0{,}52\ \text{V}$. Ez az érték összemérhető a terhelés alatti $R_\Sigma\mathbf i_{\alpha\beta}$ ohmos feszültségesés hőmérsékleti bizonytalanságával és a (2.10) szerinti inverteres holtidő-feszültséghibával, álló helyzetben ($n=0$) pedig zérus. A kiinduló hibrid becslő $350\ldots450\ \text{min}^{-1}$-es átváltási sávjában (4.3. alfejezet) a számított üresjárási indukált feszültség $1{,}83\ldots2{,}35\ \text{V}$. A hibrid eljárások az átváltási tartományban hangolják össze az anizotrópiára és az indukált feszültségre épülő becslést [[79]](https://doi.org/10.1109/TIE.2006.870867), [[91]](https://doi.org/10.3390/en16031326).

Álló helyzetben és kis fordulatszámon a HFI ismert nagyfrekvenciás feszültséget szuperponál az alapharmonikus parancsra, és a (2.11)–(2.12) szerinti, irányfüggő kisjelű áramválaszból határozza meg a mágneses tengely helyzetét [[20]](https://doi.org/10.1109/28.703973), [[81]](https://doi.org/10.1109/TIA.2003.813734). A gerjesztés lehet az állórészi rendszerben forgó feszültségvektoros [[20]](https://doi.org/10.1109/28.703973), kijelölt tengely mentén pulzáló szinuszos [[73]](https://doi.org/10.1109/TIA.2004.840978), [[115]](https://doi.org/10.1109/TIA.2013.2293000), szabályozási ciklushoz kötött négyszöghullámú [[71]](https://doi.org/10.1109/TIA.2011.2126552) vagy külön mérési kapcsolási állapotokat alkalmazó indirekt fluxusdetektálásos (INFORM) [[72]](https://doi.org/10.1109/IAS.1996.557028). Mivel a (2.11) differenciális induktivitásmátrix $2\theta_e$ szerint periodikus, a mágneses polaritás ($0^\circ$ vagy $180^\circ$) feloldásához a vasmag telítődési aszimmetriáját kihasználó külön pólusazonosítás szükséges [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418), [[94]](https://doi.org/10.1109/ACCESS.2021.3136917). Nagy nyomatékon a kereszttelítődés ($L_{dq}\ne 0$) elforgathatja a differenciális induktivitásmátrix mágneses főtengelyét [[23]](https://doi.org/10.1109/TIA.2006.882646), [[39]](https://doi.org/10.1109/TIA.2003.816538). Az inverter nemlinearitása a gerjesztőfeszültséget, ezen keresztül pedig a mért áramválaszt torzíthatja [[33]](https://doi.org/10.1109/TIA.2005.844411). A terhelésfüggő szöghiba korrekciójához a keresztcsatolás mért hatása [[92]](https://doi.org/10.1109/TEC.2021.3093361) vagy az áramhullámosság [[93]](https://doi.org/10.1109/TPEL.2024.3380261) használható fel.

Közepes és nagy fordulatszámon a (2.6) állórészi feszültségegyenlet sebességfüggő tagja külön gerjesztés nélkül is megfigyelhető. Szaliens IPMSM-ben a kiterjesztett indukált feszültségmodell (EEMF) [[22]](https://doi.org/10.1109/TIE.2003.809391) vagy az aktívfluxus-modell [[21]](https://doi.org/10.1109/TPEL.2008.2002394) a reluktanciatagot is a helyzetinformációt hordozó vektorba vonja össze. A becsült és a mért áram eltéréséből a visszacsatolás lineáris Luenberger-megfigyelővel [[82]](https://doi.org/10.1109/TME.1964.4323124), modellreferenciás adaptív rendszerrel (MRAS) [[114]](https://doi.org/10.1109/TIE.2007.895136), [[83]](https://doi.org/10.1109/ISCID.2017.17), kiterjesztett Kálmán-szűrővel (EKF) [[74]](https://doi.org/10.1109/41.744410) vagy csúszómód-megfigyelővel (SMO) [[75]](https://doi.org/10.1109/41.184818) képezhető. A másodrendű Super-Twisting algoritmus belső integrátorával mérsékli az előjelkapcsolás rezgését (angolul *chattering*) [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179), miközben a pontosságot a késleltetés és az inverterhiba kompenzálása [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[14]](https://doi.org/10.1109/TIE.2019.2952824) vagy komplex vektoros általánosított integrátor [[95]](https://doi.org/10.1109/TTE.2021.3131860) javíthatja. A feszültségvektor irányából a szöget és a sebességet rendszerint fáziszárt hurok (PLL) nyeri ki [[78]](https://doi.org/10.1109/41.824128). A fő módszercsaládokat a 4-1. táblázat veti össze.

**4-1. táblázat: A szenzor nélküli helyzetbecslési módszerek összevetése.**

| Módszer | Becslési elv | Tipikus alkalmazási tartomány | Fő korlát | Hivatkozások |
|:---|:---|:---|:---|:---|
| HFI | A mágneses anizotrópia meghatározása az injektált jel áramválaszából | Álló helyzet, kis fordulatszám | Polaritás-kétértelműség, telítődésből eredő szöghiba és áramhullámosság | [[20]](https://doi.org/10.1109/28.703973), [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[72]](https://doi.org/10.1109/IAS.1996.557028), [[80]](https://doi.org/10.1109/TPEL.2016.2569418) |
| Luenberger-megfigyelő | A modellállapotok korrekciója a mért és becsült áram eltéréséből | Közepes és nagy fordulatszám | A modellpontosság és a mérési zaj korlátozza a becslést | [[82]](https://doi.org/10.1109/TME.1964.4323124), [[113]](https://doi.org/10.1109/TIE.2024.3423441) |
| MRAS | A sebességbecslés adaptálása a referencia- és az állítható modell eltérése alapján | Közepes és nagy fordulatszám | Érzékeny a motorparaméterek eltérésére | [[83]](https://doi.org/10.1109/ISCID.2017.17), [[114]](https://doi.org/10.1109/TIE.2007.895136) |
| EKF | A becsült állapot és a kovariancia frissítése a mért áram alapján | Közepes és nagy fordulatszám | A kovarianciafrissítés számítási igénye és a zajmodell hangolása | [[74]](https://doi.org/10.1109/41.744410) |
| SMO | Csúszómódú áramkorrekció és szögbecslés az indukált feszültségből | Közepes és nagy fordulatszám | Kis fordulatszámon gyenge feszültségjel, kapcsoló jellegű korrekciónál rezgés | [[22]](https://doi.org/10.1109/TIE.2003.809391), [[75]](https://doi.org/10.1109/41.184818), [[76]](https://doi.org/10.1080/00207179308923053), [[13]](https://doi.org/10.1109/TPEL.2017.2783920) |
| Hibrid becslés | HFI és indukált feszültségre épülő becslés összehangolása | Álló helyzettől nagy fordulatszámig | Állapotátadás és a becsült szögek összehangolása átváltáskor | [[79]](https://doi.org/10.1109/TIE.2006.870867), [[86]](https://doi.org/10.3390/electronics11223747), [[87]](https://doi.org/10.3390/electronics15163526), [[96]](https://doi.org/10.1109/TPEL.2022.3151769) |

A terhelésfüggő áramválasz leírását pontosítja a fluxustérkép, amelynek azonosítását a 3. fejezet tárgyalja [[39]](https://doi.org/10.1109/TIA.2003.816538), [[63]](https://doi.org/10.1109/TIA.2013.2258876), [[98]](https://doi.org/10.1109/TPEL.2021.3084558). Az inverter holtidejének és a kapcsolóeszközök feszültségesésének kompenzálása az alkalmazott feszültség becslését javítja [[26]](https://doi.org/10.1109/63.486169), [[55]](https://doi.org/10.1109/TEC.2006.875469), [[100]](https://doi.org/10.1109/TIE.2019.2921289). Az 5. fejezet a mért fluxustérképre építve tárgyalja a HFI terhelésfüggő szöghibájának mérséklését.

## 4.2. Módszerválasztás és fejlesztési döntések

Az EPS-hajtásban a helyzetbecslőnek álló helyzettől a legnagyobb fordulatszámig mindkét tekercsrendszer számára ugyanazt a rotorhelyzetet kell szolgáltatnia. A becslő $T_s=100\ \mu\text{s}$ periódussal, külön fázisfeszültség-mérés nélkül működik. Álló helyzetben a mágneses polaritást is meg kell határozni [[73]](https://doi.org/10.1109/TIA.2004.840978), [[91]](https://doi.org/10.3390/en16031326), [[94]](https://doi.org/10.1109/ACCESS.2021.3136917), [[96]](https://doi.org/10.1109/TPEL.2022.3151769). A kiinduló hibrid becslő felépítését az ugyanezen a hajtáson végzett, öt lépésből álló előzetes vizsgálat határozta meg (F.3.4. alfejezet, F-6. táblázat):

1. **Kis sebességű HFI-megoldás:** az állórészi $\alpha$ tengelyen pulzáló $800\ \text{Hz}$-es szinuszos gerjesztés [[115]](https://doi.org/10.1109/TIA.2013.2293000) a demodulációs aluláteresztő szűrők miatt $\approx 57\ \text{Hz}$-es hurokra és $\approx 100\ \text{min}^{-1}$-es felső határra korlátozódott. Ezért a rendszer a $10\ \text{kHz}$-es ciklushoz szinkron, becsült $\hat d$ tengelyű, négyütemes ($(+,+,-,-)$, $2{,}5\ \text{kHz}$) négyszöghullámú HFI-re és hárommintás alapáram-kioltó demodulációra tért át [[71]](https://doi.org/10.1109/TIA.2011.2126552), [[80]](https://doi.org/10.1109/TPEL.2016.2569418), [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246).
2. **Nagy sebességű megfigyelő és PLL:** a Luenberger-, MRAS- és EKF-változatok zajérzékenységi, paraméterérzékenységi, illetve számításigény-korlátai miatt a választás a csúszómód-megfigyelőre esett. Ezen belül a szigmoiddal simított másodrendű Super-Twisting (STA-SMO) és az irányváltás-tűrő kétszeres szögű ($2\theta$) PLL adta a legjobb állandósult követést és irányváltást [[76]](https://doi.org/10.1080/00207179308923053), [[118]](https://doi.org/10.3390/en12071225), [[78]](https://doi.org/10.1109/41.824128).
3. **Hibrid összekapcsolás és azonosított korlát:** az ágak összekapcsolása sebességhiszterézises átváltással és előtöltéssel készült el [[86]](https://doi.org/10.3390/electronics11223747), ám az előzetes nagyterhelésű próbák ($0\to 20\ \text{N}\,\text{m}$, $1000\ \text{min}^{-1}$) már $+0{,}80\ \text{rad}$-os próbapadi, illetve utólagos kompenzációval is $+0{,}50\ldots+0{,}60\ \text{rad}$-os szöghibát mutattak, ami az 5. fejezetben tárgyalt teljes fluxustérképes továbbfejlesztést indokolta.

## 4.3. A vizsgált kiinduló változat

A 4.3–4.6. alfejezet a kiinduló hibrid becslő működését ismerteti. A HFI a becsült $\hat d$ tengely mentén injektál, mindkét becslőág utólagos táblázatos szögkorrekciót alkalmaz, az átváltás pedig sebességhiszterézises és időalapú. A teljes jelutat a 4-1. ábra mutatja, a fő beállításokat pedig az F-7. táblázat közli.

![4-1. ábra: A kiinduló hibrid helyzetbecslő jelútja](<../abrak/figures/chapter7/fig_7_1_old_sensorless_structure.png>)

*4-1. ábra: A kiinduló HFI–SMO hibrid helyzetbecslő párhuzamos becslőágai és közös visszacsatolása.*

A kiinduló változat $R_s^r=3{,}75\ \text{m}\Omega$ megfigyelői ellenállása a 3. fejezet klímakamrás mérése előtti, párhuzamos ági névleges modellparaméter: a $6{,}43\ \text{m}\Omega$-os tekercsellenállás közel $58\%$-a, a $7{,}82\ \text{m}\Omega$-os teljes ohmos modellnek pedig mintegy a fele, ami terhelés alatt szisztematikus feszültségmodell-hibát okoz.

## 4.4. A kis sebességű HFI-ág

A kis sebességű becslőág a becsült $\hat d$ tengelyen négyütemes ($s_k\in\{+1,+1,-1,-1\}$, $2{,}5\ \text{kHz}$) négyszöghullámú feszültséget injektál [[71]](https://doi.org/10.1109/TIA.2011.2126552). Mivel az áramszabályozó a korrigált és kevert $\hat\theta_M$ szöget használja, a belső $\hat\theta_H$ irányú feszültségvektor a (2.2) forgatással kerül át, miközben az áramszabályozó feszültségkerete $1{,}5U_{\mathrm{inj}}$ értékkel csökken. A $0$, $1$ és $3$ időindexű árammintákból képzett hárommintás demoduláció [[120]](https://doi.org/10.1109/ISIE45552.2021.9576246) aluláteresztő szűrő nélkül oltja ki mind az egyenáramú munkapontot, mind a lineáris alapáram-rámpát (időzítés és köztes levezetés: F.3.4. alfejezet, F-5. ábra):

$$
\begin{gathered}
\Delta\mathbf i_{\alpha\beta}
=\frac32\mathbf i_1-\mathbf i_0-\frac12\mathbf i_3,\\
H_{\mathrm{dem}}(z)=-\frac12+\frac32 z^{-2}-z^{-3}=-\frac12(1-z^{-1})^2(1+2z^{-1}).
\end{gathered}
\tag{4.2}
$$

A másodfokú alapáram-változást ez a másodrendű szűrő még nem oltja ki (azt az 5.3.1. alfejezet $(1-z^{-1})^3$ szűrője küszöböli ki). A becsült $\hat d\hat q$ rendszerbe forgatott nagyfrekvenciás áramválasz $\Delta i_{\hat q}$ komponensét a válaszvektor hosszával normálva a vivőamplitúdótól és a $T_s$ mintavételi időtől független fázishibajel adódik. Diagonális $\mathbf L_{dq}=\operatorname{diag}(L_d,L_q)$ induktivitásmodell esetén ez a következő alakban írható fel [[80]](https://doi.org/10.1109/TPEL.2016.2569418):

$$
\varepsilon_H=-\frac{\Delta i_{\hat q}}{\|\Delta\mathbf i_{\hat d\hat q}\|}
=\eta_H\frac{-L_\Delta\sin(2\tilde\theta_H)}
{\sqrt{L_\Sigma^2-2L_\Sigma L_\Delta\cos(2\tilde\theta_H)+L_\Delta^2}}.
\tag{4.3}
$$

Itt $\eta_H=-\operatorname{sgn}(\kappa_H)$ a mintavételi késleltetéstől függő előjel (egy ütem késleltetésnél $\kappa_H=-2$, $\eta_H=+1$), $L_\Sigma=(L_d+L_q)/2$ és $L_\Delta=(L_d-L_q)/2$. Kis $\tilde\theta_H=\theta_e-\hat\theta_H$ szöghibánál a detektor lineáris meredeksége:

$$
\varepsilon_H\approx\eta_H\frac{(L_q-L_d)\tilde\theta_H}{L_q}=k_H\tilde\theta_H,
\qquad
k_H=\eta_H\left(1-\frac{L_d}{L_q}\right).
\tag{4.4}
$$

A HFI PI-PLL [[78]](https://doi.org/10.1109/41.824128) linearizált sajátkörfrekvenciája $\omega_{n,H}=\sqrt{K_{I,H}k_H}$, csillapítása $\zeta_H=\tfrac12 K_{P,H}\sqrt{k_H/K_{I,H}}$ (üresjárati $k_H\approx 0{,}445$-nél $\omega_{n,H}\approx 298\ \text{rad/s}$, $\zeta_H\approx 0{,}26$). A szaliencia csökkenésével ($k_H\to 0$) tehát romlik a dinamika, miközben az előkészített szaliencia-korrekciós és megbízhatósági keresőtáblák még nincsenek bekötve. Terhelés alatt a (2.11) szerinti kereszttelítődés ($L_{dq}\ne 0$) elforgatja a legkisebb induktivitású főtengelyt [[23]](https://doi.org/10.1109/TIA.2006.882646), [[92]](https://doi.org/10.1109/TEC.2021.3093361), így a $\Delta i_{\hat q}=0$ egyensúlyhoz tartozó eltolást a $30\ \text{A}$-es rácsú $\varphi_\Delta$ keresőtábla korrigálja utólag ($\hat\theta_{H,\mathrm{out}}=W(\hat\theta_H+\varphi_\Delta)$):

$$
\varphi_\Delta=\frac12\operatorname{atan2}
(2L_{dq},L_{qq}-L_{dd}),
\qquad \psi_{\min}=-\varphi_\Delta\pmod\pi.
\tag{4.5}
$$

A $180^\circ$-os mágneses pólusirányt induláskor egy $52\ \text{ms}$-os, $\pm 2\ \text{V}$-os $\pm\hat d$ feszültségimpulzus-teszt választja ki [[73]](https://doi.org/10.1109/TIA.2004.840978), [[88]](https://doi.org/10.1109/TIA.2008.921418).

## 4.5. A nagy sebességű SMO-ág

A nagy sebességű becslőág a (2.5) egyenlet lineáris, kereszttelítődést és térbeli felharmonikusokat elhanyagoló kiterjesztett indukált feszültségmodelljéből (EEMF, részletezés: F.3.4. alfejezet) [[22]](https://doi.org/10.1109/TIE.2003.809391) képzi az állórészáram-megfigyelőt:

$$
L_d^r\frac{\mathrm d\hat{\mathbf i}_{\alpha\beta}}{\mathrm dt}
=\mathbf u_{\alpha\beta}^{*}
-R_s^r\hat{\mathbf i}_{\alpha\beta}
+\hat\omega_S(L_d^r-L_q^r)\mathbf J\hat{\mathbf i}_{\alpha\beta}
-\hat{\mathbf e}_{\alpha\beta}.
\tag{4.6}
$$

Itt $(\cdot)^r$ a redukált modell paramétereit ($L_d^r,L_q^r$ az átlagos $L_{dd},L_{qq}$ táblából, $L_{dq}=0$, $R_s^r=3{,}75\ \text{m}\Omega$), $\mathbf u_{\alpha\beta}^{*}$ az SVPWM előtti feszültségparancsot, $\hat\omega_S$ az SMO-PLL becsült sebességét jelöli. A tényleges EEMF-egyenlet és a (4.6) megfigyelő különbségéből, a sebességi keresztcsatolás elhanyagolásával adódik a hibadinamika:

$$
\mathbf s=\hat{\mathbf i}_{\alpha\beta}-\mathbf i_{\alpha\beta},
\qquad
L_d^r\frac{\mathrm d\mathbf s}{\mathrm dt}\approx -R_s^r\mathbf s+\mathbf e_{\alpha\beta}-\hat{\mathbf e}_{\alpha\beta}.
\tag{4.7}
$$

A visszacsatolt $\hat{\mathbf e}_{\alpha\beta}$ feszültséget a Super-Twisting algoritmus [[76]](https://doi.org/10.1080/00207179308923053), [[77]](https://doi.org/10.1109/TAC.2012.2186179), [[13]](https://doi.org/10.1109/TPEL.2017.2783920), [[14]](https://doi.org/10.1109/TIE.2019.2952824) állítja elő komponensenként, a diszkrét kódban simított $\phi(s_k)$ kapcsolófüggvénnyel [[75]](https://doi.org/10.1109/41.184818):

$$
\hat e=K_1\sqrt{|s|}\operatorname{sgn}(s)+z,
\qquad \frac{\mathrm dz}{\mathrm dt}=K_2\operatorname{sgn}(s),
\tag{4.8}
$$

$$
\begin{gathered}
\phi(s_k)=\frac{k_s s_k}{1+|k_s s_k|},\\
z_{k+1}=z_k+T_s K_{2,k}\phi(s_k),\\
\hat e_{k+1}=K_1\sqrt{|s_k|}\phi(s_k)+z_{k+1}.
\end{gathered}
\tag{4.9}
$$

A $k_s=0{,}001\ \text{A}^{-1}$ választás utólag feltárt paraméterezési hiba ($1/k_s=1000\ \text{A}$), így az üzemi sávban $\phi(s_k)\approx k_s s_k$, ami $1\ \text{A}$ hibánál az ideális kapcsolás ezredére csökkenti az integrátornövekményt. A normált $\mathbf e^n=\hat{\mathbf e}_{\alpha\beta}/\|\hat{\mathbf e}_{\alpha\beta}\|$ vektor irányát az irányváltás-tűrő kétszeres szögű $2\theta$-PLL ($\varepsilon_S=\tfrac12\sin[2(\theta_e-\hat\theta_{\mathrm{PLL}})]$) követi [[118]](https://doi.org/10.3390/en12071225). Mivel a (4.6) megfigyelő $L_{dq}=0$-val számol, a telítődés miatti szögelfordulást a kimeneten vonja le a keresőtáblákból számított, szűrt $\vartheta_{\mathrm{flux,f}}$ aktívfluxus-szöggel [[21]](https://doi.org/10.1109/TPEL.2008.2002394):

$$
\vartheta_{\mathrm{flux}}=\operatorname{atan2}(\lambda_q-L_q^c i_q,\ \lambda_d-L_q^c i_d),
\qquad
\hat\theta_S=W(\hat\theta_{\mathrm{PLL}}-\vartheta_{\mathrm{flux,f}}).
\tag{4.10}
$$

A két eltérő motormodell ellentmondása azonban terhelésen $+0{,}60\ \text{rad}$ maradó szöghibát okoz, amit az 5.4. alfejezet a fluxustérkép közvetlen beépítésével szüntet meg.

## 4.6. Hiszterézises átváltás

A hiszterézis $|n_H|>450\ \text{min}^{-1}$ fölött az SMO, $|n_S|<350\ \text{min}^{-1}$ alatt a HFI felé kapcsol [[96]](https://doi.org/10.1109/TPEL.2022.3151769). Átváltáskor a $w\in[0;1]$ súly (és vele $U_{\mathrm{inj}}=w U_{\mathrm{inj}}^*$) $5\ \text{ms}$ alatt fut át a két végérték között. A kimenet a rövidebb köríves $\Delta\theta_{HS}=W_\pi(\hat\theta_{H,\mathrm{out}}-\hat\theta_S)$ szögkeveréssel készül, miközben az SMO-integrátor állandósult indukált feszültséggel töltődik elő (visszaváltáskor $\hat\omega_H=\hat\omega_S$ és $\hat\theta_H=W(\hat\theta_S-\varphi_\Delta)$ adódik át, pontos egyenletek: F.3.4. alfejezet). Mivel a szögkeverés a $\Delta\theta_{HS}=\hat\theta_{H,\mathrm{out}}-\hat\theta_S$ eltérést $5\ \text{ms}$ alatt hidalja át, a kimeneti szög időderiváltjában megjelenik a zavaró áttűnési tag:

$$
\frac{\mathrm d\hat\theta_M}{\mathrm dt}
=w\frac{\mathrm d\hat\theta_{H,\mathrm{out}}}{\mathrm dt}
+(1-w)\frac{\mathrm d\hat\theta_S}{\mathrm dt}
+\frac{\mathrm dw}{\mathrm dt}\,\Delta\theta_{HS}.
\tag{4.11}
$$

Nagy $\mathrm dw/\mathrm dt$ meredekségnél ($|\mathrm dw/\mathrm dt|=200\ \text{s}^{-1}$) a két ág szögbecslésének eltérése hirtelen fázistolást, így áram- és nyomatéklökést kelt az áramszabályozóban.

## 4.7. Az azonosított motoron kimutatható korlátok

A 3.6. alfejezet referencia-bejárása $196$ munkapontban adja meg a differenciális induktivitásmátrix mind a négy elemét (3-5. ábra). A diagonális közelítés (4.4) szerinti $k_H=1-L_{dd}/L_{qq}$ detektormeredeksége ($\eta_H=+1$ mellett) a $196$ pontból $70$ esetben negatív: amikor nagy terhelésen $L_{qq}<L_{dd}$ alakul ki, az előjelváltás $90^\circ$-kal felcseréli a stabil és az instabil egyensúlyi tengelyt a (4.4) detektorban.

![4-2. ábra, felső panelek](<../abrak/figures/chapter7/fig_7_6_tensor_assumptions_marked_felso.png>)

*4-2. ábra: A szimmetrizált differenciális induktivitásmátrix relatív anizotrópiája (a) és a kisebb főértékhez tartozó főtengely elfordulása $\rho_L\ge0{,}02$ esetén (b).*

A 4-2. ábra c) panelje a diagonális közelítés korlátját szemlélteti az $i_d=0\ \text{A}$ metszetben. A nyomatékképző $i_q$ áram növelésével a keresztirányú $L_{qq}$ induktivitás telítődik, és $i_q=140\ \text{A}$-nél (függőleges pontozott vonal) eléri a hosszirányú $L_{dd}$ értékét ($L_{dd}=50{,}22\ \mu\text{H}$, $L_{qq}=50{,}34\ \mu\text{H}$). Ebben a munkapontban a csak főátlóbeli elemekkel számoló (4.4) detektor meredeksége gyakorlatilag nullára esik ($k_H\approx 0{,}0024$), így a diagonális HFI elveszíti a szögérzékenységét.

![4-2. ábra, alsó panelek](<../abrak/figures/chapter7/fig_7_6_tensor_assumptions_marked_also.png>)

*4-2. ábra (folytatás): A differenciális induktivitásmátrix elemei az $i_d=0\ \text{A}$ metszeten (c).*

A c) panel zöld görbéje viszont megmutatja, hogy a szimmetrizált keresztinduktivitás $i_q=140\ \text{A}$-nél is jelentős marad ($-18{,}37\ \mu\text{H}$). Emiatt az $\mathbf L_{dq,\mathrm{sym}}=(\mathbf L_{dq}+\mathbf L_{dq}^T)/2$ mátrix két főértékéből számított $\rho_L=(L_{\max}-L_{\min})/(L_{\max}+L_{\min})$ relatív anizotrópia ebben a pontban is erős ($\rho_L=0{,}365$, 4-2. ábra a) panel). A fizikai anizotrópia tehát nem tűnik el, csupán a legkisebb induktivitású főtengely fordul el $+44{,}9^\circ$-kal a geometriai $d$ tengelyhez képest (b) panel), összhangban a (4.5) összefüggéssel. A $\rho_L\ge0{,}02$ feltételt teljesítő $192$ munkapont közül $134$ esetben a főtengely elfordulása meghaladja a $20^\circ$-ot. Mind a 18 azonosítási bejárás igazolja, hogy a motor nagy terhelésen is megfigyelhető marad, és kizárólag az $L_{dq}$ kereszttagot elhanyagoló diagonális modell válik érzéketlenné.

A kiinduló eljárás főbb korlátai három területen foglalhatók össze (5.6. alfejezet, 5-2. táblázat):

- **A HFI-ág korlátai:** A csak főátlóbeli elemekkel számoló (4.4) detektor $k_H=1-L_{dd}/L_{qq}$ meredeksége erősen munkapontfüggő, nagy terhelésen pedig nullára csökken vagy előjelet vált. A kiinduló kód az előkészített szaliencia-erősítéskorrekciós és megbízhatósági keresőtáblát még nem kötötte be a (4.3) hibajelbe, ezért a PLL gyenge szaliencia mellett is korrigál. A (4.5) szerinti utólagos $\varphi_\Delta$ szögtábla durva, $30\ \text{A}$-es rácson tárolt, és elhagyja a 3.4. alfejezetben kimutatott 6. rendű térbeli felharmonikust (3-4. ábra). Emellett a $\pi$-periodikus detektor futás közben nem érzékeli a $180^\circ$-os póluscserét, az indulási impulzusteszt pedig lassú ($52\ \text{ms}$) és nyomatékzár hiányában zavarérzékeny.
- **Az SMO-ág korlátai:** A (4.6) állórészi EEMF-árammegfigyelő $L_{dq}=0$-val számol, és a kimeneti (4.10) $\vartheta_{\mathrm{flux}}$ aktívfluxus-korrekció sem teszi egységessé az árammegfigyelő és a szögdetektor motormodelljét. A korai terhelésrámpán emiatt szimulációban $+0{,}60\ \text{rad}$ maradó szöghiba lépett fel. A rögzített, alulbecsült $R_s^r=3{,}75\ \text{m}\Omega$ ellenállás és a holtidő-kompenzálatlan $\mathbf u_{\alpha\beta}^{*}$ feszültségparancs terhelés- és hőmérsékletfüggő feszültséghibát okoz, amely kis sebességnél nagy szögeltéréshez vezet. A (4.9) korrekciót az utólag feltárt $k_s=0{,}001\ \text{A}^{-1}$ paraméterezési hiba is gyengíti ($1\ \text{A}$ áramhibánál az ideális kapcsolás ezredére csökkenti az integrátornövekményt). Végül a forgó vektorok explicit Euler-integrálása nagy fordulatszámon fázis- és amplitúdóhibát okoz, az irányváltás-tűrő $2\theta$-PLL pedig polaritásvak.
- **Az átváltás korlátai:** A váltás kizárólag a $350/450\ \text{min}^{-1}$ sebességküszöbökön és rögzített $5\ \text{ms}$-os időzítőn alapul, a két becslés összhangját vagy megfigyelhetőségét ellenőrző minőségi kapu nélkül. HFI-ről SMO-ra váltáskor a gerjesztési amplitúdó már a keverés alatt csökken ($U_{\mathrm{inj}}=w U_{\mathrm{inj}}^*$), ami rontja a még súllyal szereplő HFI jel–zaj viszonyát. Eközben a két ág közötti $\Delta\theta_{HS}$ szögeltérés a (4.11) szerinti $(\mathrm dw/\mathrm dt)\,\Delta\theta_{HS}$ tag révén gyors fázistolást, sebesség- és áramlökést okozhat.

## 4.8. A továbbfejlesztett becslő tervezési követelményei

A 4.7. alfejezetben feltárt korlátokból (5-2. táblázat) négy tervezési követelmény adódik az 5. fejezetben kidolgozott architektúrára:

- **Teljes mátrixú HFI-előrejelzés (5.3. alfejezet):** A kis sebességű ágnak utólagos szögtábla helyett közvetlenül a kereszttelítődést és a 6. térbeli felharmonikust is tartalmazó differenciális induktivitásmátrixból kell előrejeleznie a jelöltszögek áramválaszát, a szögkorrekciót pedig irány-érzékenységi kapuhoz kell kötnie.
- **Nyomatékzár melletti polaritásazonosítás (5.3.5. alfejezet):** Álló helyzetben a tengelyirány meghatározását rövid bipoláris gerjesztés követi. Az áramreferenciát nullán kell tartani, amíg a próba egyértelműen meg nem adja a mágneses polaritást. Csak ezután engedélyezhető a nyomatékképzés.
- **Fluxustérképes SMO és normatartó integrálás (5.4. alfejezet):** A nagy sebességű ágnak a 3.2. alfejezetben azonosított eredő ellenálláshoz igazított modell-ellenállást ($R_s=8{,}0\ \text{m}\Omega$) és a holtidő-korrigált feszültséget kell használnia, a megfigyelt feszültséget pedig implicit diszkretizálással és normatartó integrálással kell a fluxustérképes modellhez illesztenie.
- **Minőségkapuzott átváltás és előtöltés (5.5. alfejezet):** Az átváltást pusztán időzítő helyett minőségkapuzott állapotgépnek, konvergált inaktív ági előtöltésnek és átadási vivőkioltásnak kell vezérelnie, hogy az ágváltás tranziens szögugrás nélkül menjen végbe.

Az 5. fejezet teljes fluxustérképes becslője az itt azonosított terhelésfüggő hibákra és az átváltáskor fellépő szögugrásra ad megoldást (5.6. alfejezet, 5-2. táblázat, valamint a részletes egyenletek: F.3.5. alfejezet). A kiinduló becslő MIL-hibaelemzését a 6.5., a továbbfejlesztett becslő szimulációs vizsgálatát és részleges összevetését a 6.6., a próbapadi validációt pedig a 7. fejezet mutatja be.

## Irodalomjegyzék

* **[[20]](https://doi.org/10.1109/28.703973)** M. J. Corley és R. D. Lorenz: „Rotor position and velocity estimation for a salient-pole permanent magnet synchronous machine at standstill and high speeds”. *IEEE Transactions on Industry Applications*, 34(4), 784–789, 1998, doi: [10.1109/28.703973](https://doi.org/10.1109/28.703973).
* **[[22]](https://doi.org/10.1109/TIE.2003.809391)** Z. Chen, M. Tomita, S. Doki és S. Okuma: „An extended electromotive force model for sensorless control of interior permanent-magnet synchronous motors”. *IEEE Transactions on Industrial Electronics*, 50(2), 288–295, 2003, doi: [10.1109/TIE.2003.809391](https://doi.org/10.1109/TIE.2003.809391).
* **[[71]](https://doi.org/10.1109/TIA.2011.2126552)** Y.-D. Yoon, S.-K. Sul, S. Morimoto és K. Ide: „High-Bandwidth Sensorless Algorithm for AC Machines Based on Square-Wave-Type Voltage Injection”. *IEEE Transactions on Industry Applications*, 47(3), 1361–1370, 2011, doi: [10.1109/TIA.2011.2126552](https://doi.org/10.1109/TIA.2011.2126552).
* **[[73]](https://doi.org/10.1109/TIA.2004.840978)** Y.-S. Jeong, R. D. Lorenz, T. M. Jahns és S.-K. Sul: „Initial rotor position estimation of an interior permanent-magnet synchronous machine using carrier-frequency injection methods”. *IEEE Transactions on Industry Applications*, 41(1), 38–45, 2005, doi: [10.1109/TIA.2004.840978](https://doi.org/10.1109/TIA.2004.840978).
* **[[76]](https://doi.org/10.1080/00207179308923053)** A. Levant: „Sliding order and sliding accuracy in sliding mode control”. *International Journal of Control*, 58(6), 1247–1263, 1993, doi: [10.1080/00207179308923053](https://doi.org/10.1080/00207179308923053).
* **[[78]](https://doi.org/10.1109/41.824128)** L. Harnefors és H.-P. Nee: „A general algorithm for speed and position estimation of AC motors”. *IEEE Transactions on Industrial Electronics*, 47(1), 77–83, 2000, doi: [10.1109/41.824128](https://doi.org/10.1109/41.824128).
* **[[90]](https://doi.org/10.1109/TPEL.2020.3048922)** A. Varatharajan, G. Pellegrino, E. Armando és M. Hinkkanen: „Sensorless Synchronous Motor Drives: A Review of Flux Observer-Based Position Estimation Schemes Using the Projection Vector Framework”. *IEEE Transactions on Power Electronics*, 36(7), 8171–8180, 2021, doi: [10.1109/TPEL.2020.3048922](https://doi.org/10.1109/TPEL.2020.3048922).
* **[[91]](https://doi.org/10.3390/en16031326)** V. Teymoori, M. Kamper, R.-J. Wang és R. Kennel: „Sensorless Control of Dual Three-Phase Permanent Magnet Synchronous Machines—A Review”. *Energies*, 16(3), 1326, 2023, doi: [10.3390/en16031326](https://doi.org/10.3390/en16031326).
* **[[92]](https://doi.org/10.1109/TEC.2021.3093361)** B. Shuang, Z. Q. Zhu és X. Wu: „Improved Cross-coupling Effect Compensation Method for Sensorless Control of IPMSM With High Frequency Voltage Injection”. *IEEE Transactions on Energy Conversion*, 37(1), 347–358, 2022, doi: [10.1109/TEC.2021.3093361](https://doi.org/10.1109/TEC.2021.3093361).
* **[[93]](https://doi.org/10.1109/TPEL.2024.3380261)** Y. Hu, W. Hua, M. Hu és Y. Wang: „Current Ripple Sampling Based Angle Error Compensation for High-Speed Permanent Magnet Synchronous Motor Sensorless Control Considering Inductance Saturation”. *IEEE Transactions on Power Electronics*, 39(7), 8497–8505, 2024, doi: [10.1109/TPEL.2024.3380261](https://doi.org/10.1109/TPEL.2024.3380261).
* **[[94]](https://doi.org/10.1109/ACCESS.2021.3136917)** I. Szalay, D. Fodor, K. Enisz és H. Medve: „Saliency Model Extension for Sensorless Initial Position and Polarity Detection of Permanent Magnet Synchronous Motors”. *IEEE Access*, 9, 168292–168314, 2021, doi: [10.1109/ACCESS.2021.3136917](https://doi.org/10.1109/ACCESS.2021.3136917).
* **[[95]](https://doi.org/10.1109/TTE.2021.3131860)** C. Wang, L. Gou, S. Dong, M. Zhou és X. You: „Sensorless Control of IPMSM Based on Super-Twisting Sliding Mode Observer With CVGI Considering Flying Start”. *IEEE Transactions on Transportation Electrification*, 8(2), 2106–2117, 2022, doi: [10.1109/TTE.2021.3131860](https://doi.org/10.1109/TTE.2021.3131860).
* **[[96]](https://doi.org/10.1109/TPEL.2022.3151769)** X. Wu, T. Wu, S. Huang, W. Pan, M. Lyu, Y. He és H. Cui: „Hybrid Position Estimation Strategy With a Smooth Transition for IPMSM Sensorless Drives in the Wide Speed Range”. *IEEE Transactions on Power Electronics*, 37(7), 7916–7927, 2022, doi: [10.1109/TPEL.2022.3151769](https://doi.org/10.1109/TPEL.2022.3151769).
* **[[100]](https://doi.org/10.1109/TIE.2019.2921289)** Y. Wang, Y. Xu és J. Zou: „ILC-Based Voltage Compensation Method for PMSM Sensorless Control Considering Inverter Nonlinearity and Sampling Current DC Bias”. *IEEE Transactions on Industrial Electronics*, 67(7), 5980–5989, 2020, doi: [10.1109/TIE.2019.2921289](https://doi.org/10.1109/TIE.2019.2921289).
* **[[113]](https://doi.org/10.1109/TIE.2024.3423441)** C. Wu, C. Wu, L. Zheng és Z. Dai: „A General Phase-Locked Loop to Enhance Sensorless Control of PMSM Based on Back Electromotive Force”. *IEEE Transactions on Industrial Electronics*, 72(3), 2285–2296, 2025, doi: [10.1109/TIE.2024.3423441](https://doi.org/10.1109/TIE.2024.3423441).
* **[[114]](https://doi.org/10.1109/TIE.2007.895136)** M. Rashed, P. F. A. MacConnell, A. F. Stronach és P. Acarnley: „Sensorless Indirect-Rotor-Field-Orientation Speed Control of a Permanent-Magnet Synchronous Motor With Stator-Resistance Estimation”. *IEEE Transactions on Industrial Electronics*, 54(3), 1664–1675, 2007, doi: [10.1109/TIE.2007.895136](https://doi.org/10.1109/TIE.2007.895136).
* **[[115]](https://doi.org/10.1109/TIA.2013.2293000)** J. M. Liu és Z. Q. Zhu: „Novel Sensorless Control Strategy With Injection of High-Frequency Pulsating Carrier Signal Into Stationary Reference Frame”. *IEEE Transactions on Industry Applications*, 50(4), 2574–2583, 2014, doi: [10.1109/TIA.2013.2293000](https://doi.org/10.1109/TIA.2013.2293000).
* **[[116]](https://doi.org/10.1109/ICECET58911.2023.10389590)** V. Tymoori, M. J. Kamper, R.-J. Wang és G. Garner: „Comparison of Sensorless Control Methods of PMSM Ship Propulsion Drives”. *2023 International Conference on Electrical, Computer and Energy Technologies (ICECET)*, 1–6, 2023, doi: [10.1109/ICECET58911.2023.10389590](https://doi.org/10.1109/ICECET58911.2023.10389590).
* **[[117]](https://doi.org/10.1109/ICAECCS56710.2023.10104927)** B. Bendjedia és S. Chouireb: „Comparative Study Between Sensorless Vector Control of PMSM Drives based on MRAS, SMO and EKF Observers”. *2023 International Conference on Advances in Electronics, Control and Communication Systems (ICAECCS)*, 1–6, 2023, doi: [10.1109/ICAECCS56710.2023.10104927](https://doi.org/10.1109/ICAECCS56710.2023.10104927).
* **[[118]](https://doi.org/10.3390/en12071225)** S. Chen, X. Zhang, X. Wu, G. Tan és X. Chen: „Sensorless Control for IPMSM Based on Adaptive Super-Twisting Sliding-Mode Observer and Improved Phase-Locked Loop”. *Energies*, 12(7), 1225, 2019, doi: [10.3390/en12071225](https://doi.org/10.3390/en12071225).
* **[[119]](https://doi.org/10.3390/en13246511)** D. Bao, H. Wu, R. Wang, F. Zhao és X. Pan: „Full-Order Sliding Mode Observer Based on Synchronous Frequency Tracking Filter for High-Speed Interior PMSM Sensorless Drives”. *Energies*, 13(24), 6511, 2020, doi: [10.3390/en13246511](https://doi.org/10.3390/en13246511).
* **[[120]](https://doi.org/10.1109/ISIE45552.2021.9576246)** W. Li, M. Wu, X. Huang és Z. Li: „Improved High Frequency Signal Injection Method Based on Fundamental Current Extraction for Permanent Magnetic Synchronous Motors”. *2021 IEEE 30th International Symposium on Industrial Electronics (ISIE)*, 1–6, 2021, doi: [10.1109/ISIE45552.2021.9576246](https://doi.org/10.1109/ISIE45552.2021.9576246).
