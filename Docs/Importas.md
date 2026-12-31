# Importas į „Unreal Engine 5.9“

Pirmiausia skaityk [UE medžiagų grafų diegimo tvarką](Shaders.md). Tekstūrų šaltiniai yra `Textures`, dalelių modeliai – `Meshes`. [Kepurę](Cap.md) importuok atskirai iš `Characters/Accessories/VaidasV2`. `Concepts` ir `Preview` skirti žmonėms. `manifest.json` nurodo originalius kelius, raiškas, formatus, trikampių skaičius ir SHA-256 kontrolines sumas. Importuok per įprastas projekto „Unreal Editor“ priemones. Neperrašyk esamų objektų. Pavadinimus bei grupes išsaugok.

| Failai | Nustatymai |
|---|---|
| `_BC` | „Default“, sRGB įjungta, „Compress Without Alpha“ išjungta. A saugo tiesinę dengiamumo kaukę ten, kur ji naudojama |
| `Faces/*_Color` | sRGB įjungta, „Compress Without Alpha“ išjungta. Abiem ašimis „Clamp“. Veidų alfa maišo naują spalvą su originalia, o tigro alfa iškerpa tik siuvinį. Tigro tekstūrai parink „Stretch to Power of Two“ |
| `_N` | „Normalmap“, sRGB išjungta, „Flip Green Channel“ išjungta |
| `_ORM` | „Masks“, sRGB išjungta. R → AO, G → Roughness, B → Metallic |
| `_H` | 16 bitų pilkumo PNG, „Grayscale“, sRGB išjungta. Skaityk R. Patikrink tikslumą tikslinėje platformoje |
| `_FX`, `Noise_MacroBrush` | „Masks“, sRGB išjungta. Kiekvienos grupės kanalai aprašyti atskirai |
| `_AO`, `_Shadow` | „Grayscale“, sRGB išjungta, „Clamp“. Balta kaukė reiškia didžiausią užtemdymą |
| `.hdr` | „TextureCube“, HDR, tiesinės spalvos. Nekoreguok kaip 8 bitų paveikslo |
| `_LUT` | 256 × 16, „ColorLookupTable“, be mip, be sRGB, nesuglaudintas RGBA8, „Clamp“ |

**UV taisyklės.** Provėžoms „Clamp“ U ir „Wrap“ V. Avalynei, smūgių atlasams, balų atlasams, vartams, `Painted`, atskiriems balkonams, langams bei durims „Clamp“ abiem kryptimis. Procedūriniam gruntui, vandeniui, trinkelių bei mūro medžiagoms „Wrap“. Vartų, apdailos ir daugiabučių motyvams patikrink tikslią UV aprėptį atskiruose aprašuose. `Painted` kanalams vienodai taikyk „Stretch to Power of Two“. Išsaugok pradinį failą ir mastelį.

| Nauji katalogai | Adresavimas ir mastelis |
|---|---|
| Gates, Fittings | Abiem ašimis „Clamp“. [Vartai](Gates.md) naudoja vietines [angų koordinates](GarageUV.md), [furnitūra](Fittings.md) – pavienes atlaso sritis |
| Sheet, Roof | Abiem ašimis „Wrap“. [Skarda](Sheet.md) kartojasi kas 80 cm, [stogas](Roof.md) kas 3,60 m |
| Coping | U kartoti, V riboti. [Keturios briaunų juostos](Coping.md) |
| Exterior | Abiem ašimis „Wrap“. [Betonas ir cokolio apdaila](Exterior.md) skirti aklinoms sienoms |
| Front | Abiem ašimis „Clamp“. Išlaikyti UV0, BC.A ir FX.B. [Išorę maišyti nekeičiant stiklų](FacadeUV.md) |
| Frames, Parapet | Abiem ašimis „Clamp“. Saugoti alfa kanalą. [Langų rėmai](Frames.md) ir [balkonų apdaila](Parapet.md) turi atskirus atlasus |
| Masonry ir Facade | Abu 4K mūrus kartoti abiem ašimis. Pavieniam „Salmon“ naudoti „Clamp“ ir „Stretch to Power of Two“. [Sienų medžiagos](Facade.md) |
| Auto | `Midnight`, `Grille`, `Trim` kartoti. Kitus riboti abiem ašimis. [Matmenys ir optika](Auto.md) |
| Coat | `Wiper` ir `ArchClay` riboti abiem ašimis. Keturi kiti kartojami. [Matmenys ir kryptis](Coat.md) |
| Rubber | Riboti U, kartoti V. [Sutapimas su vėže](Rubber.md) |
| Clay | Wet ir Clod kartoti U ir V. Ratų žymėms riboti U ir kartoti V. [Parametrai](Clay.md) |
| Jets | U kartoti, V riboti. [Importavus patikrinti pagrindo V](Jets.md) |
| Wheel, Spray, Action, Blood, Flecks, WeatherFX | Riboti abi ašis. Atlasams 4 × 4. Spray, Flecks/Beads ir Flecks/Spots langelius pasirink po vieną. Action, WeatherFX ir likusios Flecks sekos atkuriamos vieną kartą |

Visų failų, turinčių galūnę `_FX`, kanalų reikšmės priklauso nuo šeimos. Antai judesio apvadas ir vandens plėvelės storis naudoja skirtingas formules. Tikslūs aprašai pateikti [rinkinio lentelėje](../README.md).

**Atmintis.** Bibliotekoje yra 761 tekstūros failas. Vienu metu į atmintį krauk tik tuo metu rodomus variantus ir tinkamus mip lygius. Žemesniam kokybės režimui mažink naudojamą raišką ir dalelių biudžetą. Originalus laikyk nepakeistus. Žymėms svarbūs alfa kanalai ir vienoda UV fazė.

**Patikra.** Į atskirus UE 5.9 bandymų projektus be vaizdo išvesties importavome visą biblioteką (761 tekstūros failą), įskaitant tris „Faces“ failus. Pakartotinai atidarę projektus patikrinome tekstūrų nustatymus. Atskirai kaip „Static Mesh“ importavome 20 dalelių modelių iš `Meshes`. Papildomai iš [veikėjų katalogo](../Characters/assets.json) importavome keturis OBJ ir du [naujos galvos](Sculpt.md) PNG. Rėmelį, lęšius, kepurę ir galvą importuok po vieną. OBJ medžiagoms PNG priskirk atskirai pagal [kepurės](Cap.md), [akinių](Glasses.md) ir [galvos](Sculpt.md) lenteles. Įspėjimai buvo apie vietinės „Metal“ kūrimo aplinkos nebuvimą ir pasikartojančias variklio importavimo parametrų paieškas. Ši patikra neapėmė galutinės medžiagų kompiliacijos, veikimo žaidime ar spartos. Integracijos bandymus aprašo [Claude Code užduotis](../CLAUDE_CODE.md).
