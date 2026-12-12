# Spec

La cible : le système et ses règles, quelle que soit la configuration d'une exécution.

## Objet

tradewinds est la base open source d'un fournisseur d'électricité qui sert des entreprises en France.

Le système mène une demande d'offre jusqu'à la livraison : il signe le contrat, enregistre le résultat dans le CRM, couvre les volumes vendus et tient la fonction de responsable d'équilibre.

| Dans le périmètre | Hors périmètre |
| --- | --- |
| Offre à prix fixe | Prix flex |
| Demande, qualification, pricer, contrat, CRM, portfolio, responsable d'équilibre | Bascule, service client, facturation, encaissement |

Chaque étape traite le cas normal et quelques rejets, dans une version simple.

## Vocabulaire

| Terme | Définition |
| --- | --- |
| PRM | Identifiant à 14 chiffres d'un point de livraison du réseau Enedis |
| Site | Un point de livraison désigné par son PRM |
| Segment | La catégorie d'un site selon sa tension et sa puissance, de C1 (grands sites) à C5 (petits sites) |
| Client | L'entreprise qui achète l'électricité, identifiée par son SIREN |
| Courtier | Un intermédiaire qui envoie une demande pour le compte d'un client |
| Période de fourniture | Les dates de début et de fin de la livraison demandée |
| Courbe de charge | La puissance moyenne consommée par un site à chaque pas de temps |
| Température normale | La température attendue à une date, en moyenne sur les années passées |
| Gradient | La consommation supplémentaire d'un site par degré sous un seuil de température |
| Prévision | La consommation attendue de chaque site à chaque pas de temps |
| Score | La note de crédit d'un client |
| Forward | Le prix du jour d'une électricité livrée sur une période future |
| Spot | Le prix, fixé la veille, d'une électricité livrée à un pas de temps donné |
| Future | Un produit de couverture financière, réglé contre le spot, en base (toutes les heures) ou en pointe (heures de forte consommation) |
| Position ouverte | Le volume vendu moins le volume couvert |
| Responsable d'équilibre | La fonction qui répond devant RTE de l'équilibre de son périmètre et paie ses écarts |
| Écart | Pour un pas de 15 minutes, l'énergie achetée moins l'énergie vendue moins la consommation mesurée des sites du périmètre |
| Brique | Une fonctionnalité isolée, avec ses entrées, ses sorties et ses tests |
| Dossier | L'ensemble des données d'une demande, enrichi par chaque brique |
| Rejet | Le résultat d'une brique qui arrête son traitement, avec un motif |

## Chaîne

```
demande → qualification → pricer → contrat → signature → portfolio → responsable d'équilibre
                │            │                    │
                └────────────┴────── CRM ─────────┘
```

Un dossier suit ces états :

```
reçu → qualifié → offre émise → offre acceptée → contrat émis → contrat signé
  │                  │                              │
  └→ rejeté          ├→ offre refusée               ├→ signature refusée
                     └→ offre expirée               └→ signature sans réponse
```

## Briques

### Règles

- Une brique lit des données et produit soit sa sortie, soit un rejet.
- Une brique connaît les formats de données et les interfaces des systèmes externes. Les autres briques lui sont inconnues.
- Une brique déclare les données qu'elle lit et celles qu'elle produit.
- La configuration liste les briques actives de chaque étape, dans leur ordre d'exécution.
- Au démarrage, la chaîne vérifie que chaque donnée lue par une brique est produite en amont. Une configuration incomplète est refusée.
- Ajouter, retirer ou remplacer une brique se fait dans la configuration.
- Chaque brique se lance seule, à partir d'un fichier d'entrée, et écrit un fichier de sortie.
- Chaque brique a ses tests : le cas normal et ses rejets.

Les briques sont écrites en Python. Elles échangent des fichiers JSON décrits par des schémas Pydantic.

