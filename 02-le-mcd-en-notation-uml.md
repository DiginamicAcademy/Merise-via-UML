[← Chapitre précédent](01-du-besoin-au-modele.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-lire-et-ecrire-un-mcd-juste.md)

# Le modèle conceptuel en notation UML

C'est l'étape centrale du cours. On y apprend à écrire un modèle conceptuel avec
les classes, les associations et les multiplicités d'UML — et surtout à le
**lire**, parce que c'est la lecture qui révèle les erreurs.

## Objectifs

À la fin de cette étape, vous savez :

- écrire une classe avec ses attributs et son identifiant ;
- nommer une association, lui donner des rôles, et placer ses multiplicités du
  bon côté ;
- lire une association à voix haute dans les deux sens, sans hésiter ;
- reconnaître les cas où une association porte elle-même une information ;
- repérer une association réflexive et l'écrire sans ambiguïté.

## 1. La classe

Une classe se dessine en un rectangle à trois compartiments : le nom, les
attributs, les opérations. En modélisation de données, on ne remplit que les
deux premiers — les opérations appartiennent au code.

```mermaid
classDiagram
    class Apprenant {
        <<id>> numero
        nom
        prenom
        dateNaissance
    }
```

Trois règles simples, et elles suffisent pour écrire un modèle lisible :

- **le nom de la classe est un nom commun au singulier** : `Apprenant`, jamais
  `Apprenants` ni `t_apprenant`. Le pluriel et le préfixe technique sont des
  conventions de base de données ; ils n'ont pas leur place au conceptuel ;
- **un attribut décrit une seule occurrence** de la classe. Si une information
  se répète — les trois numéros de téléphone d'un apprenant — ce n'est pas un
  attribut, c'est une classe ou une association ;
- **aucun attribut calculable n'est stocké** : un âge se déduit d'une date de
  naissance. Stocker les deux, c'est garantir qu'ils divergeront.

### L'identifiant

Chaque classe doit pouvoir distinguer ses occurrences. On note l'identifiant
d'une des deux façons suivantes, les deux se rencontrent :

```mermaid
classDiagram
    class Apprenant {
        numero
        nom
        prenom
    }
    class Session {
        <<id>> reference
        dateDebut
    }
    Apprenant : numero est l'identifiant
```

Le choix de l'identifiant est une **décision métier**, pas une décision
technique :

