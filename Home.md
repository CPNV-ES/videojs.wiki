# Introduction
Ce document a pour but de vous expliquer l’architecture du projet et comment il a été construit.
Cette application utilise le Framework **Meteor**. Nous prenons en considération que vous connaissez déjà ce Framework.

# Objectifs principale du projet
Créer une application qui permet de récupérer les films d’un support de stockage, les rechercher sur une API et pouvoir faire des fonctions de tri/recherche/affichage.  

[www.meteor.com/](https://www.meteor.com/)

# Stockage des données
Pour le stockage de données nous utilisons un SGBD en NoSQL appelé **MongoDB**.   

[www.mongodb.org/](https://www.mongodb.org/)  

Les données sont stockées sous formes de collections, chaque champs d'un enregistrement peut être diffèrent d'un autre.

Notre application crée **trois collection distinct** :

1. Extensions : Collection contenant toutes les extensions de formats vidéos

2. Sources : Collection contenant une liste des répertoires à scanner.

3. Movies : Collection contenant toutes les informations concernant un film (contient aussi sont chemin).

# API
Cette application utilise une api :

## themoviedb 
Cette api permet de faire les requêtes directement à themoviedb. C'est elle qui nous donne toutes les informations sur les films recherché. Pour pouvoir utiliser l'application il faut créer un compte sur [www.themoviedb.org](www.themoviedb.org) et faire une demande de clé d'API.

[www.themoviedb.org/](https://www.themoviedb.org/)

# Architecture
Description de l’arborescence de l’application : videojs

-- client : Il s’agit de la partie front end de notre application elle contient toutes les vue ainsi que leurs évènements (action exécutée lors d’un clic sur un élément).  

-- collections : Contient toutes les déclarations de collection. C’est dans ce packages que l’on génère nos trois collections : Extensions, movies, sources.

-- lib : Contient uniquement le router (effectue le rooting des url de l’application).

-- packages : Deux packages qui gère les fichiers système et l'API. 

-- public : Packages contenant toutes les images ainsi que les polices de l’application.

-- server : Contient tous les fichiers utilisé par le serveur. 

Explication du fonctionnement général de l'application : comment elle rechercher des filmes comment elle inscrit ces données etc...

# Description des fichiers

Ici une description plus détaillée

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

* header : Template permettant d'afficher le menu à gauche lorsque l'utilisateur est sur la ** home page **.

* home : Template principal, il fait le lien avec les autre Template. Si l'application détecte aucune source on appel automatiquement le Template ** source **. 

* movie : Template pour la jaquette du film. Cette jaquette est uniquement utilisée dans la **home page** ( la home page boucle dessus suivant le nombre de film trouvé ). Ce Template gère le fait qu'il n'y est pas d'information sur le film ( l'api n'as pas trouvé le film ).

* lib : Dossier contenant tous les fichier javascript nécessaire au fonctionnement de la web application.
    > Meteor charge en priorité les fichier nommé en main.\*. Ensuite Meteor charge les fichiers dans les sous-répertoires avant les fichiers dans les répertoires parents , afin que les fichiers inclus dans le sous-répertoire le plus profond sont chargés en premier, les fichiers dans le répertoire racine soient chargés en dernier.

* sources : Template de configuration, il permet d'ajouter, supprimer des sources. C'est ici aussi où l'on peut  afficher ou masquer les films non trouvés.

* template : Contient les templates générique, erreur 404, app, loading
  * Pendant le chargement Meteor charge le Template **app.html** qui lui-même charge le Template **loading.html**.
    * app.html : Est chargé uniquement pendant que Meteor s’initialise. Ce Template charge le template loading.
    * loanding.html : Affiche uniquement le logo de l'application pendant le chargement de celui-ci.
    
* collections : Génére les collection au nivau de notre base de données.
  * E

-- lib

-- packages

-- public

-- server

# Description des actions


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
* Informer l'utilisateur que le système est en recherche de films (API limitée) 

# Origine et problèmatique du projet
Avec l’arrivée d’internet et des connexions haut débits ces dernières années, le partage d’informations n’a cessé de grandir. La facilité aujourd’hui de télécharger un film récent ou le dernier album de votre chanteur préféré donne accès à plusieurs TO de données.  Le plus souvent les personnes qui télécharge des films les stocks de manière non-ordonnée sans renommer les fichiers. C’est très courant d’avoir plusieurs dizaines de films avec des noms de fichier qui ne correspondent pas correctement au film concerné et qui sont à plusieurs endroits différents sur les disques durs.

**Comment retrouver tous ces films et les afficher de façon logique ?**

Ce projet répond à cette question via un travail de groupe effectué dans le cadre du Centre Professionnel du Nord Vaudois. Ce projet est effectué lors du 1er semestre de la formation de Technicien Web par 3 étudiants.


# Conclusion

Au stade actuel l'application est fonctionnelle, elle pourrait avoir plusieurs améliorations dans de prochaines versions :
* Gestion des séries et épisodes (Grosse fonctionnalités)  
* Trouvé une alternative pour la dépendance d'internet avec l'API  
* Un système de pagination pour alléger le navigateur de l'utilisateur  
* Utiliser une clé d'API illimitée