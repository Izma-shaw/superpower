# Spec de Conception - Application Web de Gestion de Location

## Contexte

L'objectif est de livrer une application web responsive de gestion locative permettant a un gestionnaire de piloter des logements, des locataires, des baux et des paiements depuis une interface simple. L'application doit reposer sur un frontend React, un backend Node.js + Express expose en API REST et une base SQLite locale.

Le premier livrable vise un MVP fonctionnel, propre et facile a lancer localement, avec des donnees de demonstration et une architecture suffisamment claire pour evoluer sans sur-ingenierie.

## Objectifs

- gerer les logements en creation, modification, suppression et consultation
- gerer les locataires en creation, modification, suppression et consultation
- creer et suivre les baux reliant logements et locataires
- enregistrer les paiements et suivre les statuts de reglement
- afficher un tableau de bord avec les indicateurs clefs et les anomalies de paiement
- securiser l'application avec authentification et gestion des roles

## Perimetre Fonctionnel

### 1. Authentification et roles

L'application propose une authentification locale par `email + mot de passe`. Les mots de passe sont haches en base. Le seed cree au minimum :

- un compte `admin` avec droits complets
- un compte `utilisateur` avec acces lecture seule

Permissions :

- `admin` : acces complet en lecture/ecriture sur les logements, locataires, baux et paiements
- `utilisateur` : acces en lecture seule sur toutes les pages applicatives

### 2. Gestion des logements

Chaque logement expose les champs :

- `reference`
- `adresse`
- `ville`
- `code_postal`
- `type_bien`
- `surface`
- `nb_pieces`
- `loyer_mensuel`
- `charges`
- `depot_garantie`
- `statut`

Fonctionnalites :

- ajouter un logement
- modifier un logement
- supprimer un logement
- lister et consulter les logements

Valeurs attendues pour `statut` :

- `disponible`
- `occupe`
- `maintenance`

Regles :

- un logement avec un bail actif doit etre marque `occupe`
- un logement sans bail actif redevient `disponible`, sauf si un administrateur l'a place en `maintenance`

### 3. Gestion des locataires

Chaque locataire expose les champs :

- `nom`
- `prenom`
- `telephone`
- `email`
- `date_naissance`
- `piece_identite`
- `situation_professionnelle`
- `revenus_mensuels`

Fonctionnalites :

- ajouter un locataire
- modifier un locataire
- supprimer un locataire
- consulter la fiche d'un locataire

### 4. Gestion des baux

Un bail relie un logement et un locataire avec les champs :

- `date_debut`
- `date_fin`
- `loyer`
- `charges`
- `statut_contrat`

Valeurs attendues pour `statut_contrat` :

- `actif`
- `termine`
- `resilie`

Regles :

- un seul bail actif est autorise par logement a un instant donne
- la creation d'un bail actif est refusee si le logement a deja un bail actif
- la creation, la modification du statut ou la cloture d'un bail met a jour le statut du logement concerne

### 5. Gestion des echeances et paiements

La creation d'un bail genere automatiquement les echeances mensuelles attendues entre `date_debut` et `date_fin`. Une echeance represente le montant theorique du mois pour le loyer et les charges.

Un paiement enregistre :

- le bail associe
- l'echeance associee
- la date de paiement
- le montant
- le mode de paiement
- une note optionnelle

Fonctionnalites :

- enregistrer un paiement
- consulter l'historique des paiements
- filtrer par logement, locataire et periode

Statuts de suivi affiches dans l'application :

- `paye`
- `en_retard`
- `impaye`

Regles :

- une echeance est `paye` si le cumul des paiements lies couvre le montant attendu
- une echeance est `en_retard` si sa date d'exigibilite est depassee et qu'un solde reste du
- une echeance est `impaye` si aucun paiement n'a ete recu apres la date d'exigibilite
- les statuts affiches au tableau de bord sont derives des echeances et des paiements en base

### 6. Tableau de bord

Le tableau de bord doit presenter :

- nombre total de logements
- nombre de logements occupes
- nombre de logements disponibles
- total des loyers encaisses
- liste des impayes et retards

