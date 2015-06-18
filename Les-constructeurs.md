``function Personne(nom, age) {
  this.nom = nom;
  this.age = age;
}

// Recréons bob et susan, en utilisant notre constructeur
var bob = new Personne("Bob Smith", 30);
var susan = new Personne("Susan Jordan", 25);
// Aidez-nous à créer george, dont le nom est "George Washington" et qui a 275 ans.

var george = new Personne("George Washington", 275);

var carre = new Object();
carre.longueurCote = 6;
carre.calcPerimetre = function() {
  return this.longueurCote * 4;
  //this.longueurCote = longueurCote;
};
// Aidez-nous à définir une méthode pour calculer l'aire ici
carre.calcAire = function(){
  return this.longueurCote * this.longueurCote;
  //this.longueurCote = longueurCote;
};

var p = carre.calcPerimetre();
var a = carre.calcAire();


// Notre constructeur de Personne

function Personne(nom, age){
    this.nom = nom;
    this.age = age;
}


// Maintenant, nous pouvons créer un tableau de personnes

var famille = new Array();
famille[0] = new Personne ("alice", 30);
famille[1] = new Personne ("bob", 42);
famille[2] = new Personne ("michelle", 8);
famille[3] = new Personne ("timmy", 6);


// Parcourez votre nouveau tableau

for(var i = 0; i < famille.length; i++){
    console.log(famille[i].nom);
}

Voir dernière section codeacademy les objects1 30/33