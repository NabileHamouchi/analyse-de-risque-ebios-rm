# Atelier 4 · Scénarios opérationnels

[Accueil](../README.md) · Précédent : [Atelier 3](atelier-3-scenarios-strategiques.md) · Suivant : [Atelier 5](atelier-5-traitement-du-risque.md)

---

## À quoi sert cet atelier

L'atelier 4 passe du « par où » au « comment ». Pour les chemins d'attaque les plus importants, on décrit le **mode opératoire** de l'attaquant, étape par étape, selon la séquence Connaître, Rentrer, Trouver, Exploiter. À chaque étape, on identifie la faiblesse que l'attaquant utilise. On évalue ensuite la **vraisemblance** de chaque chemin, en pesant ce qui facilite l'attaque et ce qui la freine.

## Ce que j'ai fait

* J'ai détaillé les deux chemins qui portent le plus de risque : le rançongiciel par l'accès du constructeur (CA1) et le vol des plans par un faux mail (CA4).
* Pour chaque étape, j'ai noté l'action de l'attaquant et la faiblesse qu'il exploite. Ces faiblesses deviennent les mesures de l'atelier 5.
* J'ai coté la vraisemblance des six chemins, en justifiant chaque niveau par des faits du contexte.

---

## 1. CA1 · Rançongiciel par l'accès de maintenance du constructeur (SS1)

| Étape | Ce que fait l'attaquant | Faiblesse utilisée |
|---|---|---|
| **Connaître** | Repère que le constructeur utilise le même outil de maintenance à distance chez tous ses clients | Informations publiques sur le constructeur et ses clients |
| **Rentrer** | Vole les identifiants d'un technicien du constructeur par un faux mail et ouvre le boîtier de Précimeca | Boîtier allumé en permanence, sans double authentification |
| **Trouver** | Parcourt le réseau et atteint le serveur de distribution des programmes, puis l'ERP | Réseau de l'atelier non séparé de l'informatique de gestion |
| **Exploiter** | Chiffre le serveur des programmes et les postes de l'atelier : les 40 machines s'arrêtent, faute de programmes | Sauvegardes sur le même réseau, donc chiffrées elles aussi, et jamais testées |

## 2. CA4 · Vol des plans par un faux mail (SS2)

| Étape | Ce que fait l'attaquant | Faiblesse utilisée |
|---|---|---|
| **Connaître** | Identifie sur LinkedIn les ingénieurs du bureau d'études et le nom des donneurs d'ordre | Informations publiques |
| **Rentrer** | Envoie un faux mail crédible, qui imite le portail d'un donneur d'ordre (« nouvelle révision de plan à télécharger »), et prend la main sur le poste | Un faux mail bien imité est difficile à distinguer d'un vrai message du donneur d'ordre |
| **Trouver** | Depuis le poste piégé, accède à tout le serveur du bureau d'études | Chaque ingénieur a accès à tous les plans, sans restriction par projet |
| **Exploiter** | Sort les plans par petits morceaux, de nuit, vers un serveur qu'il contrôle | Journaux de connexion jamais analysés |

## 3. La vraisemblance des chemins d'attaque

| Chemin | Ce qui facilite | Ce qui freine | Vraisemblance |
|---|---|---|---|
| **CA1** · Rançongiciel par le constructeur | Boîtier allumé en permanence, pas de double authentification, réseau non séparé, attaques déjà observées sur les outils de maintenance à distance | Il faut d'abord compromettre le constructeur | **V3** |
| **CA2** · Rançongiciel par l'infogérant | Droits d'administrateur sur tout le système d'information | Infogérant d'une maturité correcte, il faut le cibler spécifiquement | **V2** |
| **CA3** · Vol de plans chez le sous-traitant | Plans envoyés en clair par mail, sous-traitant peu protégé | Il ne détient que des extraits de plans | **V3** |
| **CA4** · Vol de plans par faux mail | Informations faciles à trouver, mail crédible, accès à tous les plans depuis un seul poste | Les ingénieurs connaissent bien les échanges habituels avec leurs donneurs d'ordre : le faux mail doit être très convaincant | **V2** |
| **CA5** · Rebond vers le donneur d'ordre | Messagerie de Précimeca connue et légitime aux yeux du client | Attaque coûteuse, réservée à des acteurs étatiques ; donneur d'ordre bien protégé | **V2** |
| **CA6** · Sabotage par un salarié licencié | Pas de procédure de départ, aucun contrôle d'intégrité des programmes | Cas rare ; ses actions restent enregistrées dans les journaux et permettraient de l'identifier | **V2** |

---

## Mes choix et pourquoi

**Je détaille les chemins qui portent le plus de risque.** La méthode n'impose pas de détailler chaque chemin. J'ai choisi CA1, le seul qui passe par une partie prenante en zone de danger, et CA4, le mode d'attaque le plus répandu. Les autres sont cotés à partir de leur description stratégique.

**Un chemin, une seule façon d'entrer.** Pour CA1, j'ai retenu le vol des identifiants d'un technicien, le plus réaliste : un boîtier 4G est rarement visible directement depuis internet. Un autre mode d'entrée ferait l'objet d'un chemin distinct.

**L'étape Trouver fait souvent la différence.** Dans CA4, si l'ingénieur piégé n'avait accès qu'aux plans de son projet, l'attaquant n'en volerait qu'une petite partie. Limiter les droits par projet réduit fortement les dégâts, même quand le faux mail a réussi.

**Chaque faiblesse devient une mesure.** Couper le boîtier casse l'étape Rentrer de CA1, séparer le réseau casse l'étape Trouver, et des sauvegardes hors ligne testées permettent de redémarrer malgré l'étape Exploiter. C'est ce lien direct qui rend le plan de traitement défendable.

**La vraisemblance se justifie toujours.** Je pèse ce qui facilite et ce qui freine à partir des faits du contexte, jamais d'une impression. CA1 est en V3 et non en V4, parce que l'attaquant doit d'abord atteindre le constructeur ; V4 est réservé aux attaques quasi certaines.

---

[Accueil](../README.md) · Précédent : [Atelier 3](atelier-3-scenarios-strategiques.md) · Suivant : [Atelier 5](atelier-5-traitement-du-risque.md)
