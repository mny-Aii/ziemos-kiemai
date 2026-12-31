# E34 medžiagos „Kvartalas Anime“ scenoje

[08_E34](../Concepts/08_E34.png) rodo automobilį iš galo, trijų ketvirčių kampu. Pirmiausia sulygink tamsiai mėlyną kėbulo spalvą, šviesią dangaus juostą ant sparno, raudonus žibintus su gintaro spalvos viršumi ir sidabrinius ratlankius. Tada pridėk kelis ryškesnius lašus ant stogo, smulkius lietaus takelius ant stiklų ir ochros purslus palei slenksčius. Šiltas garažo šviestuvo atspindys turi judėti keičiantis stebėjimo kampui. Išlaikyk žaidimo siluetą, plonus kontūrus ir dviejų ar trijų tonų šešėlius.

**Šis aprašas skirtas tik išvaizdai.** Naudok atskirus medžiagų variantus. Palik originalius tinklelius, jų atramos taškus, medžiagų lizdus ir esamus parametrų pavadinimus. Išlaikyk valdymą, automobilio fiziką, ratų sukibimą ir apšvietimo įjungimo logiką. Trūkstamus ratų kontaktus ir vaizdo efektų ryšius įgyvendink pagal [integracijos užduotį](../CLAUDE_CODE.md).

## Patikrinti projekto ištekliai

