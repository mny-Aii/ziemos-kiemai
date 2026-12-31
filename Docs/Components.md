# Iš kadro į atskiras medžiagas

Vienuolika koncepcijų sukurta „ImageGen“ pagal pateiktus žaidimo vaizdus, lašų fragmentą ir veikėjų portretus. Pirmi trys parodo tą patį kiemą skirtingu masteliu. Ketvirtame svarbiausias purvo perėjimas į vandenį, penktame – veidrodinis atspindys. Visi komponentai dedami ant savo paviršių. Šviesos, kontaktai ir atspindžiai kuriami scenoje.

## 01 · Vakaras garažų kieme

![Vakarėjantis Panevėžio garažų kiemas](../Concepts/01_Kiemas.png)

| Ką matai | Kokius failus rinktis | Kaip naudoti |
|---|---|---|
| Pirmi žali vartai dešinėje | [T_Painted_Gate](../Textures/Painted/T_Painted_Gate_BC.png) | Atskirai iš šio kadro atkurtas statinis motyvas. Fiksuota spyna, viršutinės ir apatinės standumo juostos |
| Aprūdiję kitų spalvų vartai | [T_Gate_Pine, Clay, Denim, Sage, Slate, Oxide](../Preview/Garages.jpg) | Išlaikyk projekto vartų UV ir skirtingą dažų spalvą. Mūro neuždenk |
| Mūras prie vartų iš arti | [Baltic, Reclaimed arba Salmon](Facade.md) | 4K variantus kartok per sienos ilgį. Salmon fragmentą ribok konstrukcinėmis siūlėmis |
| Šiltų plytų sienos | [T_Painted_Brick](../Textures/Painted/T_Painted_Brick_BC.png) arba [T_Brick_Apricot](../Textures/Garages/T_Brick_Apricot_BC.png) | Pieštas pavienis plotas arba kartojama medžiaga. Šviesą suteikia šviestuvas |
| Stogeliai, sąramos ir cokolis | [T_Garage_Trim](../Textures/Garages/T_Garage_Trim_BC.png) | Keturios horizontalios juostos |
| Už garažų matomi balkonai | [T_Painted_Loggia](../Textures/Painted/T_Painted_Loggia_BC.png), [Blocks](../Preview/Blocks.jpg) | Tolumoje viso balkono motyvas. Arčiau atskiri sienų, balkonų, langų ir laiptinės paviršiai |
| Rudos įdubos ir vėžės | [Mud_Pool](../Textures/Ground/Mud_Pool_BC.png), [Mud_Block](../Textures/Tracks/Mud_Block_BC.png) | Šlapia žemė ir atskiras rato įspaudas. Balos atspindys kuriamas realiu laiku |
| Žingsniai prie vartų | [Boot_L_Snow](../Textures/Footprints/Boot_L_Snow_BC.png), [Boot_R_Snow](../Textures/Footprints/Boot_R_Snow_BC.png) | Vienas kontaktas vienam batui. Priemaiša iš TransferSnow |
| Persikiniai debesys | [T_WinterPeach](../Textures/Atmosphere/Sky/T_WinterPeach.hdr) | Matomas dangus ir atskiras apšvietimo variantas be saulės disko |

## 02 · Purvas, sniegas ir slydimas

![Išstumtas sniegas ir ant jo perneštas purvas](../Concepts/02_Purslai.png)

Ant `Snow_Powder` kloti `Snow_V`, po to `Transfer_Snow` su to paties rato faze. Purve naudoti `Mud_Churn` ir `Mud_V`. Sukantis pereiti į `Drift_Mud`, `Drift_Snow` ir atitinkamą `Transfer_*_Drift`. Įspaudo kraštų kryptis keičiasi pagal slydimo ženklą. Dėmes ant kėbulo ir dangos rinktis iš `Impact_Mud` atlaso, o ore matomus grumstus iš [Meshes](../Meshes) su [Particles](../Textures/Particles) medžiagomis. Kadras rodo norimą judesio įspūdį. Tikrą žymių skaičių ir plotį nustato kiekvieno rato kontaktas.

[Protektoriai ir jų dengiamumas](../Preview/Tracks.jpg) · [Klojimo tvarka](Tracks.md) · [Dalelių dydžiai](Materials.md)

## 03 · Bėgimas per balą

![Nuo bato nusiplaunantis purvas, žingsniai sniege ir vandens purslai](../Concepts/03_Zingsnis.png)

1. Pado žymės sniege yra `Boot_L_Snow` ir `Boot_R_Snow`. Purviną dalį duoda `TransferSnow`.
2. Smūgio vietoje pakyla `T_Puddle_Crown`, sklinda `T_Puddle_Ripple`. Vandens lašeliai yra `Drop_01…04` su `Particles/Drop` medžiagomis.
3. Po vandeniu pasirodo `T_Puddle_Silt`. Jo stiprumas priklauso nuo purvo, kurį šis batas ką tik prarado.
4. Išlipus naudok `Wet` ir silpną `TransferAsphalt`, jei ant pado dar liko purvo. Kitas batas turi atskirą būseną.

