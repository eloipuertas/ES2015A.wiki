A continuació s'explica de forma ràpida com utilitzar l'eina Git des de consola.

Clonar el repositori
========

En primer lloc voldrem anar a la carpeta on descarregar el projecte. Per exemple, si el vols a `C:\Github` faries `cd /C/Github`.

A continuació clonem el projecte: `git clone https://github.com/eloipuertas/ES2015A.git`, amb el que tindríem el projecte a `C:\Github\ES2015A`

Les comandes explicades a continuació se suposa que son executades des de dins d'aquest directori.

Moure's a la branca de treball
========

Quan clonem el projecte estarem a la branca `master`. Això es pot comprobar fàcilment amb la comanda `git branch`. La branca en la que actualment estem treballant tindrà un * davant.

A més, si estem fent servir Git Bash (windows), la branca apareixerà al final de la ruta actual abans de cada input.

Supossem que som del grup 'D' i volem anar a la branca corresponent al nostre grup (suposem que ja està creada, sinó més abaix s'explica com). Aquesta branca rep el nom de `devel_d`.

Simplement farem: 
```
git checkout devel_d
```

Podem canviar `devel_d` pel nom de qualsevol branca, les quals poden ser consultades amb `git branch -a`.

*Nota:* A l'afegir `-a` a la comanda, aquesta retorna les branques locals (descarregades) i les remotes. Independentment de si es local o remota (excepte HEAD), podem fer un checkout a aquesta utilitzant solament la última part.

Per exemple, si veiem `remotes/origin/gh-pages`, podem fer `git checkout gh-pages` per anar a aquesta branca.


Crear una nova branca
========

Normalment, quan treballem amb una issue en concret, voldrem crear una nova branca per aquesta. El motiu principal per crear una branca nova i no treballar directament a `devel_x` és, simplement, per evitar conflictes amb altres commits (que ja gestionarem en la integració/merge).

Dit això, si som del grup "D" i volem treballar en una issue referent a "API d'unitats", podríem per exemple crear una nova branca anomenada `devel_d-unit_api`.

Hi ha moltes formes de fer-ho, però la més sencilla crearà la branca **a partir de la actual** i ens hi mourà. Per tant, sent el grup "D" farem:

```
git checkout devel_d  # Com que crearem a partir de la branca actual, ens movem a "devel_d"
git checkout -b devel_d-unit_api  # Branch creada i ja hi som
```

El primer cop que intentem fer un push amb un branca nova, no podrem fer simplement `git push`, doncs remotament la branca `devel_d-unit_api` encara no existeix. Per tant, el que farem serà un push especificant destí i branca:

```
git push origin devel_d-unit_api
```

En endavant ja podrem fer simplement `git push`.

*Nota: Per fer el primer push, que crea la branch remotament, no és necessari afegir nou codi ni editar res. Podem fer el push immediatament després del checkout*

*Nota2: Realment no és necessari enviar la branca remotament, sempre es pot treballar en local, fer un merge (com més endavant veurem) i pujar directament la branca sobre la que hem fet el merge.*


Afegir arxius i fer un commit
========

Supossem que estem al directori principal i volem fer un commit de tots els arxius modificats. Simplement farem:

```
git add .
git commit
```

Si solament volguéssim, per exemple, fer un commit de la carpeta Assets, faríem: `git add Assets/` en lloc de `.`.

Ara tenim el commit fet, però solament en local, cal enviar-l'ho a Github:

```
git push
```

No és necessari fer un `push` per cada `commit`, automàticament enviarà tots els commits que tinguem en local, no solament l'últim.

He borrat un arxiu però al fer el commit, no es reflecteix
========

Quan fem canvis i els afegim per fer un commit, fent servir la comanda `git add .` (on `.` es un directori, en aquest cas, l'actual).

Ara bé, aquesta comanda solament té en compte els arxius modificats, però no els borrats ni els moguts. Si volem que també els tingui en compte farem servir.

```
git add . -A
```

I el següent commit ja tindrà en compte tals arxius borrats i moguts.

He codificat en una branca que no tocava
==========
Si encara no has fet `commit`, tranquil, no passa res. Simplement fes un `checkout` a la branca on vulguis fer el commit i ja està. No perdràs cap canvi, així que no et preocupis.

Si ja has fet el commit, tot i que hi ha mètodes per arreglar-ho, són perillosos i poden reescriure l'arbre de referències del repositori, i per tant no les explicarem.

Donat aquest cas, pots si vols modificar el missatge del commit per esclarir que realment no hauria d'anar a la branca aquesta. Pots editar el missatge de l'últim commit (**si no has fet `push` encara**) amb:

```
git commit --amend
```

Si ja has fet el `commit`, o `push`, i encara vols treballar a la teva branca, fes un merge cap aquesta.

Integrar canvis entre branques
========

Supossem que ja hem fet els canvis que volíem en al branca `devel_d-unit_api` i que els volem integrar a la branca de treball del nostre grup. Se suposa que prèviament ja hem fet commits en aquesta branca. Farem:

```
git checkout `devel_d`
git merge `devel_d-uni_api`
```

Si tot va bé ja estarem i podràs saltar la secció següent.


Arreglant conflictes d'un merge
========

Del contrari tindrem conflictes a resoldre. Per arreglar-ho ens dirigirem als arxius que ens indica aquesta última comanda i buscarem blocs semblants a:
```
<<<<<<< HEAD
    codi_1
=======
    codi_2
>>>>>>> branch-a
```

Això indica que allí on nosaltres vam escriure un cert codi, algú altre també hi va escriure alguna altre cosa. Com sabem si cal mantenir `codi_1`, `codi_2` o ambdós?

No hi ha cap norma ni regla general, la única forma és mirar els commits indicats en aquetes línies:
* Per exemple, `HEAD` indica l'últim commit en la branca `devel_d` (sobre on hem fet merge)
* Però també podria haver-hi un hash d'un commit, tipus `dff804cf0c3af9d353d919ea1f2528b472748303`. En aquest cas, podem veure el commit i els canvis que va fer des de: https://github.com/eloipuertas/ES2015A/commit/HASH, o sigui, `https://github.com/eloipuertas/ES2015A/commit/dff804cf0c3af9d353d919ea1f2528b472748303`.

Observant els canvis en aquests commits i els nostres propis haurem de decidir que borrar i/o editar. Evidenment cal borrar les línies `<<<<... =====... >>>>>...`.

Un cop arreglats els conflictes farem:
```
git add .
git commit
```

Deixarem el missatge per defecte i acceptarem. Merge fet.


Integrar solament un commit
=======

Imaginem que estem treballant sobre `devel_c-fix_map` pero necessitem un commit que s'ha fet en `devel_d-unit_api`. Ara bé, un merge complet de les dues branques podría introduir masses conflictes.

El que farem s'anomena `cherry-pick`, és a dir, integrar un commit d'una altre branca en la nostra. Imaginem que el commit que necessitem té per hash `dff804cf0c3af9d353d919ea1f2528b472748303`. Si no el sabem, el podem consultar o desde github, apareix en la URL quan veiem el commit, o amb la comanda `git log` i buscant el commit.

Un cop tenim l'hash i estem en la branca a on volem integrar el commit, farem:

```
git cherry-pick dff804cf0c3af9d353d919ea1f2528b472748303
```

Com en els merge, això pot anar perfectament bé o produir conflictes. Per resoldre els possibles conflictes ho farem de la mateixa forma que amb un `merge`, com s'explica a l'anterior apartat.


Borrar un branca
================

Ara que ja hem acabat de fer la API de les unitats volem borrar aquesta branca, `devel_d-unit_api`, perque ja no ens serveix i solament molesta.

Farem:

```
git branch -d devel_d-unit_api
```

Si a més a més vam fer un (o més) `push` d'aquesta branca, caldrà borrar remotament:

```
git push origin :devel_d-unit_api
```

There is no tracking information for the current branch.
=============
És possible que en clients git moderns es perdi, sobretot al fer pulls quan hi ha noves branques, la informació d'on s'ha de pujar una branca.

Com està comentat més adalt, una cosa es la branca local `devel_d-unit_api` i l'altre la remota `remotes/origin/devel_d-unit_api`. Normalment ambdues es corresponen en nom, en aquest cas `devel_d-unit_api`, però podrieu triar que no fos així.

En qualsevol cas, si no sabeu el nom de la branca remota, ho podeu consultar amb `git branch -a`.

Com diu el missatge d'error, el problema es que git no sap a quina branca remota associar la branca local. En aquest cas, com que sabem que els noms es corresponen, simplement farem:

```
git branch --set-upstream-to=origin/devel_d-unit_api devel_d-unit_api
```

I problema solucionat. *Fixa't que s'ha omés la part de `remotes/`, doncs ja ho té en compte automàticament*

Alternativament, sempre podem fer un `pull` indicant origen i branca:

```
git pull origin devel_d-unit_api
```