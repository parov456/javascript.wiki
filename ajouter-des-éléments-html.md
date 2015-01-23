**Cloner éléments HTML**

**Ajouter element HTML**

<body>
    <div>
        <p id="myP">Un peu de texte <a>et un lien</a></p>
    </div>

    <script>
        var newLink = document.createElement('a');

        newLink.id    = 'sdz_link';
        newLink.href  = 'http://www.siteduzero.com';
        newLink.title = 'Découvrez le Site du Zéro !';
        newLink.setAttribute('tabindex', '10');

        document.getElementById('myP').appendChild(newLink);

        var newLinkText = document.createTextNode("Le Site du Zéro");

        newLink.appendChild(newLinkText);
    </script>
</body>