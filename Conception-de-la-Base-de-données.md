Modèle conceptuel de données (MCD)
=========================
Le modèle conceptuel des données de l'application est réalisé avec la méthode [MERISE](https://fr.wikipedia.org/wiki/Merise_(informatique)) 

![Parking](https://user-images.githubusercontent.com/91618272/214000649-6ce48c92-e1a4-461d-96b1-08f127251a1e.svg)

Modèle logique de données relationnelles (MLDR)
========================================
Le schema relationnel obtenu est le suivant :
* Place (num_place, est_occupee)
* Reservation (id_reservation, date_fin_reservation, statut_reservation, num_liste_attente, #num_place)
* Utilisateur (id_utilisateur, nom_utilisateur, prenom_utilisateur, est_admin, #id_reservation)
