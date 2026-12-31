# 20 „Unreal Engine 5.9“ medžiagų grafų

[UE5.9/Content/ZiemosKiemai](../UE5.9/Content/ZiemosKiemai) yra atskiras redaktoriaus turinys. Aplanke `Materials` yra 20 redaguojamų paviršiaus medžiagų. Aplanke `Textures` yra 64 jų naudojamos tekstūros UE formatu. Šių 64 tekstūrų šaltiniai jau įtraukti į 761 tekstūros biblioteką. [UE failų kontrolinės sumos](../UE5.9/assets.json).

## Perkėlimas

1. Naudok atskirą vietinę „Project1995“ darbo kopiją su UE 5.9. Uždaryk jos redaktorių. Įsitikink, kad `Content/ZiemosKiemai` dar nėra. Jei šis kelias užimtas, darbui sukurk naują tuščią tos pačios versijos bandomąjį projektą ir per jį patikrink turinį. Esamų failų neperrašyk.
2. Visą `UE5.9/Content/ZiemosKiemai` aplanką įkelk į bandymų projekto `Content`. Tikėtinas kelias yra `Content/ZiemosKiemai/Materials/M_ZK_WetPaint.uasset`. Išsaugok abu poaplankius ir jų struktūrą. Nuorodos prasideda `/Game/ZiemosKiemai/`.
3. Paleisk redaktorių su įjungtu atvaizdavimu. Atidaryk medžiagas, sulauk kompiliavimo, peržiūrėk „Output Log“ ir „Platform Stats“. Pakartok tikslinėje platformoje. Pradėk nuo šlapio lako ant lenkto paviršiaus ir vieno vandens lašo. Jei versijos skiriasi, pirmiau atidaryk suderinamame atskirame projekte. Šaltinių PNG ir kanalų formulės leidžia atkurti reikalingus sluoksnius.
4. Pagal [importo lentelę](Importas.md) į `/Game/ZiemosKiemai/Textures/<grupė>` importuok trūkstamus šaltinius. Sutikrink pavadinimus ir praleisk jau esančius. Pakartotiniam importui pasirink atitinkamo pavadinimo PNG iš pirminio katalogo `Textures`. Modelius iš `Meshes` importuok atskirai kaip „Static Mesh“.
5. Kurk vaikinius medžiagų egzempliorius per „Create Material Instance“. Dalelių medžiagas galima priskirti „Niagara Mesh Renderer“. Automobilio grafai rodo atskirų paviršių efektą. Kėbulo ir ratų UV yra bendri su kitomis detalėmis, todėl prieš įmaišant medžiagą išskirk vietines kaukes. [Esamų lizdų ir parametrų lentelė](Car.md).

## Garažų mūras

`M_ZK_Masonry` turi keturis tekstūrų parametrus ir atskirus keramikos, skiedinio, apnašų bei drėgmės valdiklius. Numatytasis variantas `Salmon` skirtas nedideliam sienos fragmentui. [Du kartojami 4K variantai](Facade.md) naudoja tą patį grafą. Naudok `Baltic` arba `Reclaimed` spalvą, normalę, ORM ir FX kartu. Aukščio žemėlapis pridedamas kaip atskiras šaltinis.

## Vartai, stogai ir daugiabučiai

Trijų grafų pradinis `Tile` yra 1, `Relief` – 0,87. Kiekvienam variantui kartu keisk jo BC, N, ORM ir FX. 16 bitų aukštį gali prijungti papildomai.

| Grafas | Pradinis variantas | Naudojimas |
|---|---|---|
| `M_ZK_Gates` | `Pine` | Visos angos vaizdas su dviem varčiomis. Pagal [esamas UV0](GarageUV.md) apskaičiuok vietines vartų koordinates. `PaintTint`, `RustTint` ir `FittingsTint` valdo atskirus atspalvius. Sausam orui nustatyk `Rain = 0`. [Visi šeši variantai](Gates.md) |
| `M_ZK_Roof` | `Felt` | Vienas pakartojimas dengia 3,60 m. `Puddles` pradžia 0,75, `Snow` – 0. `SmoothWater` sušvelnina balų normalę. `TarTint` keičia mastikos atspalvį. [Dangos ir kaukės](Roof.md) |
| `M_ZK_Front` | `Courtyard` | Atskira fasado peržiūra su „Masked“ iškirpimu. Keisk `WallTint`, `FrameTint`, `BalconyTint` ir `Dryness`. [Abiejų variantų peržiūra](../Preview/Front.jpg) |

**Neskirk `M_ZK_Front` tiesiogiai daugiabučiui.** Peržiūros grafas iškerpa stiklą formule `BC.a × (1 − FX.b)`. Žaidime šį svorį naudok tik išorės sluoksniui maišyti esamos medžiagos kopijoje. Išsaugok originalų stiklą, patalpas ir langų apšvietimą pagal [fasado UV0 ir langų apsaugos aprašą](FacadeUV.md).

## Kėbulas ir optika

![Medžiagų žemėlapių apšvietimo bandymas](../Preview/Auto.jpg)

