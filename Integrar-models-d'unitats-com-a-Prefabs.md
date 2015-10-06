Videotutorial seguint aquests mateixos pasos:
http://youtu.be/eyVkIPWuUI0

S'explica a continuació partint del codi disponible en `devel`, així com de l'estructura de carpetes de `devel` (canviada en el commit `1960ee78620fb994724bee60a47f2a128e6eaa3f`).

Els pasos a realitzar seran:

1. Importar el model a Unity i guardar-lo la carpeta corresponent d'Assets
2. Creació del Prefab

El pas (1) no s'explica aquí ja que dependrà de l'eina utilitzada per modelar, d'entre altres.

Creació d'un prefab d'unitat
===========

Un cop tenim el model importat, el primer que farem serà afegir-lo a l'escena. La forma més sencilla de fer això es arrosegar-lo des dels assets (pestanya Project) fins al món.

Tot seguit ens dirigirem a la carpeta `Resources/Prefabs/Units` en aquesta mateixa pestanya de Unity. Click dret en un espai en blanc i `Create` -> `Prefab`. Si tot ha anat bé, haurà aparegut un cub de color blanc, al que li donarem un nom qualsevol (descriptiu respecte el que és, per exemple, `Men-Hero`).

Ara, des de la pestanya de `Hierarchy` (esquerra) arrosegarem el model a sobre del prefab. Veuràs que ara el cub surt "omplert". Ja podeu treure el model de l'escena, no ens fa falta tenir-lo allí per continuar. (Supr des de `Hierarchy`).

Continuarem adjuntant l'Script `Unit`. Per fer-ho seleccionarem el Prefab i des de l'`Inspector` (dreta) farem: `Add Component` -> `Scripts` -> `Unit`.

Ara hauria de sortir un component nou en aquest Prefab (just adalt d'on estavem). Si us ho fixeu us deixa triar tant `race` com `type`. Seleccioneu el valor apropiat pel vostre model.

Segon, heu d'afegir un altre component, un `Rigidbody`. Aquest serveix per aplicar correctament la física i moviment en la unitat. Farem: `Add Component` -> `Physics` -> `Rigidbody`.
Cal marcar un seguit de coses en `Constraints` de moment, per assegurar que mentre el mapa no està acabat la unitat no actui amb forces externes (que no siguin de l'script `Unit`). En el component recentment afegit de `Rigidbody` obrirem `Constraints` i marcarem en Forces: `x` i `z`, i en Rotaciones: `x`, `y` i `z`.

Per acabar, per tal de que aquest objecte pugui colisionar amb d'altres (incluit el terreny) cal afegir un `Collider`. Evidentment aquest collider hauria d'ajustar-se al model per tal de que les colisions fossin realistes, pero ara per simplificar aquesta explicació farem servir un `Box Collider`: `Add Component` -> `Physics` -> `Box Collider`, i el deixem tal i com està.

En principi la integració ja està feta, però cal comprobar que tot segueix funcionant i que el model està ben rotat per caminar.

Diferencies amb entitat recurs
=========

En general es segueix el mateix procediment que amb les unitats. Només cal vigilar que el recurs no ha de tenir cap rigidbody i que al collider del recurs cal marcar la opció `is triger`.
Aixó farà que les unitats puguin moures dins l'espai del recurs. Es necessari perque el recurs detecta les unitats que hi ha en contacte físic amb ell. Ja decidirem quina animació posem en futurs sprints.

Testejar que tot funciona
=========

Per probar si tot està bé afagirem el nostre model a l'escena i executarem (amb el botó `Play`, adalt centre) el joc.

Si tot ha anat bé el joc executar i a la pestanya de `Console` no hi tindrem cap error. En cas d'error, el més comú seria que us digués que aquesta combinació raça/tipus ja està sent utilitzada; o tu o algú altre s'ha equivocat i els dos heu definit una unitat de la mateixa raça i tipus, canvie-ho des del component del Prefab.

Ara cal mirar que la rotació per caminar sigui la correcta. Una forma fàcil de probar-ho es obrir el fitxer `Unit.cs` (Assets/Scripts/Entities/Unit.cs) i, a la línia `282` canviar:
```c#
#if TEST_INPUT
```
per
```c#
#if !TEST_INPUT
```

Ara podeu fer clicks al mapa i el vostre model es mourà en aquella direcció. Si ja hi va de cara, perfecte, sinó des de l'`Inspector` haureu de canviar la rotació en l'eix `y` fins que quadri.

Si no hi ha errors i ja caminare recte, hem acabat. **Recorda de tornar a deixar la línia de `Unit.cs` com estava al principi!**