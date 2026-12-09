# Atelier 5 · Traitement du risque

[Accueil](../README.md) · Précédent : [Atelier 4](atelier-4-scenarios-operationnels.md) · Suivant : [Synthèse pour la direction](synthese-direction.md)

---

## À quoi sert cet atelier

L'atelier 5 transforme l'analyse en décisions. Chaque chemin d'attaque devient un risque, placé dans une grille selon sa gravité et sa vraisemblance. Pour chaque risque, on choisit une stratégie (réduire, transférer, éviter ou accepter), puis on construit un **plan de mesures** avec responsables, échéances et coûts. On évalue enfin les **risques résiduels**, qui doivent être acceptés formellement par la direction, et on définit comment on suivra le tout dans le temps.

## Ce que j'ai fait

* J'ai placé les six chemins d'attaque dans la grille des risques.
* J'ai choisi une stratégie pour chaque risque.
* J'ai construit un plan de huit mesures, chacune reliée aux faiblesses de l'atelier 4, aux écarts du socle et aux mesures sur l'écosystème de l'atelier 3.
* J'ai réévalué chaque risque après les mesures et défini des indicateurs de suivi.

---

## 1. La grille des risques

| Risque | Scénario et chemin | Gravité | Vraisemblance | Niveau | Stratégie |
|---|---|---|---|---|---|
| **R1** · Rançongiciel par l'accès du constructeur | SS1 · CA1 | G4 | V3 | **Élevé** | Réduire, et transférer une partie (assurance cyber) |
| **R2** · Rançongiciel par l'infogérant | SS1 · CA2 | G4 | V2 | **Moyen** | Réduire, et transférer une partie (assurance cyber) |
| **R3** · Vol de plans chez le sous-traitant | SS2 · CA3 | G4 | V3 | **Élevé** | Réduire |
| **R4** · Vol de plans par faux mail | SS2 · CA4 | G4 | V2 | **Moyen** | Réduire |
| **R5** · Rebond vers un donneur d'ordre | SS3 · CA5 | G3 | V2 | **Moyen** | Réduire, et informer le donneur d'ordre |
| **R6** · Sabotage des programmes | SS4 · CA6 | G4 | V2 | **Moyen** | Réduire |

<p align="center">
  <img src="../assets/grille-des-risques.svg" alt="Grille des risques avant et après traitement" width="100%">
</p>

## 2. Le plan de mesures

| N° | Mesure | Risques traités | Responsable | Échéance | Coût |
|---|---|---|---|---|---|
| **M1** | Boîtier 4G éteint par défaut, allumé à la demande pour une intervention surveillée, double authentification, clause de sécurité au contrat du constructeur | R1 | Responsable maintenance et direction | 1 mois | Faible |
| **M2** | Séparer le réseau de l'atelier de l'informatique de gestion, avec un filtrage entre les deux | R1, R2, R6 | Infogérant | Avant le raccordement à l'ERP | Moyen |
| **M3** | Sauvegardes hors ligne du serveur des programmes et de l'ERP, test de restauration chaque trimestre | R1, R2 | Infogérant | 2 mois | Moyen |
| **M4** | Plateforme d'échange chiffrée avec le sous-traitant, extraits strictement nécessaires, clause de confidentialité | R3 | Responsable du bureau d'études | 2 mois | Faible |
| **M5** | Droits d'accès par projet sur le serveur des plans | R4 | Référent informatique | 3 mois | Faible |
| **M6** | Sensibilisation aux faux mails, avec exercices réguliers | R4, R5 | Référent informatique et RH | 3 mois | Faible |
| **M7** | Contrats et preuves de sécurité des prestataires : pour l'infogérant, comptes nominatifs, double authentification (y compris sur la messagerie), obligation de prévenir en cas d'incident, audit annuel ; pour l'éditeur de l'ERP, certification ISO 27001 ou rapport d'audit indépendant | R2, R5 | Direction | 3 mois | Faible |
| **M8** | Procédure de départ (accès coupés le dernier jour) et contrôle d'intégrité des programmes avant leur envoi aux machines | R6 | RH et responsable qualité | 1 à 3 mois | Faible |

