[← Chapitre précédent](04-normaliser.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-atelier-de-conception.md)

# Du conceptuel au relationnel

Le modèle conceptuel dit ce que le métier veut dire ; le modèle relationnel dit
comment on le range dans un SGBD. Entre les deux, il n'y a pas d'intuition à
avoir : il y a des **règles**, et elles se déroulent mécaniquement. Cette étape
les énonce toutes, puis les applique au fil rouge.

## Objectifs

À la fin de cette étape, vous savez :

- transformer chaque construction conceptuelle en table, colonne, clé primaire
  ou clé étrangère ;
- choisir où placer une clé étrangère selon la multiplicité de l'association ;
- traduire une dépendance d'identification en clé primaire composée ;
- choisir une stratégie pour une généralisation, et savoir pourquoi ;
- faire porter les règles métier par le schéma lui-même : `NOT NULL`,
  `UNIQUE`, `CHECK`, clés étrangères.

## 1. Les règles de transformation

Sept règles couvrent l'immense majorité des cas. Elles s'appliquent dans
l'ordre, sans créativité — c'est leur intérêt.

### Règle 1 — une classe devient une table

Chaque classe donne une table portant le même nom. Ses attributs deviennent des
colonnes, son identifiant devient la clé primaire.

```text
Apprenant(numero, nom, prenom, dateNaissance)
```

### Règle 2 — l'association `1..*` donne une clé étrangère du côté « plusieurs »

Une association dont une extrémité porte `1` et l'autre `0..*` ou `1..*` se
transforme en clé étrangère **dans la table du côté « plusieurs »**.

```text
Cours(reference, intitule, duree)
Session(reference, dateDebut, #cours)
```

La clé étrangère `#cours` vit dans `Session`, jamais dans `Cours`. Placer une
liste de sessions dans la table `Cours` reviendrait à violer la 1FN.

### Règle 3 — la borne basse devient une contrainte

La multiplicité `1..*` du côté session signifie qu'une session a exactement un
cours : la colonne est `NOT NULL`. La multiplicité `0..*` signifie qu'un cours
peut n'avoir aucune session : rien à contraindre de ce côté.

**La borne basse se traduit toujours dans le schéma.** Un modèle dont les
multiplicités ne se retrouvent pas dans les contraintes est un modèle
décoratif.

### Règle 4 — l'association `*..*` donne une table de jointure

Quand les deux extrémités portent `0..*` ou `1..*`, aucune des deux tables ne
peut porter la clé étrangère. On crée une table intermédiaire, dont la clé
primaire est le couple des deux clés étrangères.

```text
Inscription(#apprenant, #session, dateInscription, montantRegle)
```

La table de jointure est aussi le lieu naturel des informations portées par
l'association : `dateInscription` et `montantRegle` y vivent, exactement comme
la classe d'association du modèle conceptuel.

### Règle 5 — la dépendance d'identification donne une clé composée

Une classe en dépendance d'identification donne une table dont la clé primaire
est composée de la clé de la table porteuse et du discriminant local. La
suppression du porteur supprime les dépendantes : c'est la cascade.

```text
Commande(numero, dateCommande)
LigneDeCommande(#numeroCommande, numeroLigne, quantite, prixUnitaire)
```

La clé primaire de `LigneDeCommande` est `(numeroCommande, numeroLigne)`.

### Règle 6 — l'association réflexive donne une clé étrangère vers soi-même

```text
Apprenant(numero, nom, prenom, #parrain)
```

La colonne `parrain` référence `Apprenant(numero)` et peut être nulle, ce qui
traduit la multiplicité `0..1`.

### Règle 7 — la généralisation se traduit de trois façons

C'est la seule règle qui demande un arbitrage. Trois stratégies, avec leurs
coûts :

| Stratégie | Comment | Avantages | Inconvénients |
|---|---|---|---|
| table unique | une seule table, une colonne discriminante, colonnes des sous-types nullables | simple, aucune jointure | colonnes nullables, contraintes d'exclusion à la charge du code |
| tables séparées | une table par classe, jointes par la clé primaire | pas de colonne inutile, intégrité forte | une jointure par lecture |
| table par sous-type concret | pas de table pour la classe mère | lecture directe | attributs communs dupliqués |

Le choix dépend de l'usage : si l'on interroge presque toujours la classe mère,
la table unique est souvent la bonne réponse ; si les sous-types ont des
attributs nombreux et disjoints, les tables séparées gagnent.

## 2. Faire porter les règles par le schéma

Un schéma relationnel n'est pas qu'une liste de tables : c'est le dernier
endroit où les règles métier peuvent être garanties. Ce que le schéma interdit
n'arrivera jamais, quel que soit le code applicatif — et un jour, il y aura un
autre code applicatif.

