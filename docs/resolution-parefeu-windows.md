# Débloquer une application bloquée par le pare-feu Windows

## Symptômes du problème

Une application précise n'arrive plus à se connecter au serveur local ni à recevoir de données et affiche une erreur de connexion ou un délai dépassé. Cependant, le navigateur web et les autres programmes continuent d'avoir accès à Internet normalement.

## Comment vérifier d'où vient le blocage

1. Vérifiez d'abord que la connexion Internet de base fonctionne bien en ouvrant un site web sur le poste.
2. Ouvrez le pare-feu Windows Defender avancé en appuyant sur `Win + R`, puis tapez `wf.msc` et appuyez sur **Entrée**.
3. Regardez dans les *Règles de trafic entrant* et les *Règles de trafic sortant*. Dans notre cas, une règle bloquait l'application sur le réseau privé.

## Comment régler le problème

1. Appuyez sur la touche **Windows**, tapez « Autoriser une application via le Pare-feu Windows » et ouvrez la fenêtre.
2. Cliquez sur le bouton **« Modifier les paramètres »** en haut à droite (avec l'icône de bouclier administrateur).
3. Trouvez l'application dans la liste (sinon cliquez sur « Autoriser une autre application... » pour aller chercher son fichier `.exe`) et cochez les cases **« Privé »** et **« Public »** selon le besoin.
4. Si une règle de blocage manuelle est toujours présente dans `wf.msc`, supprimez ou désactivez cette règle.
5. Cliquez sur **OK** pour sauvegarder, puis relancez l'application afin de vérifier que la connexion passe bien.
