
|Índex|
|:-----------------|
|1. [Convencions de nom](#user-content-convencions-de-nom)|
|2. [Accedir a la informació d'un GameObject](#accedir-a-la-informació-dun-gameobject)|
|····2.1 [Atributs d'una unitat](#atributs-duna-unitat)|
|····2.2 [Atributs d'un recúrs](#atributs-dun-recurs)|
|····2.3 [Llistar accions i obtenir-les](#llistar-accions-i-obtenir-les)|
|3. [Sistema d'events - Actor](#sistema-devents---actor)
|····3.1 [Entenent la classe Actor\<T\>](#entenent-la-classe-actort)|
|····3.2 [Crear nous events i llençar-los](#crear-nous-events-i-llen%C3%A7ar-los)|

En aquesta documentació ens centrem amb l'ús de la API d'Entity, el que inclou:
* IGameEntity (classe pare per unitats i edificis)
* Unit (classe per unitats)
* Building (classe per edificis)
* Resource (classe per recursos)
* Actions (obtenir el llistat i l'objecte IAction)
* Actor (gestió de gameloop per *events* vs *pooling*)

No inclou:

* Crear nous tipus d'unitats (TODO: Link a docu pertinent)
* Crear nous tipus d'habilitats (TODO: Link a docu pertinent)

Del següent diagrama tocarem:

* Groc, per interectuar amb `IGameEntity`
* Blau, per interectuar amb els atributs `EntityInfo`
* Verd, per llistar les accions

[![entity_diagram](https://cloud.githubusercontent.com/assets/1239061/10204718/b107933e-67bd-11e5-855b-9777d1abc406.png)](https://cloud.githubusercontent.com/assets/1239061/10204718/b107933e-67bd-11e5-855b-9777d1abc406.png)

Convencions de nom
========
Per simplificar, quan volguem referir-nos indiferentment a una `Unit`, `Building` `Resource `, direm `Entity`. Realment no existeix cap classe `Entity`, simplement tenir present que pot ser qualsevol dels dos anteriors.

Accedir a la informació d'un GameObject
==========
Supossem que tenim un gameobject en una variable, anomenada `gameObject`. Evidentment, hem de saber que aquest `gameObject` és una `Entity`. El primer que haurem de fer serà obtenir la interfície pare `IGameEntity`. Després ja podrem consultar la seva vida o informació estàtica (valors màxims, com ara ferides màximes, habilitat en armes...).

```c#
// Obtenim entity
IGameEntity entity = gameObject.GetComponent<IGameEntity>();

// Consultem la seva vida (en 0-100%)
entity.healthPercentage()

// Informació estàtica: la seva raça, nom...
entity.info.race
entity.info.name

/* Si volguéssim accedir al valor de l'habilitat d'armes d'aquest entity, 
primer hauriem de comprobar si és o no una unitat, i després fer-ho */
if (entity.info.isUnit)
{
    /* ATENCIO: Si la unitat no fos una Unit, la propietat toUnitInfo següent 
       retornaria "null", i per tant petaria. Assegureu-vos de comprobar-ho abans 
       amb "isUnit" o després amb un "!= null" */
    UnitInfo info = entity.info.toUnitInfo; // Ara tenim un objecte UnitInfo
    info.attributes.weaponAbility
    info.attributes.wounds
}
```

Evidentment també podem castejar l'objecte `entity` a `Unit` ,`Building` o `Resource`

```c#
// Convé sempre comprobar abans que sigui del tipus que volem
if (entity.info.isUnit)
{
    Unit unit = (Unit)entity;
}
else if (entity.info.isBuilding)
{
    Building building = (Building)entity;
}
else if (entity.info.isResource)
{
    Resource resource = (Resource)entity;
}
```

Atributs d'una unitat
---------

Una unitat, com hem vist abans, té un seguit d'atributs disponibles, els quals són i signifiquen:

* weaponAbility: Habilitat en armes, quant més alt més possible és que un atac impacti a un enemic. També, en cas de defensa, quant més alt més fàcil és parar un cop cos a cos d'un enemic  (màxim 10).
* projectileAbility: Habilitat en projectils (arcs), quan més alt més possible és que impacti a un enemic (màxim 10).
* strength: Si un cop impacta, la força amb la que ho fa. Quant més fort més possibilitats de causar una ferida (màxim 10).
* resistance: Si un cop impacta, la possibilitat de parar-l'ho sense rebre ferides (màxim 10).
* attackRate: Atacs per segon que realitza la unitat
* movementRate: Unitats de moviment per segon de la unitat. Un valor de 0 significa que no es pot moure.

Atributs d'un recurs
---------

En el cas dels recursos es mantenen els mateixos que per a les unitats i s'afegeixen alguns de nous. Hi han atributs que no tenen sentit i s'eliminaran mes endavant ( `attackRate` `movementRate` `...`).

* storeSize: El recurs genera materials en cicles de producció. Si no hi ha cap unitat recol.lectora o es produeix més del que s'està recollint es guarden al recúrs fins a un cert límit anomenat `storeSize`.
* maxUnits: Màxim nombre d'unitats recol.lectores permès.
* productionRate: qüantitat de recúrs produït en un cicle.
* updateInterval: Interval de temps entre cicles de producció.

Llistar accions i obtenir-les
--------
D'igual forma que abans obteníem els diferents atributs, podem obtenir un llistat d'habilitats de l'objecte en qüestió.

```c#
// Obtenim entity
IGameEntity entity = gameObject.GetComponent<IGameEntity>();

// Iterem accions
foreach (EntityAction action in entity.info.actions)
{
    // Obtenim nom
    action.name

    // Obtenim objecte del entity
    IAction actionObj = entity.getAction(action.name);

    // Ara podem activar/desactivar i fer consultes conforme la interfície IAction
    if (actionObj.isUsable && !actionObj.isActive)
    {
        actionObj.enable();
    }
}
```

Sistema d'events - Actor
===========
Per controlar el joc podem optar per dues solucions (que no tenen perquè ser mutuament excloents):

1. Utilitzar un sistema de pooling (a cada update preguntar als objectes si tenen dades noves)
2. Utilitzar un sistema d'events (quan hi ha una dada nova, notificar als interesats).

El sistema d'actor-observador implementa una solució per (2). Normalment aquests patrons realitzen el següent:

Un `Actor` és aquell objecte que genera dades, i un `Observador` aquell que desitja utilitzar aquestes dades. Tot i que normalment es defineix una classe per cada un dels rols, s'ha volgut simplificar i solament s'implementa l'`Actor`.

Supossem el següent escenari:

Jo estic fent la UI del joc i necessito que cada cop que una unitat rebi dany, m'ho notifiqui per poder actualitzar la barra de vida pertinentment. Com tot objecte de tipus Unit és un Actor, podríem fer el següent
```c#

class ExempleUI
{
    void onUnitDamaged(GameObject gameObject)
    {
        // Si aixo es crida tenim dades noves
    }
}

// "unit" es un objecte de tipus Unit (per tant Actor i GameObject)
// "ui" es un objecte de tipus "ExempleUI"

unit.register(Unit.DAMAGED, ui.onUnitDamaged);
```

Per tant, el mètode `register` ens permet, automàticament, ser notificats de l'acció `DAMAGED` mitjançant una crida al mètode `onUnitDamaged`.

És important recalcar que el mètode que se li passa a `register`solament pot tenir 1 únic paràmetre, una variable de tipus `GameObject`. Quan es cridi, aquest `gameObject` serà el que ha llençat l'event.

Mentre no fem res més, cada cop que la unitat sigui danyada, es cridarà el mètode. Ara bé, si volguéssim deixar de rebre l'event, solament hauríem de fer:

```c#
unit.unregister(Unit.DAMAGED, ui.onUnitDamaged);
```

I ja no rebríem més aquest event.

Entenent la classe Actor\<T\>
-----------------
El primer que crida l'atenció d'aquesta classe es la `T` aquesta.

> Què significa? Què fa?

El nom estrictament correcte és `template`, però parlant de forma més planera es diu que la `T` (que podria ser qualsevol altre paraula vàlida en C#) serveix per generalitzar la classe.

Imagineu-vos que jo tinc la classe `Unit` que vull que m'accepti les accions `DAMAGED` i `DIED`; però també tinc la classe `Building` que vull que m'accepti les accions `DAMAGED` i `DESTROYED`. Tenim 3 possibles formes d'implementar el patró d'actor:

1. Barrejar les accions i tenir `DAMAGED`, `DIED` i `DESTROYED` tot junt. Però que passarà quan algú es vulgui registrar a `Unit` per `DESTROYED`? Més val no permetre-ho, es complica bastant la lògica d'actor, no és indepentent ni agnòstic a la resta de classes.

2. Crear una classe `ActorUnit` i una classe `ActorBuilding`, cadascuna amb les accions que accepta. Però... Estarem repetint feina, creant classes de més que no aporten res.

3. Generalitzar amb una template. En realitat aquesta `T` que possem, en temps de compilació es canviarà per cadascun dels valors que li possem (el compilador estarà fent (2) per nosaltres).

Vegem un exemple:

```c#
class Unit : Actor<Unit.Actions>
{
    public enum Actions { DAMAGED, DIED }
...

class Building : Actor<Building.Actions>
{
    public enum Actions { DAMAGED, DESTROYED }
....
```

Fent això hem aconseguit que `Unit` sigui un `Actor` que solament accepti valors de `Unit.Actions` i que `Building` sigui un `Actor` que solament accepti valors de `Building.Actions`.

El compilador ja s'encarregarà després d'aquesta `T`, a nosaltres no ens ha de preocupar.

*Nota*: Degut que C# no permet múltiple herència, `Actor` hereda de `MonoBehaviour`. Per tant, s'assumeix que tot `Actor` és també un `MonoBehaviour`.


Crear nous events i llençar-los
-----------------

Si es dóna el cas que volguem crear un nou event, tot el que s'ha de fer és afegir-lo al `enum` pertinent de l'`Actor` en qüestió. Fet això, ja podrà ser usat en el `register` per altres classes.

Ara, quan ens interessi notificar d'aquest event, solament haurem de fer una crida (supossem que l'event nou es `Unit.MOVEMENT_START`)

```c#
fire(Unit.MOVEMENT_START);
```

Llestos, ja tenim un event nou funcionant.