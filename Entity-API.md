
|Índex|
|:-----------------|
|1. [Convencions de nom](#user-content-convencions-de-nom)|
|2. [Accedir a la informació d'un GameObject](#user-content-accedir-a-la-informació-dun-GameObject)|
|····2.1 [Llistar accions i obtenir-les](#user-content-llistar-accions-i-obtenir-les)|

En aquesta documentació ens centrem amb l'ús de la API d'Entity, el que inclou:
* IGameEntity (classe pare per unitats i edificis)
* Unit (classe per unitats)
* Building (classe per edificis)
* Actions (obtenir el llistat i l'objecte IAction)
* Actor (gestió de gameloop per *events* vs *pooling*)

Per tant, del següent diagrama farem referència a la part "groga" solament.

[![entity_diagram](https://cloud.githubusercontent.com/assets/1239061/10202915/7c4413fc-67b3-11e5-8e67-69b39fc466e0.png)](https://cloud.githubusercontent.com/assets/1239061/10202915/7c4413fc-67b3-11e5-8e67-69b39fc466e0.png)

Convencions de nom
========
Per simplificar, quan vulguem referir-nos indiferentment a una `Unit` o `Building`, direm `Entity`. Realment no existeix cap classe `Entity`, simplement tenir present que pot ser qualsevol dels dos anteriors.

Accedir a la informació d'un GameObject
==========
Supossem que tenim un gameobject en una variable, anomenada `gameObject`. Evidentment, hem de saber que aquest `gameObject` és una `Entity`. El primer que haurem de fer serà obtenir la interfície pare `IGameEntity`. Després ja podrem consultar la seva vida o informació estàtica (valors màxims, com ara ferides màximes, habilitat en armes...).

```C#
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

Llistar accions i obtenir-les
========================