Un rejet porte un code, la brique qui l'émet, le PRM concerné s'il y en a un, et un message lisible.

### Reproductibilité

- Toute date courante vient d'une horloge fournie à la chaîne.
- Tout tirage aléatoire vient d'une graine fixée.
- À graine, horloge et configuration égales, deux exécutions produisent les mêmes offres, contrats, positions et écarts.

## Demande d'offre

Un client ou un courtier envoie une demande.

| Champ | Contenu |
| --- | --- |
| Client | SIREN, raison sociale |
| Courtier | Identifiant, s'il y en a un |
| Sites | Une liste de PRM |
| Période de fourniture | Date de début, date de fin |
| Accord de lecture des données | Déclaration de l'accord du client pour lire les données de ses PRM |

La période de fourniture commence et finit à n'importe quelle date. Un client démarre ainsi à la fin de son contrat précédent.

| Brique | Rôle | Rejets |
| --- | --- | --- |
| `request_intake` | Vérifie la forme de la demande et ouvre le dossier | SIREN ou PRM mal formé, liste de sites vide, PRM en double, période passée ou inversée, accord absent |

## Qualification

| Brique | Entrée | Sortie | Rejets |
| --- | --- | --- | --- |
| `site_data` | PRM | Données du site | PRM inconnu, segment inéligible, Enedis sans réponse |
| `load_curve` | PRM | Courbe de charge historique | Courbe absente, Enedis sans réponse |
| `curve_check` | Courbe de charge | Courbe contrôlée | Trou trop long, historique trop court |
| `thermosensitivity` | Courbe contrôlée, températures réalisées | Gradient du site | Température manquante |
| `forecast` | Courbe contrôlée, gradient, températures normales, période de fourniture | Prévision | Température manquante |
| `scoring` | SIREN | Score | Score sous le seuil, SIREN inconnu, notation sans réponse |

### Éligibilité

Les sites des segments C1 à C4 sont acceptés.

Le rejet d'un site rejette toute la demande, avec le motif de chaque site rejeté.

### Courbe de charge et prévision

- L'historique exigé est de douze mois.
- Un trou court est interpolé. Un trou plus long qu'un seuil réglable entraîne un rejet.
- La prévision reporte la courbe de l'année passée, à jour de semaine égal.
- Le gradient corrige la prévision de l'écart entre la température de l'année passée et la température normale.

### Score

Le score est une note sur 20 de type Altares (**supposé**). Le seuil de rejet est réglable.

## Pricer

Le pricer transforme un dossier qualifié en offre à prix fixe.

### Scénarios

Un scénario est un déroulé possible, jour après jour, de la signature à la fin de la fourniture. La brique `scenarios` les tire à partir de la graine.

| Un scénario porte | Règle |
| --- | --- |
| La décision du client pendant la validité de l'offre | Elle dépend du mouvement des prix |
| Les températures | Autour des températures normales |
| Les forwards, le spot et les prix des écarts | Le chemin complet, dont dépendent les appels de marge |
| La consommation | Elle suit la température et s'arrête à la défaillance |
| La défaillance du client, avec sa date | Sa probabilité dépend du score |

| Brique | Entrée | Sortie | Rejets |
| --- | --- | --- | --- |
| `scenarios` | Prévision, gradient, score, forwards, spot, prix des écarts, durée de validité | Scénarios | Prix manquant |

Les scénarios contiennent les événements rares et graves :

- température, prix, consommation et défaillance sont tirés ensemble, avec leurs dépendances ;
- les prix connaissent des sauts et un régime de crise, aux paramètres réglables ;
- des scénarios de stress, écrits à la main, sont évalués et rapportés à part : sans probabilité, ils restent hors de la moyenne et de la CVaR.

La distribution des pertes est une sortie du pricer, que l'on peut tracer et contrôler.

### Lignes

Chaque brique de ligne lit les mêmes scénarios, calcule son coût dans chacun, et en fait une ligne de l'offre : la moyenne de ces coûts.

