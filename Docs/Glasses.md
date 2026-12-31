# Deimio akiniai

[Peržiūra](../Preview/Glasses.jpg) · [Rėmelis](../Characters/Accessories/Deimis/SM_Deimis_Frame.obj) · [Lęšiai](../Characters/Accessories/Deimis/SM_Deimis_Lenses.obj) · [Medžiagos](../Characters/Accessories/Deimis/Deimis_Glasses.mtl)

Juodo acetato rėmelis su lenktomis kojelėmis, vyriais, kniedėmis ir nosies atramomis turi 9 504 trikampius. Abu išgaubti lęšiai sudaro atskirą 4 608 trikampių objektą. Abu OBJ turi UV koordinates ir paviršiaus normales. Išskleistų akinių plotis 15,43 cm, gylis 15,05 cm, aukštis 4,07 cm. Kojelės statinės.

## Tvirtinimas „Unreal Engine“

1. Importuok abu OBJ kaip atskirus „Static Mesh“. Kiekviename faile palik vieną objektą, išlaikyk medžiagų vietas ir importuotas normales. Abu failai naudoja tą patį pradžios tašką tarp akių. Jo necentruok iš naujo. Vienetas lygus 1 cm. X ašis eina skersai rėmelio, +Z veda aukštyn, žvilgsnis nukreiptas į −Y, kojelės tęsiasi į +Y.
2. Pradinėje `SK_Deimis` FBX pozoje akinių pradžios taškas yra `(0.055, -12.150, 164.420)` cm modelio erdvėje. Akinių ir šio FBX ašys sutampa. Pagal FBX pradinę kaulo matricą taškas vietinėje `head` erdvėje yra maždaug `(14.795, -12.004, -0.055)` cm. Importuojant kaulo ašys gali pakisti.
3. Ant veikiančio skeleto kaulo `head` sukurk lizdą `Glasses_Deimis`. Atkurk pradinę pozą. Jei importuojant ašys pasisuko, pritaikyk modelio ašių konversiją ir akinių padėčiai, ir orientacijai. Lizdo transformaciją gauk iš pageidaujamos akinių transformacijos kaulo atžvilgiu (`Make Relative Transform`, abu įėjimai toje pačioje erdvėje). Abu komponentus prijunk prie to paties lizdo be papildomo poslinkio ar sukimo. Išjunk koliziją.
4. Priekinėje pradinės pozos projekcijoje abiejų vyzdžių centrai matomi pro lęšius. Ties vyzdžiais iki išorinio lęšių paviršiaus lieka apie 13,4 mm. Kojelių galai palenda po kepure. Žaidime dar patikrink pasukus galvą, mirksint ir perjungus kameras. Jei nosies atramos sminga į odą, pastumk visą lizdą žvilgsnio kryptimi po 1 mm.

## Medžiagos

MTL pateikia pradinius parametrus. Juodam `Black_Acetate` nustatyk „Roughness“ 0,25 ir ploną blizgų lako sluoksnį. `Graphite_Hinge` naudok „Metallic“ 0,77 ir „Roughness“ 0,28, o `Satin_Brass` atitinkamai 0,86 ir 0,24. Lęšiams `Clear_Lens` tinka „Thin Translucent“, labai silpnas melsvas atspalvis ir „Roughness“ 0,045. Išjunk lęšių šešėlius. Jei lūžis iškreipia akis stambiu planu, palik tik subtilų atspindį pakraščiuose.
