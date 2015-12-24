Una partida necessita els següents elements:
* Recursos inicials del jugador i la IA
* Posició del edificis inicials
* Posició de les unitats (civils i militars) inicials
* Nivell d'intel·ligència de la IA
* Paràmetres de la missió (condició de finalització)
* Recursos inicials del món

La classe `Battle` (`Assets/Scripts/Gameplay/Battle.cs`) conté les propietats necessàries per definir-los, excepte el nivell d'intel·ligència de la IA, que es gestiona des de `GameInformation` (`Assets/Scripts/Gameplay/GameInformation.cs`). Bàsicament, la classe `GameInformation` conté els elements per definir la informació del joc: conté la/es missió/ns, la modalitat de joc i la informació de la raça del jugador. Les modalitats de joc implementades són a l'_enum_ `GameMode`, i concretament, hi ha `GameMode.CAMPAIGN` i `GameMode.SKIRMISH`.

Cal indicar que les campanyes tenen peculiaritats quant a la definició de la partida. Per a més informació, llegir [Campanyes](Campanyes).

## Definició dels paràmetres de la missió
El concepte darrera de les missions és: [Destruir / Crear / Conservar / Conquerir] X quantitat de [unitats / edificis / recursos] del tipus [civil, fusta, stronghold, etc.]. Cal tenir present l'objectiu concret (`struct TargetType`), que pot ser l'heroi, l'stronghold, menjar, etc... Sempre serà un tipus d'unitat, edifici o recurs.

Com a exemple, si volem que la missió sigui matar l'heroi, fem:
```
Battle game = new Battle();
Battle.MissionDefinition.TargetType tt = new Battle.MissionDefinition.TargetType();
tt.unit = UnitTypes.HERO;
game.AddMission(Battle.MissionType.DESTROY, 1, EntityType.UNIT, objectiu, 0, true, "");
```

A la darrera línia estem dient que volem destruir 1 unitat, de tipus `tt`, i que té prioritat 0, és una missió principal i com a informació adicional, hi ha una cadena buida. **La prioritat, tipus de missió (principal o secundària) i la informació addicional no s'han utilitzat durant el joc.** Són el resultat de discussions sobre com definir l'objectiu de la missió. La informació addicional podria ser informativa o per tenir present que s'havia de destruir l'objectiu amb un nom concret; la prioritat estableix l'ordre de les missions i la qualitat de primari o secundari la seva importància.

**Les missions sempre han de definir-se abans d'executar l'escena del joc.** Quant a la resta dels paràmetres, en el cas de la modalitat _battle_ (`GameMode.SKIRMISH`), tot i que no és necessari, també es defineixen abans de l'escena del joc. No obstant això, sí **és important definir aquesta informació abans de carregar els jugadors al joc**.


## Definició dels recursos
La definició dels recursos estan codificats amb un _struct_, `ResourceAmount`, que conté quatre propietats de tipus _unsigned int_ per definir la quantitat de fusta (`uint Wood`), menjar (`uint Food`), metall (`uint Metal`) i or (`uint Gold`).

**NOTA 1:** la funció `SetWorldResources(uint wood, uint food, uint metal)` estableix la quantitat d'or igual a zero.

**NOTA 2:** no s'ha implementat cap funcionalitat dins del joc per utilitzar els recursos del món.

### Definició dels recursos del jugador
S'utilitza una classe interna, `PlayerInformation`, de què es parlarà més endavant, per definir els jugadors. Aquesta classe conté la funció `SetInitialResources` per definir les quantitats inicials d'or, fusta, metall i menjar. **És imprescindible definir els recursos inicials dels jugadors.**

## Definició dels edificis i unitats
Els edificis i unitats estan definits amb un struct, `PlayableEntity`, que conté la posició i el tipus d'entitat que representa (tipus de _building_ o tipus de _unit_). S'hi va afegir la possibilitat de definir un estat inicial, útil pels edificis (veure issue [#313](../issues/313))

* Definir la posició:
S'utilitza el `struct EntityPosition`, que conté dues propietats de tipus `float`, per les coordenades X i Y.

L'alçada en el terreny no està codificada com a posició de la unitat/edifici perquè és una propietat del terreny (si a un punt del terreny ha d'haver-hi un edifici, només pot ser-hi a una alçada concreta).

* Definir el tipus d'unitat o d'edifici:

En línies generals, si tenim una variable `EntityTypeUnion type`, per poder definir un _stronghold_, fem:
`type.building = Storage.BuildingTypes.STRONGHOLD;`
i si volem que sigui una unitat, com ara un heroi, fem:
`type.unit = Storage.UnitTypes.HERO;`

**Donat que no hi ha el concepte de _union_ en C#, el programador ha de tenir cura d'utilitzar la variable correcta.** Tot i així, quan es defineix un jugador, hi ha funcions específiques per definir edificis o unitats, segons calgui.

## Edificis, unitats i recursos de cada jugador
Per definir la informació d'un jugador (sigui l'humà o la IA), existeix la classe interna `PlayerInformation`. Quan s'instancia la classe, cal passar al constructor un paràmetre per definir la raça, e.g.:
`PlayerInformation player = new PlayerInformation(Storage.Races.ELF);`

Un cop instanciada, podem definir els edificis, recursos i unitats inicials amb els següents mètodes:
* `AddBuilding(Storage.BuildingTypes type, float x, float y, EntityStatus status)` per afegir un edifici d'un tipus concret a la posició donada i en l'estat inicial indicat.
* `AddUnit(Storage.UnitTypes type, float x, float y)` per afegir una unitat d'un tipus concret a la posició donada
* `SetInitialResources(uint wood, uint food, uint metal, uint gold)` per definir la quantitat inicial de recursos d'aquest jugador

A més a més, es poden consultar els valors amb les funcions:
* `List<PlayableEntity> GetBuildings()`
* `List<PlayableEntity> GetUnits()`
* `ResourceAmount GetResources()`
* La propietat de només lectura `Race` (de tipus `Storage.Races`)