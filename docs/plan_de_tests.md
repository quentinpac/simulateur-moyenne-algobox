\# Plan de tests — Simulateur de moyenne pondérée



&#x20;1. Objectif



Ce document présente les tests réalisés pour vérifier le bon fonctionnement du simulateur de moyenne pondérée développé avec AlgoBox.



&#x20;2. Tests fonctionnels



&#x20;Test | Situation | Résultat attendu |

&#x20;T01    Calcul avec plusieurs notes | Moyenne pondérée correcte |

&#x20;T02    Saisie d'une note supérieure à 20 | Refus de la valeur |

&#x20;T03    Saisie d'un coefficient nul | Refus du coefficient |

&#x20;T04    Objectif déjà atteint | Message de réussite |

&#x20;T05    Objectif atteignable | Affichage de la note nécessaire |

&#x20;T06    Objectif impossible | Message d'impossibilité |

&#x20;T07    Objectif déjà atteint après correction | Aucun calcul inutile de note requise |

&#x20;T08    Objectif atteignable après correction | Note nécessaire correctement calculée |

&#x20;T09    Objectif impossible après correction | Détection d'une note supérieure à 20 |



&#x20;3. Vérification des calculs



La moyenne pondérée est calculée selon la formule :



Moyenne = somme(note × coefficient) / somme(coefficients)



La note nécessaire à la prochaine évaluation est calculée en tenant compte de la moyenne cible et du coefficient de cette évaluation.



4\. Bilan



Les tests permettent de vérifier les calculs, la validation des saisies et les différents cas possibles concernant l'objectif de moyenne.



Les captures d'écran des essais sont conservées dans le dossier `captures/` du projet.

