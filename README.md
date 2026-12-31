# Žiemos kiemai

„Project1995“ · Panevėžys · „Unreal Engine 5.9“

[**Užduotis „Claude Code“**](CLAUDE_CODE.md) · [Grynas tekstas](https://raw.githubusercontent.com/mny-Aii/ziemos-kiemai/main/CLAUDE_CODE.md) · [Vaido 3D galva](Docs/Sculpt.md) · [Veikėjų veidai](Docs/Characters.md) · [Vartai](Docs/Gates.md) · [Stogai](Docs/Roof.md) · [Fasadai](Docs/FacadeUV.md) · [Kadrai ir jų komponentai](Docs/Components.md) · [Importas](Docs/Importas.md) · [Failų sąrašas](manifest.json)

![Lietus ant mėlyno E34, molis ir plona vandens vėduoklė](Concepts/08_E34.png)

Atskira grafikos biblioteka pagal žaidimo vaizdus ir veikėjų portretus. **Aplanke „Textures“ yra 761 failas, įskaitant 157 suderintus PBR rinkinius.** Pridėta 20 „Unreal“ medžiagų grafų, 20 dalelių modelių, 11 koncepcinių kadrų ir atskiras veikėjų rinkinys. Žaidimo kodas ir jo „Blueprint“ logika nepakeisti. Atnaujinta [integracijos užduotis](CLAUDE_CODE.md) apima trūkstamų fizikos ryšių kūrimą, veikėjų mimiką, kūno animacijas ir patikrą žaidžiamoje projekto kopijoje. Šioje bibliotekoje pateikti modeliai dar yra statiniai.

## Perduoti kūrėjui

1. Atsisiųsk ir išskleisk visą rinkinį. Palik `UE5.9`, `Textures`, `Meshes`, `Characters`, `Docs`, `Preview`, `Concepts` ir `manifest.json` kartu.
2. Vietinėje „Claude Code“ sesijoje nurodyk grafikos bibliotekos ir pilnos „Project1995“ darbo kopijos vietas. Duok užduotį iš [CLAUDE_CODE.md](CLAUDE_CODE.md).
3. Palygink vaizdą su [koncepciniais kadrais](Docs/Components.md). Pradėk nuo automobilio prie garažų, rato ant molio ir vieno žingsnio baloje. Kiekvieną patvirtintą efektą patikrink iš kelių kameros kampų.

## Vaidas ir Deimis

[Vaido portretas](Characters/Art/VaidasV2_Portretas.png) · [Vaido rakursai](Characters/Art/VaidasV2.png) · [Deimio rakursai](Characters/Art/Deimis.png) · [Susitikimas prie laiptinės](Concepts/11_Susitikimas.png)

![Abu veikėjai prie laiptinės, koncepcinis kadras](Concepts/11_Susitikimas.png)

**Esamiems žaidimo modeliams** skirti du [4K veido sluoksniai](Docs/Characters.md). **Artimam planui** paruoštas atskiras [3D galvos etalonas](Characters/Sculpt/VaidasV2.glb) ir lengvesnis [OBJ variantas](Docs/Sculpt.md). Jie turi skirtingas išklotines nei žaidimo veikėjas. Pridėta [kepurė su siuviniu](Docs/Cap.md), [rėmeliai ir lęšiai](Docs/Glasses.md).

![Į Blender grąžintas GLB iš dviejų kampų](Preview/VaidasV2_3D.png)

## Rinkinio turinys

| Ištekliai | Failai | Kam skirti |
|---|---:|---|
| [Painted](Textures/Painted) | 25 | Pagal kadrus atkurtų vartų, mūro, balkono, žievės ir asfalto spalva, normalės, ORM, aukštis ir FX |
| [Garages](Textures/Garages) | 40 | Šeši vartų variantai, trys mūro variantai ir keturių juostų apdailos atlasas |
| [Masonry](Docs/Masonry.md) | 10 | Du kartojami 4K mūro variantai su įdubusiomis siūlėmis, nuskilimais ir smulkiomis keramikos poromis |
| [Facade](Docs/Facade.md) | 5 | Fotorealistinis pavienis mūro fragmentas prie vartų, su siūlių, įgeriamumo ir apnašų kaukėmis |
| [Gates](Docs/Gates.md) | 36 | Šeši 4K variantai su spynomis, vyriais, rūdimis ir atskiromis detalių kaukėmis |
| [Sheet](Docs/Sheet.md) ir [Fittings](Docs/Fittings.md) | 15 | Dvi skardos ir 23 furnitūros sritys atskiroms dalims |
| [Roof](Docs/Roof.md) ir [Coping](Docs/Coping.md) | 15 | Dvi stogo dangos ir stogo briaunų atlasas |
| [Front](Docs/FacadeUV.md) | 10 | Du penkiaaukščio 4K išorės sluoksniai, apsaugoti 110 stiklo fragmentų |
| [Exterior](Docs/Exterior.md), [Frames](Docs/Frames.md) ir [Parapet](Docs/Parapet.md) | 25 | Betonas, cokolis, langų rėmai, balkonų skydai ir turėklai |
| [Faces](Docs/Characters.md) | 3 | Du UV0 sluoksniai ir atskiras tigro siuvinys su alfa kanalu |
| [Characters](Characters/assets.json) | 14 | Atskiras veikėjų rinkinys su GLB, keturiais OBJ, medžiagomis, spalvų šaltiniais ir portretais |
| [Blocks](Textures/Blocks) | 24 | Daugiabučio plokštės, balkonai, langai, laiptinės durys ir šaligatvis |
| [Ground](Textures/Ground) | 41 | Aštuonios 2K žemės dangos su FX kaukėmis ir procedūrinis triukšmas |
| [Tracks](Textures/Tracks) | 79 | 19 vieno rato žymių rinkinių, tarp jų purvo pernaša, slydimas ir šlapi takai |
| [Footprints](Textures/Footprints) | 96 | 24 žieminio bato ir sportbačio pėdsakų rinkiniai kairiajai bei dešiniajai pėdai |
| [Puddles](Textures/Puddles) | 15 | Trys 16 kadrų atlasų rinkiniai bangoms, vandens vainikui ir nusiplaunančiam purvui |
| [Particles](Textures/Particles) | 24 | Sniegas, purvas, ledas, lašai ir 32 skirtingi smūgio pėdsakai |
| [Water](Textures/Water) | 12 | Veidrodinis ežeras, vėjo bangos ir lietus |
| [Atmosphere](Textures/Atmosphere) | 14 | Šešios 4K HDR panoramos, keturios šešėlių ir AO kaukės bei keturios LUT |
| [Auto](Docs/Auto.md) | 40 | Dažai, stiklai, žibintai, ratlankis, grotelės ir apdaila |
| [Coat](Docs/Coat.md) | 30 | Lietaus lašai, srovelės, valytuvo zona, druska ir molis ant arkų |
| [Rubber](Docs/Rubber.md) | 10 | Dviejų rūšių padangų protektoriai, atitinkantys įspaudus |
| [Clay](Docs/Clay.md) | 44 | Šlapias molis, grumstai, guminio protektoriaus įspaudai, šoninis slydimas, pernaša |
| [Jets](Docs/Jets.md) | 4 | Trūkinėjančios vandens, molio, purvo ir pliurzės čiurkšlių kaukės |
| [WeatherFX](Docs/WeatherFX.md) | 6 | Šešios 16 kadrų šoninio išmetimo ir smulkių purslų sekos |
| [Wheel](Docs/Wheel.md) | 40 | Aštuonios nusėdusių medžiagų žymės ant arkos, slenksčio ir kelio |
| [Spray](Textures/Spray) | 4 | 64 nepriklausomi lašų, molio, purvo ir sniego raštai |
| [Action](Docs/Action.md) | 7 | Judesio potėpiai, dulkės, šalto oro garai ir slydimas ant pakopos |
| [Blood](Docs/Blood.md) | 80 | 16 kraujo dėmių ir nubėgimų rinkinių skirtingiems paviršiams |
| [Flecks](Textures/Flecks) | 7 | Penkios 16 kadrų sekos ir 32 pavienės lašų bei dėmių formos |
| [Meshes](Meshes) | 20 OBJ | 16 sniego, ledo, purvo bei vandens modelių ir 4 uždaros 3D čiurkšlių formos |
| [UE 5.9](Docs/Shaders.md) | 20 grafų | Automobilio, dalelių ir pastatų medžiagos. Jų naudojamos tekstūros į 761 įskaičiuotos vieną kartą |

## Automobilis ir slydimas

[Žaidimo E34 medžiagų lizdai](Docs/Car.md) · [Medžiagų grafai](Docs/Shaders.md) · [Kontakto pradžia ir išmetimas](Docs/Wheel.md)

![Momentas, kai iš po rato išlekia molis ir plona vandens srovė](Concepts/07_Protektorius.png)

| Kėbulo ir optikos paviršiai | Lietus ir apnašos |
|---|---|
| ![Automobilio detalės](Preview/Auto.jpg) | ![Lakas, vanduo, druska ir molis](Preview/Coat.jpg) |
| ![Protektoriai](Preview/Rubber.jpg) | ![Molis](Preview/Clay.jpg) |
| ![3D čiurkšlės](Preview/Jets.jpg) | ![Sniego ir purvo smulkiosios dalelės](Preview/WeatherFX.jpg) |

## Garažai ir daugiabučiai

[12 angų UV0 ir stogo matmenys](Docs/GarageUV.md) · [Vartai ir spynos](Docs/Gates.md) · [Stogo danga](Docs/Roof.md) · [Tik daugiabučio išorė](Docs/FacadeUV.md)

![Visi šeši vartai ir spynų detalės](Preview/Gates.jpg)

![Garažų eilė su stogo danga, koncepcinis kadras](Concepts/10_Stogai.png)

![Abu fasadai ir detalės iš arti. Mėlyna spalva žymi apsaugotą stiklą](Preview/Front.jpg)

[Du 4K mūro variantai ir atskiras artimo plano fragmentas](Docs/Facade.md) · [M_ZK_Masonry medžiagos nustatymai](Docs/Shaders.md)

![Naujas šviesus ir senas mūras su iškarpomis](Preview/Masonry.jpg)

![Vakarėjantis garažų kiemas](Concepts/01_Kiemas.png)

| [Garažai](Docs/Garages.md) | [Daugiabučiai](Docs/Blocks.md) |
|---|---|
| ![Vartai ir mūras](Preview/Garages.jpg) | ![Fasado dalys](Preview/Blocks.jpg) |

[Paviršiai ir apšvietimas](Docs/Materials.md) · [Dangus, AO ir šešėliai](Docs/Atmosphere.md) · [Penki piešti komponentai](Preview/Painted.jpg)

![Žemės dangos](Preview/Ground.jpg)

### Vieno rato provėžos

[Žemėlapiai, pernešamas purvas ir šlapios žymės](Docs/Tracks.md). Peržiūroje parodyta 16 iš 19 variantų. Dar trys skirti išvažiavimui iš balos.

![Sniego ir purvo provėžos, slydimas ir pernaša](Preview/Tracks.jpg)

### Žingsniai ir balos

[Pado kryptis, gylis ir pernaša](Docs/Footprints.md) · [Bangų trukmė, purslai ir nuosėdos](Docs/Puddles.md)

![Batų atspaudai](Preview/Footprints.jpg)

![Vandens paviršiaus ir purvo sluoksniai](Preview/Puddles.jpg)

## Prie laiptinės

06 kadras rodo judesį ir efektus. Veidams naudok [11 kadrą](Concepts/11_Susitikimas.png) ir [veikėjų lapus](Docs/Characters.md).

[Smūgis ir blokas](Docs/Blood.md) · [Judesio ir kvėpavimo efektai](Docs/Action.md) · [Dėmės, lašai ir pernaša](Preview/Blood.jpg)

![Artimas veiksmo kadras prie laiptinės](Concepts/06_Laiptine.png)

## Ką patikrinome

Atskiruose UE 5.9 bandymų projektuose importavome ir pakartotinai nuskaitėme 761 tekstūrą bei 20 dalelių OBJ. Papildomai patikrinome keturis veikėjų OBJ ir du naujai galvai skirtus PNG. Atidarėme 20 medžiagų grafų ir patikrinome 444 mazgus, 77 tekstūrų nuorodas bei 108 išvadų jungtis. Tikrinta failų struktūra, kontrolinės sumos, 16 bitų aukščio žemėlapiai, normalių ilgiai ir uždara 20 dalelių modelių geometrija. Bandyta be atvaizdavimo. Tikro žaidimo scenoje medžiagų grafai ir kontaktų efektai dar nesujungti.

[„ImageGen“ užklausos](Docs/ImageGen.md) dokumentuoja vienuolika kadrų, papildomus paviršių motyvus ir veikėjų piešinius. [Kiemo](Preview/Kiemas.jpg), [sniego](Preview/Sniegas.jpg), [asfalto](Preview/Asfaltas.jpg) ir [ežero](Preview/Ezeras.jpg) techniniai pavyzdžiai gauti atskiroje „Godot“ bandymų scenoje. Jie rodo dalį tekstūrų ant 3D geometrijos. Nei šie pavyzdžiai, nei koncepcijų kadrai nėra „Project1995“ žaidimo ekrano vaizdai.
