[← Chapitre précédent](02-le-mcd-en-notation-uml.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-normaliser.md)

# Lire et écrire un modèle juste

Un modèle qui « tient debout » n'est pas encore un modèle juste. Il reste à
vérifier trois familles de règles : celles qui portent sur l'**identité** d'un
objet (peut-il exister seul ?), celles qui portent sur les **contraintes entre
associations** (exclusives, obligatoires, incluses), et celles qui portent sur
la **lecture** (ce que le modèle ne dit pas et qui devrait être dit).

## Objectifs

À la fin de cette étape, vous savez :

- reconnaître une classe dont l'identité dépend d'une autre, et l'écrire ;
- exprimer une contrainte d'exclusion, de totalité ou d'inclusion sur un
  diagramme UML ;
- dérouler une relecture méthodique d'un modèle, et nommer ce que vous y
  corrigez ;
- distinguer une erreur de modèle d'un choix de modélisation discutable.

## 1. La dépendance d'identification

Certaines classes n'ont pas d'identité propre. Une ligne de commande n'existe
que rattachée à une commande : « la ligne 3 » ne désigne rien tant qu'on ne dit
pas de quelle commande. De même, une ligne de facture, un créneau d'emploi du
temps, une réponse à un questionnaire.

En Merise on parle d'**entité faible** ; en UML, de **dépendance
d'identification**. La classe dépendante n'a pas d'identifiant absolu : son
identifiant est **relatif**, composé de l'identifiant de la classe dont elle
dépend et d'un discriminant local.

```mermaid
classDiagram
    class Commande {
        <<id>>
        numero
        dateCommande
    }
    class LigneDeCommande {
        numeroLigne
        quantite
        prixUnitaire
    }
    Commande "1" -- "1..*" LigneDeCommande : composer
    note for LigneDeCommande "identifiant relatif : (numero de commande, numeroLigne)"
```

Trois signes qui doivent vous alerter :

- la classe n'a **aucun attribut** qui la distingue seule, et vous êtes tenté de
  lui donner un numéro séquentiel global (`id`) pour vous en sortir ;
- la multiplicité du côté de la classe «porteuse» est `1` et jamais `0..1` : la
  dépendante ne peut pas survivre à sa suppression ;
- l'association se lit mal hors contexte : « une ligne de commande appartient à
  une commande » est une évidence du métier, pas une relation entre pairs.

Attention à ne pas confondre avec une relation « un objet en contient un autre »
qui, elle, est une association ordinaire : une commande contient des produits,
mais un produit existe sans la commande. La question à se poser est : **si je
supprime l'objet porteur, l'autre doit-il disparaître ?** Si oui, il y a
dépendance d'identification.

## 2. Les contraintes entre associations

UML permet d'écrire sur le diagramme ce que la lecture seule ne dit pas. Trois
contraintes reviennent constamment.

### L'exclusion

Un client est **soit** une personne physique **soit** une personne morale,
jamais les deux. Les deux associations existent, mais une occurrence de `Client`
n'en active qu'une.

```mermaid
classDiagram
    class Client
    class PersonnePhysique
    class PersonneMorale
    Client "1" -- "0..1" PersonnePhysique : est
    Client "1" -- "0..1" PersonneMorale : est
    note for Client "contrainte {xor} : est une personne physique OU une personne morale"
```

L'alternative à la contrainte est une **généralisation** : `PersonnePhysique` et
`PersonneMorale` héritent de `Client`. C'est souvent plus propre quand les deux
sous-types portent beaucoup d'attributs propres ; la contrainte `{xor}` suffit
quand il s'agit de deux associations parallèles vers des classes déjà utilisées
ailleurs. Les deux choix se défendent ; ce qui ne se défend pas, c'est de
laisser un client pouvoir être les deux à la fois sans l'avoir décidé.

### La totalité

L'exclusion dit « au plus une » ; la totalité dit « au moins une ». Reprenons
l'exemple : un client est **exactement** l'un des deux. C'est l'exclusion **et**
la totalité, que l'on note souvent ensemble.

Un autre cas fréquent : une session est animée soit par un formateur salarié,
soit par un organisme prestataire, et il y en a toujours un.

### L'inclusion

Si un apprenant est inscrit à une session, alors il est aussi rattaché à la
formation correspondante. Cette règle ne se déduit pas des multiplicités : elle
s'écrit à côté du modèle, en langage naturel, et elle est vérifiée par le code
ou par un trigger.

**Conseil de rédaction** : une contrainte qui demande plus d'une ligne de
français pour être comprise est une contrainte qu'il faut rediscuter avec le
métier. Les contraintes OCL existent, mais dans la pratique d'un projet, c'est
la note en français qui est lue.

## 3. Les erreurs de lecture les plus coûteuses

Voici les cinq erreurs que l'on retrouve dans presque toutes les premières
versions d'un modèle d'apprenti. Elles se détectent toutes par la lecture.

