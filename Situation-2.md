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

Les requêtes sont correctement dirigées vers l'adresse IP 192.168.0.2, comme indiqué dans le fichier `/etc/resolv.conf`. Cependant, le serveur renvoie une erreur, ce qui suggère que le problème pourrait résider dans la configuration du protocole DNS. J'ai donc choisi de lancer une deuxième capture, cette fois du côté du résolveur, afin de mieux analyser la situation.

Resolver : 
![image](https://github.com/user-attachments/assets/afa4bca9-41ac-4623-bbd9-831db43666f1)

Analyse des logs et de la trace Wireshark :

- Échecs des requêtes DNS : Les clients DNS envoient des requêtes au serveur SOA pour résoudre les noms de domaine `mail.woodytoys.lab` et www.woodytoys.lab, mais obtiennent l'erreur "No such name", ce qui suggère que la zone woodytoys.lab n'est pas correctement configurée.

- ICMP "Port unreachable" : Des messages ICMP indiquent que le serveur SOA est accessible, mais qu'il ne répond pas sur le port 53, ce qui pourrait être lié à un problème de service ou de configuration DNS.

- Logs DNS : Les logs du serveur DNS signalent des échecs de résolution pour la zone woodytoys.lab et des erreurs "network unreachable" pour les requêtes externes, suggérant une mauvaise configuration dans le fichier named.conf ou le fichier de zone.

**Lecture des fichiers**


### **Description du problème**
***

Le problème provient d’une mauvaise configuration des serveurs DNS (SOA) dans le fichier named.conf. Les zones DNS ne sont pas définies, ce qui empêche la résolution des noms internes.

### **Proposition de solution**
***

Corriger l'adresse dans la section `listen-on` par 192.168.0.3 dans le fichier `named.conf`. 
Voila le output : 

![image](https://github.com/user-attachments/assets/9cc925ee-c1d6-4074-92b4-5717c726aab4)