- `numero` (matricule attribué par l'organisation) est stable, court, et ne
  change pas. C'est le meilleur choix quand il existe ;
- le nom et le prénom ne sont pas un identifiant : deux homonymes existent, et
  un nom change ;
- l'adresse électronique n'en est pas un non plus : elle change, elle n'est pas
  toujours unique dans le temps, et elle peut être absente.

Un identifiant peut être composé de plusieurs attributs — on parle alors
d'identifiant relatif — quand aucune propriété seule ne distingue une
occurrence. `(numéro de commande, numéro de ligne)` identifie une ligne de
commande : la ligne 3 seule ne désigne rien.

## 2. L'association

Une association relie deux classes et porte un **verbe à l'infinitif** ou un nom
d'action : `inscrire`, `appartenir`, `diriger`. Elle a deux extrémités, chacune
avec :

- un **rôle** : le nom que prend la classe vue depuis l'autre extrémité. Un
  apprenant vu depuis une session est un « inscrit » ; une session vue depuis un
  cours est une « occurrence du cours » ;
- une **multiplicité** : combien d'occurrences participent, au minimum et au
  maximum.

```mermaid
classDiagram
    class Apprenant
    class Session
    Apprenant "0..*" -- "1..*" Session : inscrire
```

Cette écriture se lit **dans les deux sens**, et c'est le seul moyen fiable de
vérifier qu'on ne s'est pas trompé :

- dans le sens « un apprenant » : un apprenant peut être inscrit à **de 0 à
  plusieurs** sessions ;
- dans le sens « une session » : une session accueille **au moins un** et
  plusieurs apprenants.

## 3. Placer la multiplicité : la règle qui évite l'erreur

L'erreur la plus fréquente consiste à placer la multiplicité du mauvais côté du
trait. La règle est pourtant mécanique :

> La multiplicité écrite près d'une classe dit **combien d'occurrences de cette
> classe** correspondent à **une** occurrence de l'autre.

Donc, pour la question « une session accueille combien d'apprenants ? », la
réponse se place **près de `Apprenant`**. Une phrase mnémotechnique qui marche :
*la multiplicité est toujours du côté de la classe qui répond à la question.*

| Question posée | Où se place la réponse |
|---|---|
| Un apprenant est inscrit à combien de sessions ? | près de `Session` |
| Une session accueille combien d'apprenants ? | près de `Apprenant` |
| Un cours comporte combien de sessions ? | près de `Session` |
| Une session relève de combien de cours ? | près de `Cours` |

### Les quatre formes utiles

| Multiplicité | Signification | Exemple |
|---|---|---|
| `1` | exactement une | une session relève d'exactement un cours |
| `0..1` | zéro ou une | un apprenant a au plus un parrain |
| `1..*` | au moins une | une commande a au moins une ligne |
| `0..*` ou `*` | zéro ou plusieurs | un apprenant peut n'avoir aucune inscription |

Les deux bornes ont un sens métier distinct, et c'est souvent la borne basse qui
porte la règle :

- `1..*` du côté d'une commande signifie **qu'une commande sans ligne n'existe
  pas** — c'est une règle de gestion, pas un détail de notation ;
- `0..*` du côté des inscriptions signifie **qu'un apprenant inscrit à rien est
  une situation légitime** (il vient d'être créé). Si ce n'est pas le cas, c'est
  `1..*` qu'il faut écrire.

## 4. L'association porteuse d'information

Il arrive qu'une information n'appartienne à aucune des deux classes, mais au
**lien** entre elles. La date d'inscription n'est ni une propriété de
l'apprenant (il en a une par session), ni une propriété de la session (elle a
une date d'inscription par apprenant). Elle appartient au couple.

En UML on l'écrit avec une **classe d'association**, reliée à l'association par
un trait pointillé :

```mermaid
classDiagram
    class Apprenant
    class Session
    class Inscription {
        dateInscription
        montantRegle
    }
    Apprenant "0..*" -- "1..*" Session : inscrire
    Inscription .. Apprenant : "concerne"
```

La même chose peut s'écrire en transformant l'association en classe à part
entière — c'est strictement équivalent, et souvent plus lisible quand
l'inscription porte beaucoup d'informations :

```mermaid
classDiagram
    class Apprenant
    class Session
    class Inscription {
        dateInscription
        montantRegle
    }
    Apprenant "1" -- "0..*" Inscription : passer
    Session "1" -- "0..*" Inscription : concerner
```

Le test qui tranche, en trois questions :

1. L'information existe-t-elle **une seule fois** pour l'apprenant, quelle que
   soit la session ? → attribut de `Apprenant`.
2. Existe-t-elle **une seule fois** pour la session, quel que soit l'apprenant ?
   → attribut de `Session`.
3. Existe-t-elle **une fois par couple** apprenant-session ? → classe
   d'association, ou classe `Inscription`.

Beaucoup de modèles d'apprentis échouent là : ils mettent `dateInscription`
dans `Session` et perdent l'information dès la deuxième inscription.

## 5. L'association réflexive

Une classe peut être reliée à elle-même : un apprenant parraine un autre
apprenant, un employé a un responsable qui est lui-même un employé. Le trait
part et revient sur la même classe, et les **rôles deviennent obligatoires** —
sans eux, on ne sait plus quel côté est le parrain et quel côté est le filleul.

```mermaid
classDiagram
    class Apprenant
    Apprenant "0..1" -- "0..*" Apprenant : parrainer
```

Lecture : un apprenant peut parrainer plusieurs apprenants ; un apprenant a au
plus un parrain. Ici le rôle se lit dans le libellé : le côté gauche porte le
parrain, le côté droit les filleuls. Sur un diagramme réel, on écrit deux rôles
distincts (`parrain` / `filleul`) pour lever toute ambiguïté.

## 6. Ce qu'on ne met pas dans un modèle conceptuel

Par honnêteté, listons ce que l'on voit souvent et qui n'a pas sa place ici :

- **une clé étrangère** : `idSession` dans `Apprenant` est une décision de
  niveau logique. Au conceptuel, on écrit l'association ;
- **une table de jointure** : conséquence du niveau logique, pas une entité du
  métier ;
- **un type technique** : `VARCHAR`, `INT`, `datetime`. Au conceptuel, on écrit
  `nom`, `dateDebut` ;
- **un champ « solde » ou « total »** : calculé, donc absent du modèle. Il
  reviendra comme vue ou colonne calculée si le besoin de performance l'exige —
  et cette décision-là se prend au niveau physique, en connaissance de cause.

## 7. À faire en séance

Reprenez le cas du club de sport de l'étape précédente, puis ajoutez-y une
contrainte : le club veut savoir, pour chaque adhérent et chaque activité, **la
date de la dernière licence médicale fournie**.

1. Écrivez le modèle complet en notation UML : classes, attributs, identifiants,
   associations, rôles et multiplicités.
2. Pour chaque association, écrivez la double lecture : « un X … combien de Y »
   et « un Y … combien de X ». Si une lecture ne se prononce pas naturellement,
   l'association est mal nommée ou mal placée.
3. Justifiez le choix de la classe d'association pour la licence médicale : en
   quoi l'information n'appartient-elle à aucune des deux classes ?
4. Confrontez votre modèle à celui de votre binôme. Les divergences sont
   intéressantes : elles indiquent presque toujours une règle de gestion qui
   n'avait pas été énoncée.

Durée conseillée : 40 minutes, dont 15 de mise en commun. Les modèles produits
servent de point de départ à l'étape suivante.

## Ce qu'il faut retenir

- Une classe porte un nom commun au singulier, des attributs qui décrivent une
  occurrence, et un identifiant choisi pour des raisons métier.
- La multiplicité se place **près de la classe qui répond à la question**.
- La double lecture est le seul contrôle fiable : si une lecture sonne faux, le
  modèle est faux.
- Une information qui existe « par couple » appartient à l'association, pas aux
  classes.
- Les clés étrangères et les types techniques n'entrent pas dans le conceptuel.

---

[← Chapitre précédent](01-du-besoin-au-modele.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-lire-et-ecrire-un-mcd-juste.md)
