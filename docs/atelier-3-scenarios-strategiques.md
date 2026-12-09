# Atelier 3 · Scénarios stratégiques

[Accueil](../README.md) · Précédent : [Atelier 2](atelier-2-sources-de-risque.md) · Suivant : [Atelier 4](atelier-4-scenarios-operationnels.md)

---

## À quoi sert cet atelier

L'atelier 3 regarde l'écosystème de l'entreprise : ses prestataires, partenaires et clients, appelés parties prenantes. Un attaquant passe souvent par l'un d'eux, moins protégé, pour atteindre sa cible. On évalue donc la dangerosité de chaque partie prenante, puis on construit les **scénarios stratégiques** : comment chaque source de risque retenue peut atteindre un événement redouté, et par quels **chemins d'attaque**. L'atelier se termine par des mesures sur l'écosystème.

## Ce que j'ai fait

* J'ai listé les organisations extérieures en relation avec Précimeca et je les ai notées sur la dépendance, la pénétration, la maturité cyber et la confiance.
* J'ai calculé leur dangerosité et je les ai placées sur la carte en cible.
* J'ai construit un scénario stratégique pour chaque couple retenu, avec ses chemins d'attaque.
* J'ai identifié ce que change le raccordement des machines à l'ERP.
* J'ai défini des mesures sur les parties prenantes et recalculé leur dangerosité après ces mesures.

---

## 1. La cartographie des parties prenantes

| Partie prenante | Dépendance | Pénétration | Maturité | Confiance | Calcul | Dangerosité |
|---|---|---|---|---|---|---|
| **Constructeur des machines** (boîtier 4G permanent) | 4 | 4 | 2 | 2 | 16 ÷ 4 | **4 · Danger** |
| **Infogérant** (serveurs, postes, messagerie) | 4 | 4 | 3 | 3 | 16 ÷ 9 | **1,78 · Contrôle** |
| **Sous-traitant de traitement de surface** (reçoit des plans par mail) | 3 | 1 | 1 | 2 | 3 ÷ 2 | **1,5 · Contrôle** |
| **Éditeur de l'ERP** (service en ligne) | 4 | 3 | 3 | 3 | 12 ÷ 9 | **1,33 · Contrôle** |
| **Donneurs d'ordre** (portail d'échange des plans) | 4 | 2 | 4 | 4 | 8 ÷ 16 | **0,5 · Veille** |

<p align="center">
  <img src="../assets/carte-parties-prenantes.svg" alt="Carte de dangerosité des parties prenantes" width="88%">
</p>

## 2. Les scénarios stratégiques

Un scénario stratégique relie une source de risque à un événement redouté. Il peut passer par plusieurs chemins d'attaque, qui seront évalués séparément.

| Scénario | Source de risque et objectif | Événement redouté | Gravité | Chemins d'attaque |
|---|---|---|---|---|
| **SS1 · Rançongiciel** | Groupe cybercriminel : bloquer la production et menacer de publier les plans (SR/OV 1, SR/OV 2) | ER3 · Production arrêtée plus de 7 jours | **G4** | **CA1** par l'accès de maintenance du constructeur, puis le réseau de l'atelier<br>**CA2** par le compte d'administration de l'infogérant, puis les serveurs |
| **SS2 · Vol des plans** | Officine payée par un concurrent (SR/OV 3) | ER1 · Plans des donneurs d'ordre divulgués | **G4** | **CA3** par la messagerie du sous-traitant, qui reçoit des extraits de plans<br>**CA4** par un faux mail à un ingénieur du bureau d'études |
| **SS3 · Rebond vers un donneur d'ordre** | Service de renseignement étranger (SR/OV 4) | ER7 · Échanges avec le donneur d'ordre usurpés | **G3** | **CA5** par la messagerie de Précimeca, d'où partent des mails piégés vers le client |
| **SS4 · Sabotage des programmes** | Salarié licencié (SR/OV 5) | ER2 · Programmes modifiés sans être détectés | **G4** | **CA6** par son compte resté actif, puis le serveur de distribution des programmes |

