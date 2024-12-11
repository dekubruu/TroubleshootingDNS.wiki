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

Je capture des 

![image](https://github.com/user-attachments/assets/70f128f0-788b-4d4d-9ab5-0cbcb9c82ac9)



### **Description du problème**
***


### Proposition de solution
***



