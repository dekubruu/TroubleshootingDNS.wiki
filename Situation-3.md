### **Identification du problème**
***
- Ping vers `www.google.com` ok !
- Ping vers `www.woodytoys.lab` ne fonctionne pas et renvoi l'`erreur "Name or service not known"`.
- Ping vers `mail.woodytoys.lab` ne fonctionne pas et renvoi l'`erreur "Name or service not known"`.

![image](https://github.com/user-attachments/assets/9275ce44-616e-4c54-9387-173330ab7bda)
![image](https://github.com/user-attachments/assets/886b700f-a099-452f-aa65-1e79233d8cb4)


### **Collecte des symptômes**
***
- Rien d'alarmant dans wireshark 

![image](https://github.com/user-attachments/assets/b4378b83-1a00-4237-9d7d-37345a87d130)

- Manque la section `woodytoys.lab` dans le fichier `named.conf` (c'est toujours lui le fautif définitevement)

![image](https://github.com/user-attachments/assets/f98430cf-ac42-4741-b999-e76c8862e481)


### **Description du problème**
***
Le problème provient du fichiers `named.conf`, après la requête DNS, le résolveur analyse la zoneassocié mais sans la section woodytoys, la seule zone présente est la zone racine. Donc il ne trouve pas `www.woodytoys.lab`.


### Proposition de solution
***
Il faut changer la zone `woodytoys.lab` dans le fichier `named.conf`.

![image](https://github.com/user-attachments/assets/694bdc53-e509-4569-aeba-f79e1ad65b29)

![image](https://github.com/user-attachments/assets/cf21e387-1fbd-4b54-bdde-86e22adcfab0)

![image](https://github.com/user-attachments/assets/53d893b7-0115-43b2-8b1d-25aeddddffbd)



