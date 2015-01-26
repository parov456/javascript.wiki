**Lors de la génération d'un formulaire en JS**

- Si il y a beaucoup d'éléments à créer,  diviser le script en deux : la structure du formulaire, et les champs. C'est plus propre, et on s'y retrouve mieux.
- Si les id et les name sont identiques, ne pas les répéter
exemple : 
`input.type = 'file';`
`input.id   = 'inputUpload';`
`input.name = input.id;`

-Liens et javascript : `<a href="javascript: alert('Vous avez cliqué !');">Cliquez-moi !</a>` !!INTERDIT!!

**Ecriture des fonctions :** 

`var element = document.getElementById('test');
element.addEventListener('click', function(){
alert ('test');
}, false);`

peut s'écrire aussi

`var myFunction = function(){
alert('test');
};
element.addEventListener('click', myFunction, false);
`
