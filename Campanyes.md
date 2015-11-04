# Definició d'una campanya
Les campanyes (i d'altres modalitats de joc, si en fem) necessiten els següents elements:
* Recursos inicials del jugador i la IA
* Posició del edificis inicials
* Posició de les unitats (civils i militars) inicials
* Nivell d'intel·ligència de la IA
* Condició de finalització
* Recursos inicials del món

Les diferents modalitats de joc estan codificades a la classe `Battle` (`Assets/Scripts/Gameplay/Battle.cs`), juntament amb els elements necessaris per definir-les.

La classe Battle té les funcions següents:
* `AddPlayerInformation(PlayerInformation player)`: Afegeix la informació (edificis, unitats i recursos) d'un jugador
* `SetWorldResources(uint wood, uint food, uint metal)`: Afegeix la informació dels recursos del món
* `AddMission(MissionType action, uint quantity, Storage.EntityType what, MissionDefinition.TargetType type, uint priority, bool isMain, string information)`: Afegeix la informació d'una missió.
* `AddMission(MissionDefinition definition)`: Igual que l'anterior, però té com a argument una definició de missió
* Els _getters_ `GetPlayerInformationList()`, `GetWorldResources()` i `GetMissions()`

## Definició dels recursos
La definició dels recursos estan codificats amb un _struct_, `ResourceAmount`, que conté quatre propietats de tipus _unsigned int_ per definir la quantitat de fusta (`uint Wood`), menjar (`uint Food`), metall (`uint Metal`) i or (`uint Gold`).

**NOTA:** la funció `SetWorldResources(uint wood, uint food, uint metal)` estableix la quantitat d'or igual a zero.

## Definició dels edificis i unitats
Els edificis i unitats estan definits amb un struct, `PlayableEntity`, que només conté la posició i el tipus d'entitat que representa (tipus de _building_ o tipus de _unit_).

* Definir la posició:
S'utilitza el `struct EntityPosition`, que conté dues propietats de tipus `float`, per les coordenades X i Y.

**QÜESTIÓ OBERTA:** L'alçada en el terreny no està codificada com a posició de la unitat/edifici perquè és una propietat del terreny (si a un punt del terreny ha d'haver-hi un edifici, només pot ser-hi a una alçada concreta). Cal prendre una decisió sobre aquest punt.

* Definir el tipus d'unitat o d'edifici:
En C\# no existeix el concepte de _union_ que hi ha a altres llenguatges de C/C++. Per tant, es fa servir un _struct_ amb atributs per simular aquest comportament:
```
    [StructLayout(LayoutKind.Explicit)]
    public struct EntityTypeUnion
    {
        [FieldOffset(0)]
        public Storage.BuildingTypes building;
        [FieldOffset(0)]
        public Storage.UnitTypes unit;
    }
```
Així, totes les variables que són a dins de l'_struct_ ocupen el mateix lloc a la memòria.

En línies generals, si tenim una variable `EntityTypeUnion type`, per poder definir un _stronghold_, fem:
`type.building = Storage.BuildingTypes.STRONGHOLD;`
i si volem que sigui una unitat, com ara un heroi, fem:
`type.unit = Storage.UnitTypes.HERO;`

**Donat que no hi ha el concepte de _union_, el programador ha de tenir cura d'utilitzar la variable correcta.** Tot i així, quan es defineix un jugador, hi ha funcions específiques per definir edificis o unitats, segons calgui.

## Edificis, unitats i recursos de cada jugador
Per definir la informació d'un jugador (sigui l'humà o la IA), existeix la classe interna `PlayerInformation`. Quan s'instancia la classe, cal passar al constructor un paràmetre per definir la raça, e.g.:
    PlayerInformation player = new PlayerInformation(Storage.Races.ELF);

Un cop instanciada, podem definir els edificis, recursos i unitats inicials amb els següents mètodes:
* `AddBuilding(Storage.BuildingTypes type, float x, float y)` per afegir un edifici d'un tipus concret a la posició donada
* `AddUnit(Storage.UnitTypes type, float x, float y)` per afegir una unitat d'un tipus concret a la posició donada
* `SetInitialResources(uint wood, uint food, uint metal, uint gold)` per definir la quantitat inicial de recursos d'aquest jugador

A més a més, es poden consultar els valors amb les funcions:
* `List<PlayableEntity> GetBuildings()`
* `List<PlayableEntity> GetUnits()`
* `ResourceAmount GetResources()`
* La propietat de només lectura `Race` (de tipus `Storage.Races`)

## Com es defineixen les missions
Una campanya, en teoria, pot tenir més d'una missió. En aquest moment, però, només tenim una missió. Les missions es basen en dos variables, una pels objectius (`enum MissionType`) i una altra per definir els detalls de l'objectiu (`struct MissionDefinition`)

El concepte darrera de les missions és: [Destruir / Crear / Conquerir / Acumular / Conservar] X quantitat de [unitats / edificis / recursos] del tipus [civil, fusta, stronghold, etc.].
**QÜESTIÓ OBERTA:** Els objectius s'han de debatre entre tots, particularment, la possibilitat de conquerir.

Així, doncs, necessitem definir l'objectiu, el nombre d'entitats (de tipus _unsigned int_) i el tipus d'entitat. Addicionalment, hem de definir la prioritat (de tipus _unsigned int_), un booleà per indicar si és una missió principal (poden haver-hi missions principals i secundàries) i un _string_ per tenir informació addicional que serà mostrada a l'usuari (un exemple seria la descripció de la missió).