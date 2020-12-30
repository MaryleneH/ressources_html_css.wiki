# Mémento CSS

Le CSS (Cascading Style Sheets) va permettre de mettre en forme la page HTML. 
Il se peut que certains très vieux navigateurs ne reconnaissent pas toutes les propriétes CSS3.  
Le site [CanIuse.com](https://www.caniuse.com/) permet d'obtenir la liste des explorateurs qui reconnaîtront ou ne reconnaîtront pas telle ou telle fonctionnalité. 

## Le CSS, ou est-ce que cela s'écrit ?

![bitmoji](https://sdk.bitmoji.com/render/panel/ded21d24-cb38-4e67-862b-4fcb8201f661-34d99585-49cf-4ff1-bdce-ee4ee11dd208-v1.png?transparent=1&palette=1&width=246)

On peut écrire du CSS : 

* Dans un fichier `.css` (c'est la méthode recommandée car plus simple à maintenir)      
* Dans l'entête (`<head>`) du fichier HTML   

[Sélecteur CSS3](https://www.w3.org/Style/css3-selectors-updates/WD-css3-selectors-20010126.fr.html#selectors)

## Choisir des fonts sympas   

![bitmoji](https://sdk.bitmoji.com/render/panel/78048204-cb40-44e7-ace4-a0064c4af63f-34d99585-49cf-4ff1-bdce-ee4ee11dd208-v1.png?transparent=1&palette=1&width=246)

Plusieurs sites :   
* [Fontsquirrel](https://www.fontsquirrel.com/)   
* [DaFont](https://www.dafont.com/fr/)   


***

## Le responsive design avec les Media Queries

Règles à appliquer pour changer le design d'un site afin qu'il s'adapte aux différentes tailles d'écran. Les Media Queries font partie des nouveautés de `CSS3`. Les Media Queries ne concernent pas que la résolution d'écran. On peut changer l'apparence d'un site en fonction du type d'écran, le nombre de couleurs, l'orientation de l'écran etc.    

**Appliquer une Media Query**    
- en chargeant une feuille de style `.css` différentes selon une condition (ex si la résolution de l'écran est inférieure à tant de px, charge le fichier `style_resolution.css`).    
- en ecrivant la règle directement dans un seul fichier `.css`    

1. Pour charger une feuille différente    
`<link rel="stylesheet" media="screen and (max-width: 1280px)" href="petite_resolution.css" />`     

2. Chargement des règles directement dans la feuille `.css`    


**Les règles disponibles**     

De nombreuses règles permettent de construire des Media Queries. Voici une première liste :    
- `color`: gestion de la couleur (bits/pixels)    
- `heigth` : hauteur de la zone d'affichage    
- `width` : largeur de la zone d'affichage    
- `device-heigth` et `device-width` : hauteur et largeur du périphérique    
- `orientation` : orientation du périphérique (paysage ou portrait)    
- `media`: type d'écran de sortie (`screen` : écran classique, `handheld` : périphérique mobile, `print` : impression, `tv`: télévision, `projection` : projecteur, `all` : tout type d'écran.)    

Toutes ces règles peuvent être combinées grâce aux mots clés suivants :     
- `only` : uniquement    
- `and` : et    
- `not` : non      

Exemple :    
`/* Paragraphes en bleu par défaut */`       
`p`    
`{`    
    `color: blue;`    
`}`

`/* Nouvelles règles si la fenêtre fait au plus 1024px de large */`     
`@media screen and (max-width: 1024px)`    
`{`    
    `p`
    `{`     
        `color: red;` 
        `background-color: black;`   
        `font-size: 1.2em;`   
    `}`    
`}`    

