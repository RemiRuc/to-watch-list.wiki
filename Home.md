Voilà comment le site est construit : 

Toutes les pages de navigations sont à la racine (bonne idée, j'en sais rien x) )

Il y en a 6 pour le moment :

Lorsque l'on est pas connecté :
* index.php : la page d'accueil avec le formulaire de connexion
* inscription.php : la page pour s'inscrire
* verification.php : la page qui permet de valider le compte (voir plus)

***

Accès lorsque l'on est connecté :
* user.php : page d'accueil d'un utilisateur connecté où apparaît toutes ses series)
* series.php : page qui s'affiche lorsque l'on souhaite afficher les détails d'une serie)
* createserie.php : page avec formulaire qui permet de créer une serie

***

En plus de cela on trouve 3 templates :
* head.php : permet d'inclure plus facilement dans le header les scripts et les styles (voir exemple d'implémentation)
* bdd.php : permet de se connecter à la base de donné
* check.php : permet de verifier si l'utilisateur est bien connecté, sinon il est renvoyé à index.php

Sur chaque page où seul un utilisateur connecté peut accéder, il faut donc inclure ses lignes là :

`<?php 
session_start(); 
include('templates/check.php');
include('templates/bdd.php');`

et dans le header inclure celle-là après la balise <title> :

`<?php include('templates/head.php') ?>`