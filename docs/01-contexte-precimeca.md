# Le contexte de Précimeca

[Accueil](../README.md) · Précédent : [Pourquoi ce projet](00-pourquoi-ce-projet.md) · Suivant : [Atelier 1](atelier-1-cadrage-et-socle.md)

> Précimeca est une entreprise fictive, construite comme cas d'étude.

---

## L'entreprise

| | |
|---|---|
| **Activité** | Usinage de pièces métalliques de précision pour l'aéronautique |
| **Taille** | 280 salariés, 2 sites, environ 40 millions d'euros de chiffre d'affaires |
| **Clients** | De grands constructeurs et équipementiers, appelés donneurs d'ordre : ils commandent les pièces et fournissent les plans |
| **Enjeux** | Un retard de livraison entraîne des pénalités lourdes ; une pièce défectueuse peut avoir des conséquences sur la sécurité des avions |

## Le système d'information

* **Un ERP** (progiciel de gestion intégré) loué en ligne chez un éditeur. Il gère les commandes, les stocks, les achats, la production et la facturation.
* **Un bureau d'études** de 15 personnes, qui travaille sur les plans 3D fournis par les donneurs d'ordre. Ces plans sont confidentiels par contrat.
* **40 machines à commande numérique** dans l'atelier. Elles reçoivent leurs programmes par le réseau.
* **Le constructeur des machines** les maintient à distance, grâce à un boîtier de connexion 4G installé dans l'atelier et allumé en permanence. Ses techniciens s'y connectent avec un identifiant et un mot de passe, sans double authentification.
* **Un infogérant** gère les serveurs, les postes et la messagerie. Il sauvegarde chaque nuit les serveurs, dont celui qui distribue les programmes aux machines, sur un disque relié au même réseau. Aucun test de restauration n'a jamais été fait.
* **Un sous-traitant** de traitement de surface, une petite entreprise de 20 personnes sans service informatique, reçoit par mail des extraits de plans.
* **Le portail des donneurs d'ordre** sert à échanger les plans avec eux.

## Ce que l'état des lieux a montré

* Le réseau de l'atelier n'est pas séparé du réseau des bureaux.
* Au bureau d'études, chaque ingénieur a accès à l'ensemble des plans, tous projets confondus.
* Les programmes sont envoyés aux machines sans contrôle de leur intégrité.
* Il n'existe pas de procédure de départ : les comptes d'un salarié qui quitte l'entreprise sont désactivés quand les ressources humaines pensent à prévenir l'infogérant.
* L'infogérant conserve les journaux de connexion, mais personne ne les analyse.

## Le contexte de la menace

* L'industrie est l'un des secteurs les plus touchés par les rançongiciels. En 2019, le producteur d'aluminium Norsk Hydro a dû repasser en production manuelle après une attaque.
* L'aéronautique est un secteur visé par l'espionnage industriel.
* Les donneurs d'ordre exigent de plus en plus un niveau de sécurité minimum de leurs fournisseurs.

## La demande

Le directeur général veut une analyse de risque EBIOS RM **avant de relier les machines de l'atelier au nouvel ERP**, pour décider des mesures à mettre en place avant ce raccordement.

## Les hypothèses de l'étude

Le cas étant fictif, les entretiens avec la direction et les équipes sont simulés à partir de ce contexte. Les éléments qu'ils auraient apportés, comme le chiffre d'affaires et les seuils de l'échelle de gravité, sont posés comme hypothèses.

---

## Les échelles de cotation

Les échelles sont fixées au début de l'étude et validées par la direction, pour que chaque note soit justifiée et reproductible.

### Échelle de gravité de Précimeca

Elle a été construite avec le directeur général, à partir de deux questions par type d'impact : « à partir de quand l'entreprise est-elle en danger ? » (G4) et « qu'est-ce que vous absorbez sans même en parler en comité de direction ? » (G1). La gravité retenue pour un événement est **la plus haute** atteinte sur l'une des lignes.

| Type d'impact | G1 · Mineure | G2 · Significative | G3 · Grave | G4 · Critique |
|---|---|---|---|---|
| **Activité** | Production ralentie moins d'une journée | Arrêt partiel ou retard de 1 à 3 jours | Arrêt de la production de 3 à 7 jours | Arrêt de plus de 7 jours |
| **Financier** | Moins de 50 000 € | 50 000 à 500 000 € | 500 000 € à 3 millions € | Plus de 3 millions € |
| **Clients et contrats** | Aucune conséquence visible | Réclamation, pénalité ponctuelle | Audit imposé par un donneur d'ordre, mise sous surveillance | Rupture de contrat ou perte de la qualification de fournisseur |
| **Juridique** | Aucune suite | Mise en demeure | Procès ou sanction administrative | Poursuites pénales, sanction mettant l'entreprise en danger |
| **Sécurité des personnes et des produits** | Aucune | Défaut détecté avant expédition | Pièce non conforme livrée puis rappelée | Risque pour la sécurité des vols ou des salariés |
| **Image** | Connue en interne seulement | Presse locale | Presse nationale ou spécialisée | Défiance de toute la filière aéronautique |

### Échelle de vraisemblance

| Niveau | Signification |
|---|---|
| **V1 · Peu vraisemblable** | Le scénario a peu de chances d'aboutir : il faut beaucoup de moyens ou de chance |
| **V2 · Vraisemblable** | Le scénario peut aboutir, mais il demande des efforts réels |
| **V3 · Très vraisemblable** | Le scénario a de fortes chances d'aboutir avec les moyens de l'attaquant |
| **V4 · Quasi certain** | Le scénario aboutira presque sûrement, ou il est déjà arrivé à des organisations semblables |

### Dangerosité des parties prenantes

Chaque partie prenante est notée de 1 à 4 sur quatre critères :

* **Dépendance** : à quel point Précimeca a besoin d'elle.
* **Pénétration** : son niveau d'accès au système d'information.
* **Maturité cyber** : son niveau de sécurité.
* **Confiance** : la confiance qu'on peut lui accorder.

**Dangerosité = (dépendance × pénétration) ÷ (maturité × confiance)**

| Zone | Seuil | Conséquence |
|---|---|---|
| **Danger** | 2,5 ou plus | Porte d'entrée sérieuse : il faut agir |
| **Contrôle** | De 0,9 à 2,5 | À surveiller de près |
| **Veille** | De 0,2 à 0,9 | À garder sous surveillance légère |

### Grille de niveau de risque

| Gravité | V1 | V2 | V3 | V4 |
|---|---|---|---|---|
| **G4** | Moyen | Moyen | Élevé | Élevé |
| **G3** | Faible | Moyen | Élevé | Élevé |
| **G2** | Faible | Faible | Moyen | Élevé |
| **G1** | Faible | Faible | Moyen | Moyen |

---

[Accueil](../README.md) · Précédent : [Pourquoi ce projet](00-pourquoi-ce-projet.md) · Suivant : [Atelier 1](atelier-1-cadrage-et-socle.md)
