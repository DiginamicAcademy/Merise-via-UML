[← Chapitre précédent](05-du-mcd-au-mld.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-memo-des-notations.md)

# Atelier de conception

Une journée sur la modélisation ne s'évalue pas sur ce qu'on a retenu, mais sur
ce qu'on produit. Cet atelier vous met devant un besoin exprimé par un client,
avec ses zones d'ombre — et c'est à vous de décider, de justifier, et de livrer.

## Objectifs

- mener une conception complète, du besoin au schéma relationnel ;
- prendre et **justifier** les décisions de modélisation que le besoin ne
  tranche pas ;
- livrer un dossier lisible par un développeur qui n'a pas participé à l'atelier.

## 1. Le besoin

> La direction du **cinéma Le Dôme** veut refondre sa billetterie. Aujourd'hui
> tout se fait sur un cahier, et les erreurs de comptabilité sont devenues
> quotidiennes.
>
> Le cinéma a trois salles, chacune avec un nombre de places fixe et une
> disposition numérotée : rangée et numéro. Une place appartient à une salle et
> n'en change pas.
>
> Un film a un titre, une durée, une date de sortie et un distributeur. Un film
> est projeté lors de séances ; une séance a lieu à une date et une heure
> données, dans une salle, et correspond à un film. Le même film peut avoir
> plusieurs séances dans la journée.
>
> Les tarifs dépendent de deux choses : la catégorie de public (plein tarif,
> étudiant, moins de 14 ans, senior) et le type de séance (séance normale,
> avant-première, séance du dimanche matin). La direction veut pouvoir changer
> un tarif sans toucher aux réservations déjà passées.
>
> Un client est identifié par son nom et son adresse électronique. Il réserve
> des places pour une séance donnée. On veut savoir, pour chaque réservation,
> quelles places ont été prises et quel tarif a été appliqué à chacune.
>
> Une réservation peut être annulée ; dans ce cas les places redeviennent
> disponibles et la réservation reste dans l'historique avec sa date
> d'annulation. On veut aussi savoir si une réservation a été payée, et par quel
> moyen (espèces, carte bancaire, chèque).

## 2. Les zones d'ombre

Le besoin ci-dessus ne tranche pas tout, volontairement. Voici les questions
auxquelles votre modèle devra répondre — soit en décidant, soit en documentant
la question comme non tranchée :

1. Un client peut-il réserver plusieurs fois la même séance ? Si oui, les
   réservations sont-elles fusionnées ?
2. Le prix appliqué à une place est-il recopié dans la réservation, ou recalculé
   à l'affichage ?
3. Un client peut-il changer l'heure d'une séance réservée, ou annule-t-il puis
   réserve-t-il à nouveau ?
4. Le moyen de paiement est-il un attribut de la réservation, ou une entité à
   part (plusieurs paiements partiels) ?
5. La catégorie de public est-elle portée par le client (il est étudiant) ou par
   la réservation (il a payé le tarif étudiant ce jour-là) ?

La question 5 est la plus importante du cas. Prenez le temps de la traiter
sérieusement : elle décide de la justesse du modèle pour tout le reste.

## 3. Ce qui est demandé

Cinq livrables, dans cet ordre. Le premier conditionne les autres.

