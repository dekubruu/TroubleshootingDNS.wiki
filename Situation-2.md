### **Identification du problème**
***
Une fois la simulation lancée, je démarre le serveur DHCP (commande : `dhcpd`) et les serveurs resolver et SOA (commande : `named`).

J'effectue des pings vers `www.google.com` qui fonctionne très bien, ensuite j'essaie vers `www.woodytoys.lab` ou `mail.woodytoys.lab` qui ne passe pas, et me renvoie l'erreur `Name or service not known`.

![image](https://github.com/user-attachments/assets/a5571f56-779c-434c-a7ba-d410d0050552)


### **Collecte des symptômes**
***

**Logs des serveurs **

Je re-ping en activant les logs des serveurs resolver/SOA en utilisant `named -g`. Et j'exécute la commande `ping www.woodytoys.lab`.

![image](https://github.com/user-attachments/assets/46ab0d85-59c1-4e18-a6b4-ecee7c47f908)

Je constate des erreurs `network unreachable resolving 'www.woodytoys.lab...` .
 
Wireshark :

Je fais une capture Wireshark entre le DHCP et le switch afin d'examiner les paquets échangés lors de la requête `ping www.woodytoys.lab`.

DHCP :
![image](https://github.com/user-attachments/assets/7cb099e5-965f-46c5-83df-12f1a1ccb1cd)

Les requêtes sont correctement dirigées vers  `192.168.0.2`, comme indiqué dans le fichier `/etc/resolv.conf`. Cependant, le serveur renvoie une erreur, ce qui suggère que le problème pourrait résider dans la configuration du protocole DNS. J'ai donc choisi de lancer une deuxième capture, cette fois du côté du résolveur, afin de mieux analyser la situation.

Resolver : 
![image](https://github.com/user-attachments/assets/afa4bca9-41ac-4623-bbd9-831db43666f1)

Analyse des logs et de la trace Wireshark :

- Échecs des requêtes DNS : Les clients DNS envoient des requêtes au serveur SOA pour résoudre les noms de domaine `mail.woodytoys.lab` et `www.woodytoys.lab`, mais obtiennent l'erreur "No such name", ce qui suggère que la zone woodytoys.lab n'est pas correctement configurée.

- ICMP "Port unreachable" : Des messages ICMP indiquent que le serveur SOA est accessible, mais qu'il ne répond pas sur le port 53, ce qui pourrait être lié à un problème de service ou de configuration DNS.

- Logs DNS : Les logs du serveur DNS signalent des échecs de résolution pour la zone woodytoys.lab et des erreurs "network unreachable" pour les requêtes externes, suggérant une mauvaise configuration dans le fichier named.conf ou le fichier de zone.

Avant de consulter les fichiers, je vais vérifier que le service de SOA soit bien lancé avec la commande `ps -A` et la commande `netstat -nltpu` pour vérifier que les ports soient bien ouverts et pour les analyser :

![image](https://github.com/user-attachments/assets/2262dbd3-33e1-417a-b107-e1cedefaa118)

Le netstat montre que le serveur SOA écoute uniquement sur l'adresse de `loopback` `127.0.0.1`. Je vais donc examiner la configuration du serveur SOA dans le fichier `/etc/bind/named.conf` pour vérifier si cela explique cette restriction et identifier d'éventuelles erreurs.


![image](https://github.com/user-attachments/assets/dff83637-28c3-473a-865e-21719dc73738)

Je vois un problème au niveau de `listen-on` et `allow-query`.

### **Description du problème**
***
Les captures Wireshark ont permis d'isoler le problème sur la machine SOA. Les commandes `ps`, `netstat` et `cat` ont révélé que le serveur `named` ne s'exécutait pas sur l'interface réseau. Ainsi, lors d'une requête pour un domaine interne (`woodytoys.lab`), le résolveur essaie d'envoyer la demande au serveur SOA. Toutefois, en l'absence de service actif, il ne peut pas récupérer les enregistrements nécessaires et interroge par défaut la zone racine, ce qui échoue à résoudre le domaine.

Le problème provient d’une mauvaise configuration des serveurs DNS (SOA) dans le fichier `named.conf`. Les zones DNS ne sont pas définies, ce qui empêche la résolution des noms internes.

### **Proposition de solution**
***

Le changements dans `named.conf` du SOA de `listen-on` et `allow-query`.

![image](https://github.com/user-attachments/assets/3a789d9d-ef18-4d70-b0a9-8cd5f3d4ef11)



Le résultat après la correction : 

Les ping vers `www.woodytoys.lab` et `mail.woodytoys.lab` fonctionnent.


![image](https://github.com/user-attachments/assets/70824729-6825-4091-8b23-29313b708044)
![image](https://github.com/user-attachments/assets/3c9f1f0f-7189-4efb-91b8-18f043565808)





