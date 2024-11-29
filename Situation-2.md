### **Identification du problème**
***
- Possible de joindre le domaine `www.google.com`  sans problème.
- Impossible de joindre `www.woodytoys.lab`, suive de `l'erreur : "Name or serivce not known"`

![image](https://github.com/user-attachments/assets/fd00b231-8554-4276-90d7-d49ac27efcf9)

### **Collecte des symptômes**
***
Wireshark :

![image](https://github.com/user-attachments/assets/1829201b-328a-4ed0-97fd-1a97033d32d3)
![image](https://github.com/user-attachments/assets/ba0a5ffe-8651-4616-9605-9f65bd7fa902)


Deux erreurs dans le fichier `named.conf`, dans la section `listen-on` et donc dans `allow-query`.

![image](https://github.com/user-attachments/assets/ab02efb6-fb73-4cdd-8ed4-bbcab0eacfd9)

### **Description du problème**
***

Le problème provient d’une mauvaise configuration des serveurs DNS (SOA) dans le fichier named.conf. Les zones DNS ne sont pas définies, ce qui empêche la résolution des noms internes.

### **Proposition de solution**
***

Corriger l'adresse dans la section `listen-on` par 192.168.0.3 dans le fichier `named.conf`. 
Voila le output : 

![image](https://github.com/user-attachments/assets/9cc925ee-c1d6-4074-92b4-5717c726aab4)





