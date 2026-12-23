<?xml version="1.0" encoding="UTF-8"?>
<Algo>
    <description texte="" courant="FIN_SI"/>
    <extension extnom="inactif"/>
    <fonction fctcode="" fctetat="inactif"/>
    <F2 F2para="" F2lignes="" F2defaut="" F2etat="inactif"/>
    <repere repcode="-10#10#-10#10#2#2" repetat="inactif"/>
    <param maxBoucle="500000" totalAffichages="1000" epaisseurLigne="2" nbDecimales="8" arrondiAuto="vrai" epaisseurPoint="2" totalBoucles="5000000"/>
    <item algoitem="FONCTIONS_UTILISEES" code="200#declarationfonctions"/>
    <item algoitem="VARIABLES" code="100#declarationsvariables">
        <item algoitem="nb_notes EST_DU_TYPE NOMBRE" code="1#NOMBRE#nb_notes"/>
        <item algoitem="i EST_DU_TYPE NOMBRE" code="1#NOMBRE#i"/>
        <item algoitem="note EST_DU_TYPE NOMBRE" code="1#NOMBRE#note"/>
        <item algoitem="coefficient EST_DU_TYPE NOMBRE" code="1#NOMBRE#coefficient"/>
        <item algoitem="somme_ponderee EST_DU_TYPE NOMBRE" code="1#NOMBRE#somme_ponderee"/>
        <item algoitem="somme_coefficients EST_DU_TYPE NOMBRE" code="1#NOMBRE#somme_coefficients"/>
        <item algoitem="moyenne EST_DU_TYPE NOMBRE" code="1#NOMBRE#moyenne"/>
        <item algoitem="objectif EST_DU_TYPE NOMBRE" code="1#NOMBRE#objectif"/>
        <item algoitem="coef_prochain EST_DU_TYPE NOMBRE" code="1#NOMBRE#coef_prochain"/>
        <item algoitem="note_requise EST_DU_TYPE NOMBRE" code="1#NOMBRE#note_requise"/>
    </item>
    <item algoitem="DEBUT_ALGORITHME" code="101#debutalgo">
        <item algoitem="AFFICHER &quot;SIMULATEUR DE MOYENNE PONDEREE&quot;" code="4#SIMULATEUR DE MOYENNE PONDEREE#0"/>
        <item algoitem="AFFICHER &quot;Combien de notes souhaitez-vous saisir ? (1 a 10)&quot;" code="4#Combien de notes souhaitez-vous saisir ? (1 a 10)#0"/>
        <item algoitem="LIRE nb_notes" code="2#nb_notes#pasliste"/>
        <item algoitem="TANT_QUE (nb_notes&lt;1 OU nb_notes>10) FAIRE" code="15#nb_notes&lt;1 OU nb_notes>10">
            <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
            <item algoitem="AFFICHER &quot;Erreur : saisir un nombre entre 1 et 10.&quot;" code="4#Erreur : saisir un nombre entre 1 et 10.#0"/>
            <item algoitem="LIRE nb_notes" code="2#nb_notes#pasliste"/>
            <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
        </item>
        <item algoitem="somme_ponderee PREND_LA_VALEUR 0" code="5#somme_ponderee#0#pasliste"/>
        <item algoitem="somme_coefficients PREND_LA_VALEUR 0" code="5#somme_coefficients#0#pasliste"/>
        <item algoitem="POUR i ALLANT_DE 1 A nb_notes" code="12#i#1#nb_notes">
            <item algoitem="DEBUT_POUR" code="13#debutpour"/>
            <item algoitem="AFFICHER &quot;Saisir une note sur 20 :&quot;" code="4#Saisir une note sur 20 :#0"/>
            <item algoitem="LIRE note" code="2#note#pasliste"/>
            <item algoitem="TANT_QUE (note&lt;0 OU note>20) FAIRE" code="15#note&lt;0 OU note>20">
                <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
                <item algoitem="AFFICHER &quot;Erreur : note entre 0 et 20.&quot;" code="4#Erreur : note entre 0 et 20.#0"/>
                <item algoitem="LIRE note" code="2#note#pasliste"/>
                <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
            </item>
            <item algoitem="AFFICHER &quot;Saisir le coefficient positif :&quot;" code="4#Saisir le coefficient positif :#0"/>
            <item algoitem="LIRE coefficient" code="2#coefficient#pasliste"/>
            <item algoitem="TANT_QUE (coefficient&lt;=0) FAIRE" code="15#coefficient&lt;=0">
                <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
                <item algoitem="AFFICHER &quot;Erreur : coefficient positif obligatoire.&quot;" code="4#Erreur : coefficient positif obligatoire.#0"/>
                <item algoitem="LIRE coefficient" code="2#coefficient#pasliste"/>
                <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
            </item>
            <item algoitem="somme_ponderee PREND_LA_VALEUR somme_ponderee+note*coefficient" code="5#somme_ponderee#somme_ponderee+note*coefficient#pasliste"/>
            <item algoitem="somme_coefficients PREND_LA_VALEUR somme_coefficients+coefficient" code="5#somme_coefficients#somme_coefficients+coefficient#pasliste"/>
            <item algoitem="FIN_POUR" code="14#finpour"/>
        </item>
        <item algoitem="moyenne PREND_LA_VALEUR somme_ponderee/somme_coefficients" code="5#moyenne#somme_ponderee/somme_coefficients#pasliste"/>
        <item algoitem="AFFICHER &quot;Votre moyenne actuelle est :&quot;" code="4#Votre moyenne actuelle est :#0"/>
        <item algoitem="AFFICHER moyenne" code="3#moyenne#0#pasliste"/>
        <item algoitem="AFFICHER &quot;Quelle moyenne cible souhaitez-vous atteindre ? (0 a 20)&quot;" code="4#Quelle moyenne cible souhaitez-vous atteindre ? (0 a 20)#0"/>
        <item algoitem="LIRE objectif" code="2#objectif#pasliste"/>
        <item algoitem="TANT_QUE (objectif&lt;0 OU objectif>20) FAIRE" code="15#objectif&lt;0 OU objectif>20">
            <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
            <item algoitem="AFFICHER &quot;Erreur : saisir une moyenne entre 0 et 20.&quot;" code="4#Erreur : saisir une moyenne entre 0 et 20.#0"/>
            <item algoitem="LIRE objectif" code="2#objectif#pasliste"/>
            <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
        </item>
        <item algoitem="AFFICHER &quot;Coefficient de la prochaine evaluation :&quot;" code="4#Coefficient de la prochaine evaluation :#0"/>
        <item algoitem="LIRE coef_prochain" code="2#coef_prochain#pasliste"/>
        <item algoitem="TANT_QUE (coef_prochain&lt;=0) FAIRE" code="15#coef_prochain&lt;=0">
            <item algoitem="DEBUT_TANT_QUE" code="16#debuttantque"/>
            <item algoitem="AFFICHER &quot;Erreur : coefficient strictement positif.&quot;" code="4#Erreur : coefficient strictement positif.#0"/>
            <item algoitem="LIRE coef_prochain" code="2#coef_prochain#pasliste"/>
            <item algoitem="FIN_TANT_QUE" code="17#fintantque"/>
        </item>
        <item algoitem="SI (moyenne>=objectif) ALORS" code="6#moyenne>=objectif">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="AFFICHER &quot;FELICITATIONS : votre objectif est deja atteint !&quot;" code="4#FELICITATIONS : votre objectif est deja atteint !#0"/>
            <item algoitem="AFFICHER &quot;Vous avez deja une moyenne superieure ou egale a votre objectif.&quot;" code="4#Vous avez deja une moyenne superieure ou egale a votre objectif.#0"/>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
        <item algoitem="SI (moyenne&lt;objectif) ALORS" code="6#moyenne&lt;objectif">
            <item algoitem="DEBUT_SI" code="7#debutsi"/>
            <item algoitem="note_requise PREND_LA_VALEUR (objectif*(somme_coefficients+coef_prochain)-somme_ponderee)/coef_prochain" code="5#note_requise#(objectif*(somme_coefficients+coef_prochain)-somme_ponderee)/coef_prochain#pasliste"/>
            <item algoitem="SI (note_requise>20) ALORS" code="6#note_requise>20">
                <item algoitem="DEBUT_SI" code="7#debutsi"/>
                <item algoitem="AFFICHER &quot;Note necessaire :&quot;" code="4#Note necessaire :#0"/>
                <item algoitem="AFFICHER note_requise" code="3#note_requise#0#pasliste"/>
                <item algoitem="AFFICHER &quot;Objectif impossible avec une seule evaluation.&quot;" code="4#Objectif impossible avec une seule evaluation.#0"/>
                <item algoitem="FIN_SI" code="8#finsi"/>
            </item>
            <item algoitem="SI (note_requise&lt;=20) ALORS" code="6#note_requise&lt;=20">
                <item algoitem="DEBUT_SI" code="7#debutsi"/>
                <item algoitem="AFFICHER &quot;Note necessaire a la prochaine evaluation :&quot;" code="4#Note necessaire a la prochaine evaluation :#0"/>
                <item algoitem="AFFICHER note_requise" code="3#note_requise#0#pasliste"/>
                <item algoitem="AFFICHER &quot;Objectif atteignable.&quot;" code="4#Objectif atteignable.#0"/>
                <item algoitem="FIN_SI" code="8#finsi"/>
            </item>
            <item algoitem="FIN_SI" code="8#finsi"/>
        </item>
    </item>
    <item algoitem="FIN_ALGORITHME" code="102#finalgo"/>
</Algo>
