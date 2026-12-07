[← Chapitre précédent](03-lire-et-ecrire-un-mcd-juste.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-du-mcd-au-mld.md)

# Normaliser un schéma

Un modèle conceptuel bien fait est presque toujours normalisé : les formes
normales ne sont pas une étape supplémentaire, elles sont un **contrôle** de ce
qu'on a écrit. Cette étape sert à deux choses : comprendre pourquoi une table
plate finit toujours par produire des incohérences, et savoir reconnaître le
moment — rare et assumé — où l'on accepte de dénormaliser.

## Objectifs

À la fin de cette étape, vous savez :

- expliquer les trois anomalies que la redondance provoque ;
- écrire les dépendances fonctionnelles d'un ensemble de données ;
- mettre un schéma en première, deuxième et troisième forme normale ;
- justifier une dénormalisation par un besoin mesuré, pas par confort.

## 1. Le problème : une table trop généreuse

Voici un extrait de table, du type de ceux qu'on produit en important un
fichier Excel :

| commande | dateCommande | client | villeClient | produit | prixUnitaire | quantite |
|---|---|---|---|---|---|---|
| C001 | 12/03 | Durand | Montpellier | Clavier | 25 | 2 |
| C001 | 12/03 | Durand | Montpellier | Souris | 15 | 1 |
| C002 | 13/03 | Petit | Nîmes | Clavier | 25 | 1 |

Trois anomalies apparaissent dès que cette table vit :

- **anomalie de mise à jour** : Durand déménage à Sète. Il faut modifier toutes
  ses lignes. En oublier une crée deux adresses pour le même client ;
- **anomalie d'insertion** : impossible d'enregistrer un nouveau client qui n'a
  pas encore commandé, puisque la ligne exige une commande ;
- **anomalie de suppression** : si l'on supprime C002, on perd Petit et Nîmes,
  qui n'existaient que par cette commande.

Ces trois anomalies viennent d'une seule cause : **la même information est
répétée dans plusieurs lignes**. La normalisation les élimine en découpant la
table selon ce qui dépend de quoi.

## 2. La dépendance fonctionnelle

Tout repose sur une notion simple. On dit que `X` détermine `Y` — noté `X → Y`
— lorsque, connaissant la valeur de `X`, on connaît nécessairement celle de
`Y`.

Dans l'extrait ci-dessus :

- `commande → dateCommande, client`
- `client → villeClient`
- `produit → prixUnitaire`
- `(commande, produit) → quantite`

Le travail de normalisation consiste à **regrouper dans une même table les
attributs qui dépendent d'une même chose**, et rien d'autre. Une table, c'est
une clé et ce qui dépend d'elle — ni plus, ni moins.

Pour trouver les dépendances, on interroge le métier, pas les données. « Un
client a-t-il une seule ville ? » — oui, dans ce besoin-là. « Un produit a-t-il
un prix unique ? » — attention : si le prix change au fil du temps ou selon le
client, la dépendance est fausse et le modèle avec.

## 3. Les trois formes normales

### Première forme normale : des valeurs atomiques

> Une relation est en première forme normale si chaque attribut contient une
> valeur atomique, et si aucune ligne n'est dupliquée.

En clair : pas de liste dans une case. `telephones = "0612…, 0698…"` n'est pas
atomique. Les symptômes qui trahissent une violation de la 1FN : des virgules
dans une colonne, des `;`, des valeurs séparées par des espaces, et l'obligation
d'écrire `LIKE '%…%'` dans les requêtes.

La correction consiste à créer une table pour les valeurs multiples — ce qui est
exactement ce que le modèle conceptuel avait déjà fait en transformant
l'attribut répétitif en classe.

### Deuxième forme normale : dépendre de toute la clé

> Une relation est en deuxième forme normale si elle est en 1FN et si chaque
> attribut non clé dépend de **toute** la clé, pas d'une partie.

Cette forme ne concerne que les tables à clé composée — et c'est précisément le
cas de l'extrait. La clé est `(commande, produit)`, mais `client` et
`villeClient` ne dépendent que de `commande` ; `prixUnitaire` ne dépend que de
`produit`. On découpe :

| commande | dateCommande | client |
|---|---|---|
| C001 | 12/03 | Durand |
| C002 | 13/03 | Petit |

| produit | prixUnitaire |
|---|---|
| Clavier | 25 |
| Souris | 15 |

