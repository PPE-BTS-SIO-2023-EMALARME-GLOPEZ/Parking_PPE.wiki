Modèle conceptuel de données (MCD)
=========================
Le modèle conceptuel des données de l'application est réalisé avec la méthode [MERISE](https://fr.wikipedia.org/wiki/Merise_(informatique)) 

![Utilisateurs](https://user-images.githubusercontent.com/91618272/204159653-30fa7541-abbf-42ee-8581-fa0da66cb6b5.svg)

Modèle logique de données relationnelles (MLDR)
========================================
Le schema relationnel obtenu est le suivant :
> **PLACE** (<ins>Num_P</ins>, Statut_P)<br>
> **RESERVATION** (<ins>Num_R</ins>, Date_Expiration, Statut_R, _#Num_U_, _#Num_P_)<br>
> **UTILISATEUR** (<ins>Num_U</ins>, Nom, Prénom, Statut_U)

