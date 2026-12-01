# Régler une perte d'accès Internet due à une erreur DNS sous Windows

## Symptômes du problème

Lorsque le client ouvre son navigateur web, il obtient l'erreur `DNS_PROBE_FINISHED_NXDOMAIN` ou le message « Impossible de trouver l'adresse IP du serveur ». Cependant, l'icône réseau en bas à droite montre quand même que l'ordinateur est connecté, mais aucun site web ni outil cloud ne charge.

## Comment vérifier d'où vient la panne

1. Appuyez sur `Win + R`, tapez `cmd` et appuyez sur **Entrée** pour ouvrir l'invite de commandes.
2. Faites un test avec `ping 8.8.8.8`. Si les réponses reviennent avec 0 % de perte, cela veut dire que la connexion Internet fonctionne bien.
3. Ensuite, essayez `ping google.com`. Si Windows affiche « La requête Ping n'a pas pu trouver l'hôte », c'est que le problème vient bien du DNS.
4. Pour confirmer, lancez `ipconfig /all` afin de voir quel serveur DNS est configuré sur la carte réseau (dans notre cas, un faux DNS statique `192.168.1.250` était inscrit).

## Comment régler le problème

1. Appuyez sur `Win + R`, tapez `ncpa.cpl` et cliquez sur **OK** pour ouvrir les cartes réseau.
2. Faites un clic droit sur la carte réseau active (*Ethernet*), cliquez sur **Propriétés**, choisissez « Protocole Internet version 4 (TCP/IPv4) » puis cliquez encore sur **Propriétés**.
3. Cochez « Obtenir les adresses des serveurs DNS automatiquement » (ou mettez un DNS valide comme `1.1.1.1` ou `8.8.8.8`) et cliquez sur **OK**.
4. Retournez dans l'invite de commandes et videz le cache DNS :
   ```cmd
   ipconfig /flushdns
   ```
5. Pour finir, refaites `ping google.com` pour voir si l'adresse IP est trouvée, puis rechargez une page dans le navigateur.