## 3. Ce que change le raccordement à l'ERP

Le réseau de l'atelier n'est déjà pas séparé de l'informatique de gestion : c'est un écart du socle. Le raccordement aggrave ce défaut de deux façons :

* **la production va dépendre de l'ERP** : une attaque qui bloque l'informatique de gestion arrêtera aussi l'atelier (chemin CA2, par l'infogérant) ;
* **des échanges permanents vont circuler entre les machines et l'ERP** : un attaquant entré dans l'atelier par le boîtier du constructeur aura un chemin tout tracé vers la gestion de l'entreprise, et inversement (chemin CA1).

C'est pourquoi la séparation du réseau de l'atelier, avec un filtrage limité aux seuls échanges nécessaires avec l'ERP, est une condition préalable au raccordement.

## 4. Les mesures sur l'écosystème

| Partie prenante | Mesure | Dangerosité visée |
|---|---|---|
| **Constructeur des machines** | Boîtier éteint par défaut, allumé seulement pour une intervention demandée par Précimeca et surveillée, avec double authentification ; clause de sécurité au contrat | Maturité et confiance à 3 : 16 ÷ 9 = **1,78**, sort de la zone de danger |
| **Infogérant** | Comptes nominatifs, double authentification, obligation de prévenir en cas d'incident et audit annuel, inscrits au contrat | Maturité à 4 : 16 ÷ 12 = **1,33** |
| **Éditeur de l'ERP** | Demander une certification ISO 27001 ou un rapport d'audit indépendant | Confiance à 4 sur preuve : 12 ÷ 12 = **1** |
| **Sous-traitant** | Plateforme d'échange chiffrée, extraits strictement nécessaires, clause de confidentialité | Maturité 2, confiance 3 : 3 ÷ 6 = **0,5**, zone de veille |

Ces mesures sont reprises dans le plan de traitement de l'atelier 5 (M1, M4 et M7).

---

## Mes choix et pourquoi

**La pénétration mesure l'accès au système d'information, pas l'accès aux données.** Le constructeur (un boîtier connecté dans l'atelier) et l'infogérant (des droits d'administrateur partout) sont à 4. Le sous-traitant, qui reçoit seulement des mails, est à 1 : le risque qu'il porte est une fuite de données, traitée par le chemin CA3.

**La maturité se juge sur des éléments concrets.** Un éditeur qui loue son ERP à de nombreuses entreprises est en général audité. Un constructeur qui laisse un accès de maintenance ouvert en permanence, sans double authentification, montre au contraire une maturité faible, tout comme un sous-traitant de 20 personnes sans service informatique. Résultat : une seule partie prenante en zone de danger, le constructeur, et c'est là que l'effort doit porter en priorité.

**Les salariés ne sont pas des parties prenantes.** Une partie prenante est une organisation extérieure. Les salariés apparaissent ailleurs : comme biens supports à l'atelier 1, comme sources de risque à l'atelier 2 quand ils sont malveillants, et comme cible du chemin CA4.

**Quatre scénarios, six chemins.** Quand une même source vise le même événement redouté, c'est un seul scénario, avec plusieurs chemins possibles. Cette structure évite de répéter les mêmes scénarios et rend l'analyse plus lisible. La gravité ne se recalcule pas : elle reprend celle de l'événement redouté de l'atelier 1.

**Une bonne mesure retire l'accès plutôt que de l'encadrer.** Un boîtier éteint ne peut pas être attaqué ; un boîtier ouvert à des heures fixes peut l'être pendant ces heures. Pour chaque mesure, je recalcule la dangerosité : c'est la preuve chiffrée de son utilité, et c'est ce qu'une direction veut voir avant d'engager une dépense.

---

[Accueil](../README.md) · Précédent : [Atelier 2](atelier-2-sources-de-risque.md) · Suivant : [Atelier 4](atelier-4-scenarios-operationnels.md)
