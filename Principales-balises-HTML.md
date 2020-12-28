# Mémento      
![bitmoji](https://sdk.bitmoji.com/render/panel/61fdb940-6c68-4fbc-8f98-377e8bc5a4af-34d99585-49cf-4ff1-bdce-ee4ee11dd208-v1.png?transparent=1&palette=1&width=246)
## Balises pour organiser le texte  
## Balises pour créer des liens   

Ecrire des pages Web, sans savoir faire de lien hyper-texte serait vraiment dommage ! 😆🤣  
**C'est l'essence même du WEB.**     

la balise **`<a></a>`** est donc très importante car c'est grâce à elle que l'on peut :   
* naviguer d'une page à l'autre   
* naviguer d'un site à l'autre   
* télécharger des fichiers depuis une page web  

***

L'un des principaux attributs est **`href`**.
Cet attribut permet d'indiquer vers quelle page on veut renvoyer (la destination du lien).   
(exemple : `<a href = "https://www.insee.fr/fr/accueil">site insee</a>` donnera <a href = "https://www.insee.fr/fr/accueil">site insee</a>)

On peut également spécifier comme attributs : 
- hreflang : langue de destination   
- media : type de média pour lequel pour lequel le lien est prévu.   
- type : le [MIME](https://fr.wikipedia.org/wiki/Multipurpose_Internet_Mail_Extensions) de la ressources de destination
- title : une info bulle avec le texte passé en paramètre de cet attribut apparaîtra
- target = "_blank" : une autre page s'ouvrira lorsque l'on cliquera sur le lien

Pour faire un lien commandant l'envoi d'un e-mail ✉️ 
`<a href = "mailto:marylene.henry@gmail.com>envoyez moi un mail</a>` donnera <p><a href = "mailto:marylene.henry@gmail.com">envoyez moi un mail 📧 </a></p>   
 

Les élements contenus peuvent également être cliquable 👍 
<a href ="https://github.com/MaryleneH" title = "Cliquez sur cette image pour voir !">![bitmoji](https://sdk.bitmoji.com/render/panel/3184fac1-45a0-4deb-ab70-35c81b789238-34d99585-49cf-4ff1-bdce-ee4ee11dd208-v1.png?transparent=1&palette=1&width=246)</a>


Pour faire télécharger un fichier - c'est extrêmement simple ✔️     

`href = "nom du fichier à télécharger"` : exemple : href ="mon_fichier.zip"


***



## Balise pour insérer une image   

L'insertion d'une image se fait grâce à la balise `<img/>`. Cette balise se trouve généralement à l'intérieur d'un paragraphe (et donc d'une balise `<p></p>`).    
Depuis HTML5, la balise figure permet également d'afficher une image. (voir dans les fichiers exemple présents dans ce repo pour avoir une idée de comment cela s'écrit). 


***

## Créer des tableaux   

En `HTML`, il est possible de créer des **tableaux simples ou complexes**. 🔡 🧮    
La balise `<table>` `</table> ` est la principale balise - puisqu'elle permet d'indiquer le début et la fin du tableau.     

`<tr>` `</tr>` indique le début de la ligne d'un tableau.   
`<td>` `</td>` indique le début et la fin d'une cellule.   
En `HTML`, un tableau se construit en ligne puis en indiquant le contenu des différentes cellules.   
Pour mettre en forme le tableau, cela se fait grâce aux propriétés CSS.     

On peut également ajouter une ligne d'en-tête -  grâce à la balise `<th>` `</th>`    

`<caption>` `</caption>` : balise pour ajouter un titre au tableau. Avec la propriété `CSS` `caption-side`, il est possible de préciser le positionnement du titre.     

Pour construire des tableaux plus complexes, il est possible de diviser le tableau en trois parties :     
- l'en-tête que l'on définira grâce à la balise `<thead></thead>`    
- le corps du tableau (le centre) défini grâce à la balise `<tbody></tbody>`    
-  le pied du tableau défini par la balise `<tfoot></tfoot>`    

Même si cela est déroutant, il est conseillé d'écrire ces balises dans l'ordre suivant :    
- `<thead></thead>`    
- `<tfoot></tfoot>`    
et      
- `<tbody></tbody>`    

Enfin, il est possible de **fusionner des cellules** d'un tableau.     
Pour cela, il suffit d'utiliser un attribut de la balise `<td></td>`      
- pour la fusion de colonnes, on utilise l'attribut `colspan`    
- pour la fusion de lignes, on utilise l'attribut `rowspan`    


***



## Créer des formulaires    
📄 📟 

La balise `<form></form>` permet de définir un formulaire.    
On peut définir un champ de saisie grâce à la balise `<input></input>`    
Quelques attributs intéressants :     
- `name` (pour utiliser pour un traitement php par exemple   
- `id` pour lier à la balise `<label></label>` (permet d'ajouter un titre au champ de saisie
- `maxlength`pour indiquer le nombre de caractères maximum    
- `placeholder` pour indiquer en grisé un exemple de champ de saisie    
- `value` pour mettre une valeur par défaut     
- `type`: `email` (pour indiquer qu'il faut renseigner un e-mail 📧 ), `url` (pour indiquer qu'il faut renseigner un e-mail), `tel`(pour un numéro de téléphone), `number`(un nombre - on peut y ajouter les attributs `min` et `max` et `step`.) , `range` (un curseur pour sélectionner un nombre), `color` (sélectionner une couleur), `date`(sélectionner une date). `search` (champ de recherche). `checkbox` (pour une boîte à cocher - avec l'attribut `ckecked`), `radio` (bouton radio)    

balise `<select></select>` pour une liste déroulante.     
balise `<fieldset></fieldset>

Attribut `autofocus` pour que le curseur soit directement dans un champ au chargement de la page.    
Attribut `required` oblige le visiteur à remplir le champ avant envoi du formulaire.  

**Pour faire un button** : `<input type = submit>envoyer</input>` 


***

 
## Ajouter l'audio et la vidéo   

![bitmoji](https://sdk.bitmoji.com/render/panel/0590ca28-a5f5-4b5d-8c01-8c0492cf834f-34d99585-49cf-4ff1-bdce-ee4ee11dd208-v1.png?transparent=1&palette=1&width=246)

C'est l'une des choses très appréciées en `HTML5` : la possibilité d'utiliser des balises pour ajouter de l'audio ou de la vidéo (et donc de ne pas passer par un plug-in Flash par exemple).   

Les balises importantes :    
- `<audio></audio>` : pour ajouter une ressource audio    
- `<video></video>`: pour une ressource vidéo    

_Quelques principes simples à retenir :_    

**Les formats audio** (MP3, AAC, OGG, WAV ....)    
**Les formats vidéo** composé de  3 éléments (un format conteneur : MP4, AVI ..., un codec audio : MP3, AAC, OGG..., un codec vidéo : H.264, Ogg Theora ...)    
Pour convertir un format vidéo --> [Miro Video](http://www.mirovideoconverter.com/)  

**Pour l'audio **    

`<audio src="musique.mp3"></audio>` 
  
les attributs intéressants :     
- `controls`  : pour ajouter les boutons « Lecture », « Pause » et la barre de défilement     
- `width`  : pour modifier la largeur de l'outil de lecture audio    
- `loop`  :   la musique sera jouée en boucle 
- `autoplay`  : la musique sera jouée dès le chargement de la page     

Pour définir plusieurs formats (au cas où le navigateur ne lise pas un format)    

`<audio controls>`    
    `<source src="hype_home.mp3">`    
    `<source src="hype_home.ogg">`    
`</audio>`    

**Pour une vidéo**

`<video src="sintel.webm"></video>`

les attributs intéressants : 

- `poster`  : image à afficher à la place de la vidéo tant que celle-ci n'est pas lancée.     
- `controls`  : pour ajouter les boutons « Lecture », « Pause » et la barre de défilement.     
- `width`  : pour modifier la largeur de la vidéo.    
- `height`  : pour modifier la hauteur de la vidéo.    
- `loop`  : la vidéo sera jouée en boucle.    
- `autoplay`  : la vidéo sera jouée dès le chargement de la page.    