[Project1995 versijoje 6993b473](https://github.com/kiprasmorkyte-debug/Project1995/tree/6993b473dde449ba8fff96eaad0380cb054f8e1c/Content/Project1995) patikrintos „Unreal Engine 5.9“ failų nuorodos ir statinių tinklelių registro laukas `Materials`. Toliau keliai prasideda nuo `/Game/Project1995/`. Pradinio žemėlapio `Maps/L_P95_KvartalasAnime` failas nurodo `Blueprints/Vehicles/Kvartalas/BP_P95Car_E34_KA` ir `BP_P95Car_E34_KV`.

KA faile yra komponentų vardai `Kebulas`, `Kebulas_Durys`, `Kebulas_Salonas` ir nuorodos į `SetStaticMesh` bei `SetMaterial`. **Lentelė rodo tinklelio numatytuosius lizdus.** Redaktoriuje palygink juos su konkretaus automobilio komponentų perrašymais ir žaidimo metu aktyviomis medžiagomis. Jei skiriasi, vadovaukis tikruoju lizdo vardu ir matomu paviršiumi.

| Tinklelis kataloge `Art/Anime` | Lizdų eilė nuo nulio |
|---|---|
| `SM_KA_Masina_Kebulas` | 0 `M_Kebulas` · 1 `M_Tamsi` · 2 `M_Stiklas` · 3 `M_Lubos` |
| `SM_KA_Masina_Durys` | 0 `M_Kebulas` · 1 `M_Tamsi` · 2 `M_Odine` · 3 `M_Chromas` · 4 `M_Stiklas` |
| `SM_KA_Masina_Salonas` | 0 `M_Odine` · 1 `M_Tamsi` · 2 `M_Chromas` · 3 `M_Kilimas` · 4 `M_Lubos` |

`M_Kebulas` nurodo `M_KA_Masina`. Kiti lizdai nurodo atitinkamai `MI_KA_MasTamsi`, `MI_KA_MasStiklas`, `MI_KA_MasLubos`, `MI_KA_MasOdine`, `MI_KA_MasChromas` ir `MI_KA_MasKilimas`. Vadinasi, stiklas ant kėbulo yra **2**, o ant durų **4** lizde. Salono 2 lizde yra chromas.

KV faile yra komponentai `Ratas_PK`, `Ratas_PD`, `Ratas_GK`, `Ratas_GD` ir nuorodos į `Art/Kvartalas/Masina1/SM_KV_Ratas_PK`, `SM_KV_Ratas_PD`, `SM_KV_Ratas_GK`, `SM_KV_Ratas_GD`. Visi keturi ratai turi po **vieną lizdą** `M_Masina1`, kuris nurodo `Art/Kvartalas/Masina1/M_KV_Masina`. Kiekvienas turi du UV kanalus. Apytikriai tinklelio gabaritai yra 61–63 × 28–29 × 62 cm. Žaidime patikrink komponentų mastelį.

Projekte dar yra atskiras `Art/Vehicles/E34/SM_P95_E34` su 14 lizdų, įskaitant `M_Rubber`, `M_Rim`, `M_Glass`, `M_Lamp` ir `M_TailRed`. Jo lizdų numeriai KA kėbului ir KV ratams netinka.

## Kėbulas, stiklai ir žibintai

Abu automobilio tekstūrų atlasai yra 4096 × 4096 BGRA8, bet jų keliai ir medžiagos skiriasi. `Art/Anime/T_Masina1` turi BC7 glaudinimą, `Art/Kvartalas/Masina1/T_Masina1` naudoja `TC_Default`. Išsaugok originalų atlasą, jo UV ir juo valdomas spalvų kaukes. Nauji [Auto rinkiniai](Auto.md) yra atskirų paviršių medžiagos. Jų viso automobilio atlaso vietoje nenaudok.

| Naujas rinkinys | Kur ir kaip taikyti |
|---|---|
| `T_Auto_Midnight` | Tik dažų plotuose. Išlaikyk `M_KA_Masina` tamsaus lako kaukę, šviesų kraštą ir stambų dangaus atspindį. Kėbulą ir duris derink bendroje automobilio erdvėje. Patikrink siūles durims užsidarius. |
| `T_Auto_Windshield` | Atskirk priekinio stiklo UV salą. Vieną kartą išdėstyk viso stiklo plote. Krašto guminė juosta turi sekti rėmą. |
| `T_Auto_HeatedGlass` | Tik galiniam stiklui. Šildymo gijos turi eiti horizontaliai. Šoniniams stiklams palik bazinį atspalvį ir subtilią drėgmę. |
| `T_Auto_TailLens` | Tik galinių žibintų srityse. Suderink raudoną dalį, gintarinį posūkį ir šviesų langelį su matoma geometrija. |
| `T_Auto_HeadLens` | Tik priekinių žibintų srityse. Įvertink reljefą žibintams šviečiant ir juos išjungus. |
| `T_Auto_Alloy` | Apribok ratlankio metalu. Centro UV derink prie stebulės. Jei stipinų forma nesutampa, naudok tik metalo savybes bei smulkias įrėžas. |
| `T_Auto_Grille` | Kauke pažymėk priekinių grotelių plotą. Sulygink juostų kryptį su esamais grioveliais. |
| `T_Auto_Trim` | Skirk tamsioms apdailos juostoms ir buferio intarpams. Atskirai apsaugok chromą, langų rėmus ir numerio lentelę. |

`M_KA_Masina` turi `Default Lit` apšvietimą ir nuorodas į `MPC_Anime`, `Vaizdas/T_KA_V_Dangus` bei `WinterDetail/T_KA_RoadSpray_Mask`. Kėbulo atspindžiui svarbūs kameros kampas, normalė ir dangaus juosta. KV medžiaga `M_KV_Masina` naudoja `Clear Coat`. Išsaugok kiekvienam variantui būdingą šešėliavimą.

Abiejose medžiagose yra `Purvas`, `Stabdo` ir `Zibintai`. Esamos žibintų kaukės priklauso nuo atlaso spalvos ir padėties. Naujo lęšio faktūrą maišyk po šių kaukių apskaičiavimo. Patikrink, ar stabdant keičiasi tik reikiamos raudonos zonos. Palik `Headlight_L` ir `Headlight_R` valdymą. `MI_KA_MasStiklas` remiasi nepermatomu `M_KA_Spalva`, todėl stiklo skaidrumo kaukę pirmiausia naudok atspalvio ir atspindžio balansui. Patikrink, ar netyčia neišnyko salono siluetai.

## Lietus, druska ir molis

[Coat sluoksnių](Coat.md) kaukes pririšk prie atitinkamos detalės. Lašai turi judėti su automobiliu, o aplinkos atspindys turi keistis jam sukantis.

- `T_Coat_PaintBeads` uždėk ant lako, `T_Coat_GlassBeads` ant stiklų. `T_Coat_RainRills` tekėjimą orientuok žemyn pagal atitinkamą langą arba dureles. Smulkias normales silpnink didėjant atstumui.
- `T_Auto_Windshield` jau turi dviejų valytuvų zonas. Jei naudoji `T_Coat_Wiper`, jo lanką sulygink su tikruoju valymo plotu ir slopink perteklinius lašus. Nedubliuok dviejų skirtingų valymo pėdsakų.
- `T_Coat_Salt` palik ties apatinėmis siūlėmis bei slenksčiais. `T_Coat_ArchClay` priderink prie ratų arkų ir jų užnugario. Esama KA purvo kaukė naudoja vietines X ir Z koordinates, `Radius` bei `T_KA_RoadSpray_Mask` raudoną kanalą. Išsaugok šį pasiskirstymą. Prieš pridėdamas naują sluoksnį įvertink jau matomo purvo kiekį.
- Vieno lizdo ratuose kauke atskirk ratlankį, padangos šoną ir išorinę riedėjimo juostą. [Rubber](Rubber.md) cilindrines UV skaičiuok rato vietinėje erdvėje. Patikrink abu esamus UV kanalus prieš pasirinkdamas vieną. `Rubber_V` derink su `Snow_V`, `Mud_V`, `Clay_V`, o `Rubber_Block` su atitinkamais `_Block` variantais. Padangos pavyzdys matomas [07_Protektorius](../Concepts/07_Protektorius.png).

## Patikra toje pačioje scenoje

1. Nufotografuok švarų ir šlapią automobilį tuo pačiu [08_E34](../Concepts/08_E34.png) kampu bei įprasta žaidimo kamera. Tolumoje turi likti aiškūs mėlyni kėbulo plotai, žibintų segmentai ir ratų siluetas.
2. Atidaryk ir uždaryk duris. Patikrink stiklo bei chromo lizdus, purvo siūles ir lietaus kryptį. Apvažiuok automobilį kamera ir patikrink dangaus atspindžio tęstinumą.
3. Palygink žibintus dieną, prie garažo šviestuvo ir stabdant. Patikrink, ar galiniai žibintai neįsižiebia ant apdailos, o stiklas nepraranda originalių šviesos ruožų.
4. Lėtai nuriedėk nuo molio ant sniego ir asfalto. Ratlankis išlieka metalinis, padangos grioveliuose matyti prilipęs molis, pėdsakas sutampa su protektoriumi. Bandymą pakartok po balos. Jei išvaizda skiriasi nuo numatytosios, pirmiausia patikrink aktyvią medžiagą, lizdą ir UV orientaciją.