**Coûts indicatifs** : faible = moins de 5 000 € ; moyen = de 5 000 à 30 000 €.

En complément, une **assurance cyber** transfère une partie du coût financier d'une attaque par rançongiciel (R1, R2).

**Traçabilité** : M1 et M2 corrigent les écarts du socle sur les systèmes industriels, M3 les sauvegardes jamais testées, M4 l'envoi des plans par mail, M8 l'absence de contrôle des programmes. M1, M4 et M7 reprennent les mesures sur l'écosystème de l'atelier 3.

## 3. Les risques résiduels et le suivi

| Risque | Niveau après mesures | Explication | Acceptation | Indicateur de suivi |
|---|---|---|---|---|
| **R1** | G3 × V1 · **Faible** | Le boîtier n'est plus attaquable hors intervention, et les sauvegardes permettent de redémarrer en moins d'une semaine | Directeur général | Contrôle mensuel que le boîtier est éteint, test de restauration trimestriel réussi |
| **R2** | G3 × V1 · **Faible** | Comptes nominatifs avec double authentification, réseau séparé, sauvegardes hors ligne | Directeur général | Rapport d'audit annuel de l'infogérant |
| **R3** | G4 × V1 · **Moyen** | Les plans ne transitent plus par mail, mais un plan divulgué reste divulgué | Directeur général | Revue annuelle des échanges avec le sous-traitant |
| **R4** | G4 × V1 · **Moyen** | Droits par projet et sensibilisation ; la gravité reste maximale | Directeur général | Taux de clics aux exercices de faux mails, revue des droits chaque semestre |
| **R5** | G3 × V1 · **Faible** | Messagerie protégée par double authentification, équipes sensibilisées | Directeur général | Échange annuel avec les donneurs d'ordre sur leurs exigences |
| **R6** | G4 × V1 · **Moyen** | Accès coupés au départ, programmes contrôlés avant envoi | Directeur général | Délai entre un départ et la coupure des accès, anomalies détectées par le contrôle d'intégrité |

**Le suivi de l'analyse** : le cycle opérationnel (chemins d'attaque et mesures) est revu chaque année, et à chaque nouveau prestataire ou changement majeur du système d'information. Le cycle stratégique (valeurs métier, sources de risque) est revu tous les trois ans.

---

## Mes choix et pourquoi

**Les mesures peu chères qui traitent un risque élevé passent en premier.** Éteindre le boîtier (M1) et remplacer les mails par une plateforme d'échange (M4) coûtent peu et traitent les deux risques élevés en quelques semaines.

**La séparation du réseau a une échéance imposée par le projet.** Elle coûte plus cher, mais elle doit être faite avant le raccordement à l'ERP : c'est elle qui empêche ce raccordement d'ouvrir un chemin entre l'informatique de gestion et les machines.

**Une mesure baisse soit la vraisemblance, soit la gravité.** Les sauvegardes hors ligne baissent la gravité du rançongiciel, puisqu'on redémarre en quelques jours au lieu de plusieurs semaines. Pour le vol de plans, la gravité reste G4 : un plan volé ne se récupère pas. Seule la vraisemblance baisse.

**Les risques résiduels sont acceptés par écrit.** Trois risques restent moyens. C'est à la direction, et non à l'analyste, de les accepter en connaissance de cause : c'est ce qui engage l'entreprise.

**Chaque mesure a un responsable, une échéance et un coût.** Sans ces trois éléments, un plan de traitement reste une liste de bonnes intentions et n'est jamais exécuté.

---

[Accueil](../README.md) · Précédent : [Atelier 4](atelier-4-scenarios-operationnels.md) · Suivant : [Synthèse pour la direction](synthese-direction.md)