**Erreur 1 — la multiplicité inversée.** La plus fréquente. Symptôme : la
lecture produit une phrase absurde (« une session est inscrite à plusieurs
apprenants »). Remède : prononcer la phrase à voix haute, dans les deux sens.

**Erreur 2 — l'attribut répétitif.** `telephone1`, `telephone2`,
`telephone3`. Un attribut ne se duplique pas : c'est une classe `Telephone`
reliée à `Apprenant`, ou une association vers une classe existante. Le signe qui
ne trompe pas : le nom de l'attribut contient un chiffre.

**Erreur 3 — l'association sans verbe.** Deux classes reliées par un trait
anonyme. Si vous ne savez pas nommer l'association, c'est que vous ne savez pas
ce qui relie les deux objets — et le code non plus ne le saura pas.

**Erreur 4 — la relation porteuse déguisée en attribut.** `montantTotal` dans
`Session`, alors que le montant dépend de l'inscription. Voir l'étape
précédente : la question « une fois par couple ? » tranche.

**Erreur 5 — la classe qui n'en est pas une.** `Gestion` ou `Systeme` posée au
milieu du diagramme parce qu'« il faut bien relier tout ça ». Une classe doit
avoir des occurrences concrètes et identifiables. Si vous ne pouvez pas citer
deux occurrences réelles, ce n'est pas une classe.

## 4. La relecture méthodique

Une relecture se déroule toujours dans le même ordre. Comptez vingt minutes pour
un modèle de taille moyenne, et faites-la à deux.

| # | Contrôle | Question posée | Ce qu'on corrige |
|---|---|---|---|
| 1 | Périmètre | chaque classe a-t-elle au moins deux occurrences réelles ? | classes inventées, classes techniques |
| 2 | Identité | chaque classe sait-elle se distinguer seule ? sinon, de qui dépend-elle ? | identifiants manquants, dépendances non écrites |
| 3 | Lecture | chaque association se lit-elle naturellement dans les deux sens ? | noms, rôles |
| 4 | Multiplicités | la borne basse est-elle justifiée par une règle métier ? | `0..*` posé par défaut |
| 5 | Portage | une information « par couple » est-elle restée attribut ? | classes d'association |
| 6 | Contraintes | les exclusivités et totalités sont-elles écrites ? | règles restées dans la tête |
| 7 | Traçabilité | chaque élément se rattache-t-il à une phrase du besoin ? | éléments décoratifs |

Le contrôle 7 est celui qu'on oublie, et c'est le seul qui protège du modèle
« joli mais hors sujet ». Un modèle conceptuel n'a pas à être exhaustif : il a à
être **justifié**. Chaque classe, chaque attribut, chaque association doit
pouvoir renvoyer à une phrase du besoin ou à une décision notée.

## 5. Distinguer une erreur d'un choix

Tous les désaccords de relecture ne sont pas des erreurs. Il vaut la peine de
nommer la différence, parce qu'elle change la façon de discuter :

- une **erreur** viole une règle : la multiplicité est inversée, l'identifiant
  est absent, une information est stockée deux fois. On corrige ;
- un **choix** privilégie une option défendable : `Client` généralisé en deux
  sous-types plutôt qu'une contrainte `{xor}`. On argumente, et on tranche ;
- une **zone d'ombre** vient d'une règle métier non énoncée : faut-il garder
  l'adresse au moment de l'inscription ? On ne tranche pas seul — on note la
  question et on la pose.

En séance, une bonne pratique consiste à tenir une colonne « questions ouvertes »
à côté du modèle. Elle évite de bloquer l'atelier et évite surtout d'inventer une
règle métier à la place du client.

## 6. À faire en séance

On distribue quatre modèles volontairement fautifs, d'une dizaine de classes
chacun, accompagnés du besoin dont ils prétendent être le modèle.

1. Pour chacun, menez la relecture dans l'ordre des sept contrôles et notez ce
   que vous corrigez.
2. Classez chaque défaut dans l'une des trois catégories : erreur, choix, zone
   d'ombre. Vous devez trouver au moins une zone d'ombre par modèle.
3. Reprenez le modèle du club de sport et appliquez-lui la même relecture, à
   deux. Le temps imparti est de vingt minutes : ne cherchez pas l'exhaustivité,
   cherchez les défauts qui coûteraient cher.

## Ce qu'il faut retenir

- Une classe sans identité propre est en dépendance d'identification : son
  identifiant est relatif.
- Les contraintes qui ne se lisent pas sur le diagramme s'écrivent à côté, en
  français, et se discutent avec le métier.
- Cinq erreurs concentrent presque tous les défauts : multiplicité inversée,
  attribut répétitif, association sans verbe, relation porteuse déguisée, classe
  inventée.
- La relecture a un ordre ; elle se fait à deux ; elle produit des corrections
  **et** une liste de questions ouvertes.
- Une erreur se corrige, un choix s'argumente, une zone d'ombre se pose au
  client.

---

[← Chapitre précédent](02-le-mcd-en-notation-uml.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-normaliser.md)
