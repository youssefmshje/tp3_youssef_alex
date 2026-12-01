# Guide d'utilisation d'AnyDesk pour le technicien

## Présentation

Du côté technicien, AnyDesk permet de se connecter rapidement sur les postes Windows des utilisateurs pour diagnostiquer les pannes. Il permet aussi d'utiliser les droits administrateur quand une fenêtre UAC apparaît et d'envoyer des fichiers utiles au dépannage.

## Installation et réglages sur le poste technicien

1. Téléchargez AnyDesk pour Windows sur https://anydesk.com/fr et lancez l'installation en tant qu'administrateur.
2. Choisissez l'option « Installer AnyDesk » pour que le service tourne en fond. C'est important si on doit redémarrer l'ordinateur du client et reprendre la session tout de suite après.
3. Allez dans `Menu (☰) > Paramètres > Sécurité` et cochez « Ne jamais afficher les demandes de session entrantes » pour éviter que quelqu'un essaie de se connecter sur votre propre poste.
4. Vérifiez que les permissions de base sont bien activées, soit le contrôle clavier et souris, le copier coller et l'affichage des infos du système.

## Se connecter au poste du client

1. Ouvrez le billet dans GLPI pour récupérer le numéro AnyDesk que le client a envoyé.
2. Entrez ce numéro dans la barre « Autre poste » en haut d'AnyDesk et appuyez sur **Entrée**.
3. Attendez que l'utilisateur clique sur « Accepter » de son côté (ou entrez le mot de passe d'accès automatique s'il s'agit d'un serveur déjà configuré).
4. Si une fenêtre administrateur Windows (UAC) bloque l'écran, ouvrez le menu `Actions` (l'icône d'éclair en haut), cliquez sur « Demander une élévation des privilèges » et entrez un compte administrateur.

## Conseils utiles pendant une intervention

* Vous pouvez utiliser l'onglet « Parcourir les fichiers » en haut de la fenêtre pour envoyer un outil ou récupérer des journaux Windows sans couper la session.
* Si le poste doit redémarrer, passez par `Actions > Redémarrer l'ordinateur distant` au lieu du menu Démarrer. Comme ça, AnyDesk se reconnecte automatiquement après le redémarrage.
* Si vous devez taper un mot de passe administrateur, activez `Actions > Activer le mode confidentialité` pour cacher l'affichage sur l'écran du client.
* Pensez toujours à noter le numéro AnyDesk du poste, les tests faits et la solution finale directement dans le billet GLPI avant de le fermer.
