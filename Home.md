# Introduction
Ce document a pour but de vous expliquer l’architecture du projet et comment il a été construit.
Cette application utilise le framework javascript **Meteor 1.2.1**.

# Origine et problèmatique du projet
Avec l’arrivée d’internet et des connexions haut débits ces dernières années, le partage d’informations n’a cessé de grandir. La facilité aujourd’hui de télécharger un film récent ou le dernier album de votre chanteur préféré donne accès à plusieurs TO de données.  Le plus souvent les personnes qui télécharge des films les stocks de manière non-ordonnée sans renommer les fichiers. C’est très courant d’avoir plusieurs dizaines de films avec des noms de fichier qui ne correspondent pas correctement au film concerné et qui sont à plusieurs endroits différents sur les disques durs.

**Comment retrouver tous ces films et les afficher de façon logique ?**

Ce projet répond à cette question via un travail de groupe effectué dans le cadre du Centre Professionnel du Nord Vaudois. Ce projet est effectué lors du 1er semestre de la formation de Technicien Web par 3 étudiants.

# Objectifs principale du projet
Créer une application qui permet de récupérer les films d’un support de stockage, les rechercher sur une API et pouvoir faire des fonctions de tri/recherche/affichage.  

# Requis
Pour continuer le développement de cette application il vous faut connaître **javascript** ainsi que le framework **Meteor** ([documentation](http://docs.meteor.com/#/basic/))

# Stockage des données
Pour le stockage de données nous utilisons un SGBD en NoSQL appelé **MongoDB**.   

[www.mongodb.org/](https://www.mongodb.org/)  

Les données sont stockées sous formes de collections, chaques champs d'un enregistrement peut être diffèrent d'un autre.

Notre application crée **trois collections distinctes** :

1. Extensions : Collection contenant toutes les extensions de formats vidéos

2. Sources : Collection contenant une liste des répertoires à scanner.

3. Movies : Collection contenant toutes les informations concernant un film (contient aussi son chemin).

# Packages locaux
Deux packages locaux sont au centre de l'application

## filemonitor

### Quésaco
Ce package analyse les sources et déclenche des events lorsqu'un fichier et ajouter et / ou supprimer

### Méthode publique
```javascript
// Both : relance la synchronisation et rechargeant les sources et les extensions
filemonitor.both();
// Sources : relance la synchronisation en rechargeant les sources seulement
filemonitor.sources();
// Extensions : relance la syncronisation en rechargeant les extensions seulement
filemonitor.extensions();
// On : ajoute un callback pour la création, modification ou suppression d'un fichier
filemonitor.on('create',function(file){ ... });
filemonitor.on('update',function(file){ ... });
filemonitor.on('delete',function(file){ ... });
```

## themoviedb

### Quésaco
Nous avons décider d'utiliser l'API Themoviedb. C'est elle qui nous donne toutes les informations sur les films recherché.

### Demander une clé API
Pour pouvoir l'utiliser, il faut faire une demander de clé sur [www.themoviedb.org](http://www.themoviedb.org) et la coller dans le fichier `settings.json` à la racine du projet.

### Méthode publique
```javascript
// Search : fait une recherche et retourne les résultats obtenus
themoviedb.search('Avatar');
// Find : cherche les informations précises pour un film
themoviedb.find(19995);
// Algo : parse le nom d'un fichier, retourne les infos précises du film si il le trouve
themoviedb.algo('The.Staying.Alive.S05E02.720p.HDTV.x264-KILLERS[rartv].mkv');
```

# Architecture
Description de l’arborescence de l’application : videojs

-- client : Il s’agit de la partie front end de notre application elle contient toutes les vues ainsi que leurs événements (actions exécutées lors d’un clic sur un document).  

-- collections : Contient toutes les déclarations de collection. C’est dans ce packages que l’on génère nos trois collections : Extensions, movies, sources.

-- lib : Contient uniquement le router (effectue le rooting des urls de l’application).

-- packages : Deux packages qui gère les fichiers système et l'API. 

-- public : Packages contenant toutes les images ainsi que les polices de l’application.

-- server : Contient tous les fichiers utilisés par le serveur. 

# Description des fichiers

dossier client :

> Chaques dossier de templates possède la même arborescence (details, detailsNoTmdb, header, home, movie, sources, template)  : 
* un dossier de Template générique : 
  * *.html : Il s'agit du Template en lui-même.
  * events.js : Contient tous les évènements du Template (click sur un bouton etc ...).
  * helpers.js : Ce fichier est utilisé pour retourner des valeurs à notre Template. Par exemple pour retourner un boolean.
  * *.css : Fichier contenant le style css spécifique au Template.

* css : Contient tous les fichiers css généraux à l'application. Lorsque vous avez besoins d'ajouter une règle css pour un Template. Veuillez ajouter la nouvelle règle dans le dossier du Template.

* details : Template détails, il est utilisé pour afficher tous les détails d'un film après la sélection de celui-ci depuis la home page. Il affiche en outre une description, la liste des acteurs, son coût etc...

* detailsNoTmdb : Template permettant d'afficher dans la vue **détails** que aucun film n'as été trouvé. Ce Template est affiché uniquement si l'api the moviedb ne nous retourne aucun film.

* header : Template permettant d'afficher le menu à gauche lorsque l'utilisateur est sur la **home page**.

* home : Template principal, il fait le lien avec les autre Template. Si l'application détecte aucune source on appelle automatiquement le Template **source**. 

* movie : Template pour la jaquette du film. Cette jaquette est uniquement utilisée dans la **home page** ( la home page boucle dessus suivant le nombre de film trouvé ). Ce Template gère le fait qu'il n'y est pas d'information sur le film ( l'api n'as pas trouvé le film ).

* lib : Dossier contenant tous les fichiers javascript nécessaire au fonctionnement de la web application.
    > Meteor charge en priorité les fichiers nommé en main.\*. Ensuite il charge les fichiers dans les sous-répertoires avant les fichiers dans les répertoires parents. En sommes, les fichiers à la racine sont chargé en dernier.

* sources : Template de configuration, il permet d'ajouter, supprimer des sources. C'est ici aussi où l'on peut afficher ou masquer les films non trouvés.

* template : Contient les templates générique, 404, app, loading
  * app.html : Template central chargé par Meteor lorsqu'il s’initialise.
  * loading.html : Affiche uniquement le logo de l'application pendant le chargement de celui-ci.
  * 404.html : Affiche le template 404, Il est afficher lorsque une ressources inconnue est demandée.
    
* collections :
  * extensions.js : Génère / charge la collection **"Extensions"**. Elle contient toutes les extensions par défaut. Ces extensions par défaut sont contenues dans le fichier de configuration settings.json situé à la racine du projet.
  * movies.js : Génère / charge la collection **"Movies"**. Elle contient la totalité des informations sur les fichiers scannés ainsi que des informations concernant les films.

Cette attribut est la uniquement lorsque l'api n'a pas trouvé le film ou lorsque l'utilisateur a choisi de supprimer le film à l'aide de l'interface "\_nosearch".

  * sources.js : Génére / Charge la collection **"Sources"**. Elle contient la liste des chemins vers les dossiers à scanner. 

  * lib : Contient le routeur de notre application, c’est lui qui redirige les url vers les bons Templates.

  * packages : contient les deux packages locaux filemonitor et themoviedb

  * public : Contient toutes les images ainsi que les polices de la web application.

  * server : Dossier back-end.
    * file : Scan l’arborescence des sources, ajoute des évènements afin de détecter les changements dans le système de fichier (ajout, suppression de fichier (film)).
    * themoviedb : Ajoute un observer sur la collection **"Movies"**. Lorsque un nouveau document est ajouté à la base de donnée on recherche ces informations à l'aide de l'objet themoviedb (packages/themoviedb.js).
    * default_extension : Charge les extensions par défaut au démarrage du serveur si la collection **"Extensions"** est vide. Il utilise le fichier settings.json pour récupérer la liste d'extension par défaut .

# Collections

## Collection "Extensions"
Voici un exemple d'un document :
```json
{
"_id": "a2eJWDMgLJ8ZJkpzS",
"extension": ".webm",
"createAt": 1450444573179,
"updateAt": 1450444573179
}
```

## Collection "Movies"

Voici un exemple d'un document lorsque un film n'a pas été trouvé :  
```json
  {
    "_id": "STLWQi4HPEPRzvtzu",
    "path": "C:\\Users\\user_name\\Desktop\\video\\to54564to.avi",
    "filename": "to54564to.avi",
    "createAt": 1450451580093,
    "updateAt": 1450451580093,
    "_nosearch": true
  }
```

Voici un exemple d'un document lorsque un film a été trouvé :
```json
{
  "_id": "JSLXJav5zqmaGm47r",
  "path": "C:\\Users\\use_name\\Desktop\\video\\Avatar.mkv",
  "filename": "Avatar.mkv",
  "createAt": 1450444595047,
  "updateAt": 1450444595047,
  "themoviedb": {
    "adult": false,
    "backdrop_path": "/5XPPB44RQGfkBrbJxmtdndKz05n.jpg",
    "belongs_to_collection": {
      "id": 87096,
      "name": "Avatar",
      "poster_path": "/oexAr649CHHdS0akKEDiHQT1qIk.jpg",
      "backdrop_path": "/9s4BM48NweGFrIRE6haIul0YJ9f.jpg"
    },
    "budget": 237000000,
    "genres": [
      {
        "id": 28,
        "name": "Action"
      },
      {
        "id": 12,
        "name": "Aventure"
      }
    ],
    "homepage": "",
    "id": 19995,
    "imdb_id": "tt0499549",
    "original_language": "en",
    "original_title": "Avatar",
    "overview": "Malgré sa paralysie, Jake Sully, un ancien marine immobilisé dans un fauteuil roulant, est resté un combattant au plus profond de son être. Il est recruté pour se rendre à des années-lumière de la Terre, sur Pandora, où de puissants groupes industriels exploitent un minerai rarissime destiné à résoudre la crise énergétique sur Terre. Parce que l'atmosphère de Pandora est toxique pour les humains, ceux-ci ont créé le Programme Avatar, qui permet à des \"pilotes\" humains de lier leur esprit à un avatar, un corps biologique commandé à distance, capable de survivre dans cette atmosphère létale. Ces avatars sont des hybrides créés génétiquement en croisant l'ADN humain avec celui des Na'vi, les autochtones de Pandora.",
    "popularity": 4.658541,
    "poster_path": "/iHyW1522lgxAY76jCqMD1dA60DK.jpg",
    "production_companies": [
      {
        "name": "20th Century Fox",
        "id": 25
      }
    ],
    "production_countries": [
      {
        "iso_3166_1": "US",
        "name": "United States of America"
      }
    ],
    "release_date": "2009-12-18",
    "revenue": 2781505847,
    "runtime": 166,
    "spoken_languages": [
      {
        "iso_639_1": "en",
        "name": "English"
      }
    ],
    "status": "Released",
    "tagline": "Entrez dans le monde de Pandora.",
    "title": "Avatar",
    "video": false,
    "vote_average": 7,
    "vote_count": 7045,
    "trailers": {
      "quicktime": [],
      "youtube": [
        {
          "name": "Bande annonce VF HD",
          "size": "HD",
          "source": "KyFoIvQgr8U",
          "type": "Trailer"
        }
      ]
    },
    "images": {
      "backdrops": [
        {
          "aspect_ratio": 1.77777777777778,
          "file_path": "/5XPPB44RQGfkBrbJxmtdndKz05n.jpg",
          "height": 1080,
          "iso_639_1": null,
          "vote_average": 5.88311688311688,
          "vote_count": 47,
          "width": 1920
        },
        {
          "aspect_ratio": 1.77777777777778,
          "file_path": "/xSxlmtLz2NYtO07N4WexY1y53pl.jpg",
          "height": 1080,
          "iso_639_1": null,
          "vote_average": 5.83758503401361,
          "vote_count": 49,
          "width": 1920
        }
      ],
      "posters": [
        {
          "aspect_ratio": 0.704095112285337,
          "file_path": "/6YZ2Cc4kYN4OLa13Yu4C6lIVHW3.jpg",
          "height": 2271,
          "iso_639_1": null,
          "vote_average": 0,
          "vote_count": 0,
          "width": 1599
        }
      ]
    },
    "keywords": {
      "keywords": [
        {
          "id": 1463,
          "name": "culture clash"
        },
        {
          "id": 2964,
          "name": "future"
        }
      ]
    },
    "credits": {
      "cast": [
        {
          "cast_id": 242,
          "character": "Jake Sully",
          "credit_id": "5602a8a7c3a3685532001c9a",
          "id": 65731,
          "name": "Sam Worthington",
          "order": 0,
          "profile_path": "/9XzAE3ZnCnazub4xrSY8YBN7sNq.jpg"
        },
        {
          "cast_id": 3,
          "character": "Neytiri",
          "credit_id": "52fe48009251416c750ac9cb",
          "id": 8691,
          "name": "Zoe Saldana",
          "order": 1,
          "profile_path": "/phTTdRgxoJmenhtmXxfmCfpvGbX.jpg"
        }
      ],
      "crew": [
        {
          "credit_id": "539c47ecc3a36810e3001f87",
          "department": "Art",
          "id": 496,
          "job": "Production Design",
          "name": "Rick Carter",
          "profile_path": null
        },
        {
          "credit_id": "539c482cc3a36810c1002062",
          "department": "Art",
          "id": 1032536,
          "job": "Production Design",
          "name": "Robert Stromberg",
          "profile_path": "/gqP1k0dJxRVj08xudosdROOn2UK.jpg"
        }
      ]
    }
  }
}
```

## Collection "Sources"
Voici un exemple d’un document 
```json
{
    "_id": "t4PBQ2A8baNWRs4kJ",
    "source": "C:\\Users\\user_name\\Desktop\\video",
    "createAt": 1450444595035,
    "updateAt": 1450444595035
}
```


# Routing

| Ressource URI  |                 Description                      |
|     ---        |                    ---                           |
|  /             | Charge la home page (Template **home.html**)     |
|  /film/:id     | Charge la vue détail (Template **details.html**), :id -> _id (clef primaire du document dans la collection **"Movies"**) si la clef primaire est invalide on redirige sur le / |  

# Description des fonctionnalités

L'application regroupe plusieurs actions possibles.
* Ajout/suppression de chemins systèmes pour récupérer les fichiers vidéos.
* Affichage des films via l'interface.
* Système de recherche.
  * Par le nom
  * Par le nom du fichier
  * Par un membre du staff (réalisateur, etc)
  * Par un acteur
  * Par une année de début/fin
  * Par les genres (action, animation, etc...)
* Cacher/afficher les films non trouvé par l'API.  
* Affichage des détails d'un film.  
  * Informations détaillées, description, score des votes, jaquette, acteurs, photo divers du film.  
* Modification/suppression du film (si l'API à trouvé le mauvais film).    
* Informer l'utilisateur que le système est en recherche de films.

# Conclusion

Au stade actuel l'application est fonctionnelle, elle pourrait avoir plusieurs améliorations dans de prochaines versions :
* Gestion des séries et épisodes (Grosse fonctionnalités).  
* Trouvé une alternative pour la dépendance d'internet avec l'API.  
* Un système de pagination pour alléger le navigateur de l'utilisateur. 
* Utiliser une clé d'API illimitée.

# P.S.
En cas de problème, ´# meteor reset´ ça fait pas d'mal :+1: