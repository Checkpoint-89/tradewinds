# Architecture Decision Records

Ce document consigne les décisions d'architecture. Chaque décision indique son contexte, ce qui est décidé, les alternatives écartées et leurs raisons, et les conséquences.

Statuts : **Ouverte**, **Acceptée**, **Remplacée par ADR-n**, **Reportée**.

Les numéros d'ADR forment une seule suite. Une nouvelle entrée prend le numéro suivant.

## ADR-1. Langage et format des échanges entre briques

Statut : **Acceptée**

**Contexte.** Chaque brique se lance seule, à partir d'un fichier d'entrée, et écrit un fichier de sortie. Quelqu'un doit pouvoir écrire sa propre brique.

**Décision.** Python, avec des schémas Pydantic et des fichiers JSON.

**Conséquences.** Le schéma d'une donnée est le contrat entre les briques.

## ADR-2. Sites éligibles

Statut : **Acceptée**

**Contexte.** Les entreprises ont des sites de tailles différentes. Les données disponibles et le calcul du prix dépendent du segment du site. L'accès aux données d'un PRM demande l'accord du client.

**Décision.** Les segments C1 à C4 sont acceptés. La demande déclare l'accord du client.

**Alternative écartée.** Accepter les sites C5 : leur prix repose sur d'autres données qu'une courbe de charge mesurée.

## ADR-3. Contrôle des courbes et prévision

Statut : **Acceptée**

**Contexte.** La qualification reçoit la courbe de charge historique d'un site, puis en tire la prévision sur la période de fourniture. Un client change de fournisseur à la fin de son contrat, à une date quelconque. La consommation d'un site chauffé dépend de la température.

**Décision.**

- Douze mois d'historique.
- Trous courts interpolés, rejet au-delà d'un seuil.
- Période de fourniture à dates libres.
- Prévision par report de l'année passée à jour de semaine égal.
- Température prise en compte par un gradient par site.

**Alternatives écartées.**

- Période en mois entiers : le client doit pouvoir démarrer à la fin de son contrat précédent.
- Prévision sans température : le risque de consommation différente de la prévision perd sa principale cause.

**Conséquences.** Une interface météo s'ajoute aux systèmes externes. Le gradient porte sur le chauffage, en dessous d'un seuil de température.

## ADR-4. Rejet d'un site dans une demande multi-sites

Statut : **Acceptée**

**Contexte.** Une demande porte plusieurs sites. L'un d'eux peut être rejeté pendant que les autres passent.

**Décision.** Toute la demande est rejetée, avec le motif de chaque site rejeté.

**Alternative écartée.** Une offre sur les sites restants : elle répond à une demande que le client n'a pas faite.

## ADR-5. Scoring

Statut : **Acceptée**

**Contexte.** Le score décide du rejet d'un client et alimente la prime de risque de crédit. Les fournisseurs l'achètent à des agences de notation, comme Allianz Trade (ex-Euler Hermes) ou Altares.

**Décision.** Une interface de notation, avec un simulateur qui rend un score sur 20 de type Altares. Le seuil de rejet est réglable.

**Conséquences.** Le format du score est supposé.

## ADR-6. Composition de l'offre

Statut : **Acceptée**

**Contexte.** Une offre à prix fixe porte le coût de l'énergie, les risques que le fournisseur prend à sa place, et sa marge.

**Décision.** Une brique par ligne : énergie, coût du profil, risque de forme, risque de volume, risque de durée de cotation, liquidité, écarts, collatéral, risque de crédit, marge. Le risque réglementaire passe par une clause du contrat.

**Alternative écartée.** Acheminement, taxes, capacité et CEE dans la première version : l'offre les signale comme exclus.

**Conséquences.** Chacun de ces postes peut s'ajouter plus tard comme une brique de ligne.

## ADR-7. Calcul des lignes

Statut : **Ouverte**

**Contexte.** Chaque ligne est calculée par une brique indépendante, à partir de la prévision et des données de marché ou de crédit.

**Question.** Quelle est la formule de chacune des lignes ?

**Recommandation.** À fixer ligne par ligne.

## ADR-8. Durée de validité d'une offre

Statut : **Acceptée**

**Contexte.** Le prix est calculé sur les prix de marché d'un jour. Plus l'offre reste ouverte, plus le fournisseur porte le risque de leur variation.

**Décision.** Durée réglable, par défaut jusqu'à la fin du jour d'émission.

**Conséquences.** La ligne de risque de durée de cotation dépend de cette durée.

## ADR-9. Signature sans réponse

Statut : **Acceptée**

**Contexte.** Le contrat est envoyé à la signature et le client reste silencieux.

**Décision.** Le dossier passe en « signature sans réponse » à l'expiration de l'offre, sans relance.

## ADR-10. Moment de l'enregistrement dans le CRM

Statut : **Acceptée**

**Contexte.** Un dossier passe par plusieurs états, dont des rejets et des refus. Le fournisseur veut anticiper les signatures à venir.

**Décision.** Le CRM est alimenté à chaque changement d'état, avec la probabilité et la date de closing estimées.

**Alternative écartée.** Un enregistrement à la seule signature : les offres perdues disparaissent.

## ADR-11. Politique de couverture

Statut : **Acceptée**

**Contexte.** Chaque contrat signé vend un volume à prix fixe. Le prix d'achat de ce volume reste inconnu tant qu'il n'est pas couvert.

**Décision.** Le portfolio vise un gain nul en moyenne. Il couvre avec tous les futures disponibles et règle le reste au spot.

**Conséquences.** La position se calcule à chaque pas de temps, pour comparer la forme de la consommation aux futures. L'interface de marché exécute des ordres.

## ADR-12. Responsable d'équilibre

Statut : **Acceptée**

**Contexte.** Un fournisseur répond devant RTE de l'équilibre de son périmètre et paie ses écarts avec la consommation mesurée. Ses achats de la veille pour le lendemain demandent une prévision.

**Décision.** La fonction fait partie du système, avec sa propre prévision de consommation à court terme.

**Alternative écartée.** Réutiliser la prévision de l'offre : elle repose sur les températures normales et sur l'historique connu à la qualification.

**Conséquences.** Une interface RTE s'ajoute aux systèmes externes.

## ADR-13. Méthode d'estimation du closing

Statut : **Reportée**

**Contexte.** La probabilité et la date de closing d'un dossier sont enregistrées dans le CRM à chaque changement d'état.

**Décision partielle.** Un estimateur ajusté sur l'historique des dossiers clos.

**Question.** Quelles variables et quel modèle ?

**Conséquences.** Sur un historique produit par les acteurs simulés, l'estimateur retrouve les règles données à ces acteurs.

## ADR-14. Livraison et portefeuille initial

Statut : **Acceptée**

**Contexte.** Un fournisseur sert des contrats signés et détient des couvertures. La bascule, qui rattache un site à son nouveau fournisseur, est hors périmètre.

**Décision.** La chaîne va jusqu'à la livraison. Les sites d'un contrat signé entrent d'office dans le périmètre d'équilibre. La simulation démarre sur un portefeuille existant ou vide.

**Alternative écartée.** Partir toujours d'un portefeuille nul : la couverture et l'équilibre d'un fournisseur en activité resteraient hors de portée.

**Conséquences.** L'entrée en livraison est supposée tant que la bascule est absente.

## ADR-15. Scénarios communs et coût du capital

Statut : **Acceptée**

**Contexte.** Les risques d'une offre sont liés : un client défaillant cesse de consommer et laisse une couverture à revendre. Un appel de marge dépend du chemin des prix. La moyenne des coûts laisse à découvert les mauvais scénarios, qui immobilisent du capital.

**Décision.** Toutes les briques de ligne lisent les mêmes scénarios et facturent le coût moyen. Une ligne facture le coût du capital, mesuré par la CVaR de la perte totale. Elle complète la liste des lignes de l'ADR-6.

**Alternatives écartées.**

- Des primes calculées séparément puis additionnées : elles comptent des risques qui s'excluent.
- Le seul coût moyen : le capital qui absorbe les pertes reste gratuit.

**Conséquences.** La loi de tirage des scénarios est à fixer avec les formules des lignes (ADR-7).

La queue de la distribution porte le coût du capital. Des tirages indépendants et sans sauts produisent trop rarement les crises, comme un froid qui fait monter à la fois la consommation et le spot. Les scénarios lient donc ces grandeurs, et des stress écrits à la main complètent la CVaR.

## ADR-16. Capital marginal d'une offre

Statut : **Acceptée**

**Contexte.** Le fournisseur porte un portefeuille. Le risque d'une nouvelle offre s'ajoute à ce portefeuille ou le compense en partie.

**Décision.** Le capital d'une offre est le capital du portefeuille avec l'offre, moins le capital du portefeuille sans elle, sur les mêmes scénarios.

**Alternative écartée.** Un capital calculé offre par offre : il facture un risque que le portefeuille compense déjà.

**Conséquences.** Le prix d'une offre dépend du portefeuille au moment de son émission.

## ADR-17. Affinage de la couverture

Statut : **Ouverte**

**Contexte.** À la signature, le portfolio couvre un contrat avec les produits les plus fins cotés à cette date. Plus tard, des produits plus fins sont cotés à leur tour : les trimestres, puis les mois. Le portfolio peut alors revendre une partie des produits détenus et racheter les produits plus fins, au plus près de la consommation prévue. Chaque revente et chaque rachat paie l'écart entre prix d'achat et prix de vente, et modifie les appels de marge.

**Question.** Le portfolio affine-t-il sa couverture quand des produits plus fins sont cotés, ou garde-t-il la couverture prise à la signature ?

**Recommandation.** Trancher sur les scénarios, en comparant le coût moyen et la CVaR des deux politiques.

## ADR-18. Perte nette de la facturation

Statut : **Acceptée**

**Contexte.** Le capital d'une offre se mesure sur sa perte dans chaque scénario. Quand le client consomme plus que prévu, le fournisseur achète l'énergie en plus au marché, et le client la paie au prix de l'offre.

**Décision.** La perte d'une offre est la somme de ses coûts, moins ce que le client paie pour l'énergie consommée. Le prix et le capital se résolvent ensemble, par itération.

**Alternative écartée.** La perte comptée comme la seule somme des coûts : elle compte comme perdue l'énergie que le client paie.

**Conséquences.** Le prix d'une offre dépend de son propre coût du capital.

## ADR-19. Calcul de l'écart

Statut : **Acceptée**

**Contexte.** Les règles de marché de RTE, chapitre 3, version V02.1 en vigueur au 4 juillet 2026, fixent le calcul de l'écart d'un responsable d'équilibre. RTE le calcule après la livraison, au pas de 15 minutes, à partir des achats et des ventes déclarés et des quantités mesurées (article 3.L.5.1). Les bourses déclarent elles-mêmes à RTE les achats et les ventes qu'elles imputent au périmètre (article 3.L.1.5). Le prix de règlement des écarts part du prix moyen des offres d'ajustement, corrigé d'un coefficient publié par RTE (article 3.M.1).

**Décision.** Le système applique cette formule pour un fournisseur sans production ni effacement. Le prix des écarts vient du simulateur RTE.

**Alternative écartée.** Une déclaration quotidienne de la consommation prévue à RTE : les règles de marché ne la prévoient pas.

**Conséquences.** Les courbes de charge passent au pas de 15 minutes. Les règles imputent au périmètre les achats de futures en bourse : un future à livraison physique entre dans le calcul de l'écart, un future financier en reste hors.
