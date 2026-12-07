[Sommaire](Readme.md) · [Chapitre suivant →](02-le-mcd-en-notation-uml.md)

# Du besoin au modèle

Une application mal conçue se reconnaît rarement à son code : elle se reconnaît à
ses données. Une information stockée à deux endroits finit par diverger, une
relation oubliée devient un traitement spécial dans le code, un identifiant mal
choisi oblige à réécrire la base au bout d'un an. Le modèle de données est la
première décision technique d'un projet — et la plus difficile à défaire.

Cette première étape donne le cadre : ce qu'on cherche à représenter, à quel
niveau de détail, et avec quels mots.

## Objectifs

À la fin de cette étape, vous savez :

- expliquer ce qu'un modèle de données apporte, et ce qu'il coûte de ne pas en
  avoir ;
- distinguer les trois niveaux d'un modèle — conceptuel, logique, physique ;
- situer la démarche Merise et dire pourquoi sa notation est aujourd'hui celle
  d'UML ;
- traduire un besoin exprimé en langage métier en objets, propriétés et
  relations.

## 1. Ce que coûte un modèle absent

Prenons une phrase banale, entendue en réunion de cadrage :

> « Un apprenant s'inscrit à une session de formation. Une session porte un
> cours, une date de début et un formateur. Un apprenant a une adresse, et on
> veut garder la trace de ses inscriptions passées. »

Sans modèle, chacun retient une partie de cette phrase et le code en décide à sa
place. Trois mois plus tard, on découvre que :

- l'adresse de l'apprenant a été recopiée dans chaque inscription, donc les
  inscriptions anciennes portent une adresse périmée ;
- rien n'empêche d'inscrire deux fois la même personne à la même session ;
- le formateur est stocké comme un simple texte, et il faut une requête de
  nettoyage le jour où il change de nom.

Aucune de ces trois erreurs ne vient du langage de programmation. Toutes
viennent d'un modèle implicite, jamais discuté. Écrire le modèle, c'est rendre
ces décisions visibles **avant** qu'elles ne coûtent.

## 2. Les trois niveaux

Un modèle de données se construit en descendant, jamais en partant du bas.
Merise a nommé ces paliers, et les noms sont restés même quand la notation a
changé.

```mermaid
flowchart TD
    A["Besoin exprimé<br/>en langage métier"] --> B["Niveau conceptuel<br/>ce qu'on veut dire"]
    B --> C["Niveau logique<br/>comment on le range"]
    C --> D["Niveau physique<br/>où et comment on l'implante"]
    B -.->|"indépendant de toute technologie"| B2["Modèle conceptuel de données"]
    C -.->|"indépendant du SGBD"| C2["Modèle logique : tables, clés"]
    D -.->|"propre à un SGBD"| D2["Modèle physique : types, index, stockage"]
```

| Niveau | Question à laquelle il répond | Ce qu'on y décide | Ce qu'on n'y met pas |
|---|---|---|---|
| Conceptuel | De quoi parle le métier ? | objets, propriétés, relations, règles | types techniques, index, noms de tables |
| Logique | Comment le ranger dans un SGBD relationnel ? | tables, clés primaires et étrangères | moteur, types de colonnes |
| Physique | Comment l'implanter concrètement ? | types, index, partitions, vues | vocabulaire métier |

Deux conséquences pratiques, et elles surprennent souvent en début de parcours :

- **le niveau conceptuel ignore la technique.** On y parle de clients, de
  commandes et de lignes de commande ; jamais de `VARCHAR(80)` ni de table de
  jointure. Une discussion sur les index à ce niveau est une discussion qui a
  lieu trop tôt ;
- **le niveau logique n'est pas une traduction automatique du conceptuel.** Il
  applique des règles, et ces règles ont des cas particuliers. C'est l'objet de
  la cinquième étape de ce cours.

## 3. Pourquoi Merise, et pourquoi UML

Merise est une démarche française de conception des systèmes d'information, née
à la fin des années 1970. Elle apporte deux choses qui ont survécu aux modes :

- **la séparation des niveaux** que nous venons de voir, et l'idée qu'un modèle
  se valide avec le métier avant d'être implanté ;
- **un vocabulaire de lecture** d'un modèle : chaque relation se lit à voix
  haute, dans les deux sens, et cette lecture révèle les erreurs.

Sa notation d'origine — rectangles pour les entités, ovales pour les relations,
cardinalités notées le long des traits — n'est plus celle qu'on emploie. Les
projets écrivent aujourd'hui leurs modèles en UML, et singulièrement avec les
**diagrammes de classes**, dont les concepts recouvrent exactement ceux de
Merise :

| Merise | UML |
|---|---|
| entité | classe |
| propriété | attribut |
| identifiant | attribut souligné, ou stéréotype `<<id>>` |
| relation | association |
| cardinalité | multiplicité, écrite aux extrémités |
| entité faible | classe en dépendance d'identification |
| contrainte | contrainte OCL, ou note sur le diagramme |