| Brique | Ligne | Coût dans un scénario |
| --- | --- | --- |
| `energy_cost` | Coût de l'énergie | Prévision achetée aux forwards du jour |
| `profile_cost` | Coût attendu du profil | Écart entre la forme de la consommation et les futures |
| `shape_risk` | Risque de forme | Couverture imparfaite ou constituée au fil de l'eau |
| `volume_risk` | Risque de volume | Consommation différente de la prévision, climat compris |
| `quote_validity_risk` | Risque de durée de cotation | Mouvement des prix entre l'émission et l'acceptation |
| `liquidity_cost` | Liquidité | Écart entre prix d'achat et prix de vente des futures |
| `imbalance_cost` | Écarts | Règlement des écarts |
| `collateral_cost` | Appels de marge | Financement du dépôt initial et des appels de marge, tant que la couverture est ouverte |
| `credit_risk_premium` | Risque de crédit | Impayés, et revente de la couverture au prix du jour de la défaillance |
| `capital_cost` | Coût du capital | Voir ci-dessous |
| `margin` | Marge | Montant réglable en €/MWh |

La brique `capital_cost` s'exécute après les autres briques de ligne. Elle facture ce que l'offre ajoute au risque du portefeuille existant.

| Brique | Entrée | Sortie |
| --- | --- | --- |
| `portfolio_losses` | Contrats signés, transactions de couverture, scénarios | Perte du portefeuille dans chaque scénario |

La perte de l'offre dans un scénario est la somme des coûts des autres briques de ligne actives, hors `margin`, moins la facturation : le prix de l'offre multiplié par la consommation du scénario. La perte du portefeuille déduit de même la facturation de chaque contrat, à son prix signé. L'offre et le portefeuille sont évalués sur les mêmes températures et les mêmes prix.

Le prix entre dans la perte, et la perte dans le capital. Le pricer résout donc le prix par itération : il part du prix sans coût du capital, calcule le capital à ce prix, en déduit un nouveau prix, et recommence jusqu'à ce que l'écart entre deux prix passe sous un seuil réglable.

```
capital(pertes) = CVaR des pertes − perte moyenne
capital de l'offre = capital(portefeuille + offre) − capital(portefeuille)
ligne = capital de l'offre × taux du capital × durée d'immobilisation
```

Une offre qui compense un risque déjà porté coûte moins cher. Sur un portefeuille vide, le capital de l'offre est celui de l'offre seule.

La CVaR est la perte moyenne des plus mauvais scénarios. Son niveau, le taux du capital et le taux de financement du collatéral sont réglables.

Une ligne porte un libellé, une quantité en MWh, un prix unitaire en €/MWh et un montant en €.

> **À revoir.** [ADR-7. Calcul des lignes](1-adr.md#adr-7-calcul-des-lignes)

### Offre

La brique `offer_assembly` réunit les lignes. L'offre contient :

- un numéro, le client, les sites et la période de fourniture ;
- les lignes ;
- le montant total, somme des montants des lignes ;
- le prix en €/MWh, montant total divisé par le volume prévu ;
- la date d'émission et la date de validité ;
- la date des prix de marché utilisés ;
- la mention « hors acheminement, taxes, capacité et CEE ».

Le pricer rejette le dossier quand un prix de marché nécessaire manque.

La durée de validité est réglable. Par défaut, l'offre vaut jusqu'à la fin de son jour d'émission.

Une offre s'accepte jusqu'à sa date de validité incluse. Passé cette date, elle est expirée.

## Contrat et signature

| Brique | Entrée | Sortie | Rejets |
| --- | --- | --- | --- |
| `contract_generation` | Offre acceptée | Contrat | Offre expirée |
| `signature` | Contrat | Statut de signature | Signature refusée, absence de réponse |

Le contrat reprend le client, les sites, la période de fourniture, les lignes et le prix de l'offre. Il porte une clause de changement réglementaire, qui couvre le risque réglementaire.

Un contrat resté sans réponse à l'expiration de l'offre passe en « signature sans réponse ». Le système envoie le contrat une seule fois, sans relance.

## CRM

Le CRM enregistre le client, les sites, l'offre, le contrat et l'estimation de closing.

| Brique | Entrée | Sortie |
| --- | --- | --- |
| `closing_estimate` | Dossier | Probabilité de signature, date de closing attendue |
| `crm_sync` | Dossier | Identifiants des objets enregistrés |

- Le CRM est alimenté à chaque changement d'état, rejets et refus compris.
- L'estimation de closing est recalculée à chaque changement d'état.
- `closing_estimate` est un estimateur ajusté sur l'historique des dossiers clos : signés, refusés, expirés.
- Un objet est retrouvé par sa clé métier : SIREN, PRM, numéro d'offre, numéro de contrat.
- Rejouer un enregistrement met l'objet à jour et conserve un seul exemplaire.
- Quand le CRM est sans réponse, le dossier garde son état et l'enregistrement reste à rejouer.

> **À revoir.** [ADR-13. Méthode d'estimation du closing](1-adr.md#adr-13-méthode-destimation-du-closing)

## Livraison

Les sites d'un contrat signé entrent d'office dans le périmètre du responsable d'équilibre à la date de début de la période de fourniture, et en sortent après la date de fin (**supposé**).

## Portfolio

Le portfolio est responsable de la couverture. Il vise un gain nul en moyenne : il ferme la position ouverte et s'abstient de tout pari sur les prix.

| Grandeur | Définition | Unité |
| --- | --- | --- |
| Volume vendu | Prévision des contrats signés | MWh |
| Volume couvert | Volume des futures détenus | MWh |
| Position ouverte | Volume vendu moins volume couvert | MWh |
| Valeur | Position ouverte multipliée par le forward du jour | € |

La position se calcule à chaque pas de temps et se lit par mois.

| Brique | Entrée | Sortie | Rejets |
| --- | --- | --- | --- |
| `sold_volume` | Contrats signés | Volume vendu | |
| `hedged_volume` | Transactions exécutées | Volume couvert | |
| `open_position` | Volumes vendu et couvert | Position ouverte | |
| `position_valuation` | Position ouverte, forwards du jour | Valeur | Prix manquant |
| `hedging` | Position ouverte, produits disponibles | Transactions exécutées | Produit indisponible, marché sans réponse |

### Couverture

- À la signature d'un contrat, le portfolio couvre sa période de fourniture avec les produits les plus fins cotés et liquides à cette date : le mois, sinon le trimestre, sinon l'année.
- Les produits sont des futures base et pointe. Pour chaque produit, le volume acheté est la puissance moyenne de la prévision sur la période du produit.
- La fenêtre de cotation et de liquidité des produits est un paramètre de l'interface de marché.
- La part de la consommation que les produits achetés ne suivent pas se règle au spot.

> **À revoir.** [ADR-17. Affinage de la couverture](1-adr.md#adr-17-affinage-de-la-couverture)

## Responsable d'équilibre

La fonction suit un cycle pour chaque jour de livraison :

```
prévision (veille) → achat au spot (veille) → règlement des écarts (après livraison)
```

| Brique | Entrée | Sortie | Rejets |
| --- | --- | --- | --- |
| `short_term_forecast` | Sites sous contrat, courbes récentes, gradients, températures prévues | Prévision du lendemain | Courbe absente, température manquante |
| `day_ahead_purchase` | Prévision du lendemain, spot | Achat au spot | Prix manquant, marché sans réponse |
| `imbalance_settlement` | Achats et ventes, courbes mesurées, prix des écarts | Écarts et leur montant | Courbe absente, prix manquant |

Les achats et les ventes passent par la bourse, qui les déclare elle-même à RTE.

RTE calcule l'écart après la livraison, pour chaque pas de 15 minutes :

```
écart = achats − ventes − consommation mesurée des sites du périmètre
```

Un écart positif est payé par RTE au prix des écarts positifs, un écart négatif est payé à RTE au prix des écarts négatifs. Ces prix partent du prix moyen des offres d'ajustement activées par RTE, majoré ou minoré d'un coefficient publié par RTE, selon le signe de l'écart et le sens du déséquilibre national.

Le volume prévu s'achète en totalité au spot. Les futures, réglés contre le spot, compensent la part couverte : l'exposition au spot porte sur la seule position ouverte.

## Systèmes externes

Chaque système externe est derrière une interface. Un simulateur l'implémente ; la vraie API le remplace sans changement dans les briques.

Les formats marqués **supposé** restent à confirmer sur la documentation de l'API réelle.

| Interface | Opérations | Format | Pannes à la demande |
| --- | --- | --- | --- |
| Enedis | Données d'un PRM ; courbe de charge d'un PRM entre deux dates | **supposé** | PRM inconnu, trou dans la courbe, absence de réponse |
| Marché | Forward d'une période à l'achat et à la vente ; spot d'un jour ; ordre d'achat ou de vente ; dépôt initial d'un future ; produits cotés et liquides à une date | **supposé** | Prix manquant, produit indisponible, absence de réponse |
| Météo | Températures réalisées, prévues et normales | **supposé** | Température manquante, absence de réponse |
| Notation | Score d'un SIREN | **supposé** | SIREN inconnu, absence de réponse |
| Signature | Envoi d'un contrat ; lecture du statut : en attente, signé, refusé | **supposé** | Refus, absence de réponse |
| RTE | Prix des écarts positifs et négatifs d'un pas de 15 minutes | **supposé** | Prix manquant, absence de réponse |
| CRM | Création et mise à jour dans une instance de test de Twenty | **supposé** | Absence de réponse |

### Données simulées (**supposé**)

| Donnée | Format |
| --- | --- |
| Site | PRM, adresse, segment, puissance souscrite en kVA |
| Courbe de charge | Horodatage avec fuseau, puissance moyenne en kW, pas de 15 minutes |
| Température | Horodatage avec fuseau, température en °C |
| Forward | Date de cotation, période de livraison, base ou pointe, prix d'achat et de vente en €/MWh |
| Spot | Pas de livraison, prix en €/MWh |
| Dépôt initial | Future, montant en €/MWh |
| Prix des écarts | Pas de 15 minutes, prix des écarts positifs et négatifs en €/MWh. Le simulateur les tire autour du spot, plus chers quand l'écart suit le sens du déséquilibre national |

La pointe couvre les jours ouvrés de 8 h à 20 h (**supposé**).

Les jours de livraison suivent le fuseau Europe/Paris, changements d'heure compris.

Les données des simulateurs sont fictives et tirées à partir de la graine.

## Simulation

L'horloge avance jour par jour jusqu'à la fin des périodes de fourniture. Le responsable d'équilibre exécute son cycle chaque jour.

La simulation démarre sur un état initial, vide ou non :

- des contrats signés et les transactions de couverture déjà exécutées à la date de départ de l'horloge ;
- au même format que les contrats et les transactions produits par la chaîne, que les briques traitent sans distinction ;
- fournis par un fichier, ou tirés à partir de la graine.

La prévision des sites de ces contrats est calculée au chargement, par les briques de qualification. La couverture initiale peut être partielle : le portfolio ferme la position ouverte restante.

## Acteurs simulés

| Acteur | Actions |
| --- | --- |
| Client | Envoie une demande ; accepte ou refuse l'offre ; signe, refuse de signer ou reste sans réponse |
| Courtier | Envoie une demande pour un client ; transmet l'acceptation ou le refus de l'offre |

Les choix des acteurs sont tirés à partir de la graine.
