# Vaido ir Deimio veidai

Pagrindinio veikėjo bruožų atskaita yra [Vaido portretas](../Characters/Art/VaidasV2_Portretas.png). Rakursams naudok portretus [Vaidas](../Characters/Art/VaidasV2.png) ir [Deimis](../Characters/Art/Deimis.png). [Susitikimas](../Concepts/11_Susitikimas.png) rodo, kaip abu veikėjai turėtų atrodyti toje pačioje scenoje. Ankstesnė [06_Laiptine](../Concepts/06_Laiptine.png) iliustruoja veiksmo efektus. Veidų bruožus lygink su naujais portretais.

Žaidimo modeliams paruošti du atskiri spalvos sluoksniai. Kiekvienas pritaikytas konkretaus modelio pirmojo UV kanalo saloms. Naudok lentelės dešinėje esantį PNG. Kairėje pateikti 1254 × 1254 px piešiniai yra spalvos ir bruožų šaltiniai.

| Piešinio šaltinis | Žaidimo modelis | 4096 × 4096 RGBA sluoksnis |
|---|---|---|
| [VaidasV2_Albedo](../Characters/Art/VaidasV2_Albedo.png) | `SK_VaidasV2` | [T_Faces_VaidasV2_Color](../Textures/Faces/T_Faces_VaidasV2_Color.png) |
| [Deimis_Albedo](../Characters/Art/Deimis_Albedo.png) | `SK_Deimis` | [T_Faces_Deimis_Color](../Textures/Faces/T_Faces_Deimis_Color.png) |

**Galvos medžiagos lizde 1 sumaišyk esamą spalvą su tinkamu RGBA sluoksniu pagal jo alfa kanalą.** Tiesiogiai priskyrus visą portretą parametrui `Tex`, veido bruožai patektų ant kitų galvos dalių. Modelių UV0 salos pasuktos, o kai kurių ribos kerta net akių vokus.

## Patikrinti modeliai ir medžiagos

