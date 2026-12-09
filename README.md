<p align="center">
  <img src="assets/banniere.svg" alt="Analyse de risque EBIOS RM" width="100%">
</p>

# Analyse de risque EBIOS RM · Précimeca

Analyse de risque complète selon la méthode **EBIOS Risk Manager** de l'ANSSI, menée sur un cas d'étude fictif : **Précimeca**, une PME industrielle qui usine des pièces de précision pour l'aéronautique. L'analyse couvre les cinq ateliers de la méthode, du cadrage jusqu'au plan de traitement proposé à la direction.

![Méthode](https://img.shields.io/badge/M%C3%A9thode-EBIOS%20Risk%20Manager%20v1.5-0B1F19?style=flat-square)
![Référentiel](https://img.shields.io/badge/Compatible-ISO%2FIEC%2027005-0B1F19?style=flat-square)
![Ateliers](https://img.shields.io/badge/Ateliers-5%20sur%205-3DDC97?style=flat-square)
![Langue](https://img.shields.io/badge/Langue-fran%C3%A7ais-0B1F19?style=flat-square)

---

## Le contexte en bref

Précimeca compte 280 salariés sur deux sites. Ses clients sont de grands constructeurs et équipementiers de l'aéronautique, qui lui confient des plans 3D confidentiels. Dans l'atelier, 40 machines à commande numérique reçoivent leurs programmes par le réseau, et leur constructeur les maintient à distance grâce à un boîtier 4G allumé en permanence.

**La demande du directeur général** : identifier les risques cyber avant de relier les machines de l'atelier au nouvel ERP, pour décider des mesures à mettre en place avant ce raccordement.

## Les résultats clés

| | |
|---|---|
| **Valeurs métier** | 4, dont la fabrication des pièces et les plans des donneurs d'ordre |
| **Événements redoutés** | 7, dont 3 au niveau de gravité maximal (G4) |
| **Couples source de risque et objectif visé** | 8 évalués, 5 retenus |
| **Parties prenantes** | 5 évaluées, 1 en zone de danger : le constructeur des machines |
| **Scénarios** | 4 scénarios stratégiques, 6 chemins d'attaque, 2 modes opératoires détaillés |
| **Risques** | 2 élevés et 4 moyens avant traitement ; 3 faibles et 3 moyens après |
| **Plan de traitement** | 8 mesures avec responsable, échéance et coût, plus une assurance cyber |

<p align="center">
  <img src="assets/grille-des-risques.svg" alt="Grille des risques avant et après traitement" width="100%">
</p>

**Les trois enseignements principaux de l'analyse**

1. **Le point d'entrée le plus dangereux n'est pas chez Précimeca, mais chez son prestataire.** L'accès de maintenance à distance du constructeur des machines, ouvert en permanence et sans double authentification, mène directement au réseau de l'atelier.
2. **Le raccordement à l'ERP ne doit pas se faire avant la séparation du réseau de l'atelier.** Il crée un lien direct entre l'informatique de gestion et les machines : sans séparation, une attaque sur l'une atteint l'autre.
3. **Précimeca peut être visée pour atteindre ses clients.** Une petite entreprise qui détient les plans et les accès d'un grand donneur d'ordre est une porte d'entrée vers lui : c'est l'attaque par rebond.

## Le sommaire

| Page | Contenu |
|---|---|
| [Pourquoi ce projet](docs/00-pourquoi-ce-projet.md) | Mon objectif, ma démarche, la méthode utilisée |
| [Le contexte de Précimeca](docs/01-contexte-precimeca.md) | L'entreprise, son informatique, la demande, les échelles de cotation |
| [Atelier 1 · Cadrage et socle de sécurité](docs/atelier-1-cadrage-et-socle.md) | Cadre de l'étude, valeurs métier, biens supports, événements redoutés, socle |
| [Atelier 2 · Sources de risque](docs/atelier-2-sources-de-risque.md) | Couples source de risque et objectif visé, évaluation, sélection |
| [Atelier 3 · Scénarios stratégiques](docs/atelier-3-scenarios-strategiques.md) | Cartographie des parties prenantes, scénarios et chemins d'attaque, effet du raccordement, mesures sur l'écosystème |
| [Atelier 4 · Scénarios opérationnels](docs/atelier-4-scenarios-operationnels.md) | Modes opératoires détaillés, vraisemblance |
| [Atelier 5 · Traitement du risque](docs/atelier-5-traitement-du-risque.md) | Grille des risques, plan de traitement, risques résiduels, suivi |
| [Synthèse pour la direction](docs/synthese-direction.md) | Ce que le directeur général doit retenir et décider |

## Les compétences mobilisées

* **Appréciation du risque** selon EBIOS RM : cadrage, valeurs métier, biens supports, événements redoutés, échelle de gravité chiffrée.
* **Analyse de la menace** : sources de risque, objectifs visés, cotation de leur pertinence.
* **Risque lié aux tiers** : cartographie et dangerosité des parties prenantes, attaque par rebond via la chaîne d'approvisionnement.
* **Sécurité des systèmes industriels** : accès de maintenance à distance, séparation des réseaux, intégrité des programmes des machines (IEC 62443).
* **Conformité** : socle de sécurité (RGPD, NIS 2, exigences contractuelles, guide d'hygiène de l'ANSSI, EN 9100, IEC 62443).
* **Traitement du risque** : stratégie, plan de mesures priorisé, risques résiduels, indicateurs de suivi.
* **Communication avec la direction** : synthèse sans jargon et demande de décision.

## Les références

* ANSSI, *Guide EBIOS Risk Manager*, version 1.5, 2024.
* ANSSI, fiches méthodes EBIOS Risk Manager (évaluation de la gravité, de la vraisemblance, des parties prenantes).
* ANSSI, *Guide d'hygiène informatique*.
* ANSSI, *La cybersécurité des systèmes industriels : méthode de classification*.
* IEC 62443, sécurité des systèmes d'automatisation et de commande industriels.
* ISO/IEC 27005:2022, gestion des risques liés à la sécurité de l'information.

---

**Auteur** : Nabile Hamouchi · Cybersécurité GRC · Master 2 Cybersécurité et e-Santé, Université Paris Cité<br>
Décembre 2026

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nabile%20Hamouchi-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hamouchi-nabile-935429357/)
