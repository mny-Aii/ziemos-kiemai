# Trumpos 3D čiurkšlės

Keturi uždari trikampių tinklai yra kataloge `Meshes`, keturios nepriklausomos RGB kaukės yra `Textures/Jets`. [Peržiūra](../Preview/Jets.jpg) rodo kiekvieną tinklą su pavyzdine medžiaga, kitu kampu be kaukės ir atskirus kanalus. Galima derinti bet kurią formą su bet kuria kauke.

| Tinklas | Trikampiai | Pobūdis | Pradinė kaukė | Orientacinis ilgis ir trukmė |
|---|---:|---|---|---|
| `Jet_Arc.obj` | 792 | Lenktas vandens lankas storėjančiu galu | `T_Jet_Water_FX` | 18–55 cm, 0,10–0,26 s |
| `Jet_Rope.obj` | 812 | Stambi, netolygi molio srovė | `T_Jet_Clay_FX` | 8–27 cm, 0,09–0,22 s |
| `Jet_Fan.obj` | 1 280 | Platėjanti, persisukusi plėvelė | `T_Jet_Slush_FX` | 15–42 cm, 0,08–0,19 s |
| `Jet_Thread.obj` | 984 | Plona gija su susiaurėjimais ir lašu gale | `T_Jet_Mud_FX` | 12–34 cm, 0,07–0,18 s |

## Koordinatės ir importas

- OBJ pradžia yra (0, 0, 0). Čiurkšlė driekiasi vietine **+X** kryptimi nuo X = 0 iki X = 1. Y nukreipta aukštyn. Leisk importuojant perskaičiuoti Y į variklio vertikalią ašį. Palik viršūnių normales bei UV0, išsaugok pradžios tašką. OBJ neturi matavimo vienetų metaduomenų. Po importo dalyk norimą ilgį iš gauto vietinio X matmens. Jei šis matmuo yra 100 cm, 24 cm čiurkšlei naudok mastelį 0,24.
- **U** apsuka skerspjūvį. Naudok `Wrap` ir, jei nori, kiekvienai dalelei atskirai pridėk pastovų U poslinkį. **V** eina išilgai srovės. Naudok `Clamp`. OBJ faile `vt.v = 1 − x`. PNG viršus atitinka pradžią. Kai variklis tekstūros V matuoja žemyn nuo viršaus, vietinis ilgis `s` sutampa su importuotu V po standartinio apvertimo. Jei ties pradžia gauni 1, shaderio viduje vieną kartą keisk į `s = 1 − V`.
- Kiekviena 1024 × 2048 px kaukė yra viena ištisinė tekstūra. Importuok kaip `Masks` su išjungtu sRGB. Tinklai turi tikrą skerspjūvį ir atskiras UV koordinates išilgai siūlės. Dalelių tinklams išjunk statinę koliziją. Susidūrimus tikrink dalelių sistemoje.

## Medžiagos kanalai

**R** saugo dengiamumą. Pradinis `Opacity Mask` slenkstis 0,42. Trūkinėjant srovei didink slenkstį ties plonesnėmis vietomis. **G** žymi santykinį storį. Tamsesnės vietos praleidžia daugiau šviesos ir plyšta pirmos. **B** išryškina vandens putas, pliurzės kristalus, molio gijas arba purvo grūdėtumą. Šie kanalai yra tiesiniai. Spalvą ir šiurkštumą parink iš šaltinio paviršiaus. B kanalo šviesumą molyje ir purve laikyk saikingą.

## Judėjimas žaidime

1. Naudok „Niagara Mesh Renderer“ arba variklio atitikmenį. Tinklo pradžią paleisk iš bato arba rato kontakto, nukreipk pagal išmetamo skysčio greitį. Įvertink šoninį slydimą bei dangos gylį. Išsaugok pasaulinę kontakto kryptį. Vėlesnis kameros ar rato posūkis jau išmesto skysčio nepasuka.
2. Pradžioje greitai ilgink tinklą, vėliau plonink skerspjūvį ir mažink dengiamumą prie pradžios. Jei `a` reiškia normalizuotą amžių, medžiagoje galima naudoti `R − 0.62 × smoothstep(0.35, 1, a) × (1 − G)`. Išmestos dalies nepritvirtink prie judančios stebulės. Atsiskyrusią dalį judink pagal gravitaciją.
3. Plyštančiose vietose išleisk nedaug `Drop_01…04`, `Mud_01…04`, `Ice_01…04` arba `Snow_01…04` dalelių. Joms perduok vietinį greitį. Pakartotinai nežymėk to paties plyšimo kas kadrą. Atsitrenkus į vandenį paleisk mažą bangą, ant kietos dangos palik atitinkamą šlapią ar purviną žymę.
4. Vienu metu didelį vėduoklės tinklą rodyk tik prie svarbiausių kontaktų. Tolėliau mažink gijų skaičių. Laiką bei ilgį pirmiausia derink pagal bandomąjį kadrą. Šie failai pateikia formas ir kaukes. Judėjimą, apšvietimą ir atsitrenkimą atlieka scena.
