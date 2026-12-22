# Analyse et documentation MPI — `cluster-prime`
Projet SAE S5 - Cluster Raspberry Pi (Groupe 3 - INFI3)

Dans le cadre de la SAE, nos enseignants nous ont transmis un projet de référence en Python (`cluster-prime`, issu du tutoriel *MagPi #87*) afin de tester le fonctionnement de MPI sur notre ferme de 5 Raspberry Pi 5. L'objectif ici n'est pas seulement de lancer le script, mais de comprendre comment il répartit le travail entre les nœuds, comment il gère la mémoire et les communications, et quelles sont ses limites concrètes en termes de performance.

Le dossier contient deux scripts très proches : **`prime.py`**, qui se concentre uniquement sur la recherche de nombres premiers jusqu'à une borne donnée, et **`prime-blinkt.py`**, qui ajoute l'affichage en temps réel des nombres testés sur un bandeau LED *Pimoroni Blinkt!*.


## 1. Point d'entrée et logique globale

Le programme se lance en ligne de commande en passant la limite supérieure de recherche (`end_number`, appelée $N$) via `sys.argv[1]`. Il n'y a aucune interface ni fichier de configuration : chaque processus démarre directement sur ce paramètre et cherche les nombres premiers par divisions successives (*trial division*) dans l'intervalle $[1, N[$.

Un point notable dès la lecture est que l'algorithme est volontairement naïf. Pour savoir si un nombre est premier, la boucle interne teste la divisibilité par absolument tous les entiers compris entre `2` et `candidate_number - 1`. À la fin de l'exécution, seul le processus de rang `0` (le maître) affiche le bilan : la borne demandée, le nombre de processus mobilisés, le temps total écoulé et la quantité de nombres premiers trouvés.


## 2. Structure du code et rôles des processus

Le code est entièrement procédural et repose sur un modèle **SPMD** (*Single Program, Multiple Data*) : exactement le même script est exécuté en parallèle sur tous les cœurs alloués, et c'est l'identifiant unique de chaque processus (`my_rank = comm.Get_rank()`) qui détermine ce qu'il a à faire.

En pratique, on retrouve deux rôles :
- **Tous les processus** (de `0` à `cluster_size - 1`) font du calcul sur leur propre portion de nombres.
- **Le processus `0`** joue en plus le rôle de coordinateur à la toute fin : une fois les calculs terminés, il récupère les listes de ses voisins, les fusionne, les trie et mesure la durée totale de l'opération.

Dans la variante `prime-blinkt.py`, une fonction `set_blinkt(val)` vient s'ajouter pour traduire chaque chiffre du nombre en cours en une couleur sur les LED du Raspberry Pi.


## 3. Stratégie de parallélisation et répartition de la charge

Le choix le plus intéressant de ce code se trouve dans la manière dont il découpe l'intervalle de recherche. Plutôt que de couper `[1, N]` en gros blocs contigus (ce qui serait catastrophique pour l'équilibrage : le dernier nœud hériterait de tous les plus grands nombres, beaucoup plus longs à tester que les petits), le script utilise une **distribution cyclique entrelacée** sur les nombres impairs :

```python
start_number = (my_rank * 2) + 1
for candidate_number in range(start_number, end_number, cluster_size * 2):
```

Concrètement, avec 4 processus (`cluster_size = 4`), le pas vaut `8`. Le rang 0 teste `1, 9, 17, 25…`, le rang 1 teste `3, 11, 19, 27…`, le rang 2 teste `5, 13, 21, 29…` et le rang 3 teste `7, 15, 23, 31…`. Cette astuce très simple permet de mélanger des petits et des grands nombres sur chaque cœur, de sorte que tout le monde finisse à peu près au même moment sans avoir besoin d'un répartiteur dynamique complexe.

On est donc sur une **granularité grossière** : chaque processus exécute l'intégralité de sa boucle de manière autonome, du début à la fin, sans jamais interrompre son calcul pour demander du travail ou échanger des résultats intermédiaires.


## 4. Mémoire distribuée et communications

Parce que nous sommes en MPI (mémoire distribuée) et non en multithreading Java (mémoire partagée), chaque processus travaille dans son propre espace mémoire avec sa propre liste locale `primes = []`. Cette isolation supprime totalement les problèmes classiques de programmation concurrente : aucune variable n'est partagée pendant la boucle, il n'y a donc ni risque de *race condition*, ni besoin de verrous (`Lock` ou `AtomicInteger`) qui ralentiraient les cœurs.

Toute la communication réseau est regroupée en une seule instruction tout à la fin du script :

```python
results = comm.gather(primes, root=0)
```

Cet appel collectif est bloquant et sert en même temps de synchronisation. Le processus `0` attend proprement que chaque nœud ait terminé sa boucle et transmis sa liste avant de calculer la durée totale et d'afficher le résultat. On évite ainsi toute attente active (comme une boucle `while` vide) qui gaspillerait du temps processeur.

---

## 5. Analyse critique : performances, bugs et scalabilité

À l'usage sur notre cluster, la principale force de `prime.py` est son très faible surcoût de communication. Puisqu'il n'y a qu'un seul `gather` final pour des millions de divisions locales, le temps passé sur le réseau Ethernet entre les Raspberry Pi 5 est quasi négligeable dès que `N` est un peu élevé. On obtient donc une bonne **scalabilité forte** : à `N` fixe, doubler le nombre de cœurs divise presque le temps de calcul par deux. À l'inverse, si `N` est trop petit, le temps nécessaire à OpenMPI pour démarrer les processus finit par prendre plus de temps que le calcul lui-même.

En revanche, côté **scalabilité faible** (si on augmente `N` en même temps que le nombre de cœurs), le comportement est moins bon à cause de l'algorithme lui-même. Comme la boucle interne va jusqu'à `candidate_number - 1` au lieu de s'arrêter à $\sqrt{\text{candidate\_number}}$, le temps de test augmente linéairement avec la valeur testée : doubler `N` quadruple donc environ la charge totale de travail.

L'analyse du code met aussi en évidence plusieurs défauts concrets qu'il faut garder en tête lors des tests :
- **Un léger bug mathématique sur `1` et `2` :** comme la boucle commence à `1` et que `range(2, 1)` est vide, le programme considère à tort que `1` est premier. À l'inverse, comme on saute tous les nombres pairs pour gagner du temps, `2` n'est jamais testé et est donc absent des résultats. (Pour `N` donné, le total numérique est parfois faux d'une unité ou identique par pure compensation entre l'ajout de `1` et l'oubli de `2`.)
- **L'impact des LED dans `prime-blinkt.py` :** appeler `set_blinkt()` à chaque itération oblige le processeur à faire des accès matériels GPIO extrêmement lents. Cette version est sympa pour montrer visuellement que les nœuds travaillent en parallèle, mais elle est totalement inutilisable pour mesurer les performances réelles du cluster.
- **Une gestion d'erreur absente :** si le script est lancé sans argument, Python s'arrête brutalement sur une `IndexError` au niveau de `sys.argv[1]`.

Pour améliorer ce code sans changer sa philosophie, il suffirait de borner la boucle interne à `int(math.sqrt(candidate_number)) + 1` (ce qui divise les temps d'exécution de manière spectaculaire), de démarrer les tests à `3` en ajoutant `2` manuellement côté maître, et d'utiliser exclusivement `prime.py` pour nos benchmarks.

## 6. Lancement sur notre cluster via SLURM

Pour intégrer `prime.py` dans notre plateforme (et donc le lancer proprement sans se connecter à la main sur chaque nœud), le serveur Flask génère un script `sbatch` dédié dans `/home/groupe3/scripts/`. Voici un exemple pour un calcul jusqu'à `50 000` réparti sur 2 Raspberry Pi 5 (soit 8 cœurs au total) :

```bash
#!/bin/bash
#SBATCH --job-name=groupe3_mpi_prime
#SBATCH --nodes=2
#SBATCH --ntasks=8
#SBATCH --time=00:10:00
#SBATCH --output=/home/groupe3/logs/mpi_prime.out
#SBATCH --error=/home/groupe3/logs/mpi_prime.err

mpirun -np 8 python3 /home/groupe3/scripts/prime.py 50000
```

Une fois l'exécution terminée, le site web récupère simplement le contenu de `mpi_prime.out` pour l'afficher au chercheur, ainsi que d'éventuelles erreurs dans `mpi_prime.err`.
