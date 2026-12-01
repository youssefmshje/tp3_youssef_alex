# Guide d'utilisation d'AnyDesk — Espace Technicien

## Présentation et prérequis

AnyDesk permet aux techniciens de soutien de niveau 1 et 2 d'établir des sessions de télémaintenance à faible latence sur les postes Windows des utilisateurs, d'élever leurs privilèges administrateur face au contrôle de compte utilisateur (UAC) et de transférer des utilitaires de diagnostic.

## Installation et configuration du poste technicien

1. **Installation locale** : Téléchargez le client Windows sur https://anydesk.com/fr et exécutez l'installateur avec les droits administrateur.
2. **Activation du service système** : Sélectionnez « Installer AnyDesk » afin d'enregistrer le service en arrière-plan, indispensable pour maintenir la liaison lors d'un redémarrage du poste client.
3. **Durcissement de la sécurité** : Dans `Menu (☰) > Paramètres > Sécurité`, activez « Ne jamais afficher les demandes de session entrantes » sur votre poste technicien afin d'empêcher toute prise en main non sollicitée.
4. **Profil d'autorisations** : Configurez le profil par défaut pour activer le contrôle clavier/souris, la synchronisation du presse-papiers et l'affichage des informations système.

## Guide de connexion et élévation de privilèges

1. **Récupération de l'ID** : Consultez le billet d'incident dans GLPI pour relever l'identifiant AnyDesk fourni par l'utilisateur.
2. **Établissement de la liaison** : Saisissez l'identifiant dans le champ « Autre poste » en haut de l'interface AnyDesk et appuyez sur **Entrée**.
3. **Validation client** : Attendez l'acceptation manuelle de l'utilisateur (ou saisissez le mot de passe d'accès non surveillé s'il s'agit d'un serveur administré).
4. **Gestion de l'UAC (Droits Administrateur)** : Lorsqu'une fenêtre d'élévation Windows bloque l'affichage ou le contrôle, ouvrez le menu `Actions` (icône éclair) dans la barre d'outils supérieure, cliquez sur « Demander une élévation des privilèges » et authentifiez-vous avec un compte administrateur.

## Conseils d'utilisation et fonctionnalités avancées

- **Transfert de fichiers intégré** : Utilisez l'onglet « Parcourir les fichiers » dans la barre supérieure pour déposer des scripts correctifs ou récupérer les journaux d'événements Windows sans perturber la session.
- **Redémarrage contrôlé** : Privilégiez la commande `Actions > Redémarrer l'ordinateur distant` plutôt que le menu Démarrer de Windows afin que AnyDesk rétablisse automatiquement la session après le redémarrage.
- **Mode confidentialité** : Activez `Actions > Activer le mode confidentialité` lors de la saisie d'identifiants administrateur sensibles pour masquer l'affichage sur l'écran physique de l'utilisateur.
- **Traçabilité GLPI** : Consignez systématiquement l'identifiant du poste, l'heure de début et l'heure de fin d'intervention dans le suivi du billet GLPI.