[Pėdsakai](../Preview/Footprints.jpg) · [Vandens judėjimo fazės](../Preview/Puddles.jpg) · [Kontaktų laikas ir kanalai](Puddles.md)

## 04 · Šlapias asfaltas

![Išvažiuojantys ratai prie šlapio kelkraščio](../Concepts/04_Asfaltas.png)

`Asphalt_Dry` ir `Asphalt_Thaw` derink su `T_Painted_Salt` lokalia grūdėtumo detale. Rudas `Transfer_Asphalt` išretėja pagal nuvažiuotą atstumą ir nusiplovimą. Vandens plėvelei naudok `Wet_V`, `Wet_Block` ar `Wet_Drift`. Ant pliko asfalto nesukurk neigiamo įspaudo. Beržų artimi šešėliai krinta nuo scenos medžių, tolumoje tinka [šešėlių kaukės](../Textures/Atmosphere/Shadows).

## 05 · Ežeras

![Vakarėjantis miškas, beržai ir atspindys ežere](../Concepts/05_Ezeras.png)

[Beržo žievė](../Textures/Painted/T_Painted_Birch_BC.png) skirta artimam kamienui. `Grass_Winter` maišoma su sniegu ant kranto. `T_WinterPeach` suteikia dangaus toną. Ramiam vandeniui naudok `Lake_Glass` ir scenoje apskaičiuojamą atspindį. `Lake_Breeze` ir `Water_Rain` skirti kitoms oro būsenoms. [Dangaus ir šviesos parametrai](Atmosphere.md)

## 06 · Prie laiptinės

Šis kadras skirtas judesiui ir efektams. Vaido bei Deimio išvaizdai naudok [11 kadrą](../Concepts/11_Susitikimas.png) ir [naują veidų aprašą](Characters.md).

![Judesio lankas, pavieniai lašai, šaltas kvėpavimas ir pado slydimas](../Concepts/06_Laiptine.png)

- Įėjimui naudok `T_Block_Entry`, betono paviršiui `T_Block_Panel`, takeliui `T_Block_Walk`. Kryptingą oranžinę šviesą kurk scenoje. Už aktorių palik gerai įskaitomą sieną.
- Virš rankos trumpam pasirodo `T_Action_Hook_FX`. Šalto oro gūsis yra `Breath`, švarko dulkės yra `Dust`. [Septyni judesio atlasai](Action.md).
- Pavieniai tamsiai raudoni lašai yra `T_Flecks_Glance_FX` ir erdviniai `Drop` variantai. Kontaktui su aplinka naudok [atitinkamą paviršiaus žymę](Blood.md).
- Slėgį po kulnu aprašo [pado žemėlapiai](Footprints.md). Artimiausio bato vandens lankas, bangos ir nuosėdos atitinka 03 kadrą.

## 07 · Ties protektoriumi

![Išspausti kraštai, plona plėvelė, molis ir purus sniegas](../Concepts/07_Protektorius.png)

| Ką matai | Komponentai |
|---|---|
| Gumą, griovelius ir apkrovą | [Rubber_V arba Rubber_Block](Rubber.md) ir tos pačios šeimos [Clay, Tracks](Clay.md) |
| Šoninį vandens lakštą bei plonas nutrūkstančias gijas | [Jet_Fan, Jet_Arc ir Jet_Thread](Jets.md) su T_Jet_Water_FX, T_Jet_Mud_FX |
| Tamsius šlapius ir ochros gabalus | Mud_01…04 su Particles/Mud arba Clay_Clod, tankiam moliui Jet_Rope |
| Baltus kampuotus trupinius | Snow_01…04, Ice_01…04, papildomi [SnowShear ir Powder](WeatherFX.md) |
| Lašus ir tolimą miglą | Drop_01…04, WeatherFX/DropSpin ir WetMist |
| Užtiškusią arką ir žymes nukritus | [Wheel ir Spray](Wheel.md), [Coat/ArchClay](Coat.md) |

Priekinės ir galinės padangos prie skirtingų dangų gali elgtis skirtingai. [Visas sluoksnių eiliškumas ir pirmi centimetrai](Wheel.md) · [Medžiagų grafai](Shaders.md)

## 08 · Šlapias E34

![Mėlynas lakas, stiklo gijos, žibintai, šlapia guma ir purvini slenksčiai](../Concepts/08_E34.png)

