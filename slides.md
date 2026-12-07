---
marp: true
theme: default
style: |
  section {background-color: #121114}
  h1,h2,h3 {color: #8393f0}
  p,ul,li,td,th {color: #ccc}
  section table {font-size: 0.85em}
  section table td {background-color: #121114}
  section table th {background-color: #272133; font-weight: bolder}
  pre {background-color: #17151a; color: #ccc}
  blockquote {border: 2px green solid; border-left-width: 15px; padding: 0.5em 15px;font-style: italic }
paginate: true
header: "Merise via UML"
footer: "![height:20px](https://raw.githubusercontent.com/DiginamicInternal/PublicAssets/refs/heads/main/Logo-diginamic-color-blk.png)"
---

# Merise via UML

### Concevoir un modèle de données — de la démarche Merise à la notation UML

<!-- Une journée. Le support écrit est le document de référence, le diaporama suit le même fil. -->

---

## 🎯 Objectifs pédagogiques

À la fin de cette journée, vous saurez :

1. Situer les trois niveaux d'un modèle de données
2. Écrire un modèle conceptuel en notation UML
3. Vérifier la justesse d'un modèle par la lecture
4. Normaliser un schéma jusqu'à la troisième forme normale
5. Transformer un modèle conceptuel en schéma relationnel
6. Justifier vos décisions de conception devant un client

---

## Le parcours de la journée

| # | Étape | Durée |
|---|---|---|
| 01 | Du besoin au modèle | 45 min |
| 02 | Le modèle conceptuel en notation UML | 1 h 30 |
| 03 | Lire et écrire un modèle juste | 1 h 15 |
| 04 | Normaliser un schéma | 45 min |
| 05 | Du conceptuel au relationnel | 1 h 15 |
| 06 | Atelier de conception | 1 h 30 |

---

## Ce qu'on cherche, et ce que ça coûte

> « Un apprenant s'inscrit à une session. Une session porte un cours, une date de
> début et un formateur. On veut garder la trace des inscriptions passées. »

Une phrase que tout le monde comprend. Et pourtant :

- l'adresse est recopiée dans chaque inscription → elle vieillit mal
- rien n'empêche la double inscription à une session
- le formateur est du texte → une requête de nettoyage à chaque changement

---

## Le coût d'un modèle implicite

Aucune de ces erreurs ne vient du langage.

Toutes viennent d'un modèle **jamais discuté**.

> Écrire le modèle, c'est rendre ces décisions visibles **avant** qu'elles ne
> coûtent.

---

## Les trois niveaux

| Niveau | Question | Ce qu'on y décide |
|---|---|---|
| Conceptuel | De quoi parle le métier ? | objets, propriétés, relations, règles |
| Logique | Comment le ranger ? | tables, clés primaires et étrangères |
| Physique | Comment l'implanter ? | types, index, stockage |

**On descend, on ne remonte pas.** Une discussion sur les index au niveau
conceptuel est une discussion qui a lieu trop tôt.

---

## Conceptuel : ce qu'on n'y met pas

- pas de types techniques (`VARCHAR`, `INT`, `datetime`)
- pas de clés étrangères
- pas de tables de jointure
- pas de colonnes calculées (âge, total, solde)

Ces décisions existent. Elles arrivent plus tard, et elles se prennent en
connaissance de cause.

---

## Merise ou UML ?

| Merise | UML |
|---|---|
| entité | classe |
| propriété | attribut |
| identifiant | attribut souligné / `<<id>>` |
| relation | association |
| cardinalité | multiplicité |

> **Merise** apporte la démarche et les niveaux.
> **UML** apporte la notation que les projets emploient.

---

## Le vocabulaire minimum

- **Classe** — un type d'objet du métier (`Apprenant`)
- **Occurrence** — un objet concret (« Camille Durand »)
- **Attribut** — une information portée par le type (`nom`)
- **Identifiant** — ce qui distingue une occurrence
- **Association** — un lien porteur de sens (`inscrire`)
- **Multiplicité** — combien d'occurrences participent

---

## 🧪 Premier passage — club de sport

> Le club propose des activités, chacune avec un tarif annuel et un encadrant.
> Un adhérent pratique plusieurs activités, une activité accueille plusieurs
> adhérents. On veut la date de règlement de la cotisation, par adhérent et par
> activité.

**15 minutes, en binôme :** listez les classes, justifiez les exclusions, puis
écrivez **toutes** les questions que le besoin ne tranche pas.

---

## La classe

Un rectangle : le nom, les attributs, l'identifiant.

```text
Apprenant
  numero        <<id>>
  nom
  prenom
  dateNaissance
```

Trois règles : nom commun **au singulier**, un attribut = une occurrence,
jamais d'attribut calculé.

---

## Choisir l'identifiant

| Candidat | Verdict |
|---|---|
| matricule attribué | ✅ stable, court, unique |
| nom + prénom | ❌ homonymes, changements |
| adresse électronique | ❌ change, parfois absente |
| numéro séquentiel inventé | ⚠️ acceptable, mais perd le sens métier |

> Un identifiant est une **décision métier**, pas une commodité technique.

---

## L'association

Deux extrémités, chacune avec :

- un **rôle** — le nom vu depuis l'autre extrémité (« les inscrits »)
- une **multiplicité** — combien d'occurrences participent

```text
Apprenant  0..* -------- 1..*  Session        (inscrire)
```

Se lit : « un apprenant peut être inscrit à plusieurs sessions » et
« une session accueille au moins un apprenant ».

---

## Où placer la multiplicité ?

> La multiplicité écrite **près d'une classe** dit combien d'occurrences de
> cette classe correspondent à **une** occurrence de l'autre.

Donc : « une session accueille combien d'apprenants ? » → la réponse se place
**près d'`Apprenant`**.

*La multiplicité est toujours du côté de la classe qui répond à la question.*

---

## Les quatre formes utiles

| Notation | Sens | Question à se poser |
|---|---|---|
| `1` | exactement une | la relation est-elle obligatoire ? |
| `0..1` | au plus une | supprime-t-on l'information, ou la trace ? |
| `1..*` | au moins une | l'objet sans lien a-t-il un sens ? |
| `0..*` | zéro ou plusieurs | l'absence est-elle légitime ? |

**C'est la borne basse qui porte la règle de gestion**, pas la borne haute.

---

## L'association porteuse

`dateInscription` : ni une propriété de l'apprenant, ni une de la session.
Elle existe **une fois par couple**.

```text
Apprenant 1 -------- 0..* Inscription 0..* -------- 1 Session
                             dateInscription
                             montantRegle
```

Les trois questions qui tranchent :

1. une seule fois pour l'apprenant ? → attribut
2. une seule fois pour la session ? → attribut
3. une fois **par couple** ? → association porteuse

---

## L'association réflexive

Un apprenant parraine un autre apprenant.

```text
Apprenant 0..1 -------- 0..* Apprenant      (parrainer)
```

Les rôles deviennent **obligatoires** : sans eux, on ne sait plus quel côté est
le parrain.

Lecture : « un apprenant peut parrainer plusieurs apprenants » et
« un apprenant a au plus un parrain ».

---

## 🧪 Pratique — 40 minutes

Reprenez le club de sport, et ajoutez : *la date de la dernière licence
médicale, par adhérent et par activité*.

1. Modèle complet : classes, attributs, identifiants, multiplicités
2. Double lecture de **chaque** association
3. Justifiez la place de la licence médicale
4. Confrontez avec votre binôme — les écarts sont des règles non énoncées

---

## La dépendance d'identification

Une ligne de commande n'existe que rattachée à sa commande.

```text
Commande           (numero)                 <<id>>
LigneDeCommande    (numeroLigne)            identifiant relatif
                   clé = (numero, numeroLigne)
```

**Trois signes d'alerte :**
- la classe n'a aucun attribut qui la distingue seule
- la multiplicité du porteur est `1`, jamais `0..1`
- la relation se lit mal hors contexte

---

## La question qui tranche

> **Si je supprime l'objet porteur, l'autre doit-il disparaître ?**

- oui → dépendance d'identification
- non → association ordinaire

Une commande contient des produits, mais un produit survit à la commande.

---

## Les contraintes : exclusion et totalité

Un client est **soit** une personne physique **soit** une personne morale.

```text
Client 1 -------- 0..1 PersonnePhysique   {xor}
Client 1 -------- 0..1 PersonneMorale
```

- **exclusion** : jamais les deux
- **totalité** : toujours l'un des deux

Alternative : la généralisation, quand les sous-types portent beaucoup
d'attributs propres.

---

## Les cinq erreurs qui coûtent

| Erreur | Signe qui ne trompe pas |
|---|---|
| multiplicité inversée | une des deux lectures est absurde |
| attribut répétitif | `telephone1`, `telephone2` |
| association sans verbe | un trait anonyme |
| relation porteuse déguisée | l'info dépend du couple, elle est sur une classe |
| classe inventée | impossible de citer deux occurrences |

---

## La relecture en sept contrôles

1. **Périmètre** — deux occurrences réelles par classe ?
2. **Identité** — chaque classe se distingue-t-elle seule ?
3. **Lecture** — les deux sens se prononcent-ils ?
4. **Multiplicités** — la borne basse est-elle justifiée ?
5. **Portage** — l'info « par couple » est-elle au bon endroit ?
6. **Contraintes** — exclusions et totalités écrites ?
7. **Traçabilité** — chaque élément renvoie-t-il au besoin ?

---

## Erreur, choix, zone d'ombre

- **Erreur** — une règle est violée → on corrige
- **Choix** — deux options défendables → on argumente et on tranche
- **Zone d'ombre** — la règle métier n'est pas énoncée → **on ne tranche pas seul**

> Une colonne « questions ouvertes » à côté du modèle évite d'inventer une règle
> à la place du client.

---

## 🧪 Pratique — 45 minutes

Quatre modèles fautifs vous sont distribués, avec le besoin dont ils se
prétendent le modèle.

1. Menez la relecture dans l'ordre des sept contrôles
2. Classez chaque défaut : erreur, choix, ou zone d'ombre
3. Au moins une zone d'ombre par modèle — cherchez-la

**20 minutes de relecture, 25 de mise en commun.**

---

## Le problème : la redondance

| commande | client | ville | produit | prix | qté |
|---|---|---|---|---|---|
| C001 | Durand | Montpellier | Clavier | 25 | 2 |
| C001 | Durand | Montpellier | Souris | 15 | 1 |
| C002 | Petit | Nîmes | Clavier | 25 | 1 |

Trois anomalies : **mise à jour**, **insertion**, **suppression**.

---

## La dépendance fonctionnelle

`X → Y` : connaître X suffit à connaître Y.

```text
commande    → dateCommande, client
client      → villeClient
produit     → prixUnitaire
(commande, produit) → quantite
```

> Une table, c'est une clé et ce qui dépend d'elle — rien de plus.

---

## Les trois formes normales

| Forme | Interdit | Question |
|---|---|---|
| 1FN | listes dans une case | valeur atomique ? |
| 2FN | dépendre d'une partie de la clé | dépend de **toute** la clé ? |
| 3FN | dépendre d'un non-clé | dépend **directement** de la clé ? |

> Un modèle conceptuel juste produit un logique **déjà** normalisé.

---

## Dénormaliser : un choix

**Recevable :**
- performance **mesurée** sur une requête critique
- historisation du prix appliqué (ce n'est pas de la redondance)
- table de reporting figée, reconstruite

**Pas recevable :**
- « ça évite une jointure »
- « c'est plus simple dans mon SELECT »
- « je ne sais pas faire la jointure »

> Une dénormalisation se **documente**, sinon c'est une dette.

---

## Les sept règles de transformation

| # | Conceptuel | Relationnel |
|---|---|---|
| 1 | classe | table + clé primaire |
| 2 | association `1` ↔ `0..*` | clé étrangère côté « plusieurs » |
| 3 | borne basse `1` | `NOT NULL` |
| 4 | association `0..*` ↔ `0..*` | table de jointure |
| 5 | dépendance d'identification | clé composée + cascade |
| 6 | association réflexive | clé étrangère vers soi-même |
| 7 | généralisation | trois stratégies au choix |

---

## Exemple : de l'association à la table

```text
Cours(code, intitule)
Session(reference, dateDebut, #codeCours NOT NULL)
Apprenant(numero, nom, prenom)
Inscription(#numeroApprenant, #referenceSession,
            dateInscription, montantRegle)
    clé primaire (numeroApprenant, referenceSession)
```

`Inscription` est une table de jointure **et** une entité : elle porte des
attributs propres. C'est le cas courant.

---

## Faire porter les règles par le schéma

| Règle métier | Traduction |
|---|---|
| une session a toujours un cours | `NOT NULL` + clé étrangère |
| une inscription unique par couple | clé primaire composée |
| un montant positif | `CHECK (montant >= 0)` |
| une ligne ne survit pas à sa commande | `ON DELETE CASCADE` |

**La clé étrangère elle-même est le plus souvent oubliée.**

---

## Ce que le schéma ne peut pas garantir

- « une session doit avoir au moins un inscrit » → contrainte inter-tables
- « un formateur n'anime pas deux sessions le même jour » → contrainte temporelle
- « le montant ne dépasse pas le tarif du cours » → comparaison de tables

Chacune doit être **écrite** dans le dossier de conception, avec l'endroit où
elle est vérifiée.

> Un schéma qui prétend tout garantir est un schéma qui ment.

---

## 🧪 Pratique — 35 minutes

Sur le modèle du club de sport :

1. Schéma relationnel complet (clés primaires et étrangères)
2. `CREATE TABLE` des trois tables les plus structurantes, avec contraintes
3. Les règles métier qui ne passent pas dans le schéma → où sont-elles vérifiées ?
4. Contrôle : chaque association a-t-elle produit une clé ou une table ?

---

## 🏗️ Atelier — le cinéma Le Dôme

> Trois salles, des places numérotées par rangée. Des films, des séances, des
> tarifs qui dépendent du public **et** du type de séance. Des réservations de
> places, annulables, payées par un moyen de paiement.

Cinq livrables : modèle conceptuel, double lecture, contraintes, schéma
relationnel, décisions.

---

## Les zones d'ombre de l'atelier

1. Un client peut-il réserver deux fois la même séance ?
2. Le prix est-il recopié dans la réservation, ou recalculé ?
3. Changement d'heure de séance, ou annulation + nouvelle réservation ?
4. Le moyen de paiement : attribut, ou entité (paiements partiels) ?
5. La catégorie de public : sur le client, ou sur la réservation ?

**La question 5 décide de la justesse de tout le reste.**

---

## Déroulé de l'atelier

| Temps | Ce qui se passe |
|---|---|
| 10 min | lecture du besoin, questions à l'animateur |
| 35 min | conception, livrables 1 et 2 |
| 15 min | mise en commun, écarts discutés |
| 20 min | reprise, livrables 3 à 5 |
| 10 min | relecture croisée |

> Un modèle qui n'a pas été confronté n'a pas été validé.

---

## Ce qu'on évalue

| Critère | Ce qu'on regarde |
|---|---|
| justesse | multiplicités, identifiants, portage |
| complétude | les cinq livrables, le schéma couvre le besoin |
| justification | décisions argumentées, zones d'ombre nommées |
| lisibilité | compréhensible sans explication orale |
| honnêteté | ce qui n'est pas fait est **dit** |

---

## Ce qu'il faut retenir

- Le modèle de données se décide tôt et se paie tard
- Trois niveaux : conceptuel, logique, physique — on ne mélange pas
- La multiplicité se place **près de la classe qui répond**
- La double lecture est le seul contrôle fiable
- L'information « par couple » va dans la table de jointure
- Une dénormalisation se documente
- Une zone d'ombre se pose au client, elle ne se comble pas au hasard
