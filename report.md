# Rapport – Laboratoire 5 : Profiling

**Nom :** Bleuer Rémy
De nouveau, ne pas pouvoir faire le labo sur son pc à la maison trop nul. J'ai lu les instructions et me suis renseigné sur les outils, mais je n'ai pas pu executer les commandes sur ma machine

## Objectif du rapport

Ce rapport présente une analyse de performances basée sur les outils de profiling étudiés dans le laboratoire : `perf`, Hotspot et Valgrind. Il couvre le programme fourni dans la partie 5.6 ainsi qu’un programme du laboratoire 01, avec une proposition d’amélioration et une comparaison avant/après lorsque des modifications ont été apportées.

## 1. Programme fourni

### 1.1 Description du programme

Le programme fourni lit un fichier de mesures au format `Ville;température`, puis calcule pour chaque ville la température minimale, maximale et moyenne. Deux exécutables sont disponibles : `build/create_sample`, qui génère un fichier de données, et `build/analyse`, qui traite ce fichier.

### 1.2 Hypothèses initiales

Avant les mesures, l’analyse doit préciser :
- quelle partie du programme semble la plus coûteuse ;
- quels accès mémoire ou structures de données peuvent influencer les performances ;
- si le coût est dominé par le calcul, les accès mémoire ou la recherche de villes.

### 1.3 Mesures avec `perf stat`

Commandes à exécuter :
```bash
perf stat ./build/analyse measurements.txt
```

Si besoin, exécuter aussi :
```bash
perf stat -e cycles,instructions,cache-references,cache-misses ./build/analyse measurements.txt
```

TODO Exécuter les commandes sur une machine du cours et compléter les résultats suivants :
- temps total
- nombre de cycles
- nombre d'instructions
- ratio instructions/cycle
- nombre de cache misses si mesuré
- différence éventuelle entre plusieurs fichiers d'entrée

### 1.4 Analyse des hotspots

Commandes à exécuter :
```bash
perf record -g ./build/analyse measurements.txt
perf report
```

TODO Exécuter les commandes sur une machine du cours et compléter les résultats suivants :
- fonctions les plus coûteuses ;
- part du temps passée dans la lecture du fichier ;
- part du temps passée dans la recherche de ville ;
- part du temps passée dans le tri final.

### 1.5 Analyse mémoire si nécessaire

Si le comportement mémoire semble important, utiliser :
```bash
valgrind --tool=cachegrind ./build/analyse measurements.txt
cg_annotate cachegrind.out.<pid>
```

TODO Exécuter les commandes sur une machine du cours et compléter les résultats suivants :
- instructions exécutées par ligne ou fonction ;
- coût de la recherche linéaire dans le tableau des villes ;
- coût du tri ;
- impact potentiel du tableau

### 1.6 Interprétation

TODO Interpéter :
- la lecture et le traitement de chaque ligne sont simples ;
- la recherche de ville peut devenir dominante si elle est répétée pour beaucoup de lignes ;
- l’ordre de complexité du tri final reste faible par rapport au traitement complet si le fichier est grand ;
- la structure de données choisie influence directement les performances.

## 2. Programme du laboratoire 01

### 2.1 Description

TODO Présenter brièvement le programme du laboratoire 01 :
- objectif ;
- structure générale ;
- type de charge de travail ;
- taille des données d’entrée ;
- scénario d’exécution retenu pour le profiling.

### 2.2 Mesures globales

Commandes à exécuter :
```bash
perf stat ./votre_programme [arguments]
```

Éventuellement :
```bash
perf stat -e cycles,instructions,cache-references,cache-misses ./votre_programme [arguments]
```

TODO Exécuter les commandes sur une machine du cours et compléter les résultats suivants :
- conditions de test ;
- valeurs mesurées ;
- stabilité des résultats ;
- comparaison entre plusieurs tailles d’entrée ou scénarios si pertinent.

### 2.3 Identification des coûts

Commandes à exécuter :
```bash
perf record -g ./votre_programme [arguments]
perf report
```

Option Hotspot :
```bash
hotspot perf.data
```

TODO À analyser :
- fonctions les plus coûteuses ;
- chaînes d’appels ;
- zones où le temps est concentré ;
- éventuels goulots d’étranglement.

### 2.4 Analyse Valgrind

Si pertinent :
```bash
valgrind --tool=cachegrind ./votre_programme [arguments]
cg_annotate cachegrind.out.<pid>
```

Si le programme a beaucoup d’appels récursifs ou imbriqués :
```bash
valgrind --tool=callgrind ./votre_programme [arguments]
callgrind_annotate callgrind.out.<pid>
```

TODO À commenter :
- comportement du cache ;
- instructions exécutées ;
- fonctions dominantes ;
- structure des appels.

## 3. Problèmes identifiés

TODO Décrire les problèmes observés :
- calcul inutile ;
- accès mémoire défavorables ;
- structure de boucles peu efficace ;
- appels de fonctions trop fréquents ;
- allocations ou copies superflues ;
- autre point détecté par les outils.

## 4. Proposition d’amélioration

TODO Décrire au moins une amélioration :
- changement algorithmique ;
- amélioration de localité mémoire ;
- réduction du nombre d’appels ;
- suppression d’opérations redondantes ;
- meilleure structure de données.

TODO Pour chaque amélioration, préciser :
- ce qui a été modifié ;
- pourquoi cela devrait aider ;
- quel outil a permis d’identifier le problème.

## 5. Comparaison avant / après

TODO Comparaison :
- avant modification ;
- après modification ;
- gain en temps ;
- gain en cycles ou en cache misses si mesuré ;
- effet sur les hotspots si applicable. 

Commandes typiques :
```bash
perf stat ./programme_avant [arguments]
perf stat ./programme_apres [arguments]
```

Ou :
```bash
valgrind --tool=cachegrind ./programme_avant [arguments]
valgrind --tool=cachegrind ./programme_apres [arguments]
```

## 6. Conclusion

TODO Résumer :
- ce que les mesures ont montré ;
- quelle partie du code coûtait réellement le plus ;
- quelle amélioration a été la plus pertinente ;
- ce que le profiling a permis de comprendre objectivement.