| Sritis | Medžiaga ir veiksmas |
|---|---|
| Stogas ir durys | `T_Auto_Midnight` su `T_Coat_PaintBeads`, o apačioje vietinė `ArchClay` ir `Salt`. Judantys šviesos ruožai ateina iš atspindžių |
| Priekinis ir galinis langai | `T_Auto_Windshield`, `HeatedGlass`, vietiniai `GlassBeads`, `RainRills` ir `Wiper` |
| Raudonos prizmės, posūkis ir priekinė optika | `TailLens`, `HeadLens` ir trys esami apšvietimo kanalai |
| Ratlankiai, tarpinės, grotelės | `Alloy`, `Trim`, `Grille`. Išsaugok esamą formą |
| Asfaltas ir dvi šlapios vėžės | `Asphalt_Thaw`, `Wet_V` arba `Wet_Block` ir to paties rašto `Clay_TransferAsphalt`. Galinės vėžės gali persidengti su priekinėmis |

[Esami automobilio medžiagų lizdai](Car.md) · [Aštuonios detalės](Auto.md) · [Šešios dangos](Coat.md) · [UE medžiagų grafai](Shaders.md)

## 09 · Daugiabučio išorė

[Spalvų ir senėjimo pavyzdys](../Concepts/09_Fasadas.png) · [Tikras dviejų tekstūrų išdėstymas](../Preview/Front.jpg)

Fasadą dėk pagal [išmatuotą UV0](FacadeUV.md). Išlaikyk penkis aukštus, aštuonis balkonus ir visas stiklo sritis. Piešinyje aukštų ir balkonų skaičius skiriasi. Stiklo spalva peržiūroje užpildo skaidrias vietas. Žaidime ten matosi esamas stiklas ir kambariai.

## 10 · Stogai ir vartai

[Garažų eilė iš viršaus](../Concepts/10_Stogai.png) · [Šešeri vartai](Gates.md) · [Stogo dangos](Roof.md) · [Kraštų skarda](Coping.md) · [Modelių matmenys](GarageUV.md)

Ant lopų ir ties užlaidomis keisk balų bei sniego svorį pagal stogo FX. Stogo šonų atlasą imk atskirai. Vartų priedus galima surinkti iš [furnitūros atlaso](Fittings.md) virš [švarios ar atsilupusios skardos](Sheet.md).

## 11 · Susitikimas

[Vaidas ir Deimis](../Concepts/11_Susitikimas.png) · [Vaido portretas](../Characters/Art/VaidasV2_Portretas.png) · [Veidų prijungimas](Characters.md) · [Vaido galvos modelis](Sculpt.md)

Išlaikyk žaidimo aprangą. Šaltas kvėpavimas iš Action grupės apšviečiamas nuo laiptinės. Akinių lęšiai turi palikti vyzdžius matomus, o kepurės snapelio šešėlis turi keistis pasukus galvą.

## Pagal kadrus sukurtos penkios spalvų tekstūros

![Penkių paviršių spalva, normalės, ORM, aukštis ir FX](../Preview/Painted.jpg)

Stulpeliai iš kairės yra vartai, mūras, balkonas, beržas ir asfaltas. Eilutės nuo viršaus yra spalva, normalė, ORM, aukštis ir FX.

Šie `Textures/Painted` spalvų žemėlapiai iš atitinkamų kadrų atkurti kaip atskiros medžiagos naudojant „ImageGen“. Pagal jų kontūrus, spalvas, konstrukcijos geometriją ir faktūrą procedūriškai apskaičiuoti suderinti N, ORM, H ir FX kanalai. Reljefas yra meninė aproksimacija. Tai pavieniai motyvai, tad saugiausia naudoti `Clamp` arba įmaišyti vietine kauke. Ištisinėms sienoms ir keliams yra kartojami procedūriniai variantai. Šaltiniai yra 1254 × 1254. Visuose penkiuose vienos medžiagos žemėlapiuose pasirink vienodą „Stretch to Power of Two“ režimą, be papildomos paraštės.

| Motyvas | Pradinis plotas | H formulė mm | FX.R | FX.G | FX.B |
|---|---|---|---|---|---|
| Gate | 3,072 × 2,304 m | (H − 0,5) × 46 | Dažai | Furnitūra | Rūdys |
| Brick | 2,08 × 1,785 m | (H − 0,5) × 17 | Siūlės | Šiltos plytos | Šviesios plytos |
| Loggia | 3,20 × 2,82 m | (H − 0,5) × 42 | Stiklas | Parapetas | Rūdys |
| Birch | 0,89 × 1,25 m | (H − 0,5) × 12 | Tamsi žievė | Atsilupimai | Šviesi žievė |
| Salt | 2,00 × 2,00 m | (H − 0,5) × 12 | Įtrūkimai | Akmenukai | Ochros intarpai |

Stiklą ir metalinę furnitūrą artimame plane galima atskirti pagal kaukes. Ant didelių plotų naudok saikingą normalės stiprumą, kad nesidubliuotų pieštos linijos. Spalvų tekstūroje jau nupieštų detalių nekartok papildomu kontūru.
