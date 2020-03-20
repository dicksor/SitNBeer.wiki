# Projet JEE architecture

## Permission
* home -> tout le monde
* showBars -> tout le monde
* showBeers -> tout le monde
* createBar -> accessible entreprise
* createBeer -> accessible entreprise
* createOrder -> accesible client
* viewOrder(client) -> accessible client
* viewOrder(entreprise) -> accessible entreprise
* viewHistory(entreprise) -> accessible entreprise

## Les modèles (tables)

* Users
    * user_id
    * Email
    * Prénom
    * Nom
    * Password
	* Role
	* Active
* Role
	* id
	* role
* Bières
    * beer_id
    * bar_id
    * Nom
    * Fabriquant
    * Prix
    * Volume (alcool)
    * Volume (quantité)
    * stock
* Bar
    * bar_id
	* user_id
    * Nom
    * Adresse
    * Nombre de table dispo
* Commandes
    * Commande_id
    * User_id
    * Biere_id
    * Table (Contraintes <= Bar.NombreTable)
    * status_service (bière reçu ou non)

## Les contrôleurs

* HomeController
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

* /login -> UserController, {get, post}
    * Connection
* /register -> UserController, {get, post}
    * Création de compte
* /beer/search -> BeerController, {get}
    * Recherche de bières par divers filtres
* /bar/search -> BarController, {get}
    * Recherche de bar par divers filtres
* /bar/{bar_id} -> BarController, {get}
    * Afficher le menu du bar

### Client

* /command/create -> CommandController, {post}
    * Ajouter une commande
* /command/client -> CommandController, {get} (utiliser l'id du user pour créer la page)
    * Lister les commandes

### Enterprise

* /bar/create -> BarController -> {get, post}
    * Ajouter un bar
* /beer/create -> BeerController -> {get, post}
    * Ajouter une bière
* /command/bar -> CommandController, {get} (utiliser l'id du bar dont le user fait partie)
    * Lister les commandes d'un bar, avec possibilité de les gérer

## Les dev tools

* Selenium
* JMeter
* Jenkins
* Docker

## Les dépendances

TODO
