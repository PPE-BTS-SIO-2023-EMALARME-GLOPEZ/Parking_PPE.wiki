Modèle conceptuel de données (MCD)
=========================
Le modèle conceptuel des données de l'application est réalisé avec la méthode [MERISE](https://fr.wikipedia.org/wiki/Merise_(informatique)) 

![PARKING](https://user-images.githubusercontent.com/91618272/204252406-62be3dcf-2ea2-4d92-a6b0-350d8727e019.svg)

Modèle logique de données relationnelles (MLDR)
========================================
Le schema relationnel obtenu est le suivant :
> **ATTRIBUER** (<ins>_#num_file_attente_</ins>, <ins>_#Num_R_</ins>)<br>
> <!--
> **LISTE ATTENTE** (<ins>num_file_attente</ins>)<br>
> -->
> **PLACE** (<ins>Num_P</ins>, Statut_P)<br>
> **RESERVATION** (<ins>Num_R</ins>, Date_Expiration, Statut_R, _#Num_U_, _#Num_P_)<br>
> **UTILISATEUR** (<ins>Num_U</ins>, Nom, Prénom, Statut_U, _#num_file_attente_)
