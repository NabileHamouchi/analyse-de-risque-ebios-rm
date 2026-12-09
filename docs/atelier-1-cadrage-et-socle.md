# Atelier 1 · Cadrage et socle de sécurité

[Accueil](../README.md) · Précédent : [Le contexte](01-contexte-precimeca.md) · Suivant : [Atelier 2](atelier-2-sources-de-risque.md)

---

## À quoi sert cet atelier

L'atelier 1 fixe le cadre de l'étude et répond à deux questions : **qu'est-ce qu'on protège, et qu'est-ce qui serait grave ?** On y identifie les valeurs métier (ce qui fait vivre l'organisation), les biens supports sur lesquels elles reposent, et les événements redoutés, notés en gravité. On y dresse aussi le socle de sécurité : les règles qui s'appliquent déjà, et les écarts constatés. Tout le reste de l'analyse s'appuie sur ces livrables.

## Ce que j'ai fait

* J'ai cadré l'étude à partir de la demande du directeur général : le raccordement des machines au nouvel ERP.
* J'ai identifié les valeurs métier avec les questions « qu'est-ce qui serait grave à arrêter, à perdre ou à voir fuiter ? », puis vérifié chacune avec le test du rachat (un bien support se remplace, une valeur métier non).
* J'ai trouvé les biens supports en suivant le parcours d'un plan, du portail du donneur d'ordre jusqu'à la machine.
* J'ai formulé les événements redoutés sur les valeurs métier, avec un seuil, et je les ai notés avec l'échelle de gravité chiffrée de Précimeca.
* J'ai construit le socle à partir de trois sources : la loi, les contrats, les bonnes pratiques du secteur.

---

## 1. Le cadre de l'étude

| Élément | Contenu |
|---|---|
| **Objectif** | Identifier les risques cyber avant de relier les machines de l'atelier au nouvel ERP, pour décider des mesures à mettre en place avant le raccordement |
| **Périmètre métier** | Production (programmes et pilotage des machines), gestion des plans 3D des donneurs d'ordre, commandes et échanges avec les donneurs d'ordre, conformité des pièces |
| **Périmètre technique** | Machines à commande numérique et leurs programmes, serveur de distribution des programmes et ses sauvegardes, ERP, logiciels 3D, réseau de l'atelier, boîtier 4G du constructeur, postes et serveur du bureau d'études, messagerie |
| **Hors périmètre** | Facturation et comptabilité ; le système d'information du sous-traitant (l'envoi des plans vers lui reste dans le périmètre) |
| **Participants** | Direction générale, bureau d'études, responsables d'atelier, responsable qualité, référent informatique, infogérant |

## 2. Les valeurs métier et leurs biens supports

| N° | Valeur métier | Nature | Biens supports |
|---|---|---|---|
| **VM1** | Fabriquer et livrer les pièces dans les délais | Processus | Machines à commande numérique, serveur de distribution des programmes, ERP, réseau de l'atelier, boîtier 4G du constructeur, opérateurs |
| **VM2** | Les plans des donneurs d'ordre | Information | Postes et serveur du bureau d'études, logiciels 3D, messagerie, portail des donneurs d'ordre, envoi des plans au sous-traitant |
| **VM3** | Garantir la conformité des pièces | Processus | Programmes des machines, serveur de distribution des programmes, logiciel de contrôle qualité, ERP |
| **VM4** | Gérer les commandes et les échanges avec les donneurs d'ordre | Processus | ERP et son éditeur, messagerie, portail des donneurs d'ordre |

## 3. Les événements redoutés

| N° | Valeur métier | Événement redouté | Impacts | Gravité |
|---|---|---|---|---|
| **ER1** | VM2 | Les plans des donneurs d'ordre sont divulgués (C) | Violation des contrats, perte possible de la qualification de fournisseur, poursuites | **G4** · clients et contrats |
| **ER2** | VM3 | Les plans ou les programmes des machines sont modifiés sans être détectés (I) | Pièces non conformes livrées et montées sur des avions | **G4** · sécurité des produits |
| **ER3** | VM1 | La production est arrêtée plus de 7 jours (D) | Livraisons manquées, pénalités, donneur d'ordre qui se tourne vers un concurrent | **G4** · activité |
| **ER4** | VM1 | La production est arrêtée de 3 à 7 jours (D) | Retards rattrapables, pénalités | **G3** · activité |
| **ER5** | VM2 | Les plans sont inaccessibles plus de 3 jours (D) | Bureau d'études bloqué, mais les machines tournent avec les programmes déjà chargés | **G2** · activité |
| **ER6** | VM4 | Les commandes ne peuvent plus être saisies ni suivies pendant 2 jours (D) | Commandes et facturation en retard, production possible avec les ordres déjà lancés | **G2** · activité |
| **ER7** | VM4 | Les échanges avec un donneur d'ordre sont usurpés : des mails piégés partent de Précimeca vers son client (I) | Audit imposé par le donneur d'ordre, mise sous surveillance | **G3** · clients et contrats |

