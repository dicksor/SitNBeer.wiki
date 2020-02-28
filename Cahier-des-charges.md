# Cahier des charges  Projet Java EE - Sit’n Beer 
 
Nom du projet :​ Sit'n Beer 
Membres et classe :  
* Capocasale Romain, INF3dlma 
* Freiburghaus Jonas, INF3dlma 
* Moulin Vincent, INF3dlma 

## Description :

Le but du projet est de créer une application web permettant de simplifier les commandes dans des bars. L’idée serait que lorsqu’on arrive dans un établissement on puisse se rendre sur le page du bar, puis sélectionner ce que nous souhaiterions commander. La commande serait alors envoyée sur la console d’administration du bar qui pourrait alors traiter la demande. 

## Objectifs : 

Trois rôles différents seraient disponible. premièrement le compte entreprise permettrait d’ajouter des bières et de recevoir des commandes. Ensuite un second compte serait un compte utilisateur logué qui pourrait consulter les bières et passer commande, ensuite un rôle visiteur qui permettrait de simplement consulter les produits. 
 
Différents formulaires de saisie permettraient de : 
 
* Créer un compte utilisateur 
* Ajouter un bar 
* Ajouter/modifier des bières 
* Passer une commande 
 
Il serait également possible faire une recherche via une barre de recherche : 
 
* Pour trouver un bar 
* Trouver une bière dans un bar 
 
Lors d’une recherche ou d’affichage des produits/bars, les informations seront paginées afin d’offrir une meilleure visibilitée. 
 
Les commandes arriveront en temps réel sur la console d'administration du bar. Les employés pourront alors consulter les commandes dans l’ordre antéchronologique et valider la commande une fois celle-ci préparée. 

## Objectifs supplémentaires : 

* Possibilité de fermer les commandes lorsque le bar est fermé. 
* Ajouter une checkbox dans le formulaire de modification des bières indiquer qu’elle n’est plus disponible pour le moment. 
* Possibilité pour le bar de refuser une commande d’un utilisateur 
 
 