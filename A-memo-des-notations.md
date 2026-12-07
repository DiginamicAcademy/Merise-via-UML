[← Chapitre précédent](06-atelier-de-conception.md) · [Sommaire](Readme.md)

# Mémo des notations

Une page à garder sous la main : le vocabulaire des deux notations, les règles de
lecture, et les réflexes de transformation.

## 1. Le vocabulaire, terme à terme

| Merise | UML | Ce que c'est |
|---|---|---|
| entité | classe | un type d'objet du métier |
| occurrence, instance | objet, instance | un objet concret de ce type |
| propriété | attribut | une information portée par le type |
| identifiant | attribut stéréotypé `<<id>>`, ou souligné | ce qui distingue une occurrence |
| relation | association | un lien porteur de sens entre deux types |
| cardinalité | multiplicité | combien d'occurrences participent |
| entité faible | classe en dépendance d'identification | une classe sans identité propre |
| contrainte | contrainte, note | une règle que le dessin ne dit pas |

## 2. Lire une multiplicité

La valeur écrite **près d'une classe** indique combien d'occurrences de cette
classe répondent à **une** occurrence de l'autre.

| Notation | Se lit | Règle métier sous-jacente |
|---|---|---|
| `1` | exactement une | la relation est obligatoire et unique |
| `0..1` | zéro ou une | facultative, jamais plusieurs |
| `1..*` | au moins une | obligatoire, éventuellement plusieurs |
| `0..*` ou `*` | zéro ou plusieurs | facultative, éventuellement plusieurs |
| `2..4` | entre deux et quatre | une borne métier explicite |

Trois phrases de contrôle, à prononcer dans les deux sens :

- « un *client* passe **plusieurs** réservations » ;
- « une *réservation* concerne **exactement un** client » ;
- si l'une des deux sonne faux, la multiplicité est du mauvais côté.

## 3. Les sept règles de transformation

| # | Construction conceptuelle | Traduction relationnelle |
|---|---|---|
| 1 | classe + attributs + identifiant | table, colonnes, clé primaire |
| 2 | association `1` ↔ `0..*` ou `1..*` | clé étrangère dans la table du côté « plusieurs » |
| 3 | borne basse `1` | `NOT NULL` sur la clé étrangère |
| 4 | association `0..*` ↔ `0..*` | table de jointure, clé primaire = le couple |
| 5 | dépendance d'identification | clé primaire composée, suppression en cascade |
| 6 | association réflexive | clé étrangère vers la même table |
| 7 | généralisation | table unique + discriminant, ou tables séparées, ou table par sous-type |

Et deux contraintes qui vont avec :

- borne haute `1` → `UNIQUE` sur la clé étrangère ;
- information portée par l'association → colonne dans la table de jointure.

## 4. Les formes normales en une ligne chacune

| Forme | Ce qu'elle interdit | Question de contrôle |
|---|---|---|
| 1FN | les listes dans une case, les lignes dupliquées | chaque case contient-elle une valeur unique ? |
| 2FN | dépendre d'une partie seulement de la clé | chaque attribut dépend-il de **toute** la clé ? |
| 3FN | dépendre d'un attribut non clé | chaque attribut dépend-il **directement** de la clé ? |

## 5. Relecture en sept contrôles

1. **Périmètre** — chaque classe a-t-elle au moins deux occurrences réelles ?
2. **Identité** — chaque classe sait-elle se distinguer seule ?
3. **Lecture** — chaque association se lit-elle naturellement dans les deux sens ?
4. **Multiplicités** — chaque borne basse est-elle justifiée par une règle métier ?
5. **Portage** — l'information « par couple » est-elle dans la table de jointure ?
6. **Contraintes** — les exclusions et totalités sont-elles écrites ?
7. **Traçabilité** — chaque élément renvoie-t-il à une phrase du besoin ?

## 6. Les cinq erreurs qui coûtent le plus

| Erreur | Signe qui ne trompe pas |
|---|---|
| multiplicité inversée | une des deux lectures est absurde |
| attribut répétitif | le nom contient un chiffre (`telephone2`) |
| association sans verbe | un trait anonyme entre deux classes |
| relation porteuse déguisée | une information qui dépend du couple est posée sur une seule classe |
| classe inventée | impossible de citer deux occurrences réelles |

## 7. Ce qu'on ne met pas dans un modèle conceptuel

Clés étrangères, tables de jointure, types techniques (`VARCHAR`, `INT`,
`datetime`), colonnes calculées (âge, total), et noms de tables préfixés. Toutes
ces décisions appartiennent au niveau logique ou physique — et se prennent
**après** la validation du conceptuel avec le métier.

---

[← Chapitre précédent](06-atelier-de-conception.md) · [Sommaire](Readme.md)
