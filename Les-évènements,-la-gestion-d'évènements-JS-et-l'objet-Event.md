**Récupérer les touches frappées par l'utilisateur**

`preventDefault()` -> bloque l'action d'un évènement comme `return false`
exemple : http://www.sdz-files.com/cours/javascript/part2/chap3/ex18.html ici c'est l'accès à la page qui est bloqué.

`keyCode` -> renvoie le code de la touche clavier. A utiliser avec `fromCharCode()` pour convertir le code en caractère.

`keyup` se déclenche lorsque vous relâchez une touche
`keydown` se déclenche au moment de l'appui sur la touche (voir `mousedown`)
`keypress`il sert uniquement à capter les touches qui écrivent un caractère, oublier ctrl, alt et autres
 
**Récupérer l'élément en relation avec un événement de souris**

`relatedTarget` -> ne s'utilise qu'avec les événements `mouseover` et `mouseout`.
Avec l'événement mouseout, elle vous fournira l'objet de l'élément sur lequel le curseur vient d'entrer ; avec l'événement `mouseover`, elle vous fournira l'objet de l'élément dont le curseur vient de sortir.

**Récupérer la position du curseur**

évènement : `mouseover`
propriétés : 
`clientX` -> récupère la position du cursor sur la position horizontal
`clientY` -> récupère la position du cursor sur la position vertical

exemple : `document.addEventListener('mousemove', function(e) {        position.innerHTML = 'Position X : ' + e.clientX + 'px<br />Position Y : ' + e.clientY + 'px';    }, false);`

**Récupérer l'élément à l'origine du déclenchement de l'événement**

`currentTarget` -> renvoit l'élément à l'origine de l'événement, et non pas ses enfants.

`target`-> Il s'agit de la cible de l'événement. C'est le nœud de l'arbre DOM concerné par le changement d'état associé à l'événement. Dans le cas d'un événement de souris par exemple, c'est l'élément le plus profond de l'arbre au-dessus duquel se trouve la souris.  Celle-ci permet de récupérer une référence vers l'élément dont l'événement a été déclenché (**exactement comme le this pour les événements sans le DOM ou avec DOM-0**)

`.remoteEventListener()` -> supprimer des évènements

`.addEventListener()` -> ajoute un evènement. `element.addEventListener(type, listener, boolean(en général false));`

`<span onclick="alert('Voici le contenu de l\'élément que vous avez cliqué :\n\n' + this.innerHTML);">Cliquez-moi !</span>`

**element.addEventListener**

`element.addEventListener(type, listener, useCapture);`
addEventListener permet l'assignation de gestionnaires d'évènements sur un élément cible. La cible d'un évènement peut être un nœud dans un document, le document lui-même, un élément window ou un objet XMLHttpRequest.

**Paramètres**

type 
    une chaîne représentant le type d'évènement à enregistrer.
listener 
    l'objet qui recevra une notification lorsqu'un évènement du type spécifié se produit. Il doit s'agir d'un objet implémentant l'interface EventListener interface, ou simplement une fonction JavaScript.
useCapture 
     Sachez simplement que l'on utilise généralement la valeur false pour ce paramètre. 

**L'objet Event**

Cet objet est bien particulier dans le sens où il n'est accessible que lorsqu'un événement est déclenché

`element.addEventListener('click', function(e) {
alert(e.type); //Ceci affiche le type de l'événement (click, mouseover, etc.)
}, false);`

L'argument « e » va récupérer une référence vers l'objet « Event »
Il est important de préciser que l'objet Event peut se récupérer dans un argument autre que e