**Livrable 1 — Le modèle conceptuel.** Diagramme UML avec classes, attributs,
identifiants, associations nommées, rôles et multiplicités. Format libre
(photographie d'un tableau blanc, fichier rédigé, outil de modélisation) dès
lors que c'est lisible.

**Livrable 2 — La double lecture.** Pour chaque association, la phrase « un X …
combien de Y » dans les deux sens. Une association dont vous n'arrivez pas à
écrire les deux phrases doit être signalée.

**Livrable 3 — Les contraintes.** La liste des règles qui ne se lisent pas sur
le diagramme : exclusions, totalités, inclusions, et leur traduction en
contraintes de schéma ou de code.

**Livrable 4 — Le schéma relationnel.** Les tables, avec clé primaire, clés
étrangères, et les contraintes `NOT NULL`, `UNIQUE`, `CHECK` là où les
multiplicités les appellent. Le `CREATE TABLE` n'est demandé que pour
`Reservation` et `Place`.

**Livrable 5 — Les décisions.** Une page au plus : pour chaque question de la
partie 2, la décision prise, la raison, et — s'il y a lieu — la question restée
ouverte pour le client.

## 4. Points de contrôle

Avant de rendre, vérifiez mécaniquement. Ces cinq contrôles attrapent la
majorité des défauts, et ils ne demandent aucune inspiration :

| # | Contrôle | Comment le vérifier |
|---|---|---|
| 1 | chaque multiplicité est lisible dans les deux sens | relire à voix haute le livrable 2 |
| 2 | aucune information « par couple » n'est restée attribut | repérer ce qui dépend de la réservation et de la place |
| 3 | le prix historique est préservé | changer un tarif : les anciennes réservations doivent garder leur prix |
| 4 | les places sont bien dépendantes de la salle | l'identifiant d'une place est-il absolu ou relatif ? |
| 5 | l'annulation ne supprime rien | la réservation reste-t-elle consultable ? |

## 5. Pièges attendus

Quatre erreurs reviennent dans presque tous les rendus sur ce cas. Nous les
signalons sans les résoudre, parce que les reconnaître fait partie de
l'exercice :

- **la place rattachée à la séance** au lieu de la salle : la même place change
  alors d'existence à chaque séance, et le numéro doit être ressaisi ;
- **le tarif stocké une seule fois** dans la réservation, sans la place : on ne
  sait plus quel tarif s'appliquait à quelle place quand deux catégories se
  côtoient dans une même réservation ;
- **le paiement en attribut booléen** : `paye = vrai/faux` interdit le paiement
  partiel et efface le moyen de paiement ;
- **la salle de la séance en doublon** — la séance porte la salle *et* le film
  *et* l'heure, sans lien avec les places déjà réservées : rien n'empêche alors
  de vendre deux fois la même place.

## 6. Déroulé

| Temps | Ce qui se passe |
|---|---|
| 10 min | lecture du besoin, questions de compréhension à l'animateur |
| 35 min | conception individuelle ou en binôme, livrables 1 et 2 |
| 15 min | mise en commun : les modèles sont affichés, les écarts sont discutés |
| 20 min | reprise individuelle : livrables 3 à 5 |
| 10 min | relecture croisée avec la grille de contrôle |

La mise en commun du milieu n'est pas décorative : c'est le moment où les
désaccords révèlent les règles que personne n'avait formulées. Un modèle qui
n'a pas été confronté n'a pas été validé.

## 7. Ce qui est évalué

| Critère | Ce qu'on regarde |
|---|---|
| justesse | multiplicités, identifiants, portage des informations |
| complétude | les cinq livrables sont là, le schéma couvre le besoin |
| justification | les décisions du livrable 5 sont argumentées, les zones d'ombre nommées |
| lisibilité | un développeur extérieur comprend le modèle sans explication orale |
| honnêteté | ce qui n'est pas fait est dit, plutôt que masqué |

Le dernier critère n'est pas une clause de style : en situation professionnelle,
un modèle livré avec ses incertitudes déclarées est utilisable ; un modèle qui
les cache ne l'est pas.

## Ce qu'il faut retenir

- Un atelier de conception se juge sur le livrable, pas sur l'intention.
- Les zones d'ombre sont normales : les nommer vaut mieux que les combler au
  hasard.
- Le contrôle est mécanique : chaque multiplicité se lit, chaque information
  « par couple » se retrouve dans la bonne table.
- Une conception se relit à deux avant d'être remise — et la grille de contrôle
  de l'étape 3 s'applique telle quelle.

---

[← Chapitre précédent](05-du-mcd-au-mld.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-memo-des-notations.md)
