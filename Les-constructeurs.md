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