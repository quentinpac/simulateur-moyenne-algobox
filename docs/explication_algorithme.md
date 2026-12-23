\# Explication de l'algorithme



\## 1. Calcul de la moyenne pondérée



Le programme calcule la moyenne en tenant compte du poids de chaque note.



Chaque note est multipliée par son coefficient. Les résultats sont additionnés, puis divisés par la somme des coefficients.



\## 2. Validation des données



Plusieurs contrôles empêchent les saisies incorrectes :



\- Le nombre de notes doit être compris entre 1 et 10.

\- Chaque note doit être comprise entre 0 et 20.

\- Chaque coefficient doit être strictement positif.

\- La moyenne cible doit être comprise entre 0 et 20.



Les boucles TANT\_QUE permettent de redemander une valeur tant qu'elle n'est pas valide.



\## 3. Calcul de la note nécessaire



Le programme utilise la formule suivante :



Note nécessaire = \[Objectif × (Somme des coefficients + Coefficient prochain) − Somme pondérée] / Coefficient prochain



Cette formule permet de déterminer la note à obtenir à la prochaine évaluation pour atteindre la moyenne souhaitée.



\## 4. Analyse du résultat



Trois situations sont distinguées :



\- Si la moyenne actuelle est supérieure ou égale à l'objectif, celui-ci est déjà atteint.

\- Si la note nécessaire est inférieure ou égale à 20, l'objectif est atteignable.

\- Si la note nécessaire dépasse 20, l'objectif est impossible à atteindre avec une seule évaluation.



\## 5. Structures algorithmiques utilisées



Le programme utilise :



\- Des variables numériques pour stocker les données.

\- Une boucle POUR pour parcourir les notes.

\- Des boucles TANT\_QUE pour contrôler les saisies.

\- Des conditions SI pour analyser les résultats.