ER5 et ER6, de gravité G2, ne sont pas repris dans les scénarios : les sauvegardes et les engagements des prestataires suffisent à les traiter. L'analyse se concentre sur les événements de gravité G3 et G4.

## 4. Le socle de sécurité

| Référentiel | État | Écarts constatés |
|---|---|---|
| **Exigences de sécurité des contrats des donneurs d'ordre** (et référentiel AirCyber de la filière) | Appliqué en partie | Plans envoyés en clair par mail au sous-traitant |
| **Guide d'hygiène informatique de l'ANSSI** | Appliqué en partie | Accès de maintenance sans double authentification ; sauvegardes stockées sur le même réseau et jamais testées ; droits d'accès aux plans non limités par projet ; pas de procédure de départ ; journaux jamais analysés |
| **Sécurité des systèmes industriels** : série de normes IEC 62443, guide de l'ANSSI « La cybersécurité des systèmes industriels : méthode de classification » | Non appliqué | Réseau de l'atelier non séparé de l'informatique de gestion ; accès de maintenance du constructeur ouvert en permanence |
| **EN 9100** (norme qualité aéronautique) | Appliqué en partie | Aucun contrôle que les programmes des machines n'ont pas été modifiés |
| **RGPD** | À vérifier en entretien | Enjeu secondaire : peu de données personnelles dans le périmètre |
| **NIS 2** | Applicabilité à vérifier | La loi française de transposition a été adoptée en première lecture par l'Assemblée nationale le 17 novembre 2026, mais n'est pas définitive à la date de l'analyse ; l'applicabilité dépendra du secteur et de la taille retenus |

---

## Mes choix et pourquoi

**Le périmètre suit la décision à prendre.** Ce qui change pour Précimeca, c'est le raccordement des machines à l'ERP. J'ai donc inclus tout ce que ce raccordement touche (atelier, ERP, plans) et sorti ce qui n'en dépend pas (comptabilité). J'ai ajouté l'infogérant aux participants : c'est lui qui connaît la technique, et une PME de cette taille a rarement un RSSI.

**Quatre valeurs métier, pas plus.** Précimeca vit de deux choses : livrer à l'heure (VM1) et livrer des pièces conformes (VM3), qui conditionne son droit de rester fournisseur. Les plans (VM2) sont la seule information vraiment critique, parce que les contrats les protègent. Le fichier des clients, qui ne contient que des contacts professionnels, n'a pas été retenu comme valeur métier.

**Les biens supports viennent du parcours d'un plan.** En suivant un plan depuis le portail du donneur d'ordre jusqu'à la machine, on découvre des biens supports que personne ne cite spontanément : le serveur qui distribue les programmes aux machines, et surtout le boîtier 4G du constructeur, qui se révélera le point le plus dangereux de l'analyse.

**Chaque gravité est justifiée par une ligne de l'échelle.** Les plans divulgués passent en G4 non pas à cause de leur valeur financière, mais parce que le donneur d'ordre peut retirer la qualification de fournisseur. J'ai séparé l'arrêt de production en deux événements (3 à 7 jours, plus de 7 jours), parce que la durée change la note et donc les décisions. Les événements de gravité G2 sont notés pour être complet, mais ne sont pas développés : ils ne changeraient aucune décision.

**Le socle s'appuie sur trois sources.** La loi (RGPD, NIS 2), les contrats (exigences des donneurs d'ordre) et les bonnes pratiques (guide d'hygiène de l'ANSSI, EN 9100, et les référentiels propres aux systèmes industriels, indispensables dès qu'on touche à des machines pilotées par le réseau). Chaque écart provient d'un fait précis du contexte. Ce qui n'est pas établi est noté « à vérifier » : affirmer qu'une loi s'applique sans l'avoir vérifié serait une erreur devant une direction.

---

[Accueil](../README.md) · Précédent : [Le contexte](01-contexte-precimeca.md) · Suivant : [Atelier 2](atelier-2-sources-de-risque.md)
