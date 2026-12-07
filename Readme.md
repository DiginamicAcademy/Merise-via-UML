<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Merise via UML

Ce cours présente la démarche Merise en s'appuyant sur la notation UML : mêmes
concepts — entités, associations, cardinalités — décrits avec les classes et les
multiplicités que les projets emploient aujourd'hui. Une journée pour apprendre
à lire un modèle de données, à en écrire un, et à le traduire en schéma
relationnel.

## Objectifs pédagogiques

À la fin de la journée, vous êtes capable de :

- situer les trois niveaux d'un modèle — conceptuel, logique, physique — et dire
  ce que chacun décide ;
- construire un modèle conceptuel de données en notation UML : classes,
  attributs, identifiants, associations, rôles, multiplicités ;
- vérifier la justesse d'un modèle : dépendance d'identification, contraintes
  d'exclusion et de totalité, erreurs de lecture fréquentes ;
- normaliser un schéma jusqu'à la troisième forme normale, et savoir quand s'en
  écarter délibérément ;
- transformer un modèle conceptuel en modèle relationnel : tables, clés
  primaires et étrangères, tables de jointure, intégrité référentielle.

## Le parcours

Chaque étape est un fichier. On les suit **dans l'ordre** : chacune s'appuie sur
le modèle laissé par la précédente.

| # | Étape | Durée | Ce qu'on y fait |
|---|---|---|---|
| [01](01-du-besoin-au-modele.md) | Du besoin au modèle | 45 min | le cycle Merise et ses trois niveaux, ce qu'UML apporte comme notation, et ce qu'un modèle doit prouver |
| [02](02-le-mcd-en-notation-uml.md) | Le modèle conceptuel en notation UML | 1 h 30 | classes, attributs et identifiants, associations et rôles, multiplicités, associations porteuses |
| [03](03-lire-et-ecrire-un-mcd-juste.md) | Lire et écrire un modèle juste | 1 h 15 | dépendance d'identification, contraintes d'exclusion et de totalité, les erreurs de lecture qui coûtent cher |
| [04](04-normaliser.md) | Normaliser un schéma | 45 min | dépendances fonctionnelles, première à troisième forme normale, et le prix d'une dénormalisation |
| [05](05-du-mcd-au-mld.md) | Du conceptuel au relationnel | 1 h 15 | règles de transformation, clés primaires et étrangères, tables de jointure, intégrité référentielle |
| [06](06-atelier-de-conception.md) | Atelier de conception | 1 h 30 | un cas complet, du besoin exprimé au schéma relationnel, avec les vérifications qui vont avec |

## Annexes

| # | Annexe | Ce qu'on y trouve |
|---|---|---|
| [A](A-memo-des-notations.md) | Mémo des notations | la correspondance terme à terme entre le vocabulaire Merise et celui d'UML, à garder sous la main |