| Règle métier | Traduction |
|---|---|
| une session a toujours un cours | `cours NOT NULL` + clé étrangère |
| un apprenant a au plus un parrain | colonne unique si la relation est `1..1`, sinon contrôle applicatif |
| une inscription est unique par couple | clé primaire `(apprenant, session)` |
| un montant est positif | `CHECK (montantRegle >= 0)` |
| une ligne ne survit pas à sa commande | `FOREIGN KEY … ON DELETE CASCADE` |

Le point le plus souvent oublié : **la clé étrangère elle-même**. Sans elle, la
base accepte une inscription vers une session supprimée, et l'incohérence
n'apparaît que des mois plus tard, dans un rapport faux.

## 3. Exemple complet

Reprenons le modèle du cours : des apprenants s'inscrivent à des sessions, une
session porte un cours, un formateur anime les sessions.

Modèle conceptuel :

```mermaid
classDiagram
    class Apprenant {
        numero
        nom
        prenom
    }
    class Session {
        reference
        dateDebut
    }
    class Cours {
        code
        intitule
    }
    class Formateur {
        matricule
        nom
    }
    class Inscription {
        dateInscription
        montantRegle
    }
    Apprenant "1" -- "0..*" Inscription : passer
    Session "1" -- "0..*" Inscription : concerner
    Cours "1" -- "0..*" Session : structurer
    Formateur "1" -- "0..*" Session : animer
```

Modèle relationnel :

```text
Cours(code, intitule)
Formateur(matricule, nom)
Session(reference, dateDebut, #codeCours NOT NULL, #matriculeFormateur NOT NULL)
Apprenant(numero, nom, prenom)
Inscription(#numeroApprenant, #referenceSession, dateInscription, montantRegle)
    clé primaire (numeroApprenant, referenceSession)
```

Trois remarques sur ce passage :

- `Inscription` est une table de jointure **et** une entité : elle porte des
  attributs propres. C'est le cas courant, pas l'exception ;
- l'information `montantRegle` reste dans `Inscription` : elle est propre au
  couple apprenant-session ;
- si le besoin exigeait qu'une session ait **au moins un** apprenant pour
  exister, aucune clé étrangère ne saurait l'exprimer — c'est une contrainte
  d'égalité entre deux tables, qui demande un trigger ou une validation
  applicative. Savoir dire « ceci ne s'exprime pas dans le schéma » fait partie
  du métier.

## 4. Ce qui ne se traduit pas

Toutes les règles métier ne descendent pas dans le schéma, et il faut le dire
explicitement dans le dossier de conception :

- « une session doit avoir au moins un inscrit pour être ouverte » : contrainte
  inter-tables, à porter par le code ou un trigger ;
- « un formateur ne peut pas animer deux sessions le même jour » : contrainte
  temporelle, hors de portée du modèle relationnel simple ;
- « le montant réglé ne peut pas dépasser le tarif du cours » : comparaison
  entre deux tables, exprimable par un trigger, plus lisible dans le code.

Chacune de ces règles doit apparaître dans le dossier de conception, avec la
mention de l'endroit où elle est implémentée. Un schéma qui prétend tout
garantir est un schéma qui ment.

## 5. À faire en séance

Reprenez le modèle du club de sport, corrigé à l'étape 3.

1. Appliquez les sept règles et écrivez le schéma relationnel complet, en
   indiquant pour chaque table sa clé primaire et ses clés étrangères.
2. Écrivez le `CREATE TABLE` des trois tables les plus structurantes, avec les
   contraintes : `NOT NULL`, `UNIQUE`, `CHECK`, clés étrangères et cascades.
3. Listez les règles métier qui **ne** passent pas dans le schéma, et proposez
   pour chacune où elle sera vérifiée.
4. Vérifiez votre schéma contre le modèle : chaque association a-t-elle produit
   une clé étrangère ou une table ? Aucune n'a-t-elle été oubliée ?

Durée : 35 minutes. La vérification du point 4 est celle qui rapporte le plus de
points en évaluation : c'est un contrôle mécanique, et il attrape les oublis.

## Ce qu'il faut retenir

- Sept règles suffisent : classe, `1..*`, borne basse, `*..*`, dépendance
  d'identification, association réflexive, généralisation.
- La clé étrangère se place du côté « plusieurs » ; la borne basse devient
  `NOT NULL` ; la borne haute devient `UNIQUE`.
- La table de jointure porte les attributs de l'association.
- La généralisation demande un arbitrage, pas une règle unique.
- Ce que le schéma ne peut pas garantir doit être écrit noir sur blanc dans le
  dossier de conception, avec l'endroit où c'est vérifié.

---

[← Chapitre précédent](04-normaliser.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-atelier-de-conception.md)