Ce cours emploie donc la **démarche** Merise — les niveaux, la validation avec
le métier, la lecture des relations — avec la **notation** UML, parce que c'est
celle que vous retrouverez dans les projets, dans les outils et dans les
entretiens.

## 4. Le vocabulaire minimum

Six mots suffisent pour commencer, et les confondre coûte cher.

- **Classe** (ou entité) : un type d'objet du métier dont on veut garder la
  trace. `Apprenant`, `Session`, `Cours`. Une classe est un moule ; elle ne
  contient aucune donnée tant qu'aucun objet n'existe.
- **Occurrence** (ou instance) : un objet concret de cette classe. « Camille
  Durand » est une occurrence de `Apprenant`.
- **Attribut** (ou propriété) : une information portée par la classe. `nom`,
  `dateDebut`. Un attribut décrit **une** occurrence, jamais plusieurs.
- **Identifiant** : l'attribut, ou la combinaison d'attributs, qui distingue une
  occurrence de toutes les autres au sein de sa classe.
- **Association** (ou relation) : un lien porteur de sens entre deux classes.
  `inscription` relie `Apprenant` et `Session`.
- **Multiplicité** (ou cardinalité) : combien d'occurrences d'une classe
  participent, au minimum et au maximum, à une occurrence de la relation. Nous
  y consacrons toute l'étape suivante : c'est la partie du modèle où l'on se
  trompe le plus.

## 5. Premier passage sur la phrase de cadrage

Reprenons la phrase du début. Un premier découpage, volontairement naïf :

```mermaid
classDiagram
    class Apprenant {
        nom
        adresse
    }
    class Session {
        dateDebut
        formateur
    }
    class Cours {
        intitule
        duree
    }
    Apprenant "1" -- "*" Session : inscription
    Cours "1" -- "*" Session : porte
```

Ce modèle tient debout, et il est déjà faux sur trois points que la lecture à
voix haute fait apparaître :

- « une session porte un cours » : la multiplicité `1 -- *` dit qu'un cours peut
  avoir plusieurs sessions, ce qui est voulu, mais aussi qu'une session porte
  exactement un cours. Est-ce vrai ? Une session commune à deux modules existe
  dans beaucoup d'organisations ;
- `formateur` est un attribut de `Session`. Le jour où le formateur a une
  adresse, un numéro et qu'il anime trente sessions, l'information est répétée
  trente fois ;
- `adresse` est un attribut de `Apprenant`, donc l'adresse d'aujourd'hui. Or la
  phrase demande de garder la trace des inscriptions passées : faut-il l'adresse
  au moment de l'inscription, ou l'adresse actuelle ? Le modèle actuel ne permet
  pas de répondre — et c'est justement l'intérêt de l'écrire.

Retenez la méthode : **on écrit un premier modèle volontairement imparfait, puis
on le lit à voix haute pour trouver ce qu'il ne dit pas.**

## 6. À faire en séance

En binôme, sur le besoin suivant — un club de sport :

> Le club propose des activités. Chaque activité a un tarif annuel et un
> encadrant. Un adhérent peut pratiquer plusieurs activités, et une même
> activité accueille plusieurs adhérents. On veut savoir, pour chaque adhérent,
> quand il a réglé sa cotisation et pour quelle activité.

1. Listez les classes candidates. Justifiez chaque exclusion : ce que vous
   n'avez pas retenu, et pourquoi.
2. Décidez pour chacune ce qui relève de l'attribut et ce qui mérite de devenir
   une classe. La question « cette information décrit-elle une occurrence, ou
   relie-t-elle deux occurrences ? » tranche la plupart des cas.
3. Écrivez la liste des questions que le besoin ne tranche pas (le montant d'une
   cotisation est-il celui de l'activité ou négocié ? un encadrant est-il un
   adhérent ?).
4. Gardez cette liste : nous reprendrons ce cas à la deuxième étape, quand les
   multiplicités seront acquises.

Le troisième point est le plus important, et c'est celui qu'on saute. Un modèle
juste n'est pas un modèle qui répond à tout : c'est un modèle dont **chaque**
décision a été prise explicitement, avec la personne qui porte le besoin.

## Ce qu'il faut retenir

- Le modèle de données se décide tôt, se paie tard.
- Trois niveaux : conceptuel (le métier), logique (le rangement), physique
  (l'implantation). On ne mélange pas.
- Merise fournit la démarche et le vocabulaire ; UML fournit la notation, avec
  des concepts identiques.
- Un modèle se valide en le lisant à voix haute, avec le métier.
- Un premier modèle imparfait, discuté, vaut mieux qu'un modèle parfait jamais
  montré.

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-le-mcd-en-notation-uml.md)
