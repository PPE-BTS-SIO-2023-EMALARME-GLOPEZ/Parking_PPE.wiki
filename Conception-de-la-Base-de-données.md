Modèle conceptuel de données (MCD)
=========================
Le modèle conceptuel des données de l'application est réalisé avec la méthode [MERISE](https://fr.wikipedia.org/wiki/Merise_(informatique)) 

![MCD_Parking_v3](https://user-images.githubusercontent.com/91618272/215092887-00ef6d94-b149-456c-bd61-0962384cbefd.svg)

Modèle logique de données relationnelles (MLDR)
========================================
Le schema relationnel obtenu est le suivant :
* **Places** (<ins>num_place</ins>, est_occupee)<br>
* **Reservations** (<ins>id_reservation</ins>, date_fin_reservation, statut_reservation, _#id_utilisateur_, num_liste_attente, _#num_place_)<br>
* **Utilisateurs** (<ins>id_utilisateur</ins>, nom_utilisateur, prenom_utilisateur, est_admin, , _#id_reservation_)
