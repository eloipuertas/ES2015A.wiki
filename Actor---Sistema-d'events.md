
|Índex|
|:-----------------|
|1. [Sistema d'events - Actor](#sistema-devents---actor)
|····1.1 [Introducció](#introducci%C3%B3)
|....1.2 [Evitar registrar-nos sempre](#evitar-registrar-nos-sempre)|
|....1.3 [Problemes amb `unregister` i `Destroy`](#problemes-amb-unregister-i-destroy)|
|····1.4 [Entenent la classe Actor\<T\>](#entenent-la-classe-actort)|
|····1.5 [Crear nous events i llençar-los](#crear-nous-events-i-llen%C3%A7ar-los)|
|····1.5 [Condicions per `register` i `fire`](#condicions-per-register-i-fire)|


Sistema d'events - Actor
===========

Introducció
-----------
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

És important recalcar que el mètode que se li passa a `register`solament pot tenir 1 únic paràmetre. Tot i ser un únic argument, aquest és de tipus `System.Object`, és a dir que en realitat pot ser qualsevol tipus, des d'un `GameObject` fins a una array o una `List`, pel que objectivament parlant no existeix tal limitació.. En una crida per defecte, aquest paràmetre contindrà el `GameObject` que està llençant l'event, però es pot modificar perquè no sigui així (més abaix ho veurem).

Mentre no fem res més, cada cop que la unitat sigui danyada, es cridarà el mètode. Ara bé, si volguéssim deixar de rebre l'event, solament hauríem de fer:

```c#
unit.unregister(Unit.DAMAGED, ui.onUnitDamaged);
```

I ja no rebríem més aquest event.


Evitar registrar-nos sempre
------------------

Com dèiem abans, si volem rebre un event cal registrar-nos d'aquest event. Però això planteja un problema, sempre que creem una unitat nova ens haurem de registrar de tots els events?

La resposta és **no**. Mirem per exemple la classe `Selectable`. Veureu que no hereda d'`Actor` sinó de `SubscribableActor`. De fet, per ser més exactes, de `SubscribableActor<Selectable.Actions, Selectable>` (s'assembla força a `Actor<Selectable.Actions>` no?).

Aquest és un tipus d'actor especial que ens permet registrar-nos automàticament de tots els objectes que vulguem (en aquest cas, tots els `Selectable`). I quan diem tots, vol dir tants els ja existents com els nous que es crearan en un possible futur.

Com ho farem? Mitjançant la classe `Subscriber`. Seguint l'exemple, seria `Subscriber<Selectable.Actions, Selectable>`. I podríem registrar-nos de tots els clicks, per exemple, fent:

```c#
// Supossant que tenim un metode `void onUnitSelected(System.Object obj)`
Subscriber<Selectable.Actions, Selectable>.get.registerForAll(Selectable.Actions.SELECTED, onUnitSelected);
```

Llestos, ja rebren notificacions de tots els objectes `Selectable` que es vagin creant en un futur, sense necessitat de registrar-nos a ells.

Aquest procés implica que abans de la destrucció de l'objecte que s'ha autoregistrar, es faci una crida a `unregisterFromAll`, per evitar problemes de memoria.

Problemes amb unregister i Destroy
-------------------
Com ja s'ha comentat, es molt important que abans de que l'objecte es destrueixi faci un `unregister` de totes aquelles accions a las que s'ha registrat.

Això implica un problema, estem obligant a mantenir una llista o una constància explícita de quins `register` hem fet i encara tenim pendents de fer un `unregister`. Per solucionar aquest problema s'introdueix l'`AutoUnregister`.

Un exemple en pseudocodi:

```c#
AutoUnregister auto = this;

auto += someActor.register(...);
auto += anotherActor.register(...);

...

auto -= someActor.unregister(...);
```

El següent codi el que fa es crear un objecte `AutoUnregister` assosiat a nosaltres mateixos (`this`). Notifiquem a aquest objecte, amb `+=` que ens registrem a 2 events.

Més tard, decidim fer un `unregister` manual, cosa que també notifiquem a l'objecte `auto` mitjançant `-=`.

Ara, quan destruim el nostre objecte, l'`AutoUnregister` s'encarregarà de fer automàticament l'`unregister` que encara no em fet de l'actor `anotherActor`.

Ja no hem d'estar pendents de fer els `register`/`unregister` de forma manual quan es fa el `Destroy`.

*Nota*: Per poder fer servir `AutoUnregister`, l'objecte associat ha d'heredar d'`IObserver`, en detall: `Actor` o `Observer`, ambdós són `MonoBehaviour`.

Entenent la classe Actor\<T\>
-----------------
El primer que crida l'atenció d'aquesta classe es la `T` aquesta.

> Què significa? Què fa?

El nom estrictament correcte és `generic type` (`template` per Java/C++), però parlant de forma més planera es diu que la `T` (que podria ser qualsevol altre paraula vàlida en C#) serveix per generalitzar la classe.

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


I ara, `SubscribableActor`. A més de la `T` accepta una `S`, pero si us fixeu en el codi, aquesta `S` no s'utilitza en cap moment.

La única funció d'aquesta `S` és la de discriminar entre dos `SubscribableActor` que actuen sobre una mateixa `T` però diferents objectes.

Supossem que les classes `A` i `B` actuen les dos sobre `Actions`, però jo solament vull autoregistrar-me de totes les `A`. Si fes `A : Actor<Actions>` i `B : Actor<Actions>`, com diferenciaríem un `Actor` de l'altre? En canvi, si fem `A : SubscribableActor<Actions, A>` i `B : SubscribableActor<Actions, B>`, discernir entre els dos és quelcom trivial.

Per l'ho demés, la única diferència és que l'`Start` del `SubscribableActor` crida a `Subscriber` per informar de la nova creació.

Crear nous events i llençar-los
-----------------

Si es dóna el cas que volguem crear un nou event, tot el que s'ha de fer és afegir-lo al `enum` pertinent de l'`Actor` en qüestió. Fet això, ja podrà ser usat en el `register` per altres classes.

Ara, quan ens interessi notificar d'aquest event, solament haurem de fer una crida (supossem que l'event nou es `Unit.MOVEMENT_START`)

```c#
fire(Unit.MOVEMENT_START);
```

Llestos, ja tenim un event nou funcionant.

Ara bé, com dèiem abans això passarà per defecte el `gameObject` com a paràmetre, si volguéssim enviar quelcom diferent simplement faríem:

```c#
fire(Unit.MOVEMENT_START, VARIABLE_A_ENVIAR);
```

Condicions per `register` i `fire`
-----------------
Quan treballem amb `Subscriber` i amb `SubscribableActor`(s) podem seleccionar quins elements volem que ens notifiquin, quins no i, dels qui sí, sota quines condicions.

Això es pot especificar utiltizant el tercer paràmetre de `Subscriber`, que demana un objecte de tipus `ActorSelector`.

Aquest permet especificar 2 funcions (lambdes o no), en els següents camps:
* `registerCondition`: Funció `bool` que acepta un paràmetre `GameObject` i retorna true si vol registrar-se'n, false sino
* `fireCondition`: D'igual forma que l'anterior, però s'aplica solament als objectes dels quals estem registrats i, ha de retornar true quan volguem rebre la notificació.

El selector per defecte té la següent forma:
```c#
new ActorSelector()
{
  registerCondition = x => true;
  fireCondition = x => true;
}
```

Així doncs, veiem que per defecte sempre retorna true, fent que l'actor sigui retrocompatible amb anteriors versions.