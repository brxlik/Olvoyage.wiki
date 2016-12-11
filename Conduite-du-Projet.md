### Rapport 1 : Meilleur employé  
Nous n’avons pas réussi à utiliser la clause ROWNUM ici.

### Rapport 2 : Acheteurs réservistes sans billet  
Nous avons hésité entre :
* joindre les tables t_customer et t_reservation directement entre elles en liant r.buyer_id = c.customer_id
* Ou bien relier t_customer à t_ticket via le customer_id, et t_ticket à t_reservation via le reservation_id


### Rapport 3 : Première réservation effectuée  


### Rapport 4 : Titres d’abonnement  


### Rapport 5 : Trajets effectués  


### Rapport 6 : Statistiques  
Quelques difficultés car beaucoup de sous-requêtes et notamment sur le calcul du pourcentage où il fallait exclure les abonnements périmés : un bon moment de réflexion car il a fallu décomposer la requête plusieurs fois avant de trouver la solution.

### Rapport 7 : Top-5 des trains  
### Rapport 8 : Clients sans abonnement  
### Rapport 9 : Vitesse moyenne d’un train  
Pas de difficulté rencontrée.

### Rapport 10 : Réservations « Séniors » de janvier 2017  

### Rapport 11 : Trains de Paris  
Beaucoup de jointures. Il fallait prendre le temps d'attribuer la bonne réduction pour la bonne période (semaine ou week-end)

### Rapport 12 : Popularité des abonnements  
Pas de difficulté rencontrée.

### Rapport 13 : Billets des moins de 25 ans 
Beaucoup de jointures mais pas vraiment de problèmes.
 
### Rapport 14 : Places disponibles  
Le nombre de places restantes sur l'un des trains m'a paru un peu élevé

### Rapport 15 : Organigramme
Quelques difficultés pour l'indentation
  
### Rapport 16 : Augmentation des coordinateurs  
Pas de difficulté rencontrée.

### Rapport 17 : Paiement des réservations  