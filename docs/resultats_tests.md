\# Résultats des tests — Simulateur de moyenne pondérée



\## 1. Tests de validation des saisies



| Test | Données saisies | Résultat observé |

|---|---|---|

| T01 | Notes et coefficients valides | Calcul de la moyenne effectué |

| T02 | Note égale à 25 | Saisie refusée, nouvelle saisie demandée |

| T03 | Coefficient égal à 0 | Coefficient refusé, nouvelle saisie demandée |



\## 2. Tests de calcul



| Test | Situation | Résultat observé |

|---|---|---|

| T04 | Moyenne actuelle supérieure à l'objectif | Objectif déjà atteint |

| T05 | Objectif maximal de 20/20 avec des notes de 20 | Note nécessaire égale à 20 |

| T06 | Note nécessaire supérieure à 20 | Objectif impossible |



\## 3. Tests après correction du programme



| Test | Données principales | Résultat attendu |

|---|---|---|

| T07 | Notes 16 et 18, objectif 15 | Objectif déjà atteint, moyenne 17 |

| T08 | Notes 12 et 16, objectif 15 | Note nécessaire égale à 17 |

| T09 | Note 10, objectif 18 | Note nécessaire égale à 26, objectif impossible |



\## 4. Conclusion



Les essais couvrent les principaux cas d'utilisation du simulateur : saisies valides et invalides, calcul de moyenne, objectif déjà atteint, objectif atteignable et objectif impossible.



Les captures d'écran associées aux essais sont conservées dans le dossier captures/.

