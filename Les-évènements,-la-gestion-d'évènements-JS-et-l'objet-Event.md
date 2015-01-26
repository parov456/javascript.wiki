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
