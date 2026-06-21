# PROC-001 — Création d'un utilisateur Active Directory

## Objectif
Créer un nouvel utilisateur dans Active Directory afin de lui permettre d'accéder aux ressources du domaine.

## Prérequis
* Diposer d'un compte administrateur Active Directory
* Être connecté à un contrôleur de domaine ou à un poste d'administration
* Avoir les informations de l'utilisateur à créer :
  * Nom
  * Prénom
  * Identifiant
  * Service
  * Mot de passe initial

 ## Procédure

 ### 1. Ouvrir la console Active Directory

 ```cmd
dsa.msc
```

La console "Utilisateurs et ordinateurs Active Directory" s'ouvre.

### 2. Sélectionner l'unité d'organisation

* Naviguer dans l'arborescence du domaine
* Sélectionner l'OU correspondant au service concerné

Exemple :

```text
Entreprise.local
|____ Uutilisateurs
|____ Informatique
```

### 3. Créer le nouvcel utilisateur

* Clic droit sur l'OU
* Nouveau
* Utilisateur

Renseigner :

* Prénom
* Nom
* Nom d'ouverture de session

Exemple :

```text
Nom : Dupont
Prénom : Pierre
Identifiant : pdupont
```
Cliquer sur "Suivant".

### 4. Définir le mot de passe

Saisir un mot de passe temporaire.

Options recommandées :

* L'utilisateur doit changer le mot de passe à la prochaine ouverture de session
* Le mot de passe n'expire jamais (désactivé)

* Cliquer sur "Suivant" puis "Terminer" .

### 5. Vérifier la création du compte 

Contrôler :

* Présence du compte dans l'OU
* Nom d'utilisateur correct
* Compte activé

## Validation

La procédure est considérée comme réussie lorsque :

* Le compte apparaît dans Active Directory
* L'utilisateur peut ouvrir une seesion sur le domaine
* Le changement de mot de passe est demandé lmors de la première connexion

## Compétences démontrées

* Administration Active Directory
* Gestion des identitées
* Gestion des comptes utilisateurs
* Windows Server
* Support systèmes
