 var element = document.getElementById('clickme');

    element.addEventListener('click', function() {
        alert("Vous m'avez cliqué !");
    }, false);



var myFunction = function() {
    alert("Vous m'avez cliqué !");
};
element.addEventListener('click', myFunction, false);