Le tableau de bord doit rendre les anomalies visibles rapidement, avec acces direct vers les pages detaillees.

## Architecture Technique

### Structure de projet

Le depot est organise en plusieurs repertoires :

- `frontend/` : application React
- `backend/` : application Express et logique API
- `database/` : scripts SQL de creation et de seed
- `docs/` : documentation fonctionnelle et technique

### Frontend

Le frontend est une SPA React creee avec Vite. Il comprend :

- une page de connexion
- un shell applicatif responsive
- des pages dediees pour le tableau de bord, les logements, les locataires, les baux et les paiements
- des formulaires avec validation cote client
- des tableaux filtrables

Contraintes UX :

- interface sobre, lisible et responsive
- navigation laterale sur grand ecran et version adaptee sur mobile
- feedback utilisateur clair en cas de succes, d'erreur ou de validation incomplete

### Backend

Le backend Node.js + Express expose une API REST securisee. Il gere :

- l'authentification par JWT
- l'autorisation selon le role
- la validation des donnees recues
- les operations CRUD metier
- la generation d'echeances lors de la creation d'un bail
- les aggregations du tableau de bord

Organisation recommandee :

- `routes/` pour les endpoints
- `controllers/` pour l'orchestration HTTP
- `services/` pour les regles metier
- `repositories/` ou `models/` pour l'acces SQLite
- `middleware/` pour auth, gestion d'erreur et validation

### Base de donnees

SQLite contient au minimum les tables suivantes :

- `users`
- `logements`
- `locataires`
- `baux`
- `echeances`
- `paiements`

Relations attendues :

- un bail appartient a un logement et a un locataire
- une echeance appartient a un bail
- un paiement est rattache a un bail et a une echeance

## API REST

L'API couvre au minimum :

- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET/POST/PUT/DELETE /api/logements`
- `GET/POST/PUT/DELETE /api/locataires`
- `GET/POST/PUT /api/baux`
- `GET/POST /api/paiements`
- `GET /api/dashboard`

Principes :

- reponses JSON coherentes
- erreurs metier explicites
- codes HTTP adaptes
- endpoints proteges par authentification
- endpoints d'ecriture reserves au role `admin`

## Validation et Gestion des Erreurs

Le backend valide les donnees entrantes avant toute ecriture en base. Les formulaires frontend appliquent aussi des controles basiques pour guider l'utilisateur.

Cas d'erreur a couvrir :

- identifiants invalides a la connexion
- tentative de creation d'un bail sur logement deja occupe
- references ou relations inexistantes
- donnees numeriques ou dates invalides
- tentative d'ecriture par un utilisateur lecture seule

L'API doit renvoyer des messages exploitables par le frontend sans exposer de details techniques sensibles.

## Donnees de Demonstration

Le seed doit fournir des donnees realistes montrant plusieurs cas :

- logements disponibles, occupes et en maintenance
- plusieurs locataires
- baux actifs et termines
- echeances reglees, en retard et impayees
- au moins un compte `admin` et un compte `utilisateur`

## Tests et Verification

Le projet doit etre concu pour etre teste de maniere ciblee :

- tests backend sur les regles critiques : login, permissions, creation de bail, unicite du bail actif, generation d'echeances, calcul des statuts
- tests frontend sur les ecrans principaux et les flux utiles
- verification manuelle responsive sur desktop et mobile

## Livrables Attendus

- projet complet `frontend + backend`
- script de creation de base SQLite
- donnees de seed
- README d'installation et de lancement
- architecture lisible et dossier de documentation

## Hors Perimetre du Premier Livrable

Les elements suivants ne sont pas inclus dans ce MVP :

- gestion multi-agence ou multi-proprietaire
- signatures electroniques
- relances automatiques par email ou SMS
- import bancaire
- generation de quittances PDF

## Critere de Reussite

Le livrable est considere reussi si un utilisateur peut lancer l'application localement, se connecter avec un compte seed, creer et consulter logements, locataires, baux et paiements, puis visualiser un tableau de bord coherent avec les donnees et les statuts de suivi.
