### **Identification du problème**
***
Le ping vers `www.google.com` et `www.woodytoys.lab` ne passe pas (erreur : `Temporary failure in name resolution`) affectant le poste de travail direction et atelier. 

![image](https://github.com/user-attachments/assets/530ac1e9-6dd0-48be-86e4-e98d05b6d0dc)

### **Collecte des symptômes**
***
- Pings depuis direction vers 8.8.8.8 fonctionne parfaitement.
- Le problème vient d'un fichier nommé named.conf dans lequel une adresse IP est mal définie.

![image](https://github.com/user-attachments/assets/129bcfe1-a823-4453-b10a-6e21e133e8a9)

### **Description du problème**
***
Une adresse IP mal configurée pose problème.(Voir image au-dessus) 

### **Proposition de solution**
***
Il faut corriger la configuration du Resolver dans le fichier qui pose problème (named.conf) dans la section allow-recursion par 192.168.0.0/24.

Après avoir corrigé la configuration et redémarré le service, on peut voir que les pings vers `www.google.com` et `www.woodytoys.lab` fonctionnent.

![image](https://github.com/user-attachments/assets/6314ca85-73c3-4250-96ed-25085ed71779)

