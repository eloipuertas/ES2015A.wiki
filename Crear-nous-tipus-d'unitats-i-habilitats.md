
|Índex|
|:-----------------|
|1. [Creació de noves unitats](#creaci%C3%B3-de-noves-unitats)|
|2. [Creació de noves habilitats](#creaci%C3%B3-de-noves-habilitats)|
|····2.1 [Part general](#part-general)|
|····2.2 [Part opcional](#part-opcional)|

En aquesta secció s'explica com es creen noves unitats i habilitats. Per ara no parlarem d'habilitats sinó d'accions, ja que per convenció amb el grup C ha quedat així.

Creació de noves unitats
=========================

El primer que farem serà mirar que la raça de la nova unitat existeixi. Anirem a l'arxiu `Storage/EntityInfo.cs` i comprobarem que aquesta figuri en l'`enum` de `Races`. Sinó, simplement l'afegirem.

El següent pas es mirar que la unitat existeixi, de nou anirem a l'arxiu `Storage/UnitInfo.cs` i afegirem el tipus d'unitat si no existeix en l'`enum` anomenat `UnitTypes`.

Ara simplement crearem un document en format `JSON` en la carpeta `Resources/Data/Units`. El nom hauria de ser tant descriptiu com sigui possible, per exemple, `Skaven-Hero` si estem creant l'heroi Skaven. El contigut ha de ser l'especificat per `UnitInfo`, i per `EntityInfo` ja que es el pare d'aquesta primera.

Un example seria:

```json
{
    "race": "ELVES",
    "type": "HERO",

    "attributes": {
        "weaponAbility": 7,
        "projectileAbility": 6,
        "strength": 4,
        "resistance": 4,
        "wounds": 3,

        "attackRate": 0.3,
        "movementRate": 1.2
    },

    "resources": {
        "wood": 1,
        "metal": 2,
        "food": 1
    }
}
```

I això és tot, aquesta unitat ja podrà ser creada i utilitzada.

Creació de noves habilitats
=========================

El procés es composa de dues parts, una primera general i una altre opcional, segons el tipus d'habilitats que estem creant.

Part general
------------
Per començar tot el que farem serà afegir una nova clau al `JSON` (si no existeix) del tipus array:
```json
{
    [...]
    },
    "abilities": []
}
```

Ara, cada habilitat serà un objecte tipus `UnitAbility` dins d'aquest array:

```json
    actions: [
        {
            "name": "Nom habilitat",
            "weaponAbilityModifier": 1
        }
    ]
```

*Nota:* els camps no posats al `JSON` que existeixen a `UnitAbility` tenen un valor de `0` per defecte.

Si l'habilitat no ha de fer res en concret, és a dir, si solament ha d'aplicar els valors dels modificadors i no tenir funcionalitats especials o animacions, ja hem acabat. Del contrari, continua llegint.

Part opcional
-------------

Supossem que l'habilitat ha de realitzar algo en concret, i que com hem vist abans, es diu `Nom habilitat`. Podem crear una classe que heredi d'`Ability` i implementi tots els seus mètodes.

Tot el que hem de tenir en compte és que la classe s'ha de dir igual que l'acció però sense espais entre mig. En aquest class, la classe es diria `Nomhabilitat`.

Podeu veure un exemple de com implementar tal classe en `GenericAbility`.