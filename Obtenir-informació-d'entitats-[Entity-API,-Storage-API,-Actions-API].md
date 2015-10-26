
|Índex|
|:-----------------|
|1. [Convencions de nom](#user-content-convencions-de-nom)|
|2. [Accedir a la informació d'un GameObject](#accedir-a-la-informació-dun-gameobject)|
|····2.1 [Atributs d'una unitat](#atributs-duna-unitat)|
|····2.2 [Atributs d'un recúrs](#atributs-dun-recurs)|
|····2.3 [Llistar accions i obtenir-les](#llistar-accions-i-obtenir-les)|

En aquesta documentació ens centrem amb l'ús de la API d'Entity, el que inclou:
* IGameEntity (classe pare per unitats i edificis)
* Unit (classe per unitats)
* Building (classe abstracta base per edificis)
* Barrack (classe per barraques/army buildings)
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
Per simplificar, quan volguem referir-nos indiferentment a una `Unit`, `Barrack` `Resource `, direm `Entity`. Realment no existeix cap classe `Entity`, simplement tenir present que pot ser qualsevol dels dos anteriors.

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
    /* ATENCIO: Si la unitat no fos una Unit, la propietat unitAttributes següent 
       retornaria "null", i per tant petaria. Assegureu-vos de comprobar-ho abans 
       amb "isUnit" o després amb un "!= null" */
    info.unitAttributes.weaponAbility
    info.unitAttributes.wounds
}
```

Evidentment també podem castejar l'objecte `entity` a `Unit` ,`Barrack` o `Resource`

```c#
// Convé sempre comprobar abans que sigui del tipus que volem
if (entity.info.isUnit)
{
    Unit unit = (Unit)entity;
}
else if (entity.info.isBarrack)
{
    Barrack building = (Barrack)entity;
}
else if (entity.info.isResource)
{
    Resourcebuilding = (Resource)entity;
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
foreach (EntityAbility ability in entity.info.abilities)
{
    // Obtenim nom
    ability.name

    // Obtenim objecte del entity
    Ability abilityObj = entity.getAbility(ability.name);

    // Ara podem activar/desactivar i fer consultes conforme la classe abstracte Ability
    if (abilityObj.isUsable && !abilityObj.isActive)
    {
        abilityObj.enable();
    }
}
```