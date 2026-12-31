# Vaidas · pagrindinio veikėjo 3D galva

**Panašumo atskaita yra [frontalus anime portretas](../Characters/Art/VaidasV2_Portretas.png).** Lygink vyzdžių tarpus, tarpuakio raukšlę, nosies galiuką, įdubusius skruostus, suspaustą lūpų liniją ir platų smakrą. [Trys rakursai](../Characters/Art/VaidasV2.png) padeda įvertinti galvos siluetą. Akių bei plaukų spalva ir nematomas profilis interpretuoti iš vieno nespalvoto vaizdo.

![Pakartotinai atidarytas GLB iš priekio ir pasuktas 58 laipsniais](../Preview/VaidasV2_3D.png)

## Kurį failą naudoti

| Failas | Paskirtis |
|---|---|
| [VaidasV2.glb](../Characters/Sculpt/VaidasV2.glb) | Artimų planų etalonas su trimis įterptais PNG. Galva, ausys, kaklas ir nuimama kepurė kartu turi 103 214 trikampių. GLB vienetai yra metrai |
| [SM_VaidasV2_Head.obj](../Characters/Sculpt/SM_VaidasV2_Head.obj) ir [MTL](../Characters/Sculpt/SM_VaidasV2_Head.mtl) | Supaprastinta galva su ausimis ir kaklo dalimi, be kepurės. 20 628 trikampiai. Du medžiagos lizdai. [Kepurę](Cap.md) pridėk vieną kartą |
| [T_VaidasV2_Sculpt](../Characters/Sculpt/T_VaidasV2_Sculpt.png) | Tik naujos galvos M_Vaidas_Sculpt lizdui skirtas 4096 × 4096 spalvos atlasas. UV siūlė pakaušyje, U kartojama. Aplink galvą pereinama į procedūriškai sukurtų trumpų plaukų ir barzdos faktūrą |
| [VaidasV2_Albedo](../Characters/Art/VaidasV2_Albedo.png) | M_Vaidas_Albedo lizdui ant naujo modelio ausų bei kaklo, 1254 × 1254. Abi kryptys apribotos. Importuojant naudok „Stretch to Power of Two“ be paraščių |
| [Dabartinių veikėjų veido sluoksniai](Characters.md) | Pirmajam bandymui ant esamo judančio SK_VaidasV2 naudok tik jam sukurtą T_Faces_VaidasV2_Color. Jo UV išklotinė skiriasi nuo abiejų naujų modelių |

## Prijungimas ir suderinamumas

1. Bandomojoje kopijoje atsidaryk veikėją su originaliu skeletu ir [patikrink esamos galvos sluoksnį](Characters.md). Kartu atskiroje scenoje palygink GLB bei supaprastintą galvą. Iš pradžių išjunk perspektyvą ir žiūrėk tiesiai, tada atkartok žemos kameros kampą ir snapelio šešėlį iš portreto. Apšvietimą reguliuok scenoje.
2. OBJ viršus yra +Z, žvilgsnis į −Y, vienetas lygus 1 cm. Galvos plotis su ausimis ≈ 16,73 cm, aukštis su kaklu ≈ 27,72 cm. Šio OBJ ir atskiros kepurės atskaitos taškai vienodi. Modelio koordinatėse pradėk ties (0, −1,80, 173,55) cm pagal [kepurės aprašą](Cap.md). Patikrink konvertuotas ašis. Bandant UE importą Y kryptis apsivertė, po importo snapelis buvo nukreiptas į +Y. Lygiuok pagal faktinę žvilgsnio kryptį ir galvos kaulą.
3. PNG įkelk atskirai kaip sRGB. MTL naudojamas lizdams išsaugoti. Susiek pagal lentelėje nurodytus lizdų vardus, išlaikyk UV0. Pradėk nuo nemetalinės matinės odos, smulkios šviesos sklaidos ir esamo anime apšvietimo. Kontūrą pridėk tik vieną kartą.
4. GLB ir OBJ turi pastovią išraišką. Akys, burna ir barzda yra tekstūros dalys. Modeliai neturi skeleto, veido kaulų ar mimikos formų. Esamo veikėjo animacijoms pirmiausia naudok jam pritaikytą spalvos sluoksnį. Jei reikalingas naujos galvos siluetas, atskiroje veikėjo kopijoje sulygiuok kaklo ribą, perkelk odos svorius nuo gretimų kaklo bei galvos sričių ir patikrink visus LOD. Sukurk trūkstamus veido valdiklius ir paruošk judančias akis, vokus bei lūpas pagal [integracijos užduotį](../CLAUDE_CODE.md). Išbandęs svorius ir jungtį peržiūroje, prijunk pasirinktą animuojamą variantą prie aktyvaus veikėjo. Visiems detalumo lygiams palik vieną matomą galvą.

## Patikra

Iš naujo atidarėme savarankišką GLB „Blender“, patikrinome penkis objektus ir iš jo sugeneravome viršuje esantį vaizdą. Galvos paviršiaus ir kepurės trikampių sankirtų ramybės pozoje nerasta. Atskiras UE 5.9 bandymas apėmė OBJ geometriją, du medžiagos lizdus ir atskirą abiejų PNG importą. Žaidime dar patikrink kaklo sąnarį, plaukų siūlę, ausis, apšvietimą bei susidūrimus su apranga ir sėdyne.
