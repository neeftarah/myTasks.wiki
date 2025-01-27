# Description générale
L'application "To-Do List Avancée" permettra aux utilisateurs de gérer des tâches personnelles avec des fonctionnalités évolutives. Chaque utilisateur pourra créer, modifier, supprimer et consulter ses tâches. Les tâches peuvent être organisées par projets et priorisées. L'API inclut des tests unitaires et fonctionnels (PHPUnit), des tests end-to-end (Cypress) et un frontend moderne avec Vue.js.

# MVP : Version basique (API seule)
## Fonctionnalités essentielles
1. Gestion des tâches :
    * Créer une tâche avec :
        * Titre
        * Description (optionnelle)
        * Date d'échéance (optionnelle)
        * Statut (A faire, En cours, Terminée)
    * Lire une tâche spécifique.
    * Lister toutes les tâches.
    * Modifier une tâche existante.
    * Supprimer une tâche.
2. Validation des données :
    * Les champs obligatoires sont validés (titre).
    * Validation des formats (exemple : date d'échéance).
3. Pagination des tâches :
    * Permettre de limiter le nombre de résultats renvoyés (par exemple 10 par page).
4. Documentation API :
    * Générer une documentation Swagger grâce à API Platform.
5. Tests :
    * Tests unitaires avec PHPUnit.
    * Tests de validation de schémas et de réponse.

# Version intermédiaire : Ajout de la gestion utilisateur
## Fonctionnalités supplémentaires
1. Authentification utilisateur :
    * Authentification avec JWT (via LexikJWTAuthenticationBundle).
    * Enregistrement d'un utilisateur.
    * Connexion utilisateur (récupération du token JWT).
2. Gestion des permissions :
    * Chaque utilisateur ne peut gérer que ses propres tâches.
3. Amélioration des tâches :
    * Ajout d'une notion de priorité (Haute, Moyenne, Basse).
    * Filtres par :
        * Statut
        * Priorité
        * Date d'échéance (avant ou après une date donnée).
4. Tests avancés :
    * Tests d'intégration avec l'authentification.
    * Tests de sécurité (par exemple, un utilisateur ne peut pas accéder aux tâches d'un autre).

# Version avancée : Frontend avec Vue.js
## Fonctionnalités supplémentaires
1. Frontend Vue.js :
    * Une interface utilisateur pour :
        * Se connecter.
        * Visualiser ses tâches dans une liste (avec pagination et filtres).
        * Créer, modifier et supprimer des tâches via des formulaires.
    * Notifications ou alertes sur les actions réussies ou échouées (ex. : tâche supprimée).
    * Gestion d'états avec Vuex ou Pinia (pour gérer les données localement).
2. Sécurité renforcée :
    * Middleware côté frontend pour vérifier la présence d'un token JWT avant chaque requête.
    * Déconnexion automatique en cas d'expiration du token.
3. Tests end-to-end :
    * Tests avec Cypress pour valider le parcours utilisateur (exemple : connexion, ajout de tâche, déconnexion).

