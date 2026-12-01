# Autoriser une application bloquée par le Pare-feu Windows

## Symptômes observés

Une application spécifique affiche une erreur de connexion ou un délai dépassé (impossible de se connecter au serveur local ou de recevoir des données), alors que le navigateur web et les autres logiciels accèdent normalement au réseau.

## Procédure de diagnostic

1. **Vérifier la connectivité réseau de base** : Confirmez que la navigation web fonctionne normalement afin d'écarter une panne réseau globale.
2. **Ouvrir le Pare-feu Windows Defender** : Appuyez sur `Win + R`, tapez `wf.msc` et validez par **Entrée**.
3. **Inspecter les règles de trafic** : Vérifiez les *Règles de trafic entrant* et *Règles de trafic sortant* pour identifier une règle de blocage empêchant l'application de communiquer sur le réseau privé.

## Étapes de résolution

1. **Ouvrir les paramètres du Pare-feu** : Appuyez sur la touche **Windows**, tapez « Autoriser une application via le Pare-feu Windows » et ouvrez le résultat.
2. **Activer les permissions** : Cliquez sur le bouton **« Modifier les paramètres »** (icône bouclier administrateur) en haut à droite.
3. **Autoriser l'application** : Repérez l'application dans la liste (ou cliquez sur « Autoriser une autre application... » pour sélectionner son fichier `.exe`) et cochez la case **« Privé »** (et **« Public »** si nécessaire). Supprimez également toute règle de blocage explicite dans `wf.msc` si elle existe.
4. **Valider et tester** : Cliquez sur **OK** pour enregistrer, puis relancez l'application afin de confirmer que la connexion fonctionne.
