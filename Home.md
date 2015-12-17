Welcome to the videojs wiki!

Tables des matières temporaire

# Introduction
Ce document a pour but de vous expliquer l’architecture de cette application. Cette application utilise le Framework Meteor. Nous prenons en considération que vous connaissez déjà ce Framework.

# Stockage des données
Pour le stockage de donnée nous utilisons un SGBD en NoSQL appelé **MongoDB **. Les données sont stockées sous formes de collections, chaque champs d'un enregistrement peux être diffèrent d'un autre.

Notre application créer trois collection distinct :

1. Extensions : Collection contenant toutes les extensions de format video

2. Sources : Collection contenant une liste des répertoires à scanner.

3. Movies : Collection contenant toutes les informations concernant un film ( contient aussi sont chemin ).

# Api utilisée
Cette application utilise plusieurs api :

* themoviedb : cette api permet de faire les requetes directement à the movieDB. C'est elle qui nous donnes toutes les informations sur les films recherché.

# Architecture
Description de l’arborescence de l’application : videojs

-- client

--- css

--- bindTmdb

--- details

--- detailsNoTmdb

--- header

--- home

--- lib

--- movie

--- sources

--- template

-- collections

-- lib

-- packages

-- public

-- server

# Description des fichiers
# Description des actions
# Description des fonctionalités
# Conclusion
