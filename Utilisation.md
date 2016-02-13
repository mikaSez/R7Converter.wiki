# Introduction
L'utilisation de chaque logiciel doit se faire de manière séparée. 

## EtoR
EtoR est l'application qui fait la conversion de EAST vers Reveal.js
La conversion tente de garder un maximum des détails de la présentation d'origine tout en offrant un look&feel approchant de l'idée du second framework. 

### Portée de la conversion 

La conversion englobe les styles suivants : 
* Couleur du fond ;
* Type de la police;
* Couleur des titre;
* Couleur des liens;
* Couleur du texte.


La conversion englobe les éléments suivants : 
* Listes;
* HTML;
* Paragraphes;
* Multi-colonnes;
* Emphases ; 
* Liens internes ; 
* Listes de définitions ;
* Liens externes. 

### Plus de la conversion 

* Gestion des navigateurs principaux (firefox uniquement pour EAST);
* Gestion de la coloration syntaxique dans le HTML.

### Utilisation

#### Pré-requis

L'application utilise le Python de version 3.5.1 (https://www.python.org/downloads/)
Il utilise de plus les librairies suivantes devant se trouver chez l'utilisateur : L-XML, BS4.
Pour installer ces librairies sur un distributif linux (ubuntu, debian) faire les commandes suivantes : 
```
apt-get install python-bs4
apt-get install python-lxml
```
Pour les autres se référer au : http://www.crummy.com/software/BeautifulSoup/bs4/doc/#installing-beautiful-soup

#### Démarrage

*L'application réécrit les fichiers sans avertissement!*

Le fichier à démarrer est le EtoR.py
```
python EtoR.py
```

#### Contrôles

##### Choose Entry 
Choisir le fichier XML à convertir.

##### Choose exit directory
Choisir le nom du fichier de sortie. Par défaut le même que l'emplacement du fichier XML. 

##### Disable custom styles 
Le style beige de Reveal sera utilisé à la place des styles spécifiés dans EAST. 
Il n'est possible d'utiliser les autres styles par défaut de Reveal qu'en les spécifiant à la main dans le fichier HTML généré.

