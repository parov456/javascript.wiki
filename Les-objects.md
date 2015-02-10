Les objets sont simplement des collections d'informations (clefs et valeurs) entre accolades, comme ceci :

`var monObjet = {`
`clef ou  indice : valeur ou propriété,`
`clef: valeur,`
`clef: valeur;`
`};`

`var moi = {`
  `nom:"landry",`
  `age:25`
`};`

`____`

`2 façon de créer des objects :`

`var monObj = {`
    `clef1: valeur,`
    `clef2: valeur`
`}`

`var monObj = {};`
`myObj.clef1 = valeur;`
`myObj['clef2'] = valeur;`

**Object constructor:**

`var monObj = new Object();`
`myObj.clef1= valeur;`
`myObj['clef2'] = valeur;`


function Person(age, sex, work){
  this.age = age;
  this.sex  =sex;
  this.work = work;
}

var seb = new Person (23, 'masculin', 'javascript');

alert(seb.age);

**Ajouter une méthode via prototype**




