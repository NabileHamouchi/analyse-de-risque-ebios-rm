# Synthèse pour la direction

[Accueil](../README.md) · Précédent : [Atelier 5](atelier-5-traitement-du-risque.md)

---

Ce document est celui que lirait le directeur général de Précimeca. Il ne demande aucune connaissance de la méthode.

## Le message

> Aujourd'hui, un pirate peut entrer dans notre atelier par le boîtier de maintenance du constructeur, allumé en permanence, et arrêter toute la production plus d'une semaine. Nos plans clients partent aussi en clair par mail chez notre sous-traitant, ce qui met en jeu nos contrats. Huit mesures, la plupart peu coûteuses, rendent ces attaques très difficiles et nous permettent de redémarrer en quelques jours en cas de problème. La séparation du réseau de l'atelier doit être faite avant le raccordement au nouvel ERP. Je vous propose de valider ce plan et d'accepter par écrit les risques restants.

## Ce que change le raccordement à l'ERP

Aujourd'hui, nos machines ne dépendent pas de l'ERP. Après le raccordement, la production en dépendra, et des échanges permanents relieront l'atelier au reste de l'entreprise. Sans séparation du réseau, un virus entré par un poste de bureau pourra arrêter l'atelier, et un pirate entré par l'atelier pourra atteindre toute l'entreprise. **La séparation du réseau de l'atelier doit donc être faite avant le raccordement.**

## Ce qui menace l'entreprise

| Ce qui pourrait arriver | Comment | Niveau aujourd'hui | Après le plan |
|---|---|---|---|
| **La production s'arrête plus d'une semaine** | Un rançongiciel entre par l'accès de maintenance du constructeur ou par notre infogérant | Élevé | Faible |
| **Les plans de nos clients sont volés** | Par la messagerie de notre sous-traitant, ou par un faux mail envoyé à un ingénieur | Élevé | Moyen |
| **Nos programmes de machines sont modifiés** | Par un ancien salarié dont les accès n'ont pas été coupés | Moyen | Moyen |
| **Notre messagerie sert à attaquer un client** | Un attaquant étatique passe par nous pour atteindre un donneur d'ordre | Moyen | Faible |

## Ce que je recommande

Les huit mesures du plan sont regroupées ici en six priorités.

| Priorité | Mesure | Délai | Coût |
|---|---|---|---|
| **1** | Éteindre le boîtier de maintenance, l'allumer seulement à la demande | 1 mois | Faible |
| **2** | Séparer le réseau de l'atelier du reste, avant le raccordement à l'ERP | Avant le raccordement | Moyen |
| **3** | Sauvegardes hors ligne, testées chaque trimestre | 2 mois | Moyen |
| **4** | Échanger les plans avec le sous-traitant par une plateforme sécurisée | 2 mois | Faible |
| **5** | Limiter l'accès aux plans projet par projet, sensibiliser aux faux mails | 3 mois | Faible |
| **6** | Renforcer les contrats de l'infogérant et de l'éditeur de l'ERP, couper les accès au départ d'un salarié, contrôler les programmes avant envoi | 1 à 3 mois | Faible |
| **En plus** | Souscrire une assurance cyber | 3 mois | Selon devis |

Coûts indicatifs : faible = moins de 5 000 € ; moyen = de 5 000 à 30 000 €.

## Les décisions attendues

1. **Valider le plan de mesures** et son budget.
2. **Conditionner le raccordement des machines à l'ERP** à la séparation du réseau de l'atelier.
3. **Accepter par écrit les risques restants** : trois risques restent à un niveau moyen, car un plan volé ou une pièce faussée garde une gravité maximale même quand l'attaque devient peu probable.

---

[Accueil](../README.md) · Précédent : [Atelier 5](atelier-5-traitement-du-risque.md)
