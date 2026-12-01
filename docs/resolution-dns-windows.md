# Résolution d'une perte d'accès Internet causée par une erreur DNS sous Windows

## Symptômes observés

Le navigateur web affiche l'erreur `DNS_PROBE_FINISHED_NXDOMAIN` ou « Impossible de trouver l'adresse IP du serveur », alors que l'icône réseau dans la barre des tâches n'affiche aucun avertissement de déconnexion.

## Procédure de diagnostic

1. **Ouvrir l'invite de commandes** : Appuyez sur `Win + R`, saisissez `cmd` et validez par **Entrée**.
2. **Tester la connectivité IP brute** : Exécutez `ping 8.8.8.8`. Si les paquets reçoivent une réponse (0 % de perte), l'accès réseau physique et le routage fonctionnent.
3. **Tester la résolution DNS** : Exécutez `ping google.com`. Si le message « La requête Ping n'a pas pu trouver l'hôte » apparaît, le dysfonctionnement provient uniquement de la résolution DNS.
4. **Inspecter la configuration IP / DNS** : Exécutez `ipconfig /all` afin de vérifier si un serveur DNS statique invalide (ex. `192.168.1.250`) est configuré sur la carte réseau active.

## Étapes de résolution

1. **Ouvrir les connexions réseau** : Appuyez sur `Win + R`, tapez `ncpa.cpl` et cliquez sur **OK**.
2. **Accéder aux propriétés IPv4** : Faites un clic droit sur la carte réseau active (ex. : *Ethernet*) > **Propriétés** > sélectionnez « Protocole Internet version 4 (TCP/IPv4) » > **Propriétés**.
3. **Rétablir le DNS automatique** : Cochez « Obtenir les adresses des serveurs DNS automatiquement » (ou renseignez un serveur DNS valide tel que `1.1.1.1` ou `8.8.8.8`) puis cliquez sur **OK**.
4. **Vider le cache DNS local** : Dans l'invite de commandes, exécutez :
   ```cmd
   ipconfig /flushdns
   ```
5. **Valider le rétablissement** : Relancez `ping google.com` pour confirmer la résolution de l'adresse IP et actualisez le navigateur web.