Išmatuota pagal [„Project1995“ versiją 6993b473](https://github.com/kiprasmorkyte-debug/Project1995/tree/6993b473dde449ba8fff96eaad0380cb054f8e1c). Žemiau išvardyti keliai prasideda `/Game/Project1995/`. Abu skeletiniai modeliai turi po du medžiagų lizdus ir neturi įrašytų `Morph Target` formų.

| Savybė | Vaidas | Deimis |
|---|---|---|
| Modelio kelias | `Characters/VaidasV2/SK_VaidasV2` | `Characters/Deimis/SK_Deimis` |
| Kūnas, indeksas 0 | `M_Body` | `Body` |
| Galva, indeksas 1 | `M_Head` | `Head` |
| LOD0 trikampiai, iš jų galvos lizde | 90 000 / 4 141 | 30 000 / 5 585 |
| Anime medžiagos egzempliorius | `Art/Anime/MI_KA_VaidasV2_Head` | `Art/Anime/MI_KA_Deimis_Head` |
| Anime spalva | `Art/Anime/T_VaidasV2_Head` | `Art/Anime/T_Deimis_Head` |

Abu anime egzemplioriai remiasi `Art/Anime/M_KA_Zmogus` su `Subsurface` apšvietimu ir `MPC_Anime`. Jų 2048 × 2048 spalvos tekstūros naudoja sRGB ir BC7. Pačių modelių numatytosios medžiagos `Characters/VaidasV2/M_Head` ir `Characters/Deimis/M_Head` naudoja `Default Lit`, `MPC_P95_World` ir to paties pavadinimo tekstūras veikėjo aplanke. Abiem atvejais tekstūros parametras yra `Tex`. Tikrink visą ištekliaus kelią.

- **Žaidėjas.** `Blueprints/Core/BP_P95GameMode_KA` nurodo `Blueprints/Player/BP_P95Player_KA`. Susijusiame `BP_P95Player_KV` yra nuoroda į `SK_VaidasV2`. Anime žaidėjo ištekliuose rasti `Veidas`, `Kunas` ir dinaminių medžiagų naudojimo požymiai. Kuri galvos medžiaga aktyvi po veikėjo sukūrimo, tikrink veikiančio egzemplioriaus komponente.
- **Deimis.** Žemėlapyje `Maps/L_P95_KvartalasAnime` yra nuorodos į `Blueprints/World/BP_KA_Priesas`, `SK_Deimis` ir Deimio anime medžiagas. Vien klasės pavadinimo neužtenka. Atsirink komponentą pagal tikrą modelį ir lizdo pavadinimą. Išlaikyk esamą kontūrą, medžiagų perjungimą ir dinaminius parametrus.

## Prijungimas prie medžiagos kopijos

1. Bandomojoje scenoje patikrink matomą `SkeletalMeshComponent`, jo `GetMaterial(1)` rezultatą ir pirminę medžiagą. Jei naudojamas dinaminis egzempliorius, užsirašyk jo parametrus ir įsitikink, kad po inicializavimo lieka tas pats priskyrimas. Bandomajai kopijai išsaugok originalų `Tex` ir visus ankstesnius parametrų pavadinimus.
2. Naują PNG importuok kaip įprastą spalvos tekstūrą. Įjunk sRGB, išlaikyk alfa kanalą, abiem ašimis parink `Clamp`. Pirmam patikrinimui naudok BC7 su mažesnėmis raiškomis. RGB yra spalva, A yra tiesinis pakeitimo svoris. Juoda A reikšmė palieka pirminę išvaizdą, balta ją pakeičia. Kraštai pereina palaipsniui.
3. Prie aktyvios medžiagos kopijos pridėk `Texture Sample Parameter 2D` su nauju parametru `FaceOverlay` ir skaliarą `FaceStrength`. Abu pavadinimai siūlomi naujam sluoksniui. Imk tą patį `TextureCoordinate[0]` be poslinkio, sukimo, papildomo vertimo ar kartojimo. Spalvas maišyk tiesinėje erdvėje po sRGB iškodavimo.

```text
Weight    = saturate(FaceStrength) * FaceOverlay.a
FaceColor = lerp(Tex.rgb, FaceOverlay.rgb, Weight)
```

4. `FaceColor` perduok į tas pačias šakas, kurios iki tol naudojo pradinę odos spalvą. `M_KA_Zmogus` odą atpažįsta pagal šviesį ir RGB kanalų santykius. Išsaugok esamą atspalvį, šviesos sklaidą odoje, kontūro pašviesinimą, šešėlius bei laikinus efektus. Palik visos medžiagos nepermatomumą ir pirminio `Tex` alfa kanalą. Sluoksnio A naudok tik maišymui. Kūno lizdo 0 nekeisk.
5. Pirmiausia nustatyk `FaceStrength = 0` ir sulygink su originalu. Tada pereik prie 1. Mažas tarpinis svoris gali parodyti dvejus antakius ar dvigubą burnos kontūrą. Ryškumą derink per šviesą ir odos atspalvį, kai bruožai jau sutampa.

## Patikra ir ribos

Veido piešiniai pagal akių, nosies, lūpų ir žandikaulio atramos taškus suprojektuoti į UE 5.9 eksportuotus LOD0 galvos trikampius. UV0 saloms pridėta iki 8 px kraštų atsarga. Skaidrumas ties smilkiniais ir žandikauliu leidžia išlikti esamiems plaukams, ausims, kepurei bei kaklui. 4096 px yra atlaso raiška. Veido piešinio detalumą lemia ir 1254 px šaltinis, ir plotas, kurį jam skiria UV salos.

Abu galutiniai PNG atskirai patikrinti ant modelių iš priekio ir pasukus +35° bei −42°. 1024 × 1024 kontrolinio vaizdo centrinėje 315 × 283 px srityje visi 89 145 kiekvieno veikėjo taškai turėjo pilną alfa reikšmę. Akių, nosies ir burnos srityse skaidrių plyšių nerasta. Šis bandymas atliktas atskirame geometrijos patikros įrankyje. Žaidimo failai, „Blueprint“ grafai ir animacijos nepakeisti.

Žaidimo redaktoriuje dar patikrink šonines šviesas, dieną, prieblandą ir ugnies apšvietimą. Atsitrauk nuo artimo plano iki įprasto žaidimo atstumo ir stebėk UV siūles, modelio detalumo lygių (LOD) kaitą, plonus antakius bei barzdos pakraščius. Profilyje ties smilkiniais gali matytis odos tono skirtumas. Jei pačiame žaidime pakeistas modelis ar UV0 išdėstymas, pirmiausia pakartok sutapimo patikrą. Spalvos sluoksnis nekeičia nosies, žandikaulio, plaukų ar kepurės geometrijos.

[Kepurė](Cap.md) · [Akiniai](Glasses.md) · [Atskiras 3D galvos modelis](Sculpt.md)