| commande | produit | quantite |
|---|---|---|
| C001 | Clavier | 2 |
| C001 | Souris | 1 |
| C002 | Clavier | 1 |

Notez ce qui vient de se passer : la troisième table est exactement la classe
d'association `Inscription` de l'étape 2, avec ses deux clés étrangères. La
deuxième forme normale **redécouvre** la modélisation conceptuelle. C'est le
meilleur argument en faveur du modèle : un conceptuel juste produit un logique
déjà normalisé.

### Troisième forme normale : aucune dépendance transitive

> Une relation est en troisième forme normale si elle est en 2FN et si aucun
> attribut non clé ne dépend d'un autre attribut non clé.

Dans la table `commande (commande, dateCommande, client)`, la dépendance
`client → villeClient` créait une dépendance transitive : `commande → client →
villeClient`. On sépare :

| client | villeClient |
|---|---|
| Durand | Montpellier |
| Petit | Nîmes |

Trois formes normales, trois questions à poser sur chaque table :

1. Chaque case contient-elle une valeur unique et atomique ?
2. Chaque attribut dépend-il de **toute** la clé ?
3. Chaque attribut dépend-il **directement** de la clé, sans passer par un
   autre attribut ?

## 4. Quand s'arrêter

Au-delà de la troisième forme normale existent la forme normale de Boyce-Codd
et les formes supérieures. Elles intéressent les concepteurs de SGBD et les cas
de clés candidates multiples ; dans un projet applicatif courant, s'arrêter à la
3FN est la pratique standard, et c'est suffisant.

## 5. Dénormaliser : un choix, jamais un défaut

Il existe des cas où l'on conserve volontairement de la redondance. Trois
justifications recevables :

- **performance mesurée** : une jointure coûteuse sur une table de plusieurs
  millions de lignes, avec une requête exécutée des milliers de fois par minute.
  Mesurée, pas supposée ;
- **historisation** : conserver le prix appliqué au moment de la commande, alors
  que le prix du produit change. Ce n'est pas de la redondance, c'est une
  information différente — `prixUnitaire` dans la ligne de commande n'est pas
  `prix` dans la table produit ;
- **instantané** : une table de reporting figée, reconstruite périodiquement,
  et qui n'est jamais mise à jour à la main.

Trois mauvaises raisons, que l'on entend souvent :

- « ça évite une jointure » — une jointure n'est pas un problème en soi ;
- « c'est plus simple à lire dans mon SELECT » — une vue le fait aussi ;
- « j'ai peur de ne pas savoir faire la jointure » — c'est un aveu de formation,
  pas un argument de conception.

La règle de conduite : **une dénormalisation se documente**. Un commentaire dans
le schéma, un ADR dans le dépôt, peu importe la forme — mais la décision et sa
raison doivent être écrites, sans quoi le prochain lecteur la prendra pour une
erreur et la corrigera.

## 6. À faire en séance

Un extrait de 12 lignes vous est distribué, issu d'un fichier de suivi de
matériel : `inventaire.csv`, avec les colonnes `numeroSerie`, `modele`,
`marque`, `site`, `ville`, `dateAchat`, `utilisateur`, `serviceUtilisateur`.

1. Écrivez toutes les dépendances fonctionnelles que vous pouvez déduire du
   fichier, puis celles qui manquent et qu'il faut demander au métier.
2. Mettez le schéma en 3FN, en montrant à chaque étape ce que vous déplacez et
   pourquoi.
3. Identifiez au moins une dépendance fonctionnelle dont vous **n'êtes pas
   sûr** : c'est celle qui doit faire l'objet d'une question. Un utilisateur
   change-t-il de service, et faut-il garder l'historique ?

Durée : 25 minutes. Le corrigé n'est pas distribué : les propositions sont mises
au tableau et discutées.

## Ce qu'il faut retenir

- La redondance produit trois anomalies : mise à jour, insertion, suppression.
- Une dépendance fonctionnelle relie ce qui se détermine à ce qui le détermine ;
  une table, c'est une clé et ce qui dépend d'elle.
- 1FN : atomique. 2FN : dépend de toute la clé. 3FN : pas de dépendance
  transitive.
- Un modèle conceptuel juste produit un logique déjà normalisé — la
  normalisation est un contrôle, pas une étape.
- Une dénormalisation se justifie par une mesure et se documente ; sinon, c'est
  une dette.

---

[← Chapitre précédent](03-lire-et-ecrire-un-mcd-juste.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-du-mcd-au-mld.md)
