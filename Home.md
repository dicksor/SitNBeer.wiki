# Projet JEE architecture

## Les modèles (tables)

* Users
    * user_id
    * Email
    * Prénom
    * Nom
    * Password
* Bières
    * beer_id
    * bar_id
    * Nom
    * Fabriquant -> faut-il le sortir ??
    * Prix
    * Volume (alcool)
    * Volume (quantité)
    * stock
* User_bar
    * user_id
    * bar_id
* Bar
    * bar_id
    * Nom
    * Adresse
    * Nombre de table dispo
* Bar_Biere
    * beer_id
    * bar_id
* Commandes
    * Commande_id
    * User_id
    * Biere_id
    * Table (Contraintes <= Bar.NombreTable)
    * status_service (bière reçu ou non)


**A voir avec le prof pour les commandes**

## Les contrôleurs

* BarController
* BeerController
* CommandController
* UserController

## Les rôles

* Entreprises
* User / client
* Visiteur (peut voir tous les produits mais pas commander)

## Les vues

* Création de compte
* Login
* Créer un bar
* Ajouter une bière
* Gestion des commandes
* Créer une commande
* Recherche des bières (prix, string, volume, fabricant)
    * Dans quel bar
    * Le prix
    * Le volume
* Recherche de bar (par champ dans adresse -> ville, adresse, code postal, par nom)
    * L'adresse
* Afficher une page du bar avec les bières disponnibiles

**Les recherches doivent pouvoir utiliser plusieurs critères**

## Les routes

### Visitors

* /login
    * Connection
* /register
    * Création de compte
* /search/beer/{research parameters}
    * Recherche de bières par divers filtres
* /search/bar/{research parameters}
    * Recherche de bar par divers filtres
* /bar/{bar_id}
    * Afficher le menu du bar

### Client

* /add_command
    * Ajouter une commande
* /command -> utiliser l'id du user pour créer la page
    * Lister les commandes

### Enterprise

* /add_bar
    * Ajouter un bar
* /add_beer
    * Ajouter une bière
* /commands -> utiliser l'id du bar dont le user fait partie
    * Lister les commandes d'un bar, avec possibilité de les gérer

## Les dev tools

* Selenium
* JMeter
* Jenkins
* Docker

## Les dépendances

TODO