| Medžiaga | Paruošta grafuose | Ką valdyti |
|---|---|---|
| `M_ZK_Lacquer` | „Clear Coat“, metalo dalelės, paviršiaus normalės ir antras lako šiurkštumas | `Tile`, `Tint`, `FlakeLift`, `Clearcoat`, `CoatBlur` |
| `M_ZK_WetPaint` | Dažai su atskiru lašų masteliu, perskaičiuota normale, molio skaidrumu ir blėstančiu laku po purvu | `PaintTile`, `BeadTile`, `Rain`, `Dirt`, `PaintTint`, `BeadBlur`. Arka naudoja vietines UV0 |
| `M_ZK_Glass` | Priekinio lango šviesos pralaidumas, vandens ruožai ir Fresnel kraštai | `GlassDensity`, `Frost`, `Rim` |
| `M_ZK_RearGlass` | Galinis stiklas su šildymo gijomis ir vietiniu rasojimu | Tie patys trys parametrai. Patikrink matomumą pro saloną |
| `M_ZK_HeadLamp` | Prizminė optika, atskirai valdomi trys šviečiantys plotai | `LowBeam`, `HighBeam`, `Indicator` |
| `M_ZK_TailLamp` | Raudonas, baltas ir gintarinis šviesos segmentai | `Stop`, `Reverse`, `Indicator`. Pradinės reikšmės skirtos medžiagos peržiūrai |
| `M_ZK_Rim` | Aliuminio mikronormalės, metalas ir įdubos | `Tint`, `Tile`, `RoughnessGain`. Derink su ratlankio geometrija |
| `M_ZK_Tread` | Protektoriaus blokai su purvu grioveliuose ir atskiru drėgmės sluoksniu | `MudRetention`, `WetClay`, `Water`, `FilmRoughness`. Pradinis V raštas. Kitam raštui vienu metu keisk visus 4 tekstūros parametrus |

[Dažų ir optikos kanalai](Auto.md) · [Lašų, druskos ir molio sluoksniai](Coat.md) · [Gumos derinimas prie provėžų](Rubber.md)

## Tūrinės dalelės ir čiurkšlės

![Čiurkšlių formos, jų paviršiai ir kaukės](../Preview/Jets.jpg)

| Medžiaga | Modelis | Elgesys |
|---|---|---|
| `M_ZK_ClayClod` | Mud_01…04 | Šilta klostėta molio faktūra. `Ink` pritemdo pakraštį, `Wetness` ir `WetRoughness` valdo drėgmę |
| `M_ZK_MudClod` | Mud_01…04 | Tamsus purus purvas su tais pačiais valdikliais |
| `M_ZK_SnowClump` | Snow_01…04 | Šaltas kontūras ir „Subsurface“. Reguliuok `ScatterTint`, `Density`, `Ink` |
| `M_ZK_WaterDrop` | Drop_01…04 | Skaidrus tūris su paviršiaus normale, kampiniu atspindžiu, lūžiu ir kintančiu dengiamumu |
| `M_ZK_WaterFan` | Jet_Fan ar Jet_Arc | Permatoma plėvelė. `Rip` praplėšia plonas dalis, `Thickness` stiprina tankesnes, `Foam` nuspalvina briaunas |
| `M_ZK_MudThread` | Jet_Thread | Besitraukianti tamsi gija. `Rip` didink per gyvavimo laiką |
| `M_ZK_ClayRope` | Jet_Rope | Klampus molis. `Rip` didink lėčiau, `Grains` valdo faktūros mastelį |
| `M_ZK_SlushFan` | Jet_Fan | Plėšyta sniego ir pliurzės briauna. `Damp` valdo šiurkštumo daugiklį |

Vandens medžiagose `IOR` pradžia 1,333. Tikrink, ar artimame plane prie ekrano kraštų neatsiranda pašalinio vaizdo. Jei jis atsiranda, artink `IOR` prie 1 ir pirmiausia išlaikyk paviršiaus atspindį. `BodyAlpha` ir `RimStrength` valdo permatomo vidurio bei briaunos kontrastą. Smarkiai persidengiančioms smulkioms dalelėms sukurk lengvesnį variantą be lūžio. Silpnesnei įrangai matuok permatomų sluoksnių kainą.

Didesnėms čiurkšlėms pirmiausia patikrink UV kryptį. Parametrus keisk per grafikos išteklių egzempliorius ir „Niagara“ susiejimus. Vienas visoms dalelėms bendras parametras negali tiksliai aprašyti skirtingų lašų amžiaus. Individualiam plyšimui grafikos kopijoje susiek `Rip` su dalelės amžiumi per medžiagos dinaminius parametrus. [Geometrija ir judesys](Jets.md) · [Viso kadro sluoksniai](Wheel.md)

## Patikros ribos

UE 5.9 redaktoriuje patikrinome 20 grafų, 444 mazgus, 77 tekstūrų parametrų nuorodas ir 108 sujungtus medžiagų išvadus. Grafus atidarėme atskirame projekte su 64 jiems reikalingomis tekstūromis. Naudotas „NullRHI“. Kompiuteryje nebuvo „Metal“ kompiliatoriaus. Galutinių šešėliuoklių, atvaizdavimo, automobilio UV, „Niagara“ judėjimo ir spartos patikra lieka kūrėjo bandymų kopijai. Peržiūrose matyti žemėlapių apšvietimo pavyzdžiai ir modelių forma.
