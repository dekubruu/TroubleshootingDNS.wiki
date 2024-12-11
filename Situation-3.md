### **Identification du problème**
***
Je commence par démarrer le serveur DHCP (commande : `dhcpd`) et les serveurs resolver/SOA (commande : `named`).

Je réalise depuis le poste du directeur un ping vers `www.google.com` qui fonctionne.
Mais le ping vers `www.woodytoys.lab` et `mail.woodytoys.lab` ne fonctionne pas et retourne l'erreur : `Name or service not known`.

![image](https://github.com/user-attachments/assets/865a631d-cf6a-4b05-a3b6-d9426e5d76a6)


### **Collecte des symptômes**
***
**Logs des serveurs**

J'ai executé la commande `dig @192.168.0.2 www.woodytoys.lab` pour vérifier le fonctionnement du resolver. Bien que l'on obtienne une réponse dans la section `AUTHORITY SECTION`, celle-ci provient du serveur racine, ce qui indique un problème d'adressage ou de configuration empêchant le resolver d'interroger correctement la zone définie.

![image](https://github.com/user-attachments/assets/57287027-65ce-4bd1-9932-0d89ba1f3422)

Pour vérifier le bon fonctionnement du SOA, j'ai utilisé à nouveau la commande `dig`, cette fois en ciblant directement le SOA avec `dig @192.168.0.3 www.woodytoys.lab`. Les résultats montrent une réponse normale, confirmant que le SOA est correctement configuré. Cela indique que le problème ne réside pas au niveau du SOA, mais bien au niveau du résolveur, qui semble avoir des difficultés à gérer ou transmettre les requêtes DNS correctement.

![image](https://github.com/user-attachments/assets/1a255559-e423-4b53-917d-e2663e08ef49)

**Wireshark**

Je fais une capture entre le switch et le resolver en utilisant la commande ping www.woodytoys.lab.

![image](https://github.com/user-attachments/assets/70f128f0-788b-4d4d-9ab5-0cbcb9c82ac9)

J'observe que le resolver interroge le `root server` au lieu de se tourner vers le `SOA`, qui devrait être accessible à l'adresse `192.168.0.30`. Pour mieux comprendre ce comportement, j'ai décidé d'inspecter la configuration du resolver en ouvrant le fichier `/etc/bind/named.conf`, notamment dans la section dédiée à la zone *woodytoys.lab*. Cette vérification permettra de confirmer si l'adresse du `SOA `est correctement définie ou s'il y a une erreur de configuration.

![image](https://github.com/user-attachments/assets/33e08831-09e3-4e7b-8b6e-044b69db9c01)

Je constate que la `zone woodytoys.lab` n'est pas definie.

### **Description du problème**
***

La commande `dig` a révélé que le problème provenait de la configuration du resolver. Les analyses de paquets réalisées avec Wireshark ont permis de valider cette hypothèse.

Lorsqu’un client envoie une requête DNS, le resolver examine les zones configurées. Or, dans ce cas, seule la zone racine était définie, ce qui contraint le resolver à interroger Internet par défaut. Ne trouvant pas *[www.woodytoys.lab](http://www.woodytoys.lab/)* dans la zone racine, il renvoie une erreur au client, indiquant une configuration incomplète ou erronée.


### Proposition de solution
***

Pour résoudre ce problème, il faut ajouter la zone *woodytoys.lab* dans le fichier de configuration du resolver. Cela permettra à ce dernier de rediriger correctement les requêtes DNS vers le serveur SOA grâce à son adresse IP, qui est 192.168.0.3. Cette modification garantit que les noms de domaine internes seront résolus sans erreur.

![image](https://github.com/user-attachments/assets/f05d73bf-fcf7-419a-bae8-5f2c949ec227)


Après correction : 

Les pings vers `www.woodytoys.lab` et `mail.woodytoys.lab` fonctionnent.

![image](https://github.com/user-attachments/assets/94508ed0-b453-4afd-8367-e64f5763ceae)
