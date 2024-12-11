### **Identification du problème**
***
Je commencé par démarrer les serveur DHCP (commande : `dhcpd`) et les serveurs resolver et SOA ( commande : `named`).

Le ping depuis le poste de direction vers `www.google.com` et `www.woodytoys.lab` ne passe pas, et retourne l'erreur suivante `Temporary failure in name resolution`.

![image](https://github.com/user-attachments/assets/658b64b6-0cff-4124-bc7f-3ebcf8ea7393)

Les erreurs indiquent que la résolution des noms de domaine échoue pour les deux requêtes.
Je vais donc analyser la configuration des serveurs réseau.

### **Collecte des symptômes**
***
**Requêtes DNS sur les serveurs**

- `pings` vers `8.8.8.8 ` fonctionnent 

![image](https://github.com/user-attachments/assets/8997c696-9bba-4a9d-943e-6f39b283fb96)

- la commande `nslookup` et `dig` retourne une erreur `Got recursion not available`

![image](https://github.com/user-attachments/assets/267c135d-83ad-4b23-b613-6506a71cc11e)
![image](https://github.com/user-attachments/assets/6f9ebbb5-b6bf-48e9-85de-f71a6e22d5eb)


**Wireshark**


Premièrement, j'effectue une capture entre le DHCP et le switch en exécutant des pings depuis la direction.

![image](https://github.com/user-attachments/assets/9d51fe71-7caf-48ed-b807-efb7ad949acf)

J'observe que les requêtes sont refusées.

Ensuite, je réalise une capture entre le switch et les serveurs `resolver`

![image](https://github.com/user-attachments/assets/9520e7fa-c19a-4d25-885a-392ecee5abab)

Après avoir exécuté `nslookup` , je m'aperçois que j'ai un problème avec `Got recursion not available from 192.168.0.2` qui est l'adresse IP du serveur resolver. Je peux supposer que le problème provient de la configuration du serveur resolver ! 


**Fichiers de configuration**

J'accède au fichier de configuration du resolver en utilisant `cd /etc/bind` et `cat named.conf` pour l'inspecter.

![image](https://github.com/user-attachments/assets/a7a3d3df-af5c-45f7-aa82-77aa0219942c)

Le bloc `allow-recursion` permet la récursion uniquement pour le `sous-réseau 192.168.1.0` et lui-même. Cependant, il est nécessaire que toute l'étendue du réseau (`192.168.0.0`) puisse y accéder. Il faut donc étendre la permission pour inclure l'ensemble du réseau plutôt que de restreindre cela à un sous-réseau spécifique.

### **Description du problème**
***
Grâce à  `nslookup`, nous avons pu identifier un problème de récursion DNS lié à la configuration du fichier named.conf. Les clients du réseau 192.168.0.0/24, lorsqu'ils envoyaient des requêtes DNS récursives via le résolveur, se voyaient refuser l'accès, car leur plage d'adresses n'était pas autorisée. Cela empêchait le résolveur de récupérer les adresses IPv4 associées aux noms de domaine demandés. 

### **Proposition de solution**
***
Correction de `192.168.0.0` dans la section `allow_recursion` de named.conf : 

![image](https://github.com/user-attachments/assets/1e6d9aa4-b710-4b1f-bd7f-3e8ad9217bf6)

**Problème résolu :** 


![image](https://github.com/user-attachments/assets/9093b0e1-5921-420b-ad8c-ebcb1081b251)

 


