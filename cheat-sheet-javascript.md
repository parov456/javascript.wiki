23/01/2015 TP 3 objet dans tableau A FAIRE

`.addEventListener()` -> voir doc spéciale

a voir dans http://openclassrooms.com/courses/dynamisez-vos-sites-web-avec-javascript/manipuler-le-code-html-partie-2-2

`.insertAfter()` -> cette fonction n'existe pas on la créer depuis une fonction : 

`function insertAfter(newElement, afterElement) {
    var parent = afterElement.parentNode;`
	
    `if (parent.lastChild === afterElement) { // Si le dernier élément est le même que l'élément après lequel on veut insérer, il suffit de faire appendChild()
        parent.appendChild(newElement);
    } else { // Dans le cas contraire, on fait un insertBefore() sur l'élément suivant
        parent.insertBefore(newElement, afterElement.nextSibling);
    }
}`

`insertBefore()` permet d'insérer un élément avant un autre. Elle reçoit deux paramètres : le premier est l'élément à insérer, tandis que le deuxième est l'élément avant lequel l'élément va être inséré. 
Exemple : `paragraph.insertBefore(emphasis, paragraph.lastChild);`

`replaceChild()` -> remplace des élément HTML

`.cloneNode()` requiert 2 paramètre boolénan: `true `ou `false`. 
`true`:  si vous désirez cloner le nœud AVEC ses enfants et ses différents attributs.
`false`:  si vous désirez cloner le nœud SANS ses enfants et ses différents attributs.

**Ajouter des éléments HTML :**

`document.getElementById` -> selectionne un élément par son id
`document.createElement` -> créer un noeud textuel
`document.createTextNode` -> ajouter une chaine de caractère à un élément HTML créer

`appendChild` -> insère ajoute un élément en tant que dernier enfant de l'éléméent ciblé ex :  `document.getElementById('myP').appendChild(newLink);`

**Cibler/se déplacer dans de noeuds textuel, éléments HTML**

`nextSibling` et `previousSibling` sont deux propriétés qui permettent d'accéder respectivement au nœud suivant et au nœud précédent.

`childNodes` retourne un tableau contenant la liste des enfants d'un élément

`nodeValue` ou `data` permet de récupérer le contenu d'un noeud textuel. Ne s'applique que sur des noeuds textuels. ex: <p>test test test </p> test est un noued textuel.

`nodeName` Renvoie le nom du nœud courant dans une chaîne

**Retournent des éléments HTML mais prennent en compte les noeuds textuels :**

`lastChild` permet d'accèder au dernier élément d'un noeud.
exemple lastChild : 
`var paragraph    = document.getElementById('myP');`
`var lastChild = paragraph.lastChild;`
`alert(lastChild.firstChild.data);`

`firstChild` permet d'accèder au premier élément d'un noeud.

exemple firstChild : 
`var paragraph = document.getElementById('myP');`
`var first = paragraph.firstChild;`
`alert(first.nodeValue);`

**Retournent que des éléments HTML et permettent d'ignorer les nœuds textuels (espace...) :**

`firstElementChild`
`lastElementChild`
`nextElementSibling`
`previousElementSibling`

exemple : `<div>` `<p id="myP">Un peu de texte, <a>un lien</a> et <strong>une portion en emphase</strong></p>` `</div>`->alert(paragraph.firstChild()); renvoie le a.

`nodeType` retourne un nombre, qui correspond à un type de nœud

`.parentNode() `permet d'accéder à l'élément parent d'un élément : 

`.getElementById()`Cette méthode permet d'accéder à un élément en connaissant son ID qui est simplement l'attribut id de l'élément 

`<div id="myDiv"> `
    `<p>Un peu de texte <a>et un lien</a></p>`
`</div>`
`<script>`
    `var div = document.getElementById('myDiv');`
    `alert(div);`
`</script>`

`.getElementsByTagName()` Cette méthode permet de récupérer, sous la forme d'un tableau, tous les éléments de la famille<br/>
`.htmlFor` -> ajouter un attribut for
`.getAttribute()` : récupérer un attribut<br/>
`.setAttribute()` : éditer un attribut<br/>
exemple :  
`var div = document.createElement('div');`
`div.setAttribute('text-align', 'center'); et non div.style = 'text-align:center';`

`.innerHTML()` ou `textContent()` : innerHTML permet de récupérer le code HTML enfant d'un élément sous forme de texte. innerText() récupère tout sauf les balises.<br/>
`.querySelector()` :<br/>
`.querySelectorAll()` :<br/>
, `.querySelector()` ou `.querySelectorAll()`<br/>
`.parseInt` convertir la chaîne de caractères en nombre<br/>
`.shift()` retire le premier élément d'un tableau<br/>
`.pop()` retire le dernier élément d'un tableau<br/>
`.split()` va couper la chaîne de caractères à chaque fois qu'elle va rencontrer une espace<br/>
`.join()` inverse de split<br/>
`.length` compte la longeur d'un caine de caractère "sqdsqd".length;<br/>
`.prompt` renvoie une alert avec un champs pour saisir et récupéré une information.<br/>
confirm("Je vais bien");
prompt("Allez-vous bien ?");

    Les chaînes de caractères (e.g. "Les chiens aboient !")
    Les nombres (e.g. 4, 10)
    Les booléens (e.g. false, 5 > 4)

    === égal à
    !== Différent de

Modulos : Quand % est placé entre deux nombre, l'ordinateur va diviser le premier nombre par le second et retourner le reste de cette division.Donc si nous faisons 23 % 10, nous divisons 23 par 10, ce qui fait 2 et un reste de 3. Donc 23 % 10 vaut 3.

Plus d'exemples :
17 % 5 vaut 2
13 % 7 vaut 6

.subtring();

1. Les trois premières lettres de "Batman"
"Batman".substring(0,3);

2. Les lettres 4 à 6 de "portable"
"portable".substring(3,6);

console.log("Hamburgers".substring(3,10)); -> burgers

variable :

var monNom = "test";     
console.log(monNom);

var test = "test"; et test = "test"; ne se comporte pas pareil. Dans un if/else le test = "test"; est correctement pris en compte mais pas l'inverse;

opérateur logique :

&& ET

true && true;    // => true
true && false;   // => false
false && true;   // => false
false && false;  // => false

|| OU

true || true;     // => true
true || false;    // => true
false || true;    // => true
false || false;   // => false

NON



!true; // => false
 !false; // => true 

