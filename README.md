\# Simulateur de moyenne pondérée



\## Contexte



Ce projet a été réalisé dans le cadre d'un travail pratique à l'EPF consacré à l'utilisation de Git et GitHub pour gérer et suivre un projet informatique.



Le programme est développé avec AlgoBox. Il permet à un étudiant de calculer sa moyenne pondérée et d'estimer la note à obtenir à une prochaine évaluation pour atteindre une moyenne cible.



\## Objectifs



\- Calculer une moyenne à partir de plusieurs notes et de leurs coefficients.

\- Vérifier la validité des données saisies.

\- Déterminer la note nécessaire à la prochaine évaluation.

\- Indiquer si l'objectif est déjà atteint, atteignable ou impossible avec une seule évaluation.



\## Fonctionnalités



\- Saisie de 1 à 10 notes.

\- Vérification que chaque note est comprise entre 0 et 20.

\- Vérification que chaque coefficient est strictement positif.

\- Calcul de la moyenne pondérée.

\- Saisie d'une moyenne cible comprise entre 0 et 20.

\- Calcul de la note nécessaire à la prochaine évaluation selon son coefficient.

\- Affichage d'un résultat indiquant si l'objectif est déjà atteint, atteignable ou impossible avec une seule évaluation.



\## Technologies utilisées



\- \*\*AlgoBox\*\* : création et exécution de l'algorithme.

\- \*\*Git\*\* : suivi des versions et historique des modifications.

\- \*\*GitHub\*\* : hébergement du dépôt et partage du projet.



\## Organisation du dépôt



```text

simulateur-moyenne-algobox/

├── captures/

├── docs/

├── src/

│   └── simulateur\_moyenne.algo

├── .gitignore

└── README.md

```



\## Exécution du programme



1\. Télécharger ou cloner le dépôt GitHub.

2\. Ouvrir AlgoBox.

3\. Ouvrir le fichier `src/simulateur\_moyenne.algo` avec AlgoBox.

4\. Lancer l'algorithme avec la commande d'exécution d'AlgoBox.

5\. Saisir le nombre de notes, puis chaque note et son coefficient.

6\. Saisir la moyenne cible et le coefficient de la prochaine évaluation.

7\. Lire la moyenne actuelle et le résultat du calcul.



\## Formules utilisées



La moyenne pondérée actuelle est calculée avec :



$$

\\text{Moyenne} =

\\frac{\\sum (\\text{note} \\times \\text{coefficient})}

{\\sum \\text{coefficients}}

$$



La note nécessaire à la prochaine évaluation est calculée avec :



$$

\\text{Note nécessaire} =

\\frac{

\\text{objectif} \\times (\\text{somme des coefficients} + \\text{coefficient prochain}) - \\text{somme pondérée}

}{

\\text{coefficient prochain}

}

$$



Si la moyenne actuelle est déjà supérieure ou égale à l'objectif, le programme indique que l'objectif est déjà atteint.



Si la note nécessaire dépasse 20/20, il indique que l'objectif est impossible à atteindre avec une seule évaluation.



\## Tests



Le programme a été vérifié avec plusieurs cas de test, notamment :



\- Calcul d'une moyenne pondérée.

\- Saisie d'une note invalide.

\- Saisie d'un coefficient invalide.

\- Objectif déjà atteint.

\- Objectif atteignable.

\- Objectif impossible avec une seule évaluation.



Les captures correspondantes sont regroupées dans le dossier `captures/`.



\## Dépôt GitHub



\[Accéder au dépôt GitHub](https://github.com/quentinpac/simulateur-moyenne-algobox)



\## Auteur



Quentin Pacifici — EPF, 2026.

