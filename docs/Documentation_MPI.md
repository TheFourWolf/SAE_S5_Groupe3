# Documentation technique et analyse MPI — `cluster-prime`
Projet SAE S5 - Cluster Raspberry Pi (Groupe 3 - INFI3)

## 1. Présentation de MPI et rôle dans notre architecture
**MPI** (*Message Passing Interface*) est un standard de programmation parallèle permettant à plusieurs processus, répartis sur différents cœurs ou différentes machines (les **4 nœuds Raspberry Pi 5**), d'échanger des données via le réseau local.

Dans notre architecture :
- **SLURM** réserve les cœurs/nœuds et lance les processus (`mpirun` / `srun`).
- **OpenMPI** et **`mpi4py`** (Python) assurent la communication entre les processus exécutés sur chaque carte.

### Contenu du projet de référence (`cluster-prime`)
Le dépôt de référence (issu du tutoriel *MagPi #87*) contient deux scripts :
1. **`prime.py`** : version purement calculatoire (recherche des nombres premiers jusqu'à `N`).
2. **`prime-blinkt.py`** : variante utilisant un bandeau LED *Pimoroni Blinkt!* sur chaque carte pour visualiser en couleur le nombre testé en temps réel (ce qui ralentit fortement le calcul).

---

## 2. Analyse du code parallèle `cluster-prime` (Méthode en 5 étapes)

### Étape 1 — Point d'entrée et but global
- **Point d'entrée :** exécution directe du script Python avec un argument en ligne de commande : `sys.argv[1]` qui représente la borne supérieure **`end_number` ($N$)**.
- **Algorithme :** recherche des nombres premiers par **divisions successives naïves** (*trial division*) dans l'intervalle $[1, N[$.
- **Sorties affichées (par le nœud maître, `rank 0`) :** borne $N$, nombre de processus/nœuds (`cluster_size`), temps total écoulé en secondes et nombre total de nombres premiers découverts (`len(merged_primes)`).

### Étape 2 — Structure et rôles
Il n'y a pas de classes orientées objet : le script est procédural et exécuté simultanément par tous les processus.
- **Tous les processus (`my_rank` de `0` à `cluster_size - 1`) :** exécutent la même boucle de calcul sur un sous-ensemble distinct de nombres impairs.
- **Processus maître (`my_rank == 0`) :** en plus de faire sa part de calcul, il centralise les listes renvoyées par tous les autres nœuds, fusionne et trie les résultats, mesure le temps total et affiche le bilan.
- **Fonction annexe (`prime-blinkt.py` uniquement) :** `set_blinkt(val)` convertit le nombre testé en couleurs sur les LED du bandeau *Blinkt!*.

### Étape 3 — Modèle de parallélisation et granularité
- **Paradigme :** **SPMD** (*Single Program, Multiple Data*) combiné à un regroupement **Maître-Esclave** en fin d'exécution. Chaque processus s'identifie grâce à `comm = MPI.COMM_WORLD`, `my_rank = comm.Get_rank()` et `cluster_size = comm.Get_size()`.
- **Répartition du travail (distribution cyclique / entrelacée) :**
  - Nombre de départ : `start_number = (my_rank * 2) + 1` (chaque rang commence sur un nombre impair différent).
  - Pas d'itération : `cluster_size * 2` (on saute les nombres pairs et ceux traités par les autres processus).
  - *Exemple avec 4 processus (`cluster_size = 4`, pas = `8`) :*
    - Rang 0 : `1, 9, 17, 25, ...`
    - Rang 1 : `3, 11, 19, 27, ...`
    - Rang 2 : `5, 13, 21, 29, ...`
    - Rang 3 : `7, 15, 23, 31, ...`
- **Granularité :** **grossière / statique**. Chaque processus effectue tout son bloc d'itérations en autonomie du début à la fin, sans aucune communication pendant la boucle de calcul.

### Étape 4 — Mémoire, synchronisation et communication
- **Mémoire distribuée (pas de variable partagée) :** chaque processus possède sa propre liste locale `primes = []` en mémoire. Il n'y a donc **aucun risque de *race condition*** ni besoin de verrous (`Lock` ou `AtomicInteger`).
- **Communication collective et synchronisation :**
  - L'unique échange réseau a lieu tout à la fin avec `results = comm.gather(primes, root=0)`.
  - `comm.gather` est une opération **bloquante et synchronisante** : le processus `0` attend automatiquement que tous les autres processus aient fini leur calcul et envoyé leur liste avant d'afficher le temps et le résultat final (il n'y a donc aucune attente active).

### Étape 5 — Analyse critique (performance et scalabilité)

#### Points forts
- **Faible surcoût de communication :** une seule communication MPI (`gather`) à la toute fin du programme.
- **Équilibrage de charge correct :** contrairement à un découpage par blocs contigus (où le dernier nœud aurait les plus grands nombres, donc les boucles les plus longues), la répartition cyclique (`cluster_size * 2`) mélange petits et grands nombres sur chaque processus.

#### Points faibles et bugs / limites repérés
1. **Bug mathématique mineur sur `1` et `2` :** le script commence à `1` (qui n'est pas premier, mais la boucle `range(2, 1)` étant vide, `1` est compté comme premier) et saute tous les nombres pairs (donc `2`, qui est premier, est ignoré).
2. **Complexité algorithmique non optimale ($O(n^2)$) :** la boucle interne teste tous les diviseurs jusqu'à `candidate_number - 1` au lieu de s'arrêter à $\sqrt{\text{candidate\_number}}$ (ce qui ralentit inutilement le test).
3. **Goulot d'étranglement I/O sur `prime-blinkt.py` :** l'appel à `set_blinkt(candidate_number)` à chaque itération génère des accès matériels GPIO très lents par rapport à la vitesse du CPU, ce qui fausse totalement les mesures de performance.
4. **Absence de validation de l'argument :** si le script est lancé sans `sys.argv[1]`, il lève une exception `IndexError`.
5. **Temps mesuré côté rang 0 :** `start = time.time()` est lancé avant la boucle, mais la fin du chronomètre dépend du retour de `comm.gather`, ce qui inclut le temps d'attente du nœud le plus lent (ce qui reste cohérent pour mesurer le temps total réel).

#### Scalabilité (forte et faible)
- **Scalabilité forte ($N$ fixe, on augmente le nombre de processus/cœurs) :** le temps de calcul est très proche d'une accélération linéaire tant que $N$ est suffisamment grand, car la communication finale (`gather`) est négligeable devant la durée des divisions. Pour un très petit $N$, le temps de démarrage d'OpenMPI domine et l'accélération devient nulle voire négative.
- **Scalabilité faible ($N$ augmente proportionnellement aux cœurs) :** comme la complexité du test de primalité est quadratique ($O(n)$ par nombre testé), doubler $N$ ne double pas la charge mais la quadruple environ ; le temps par cœur finit donc par augmenter.

#### Améliorations possibles
- Tester uniquement jusqu'à `int(math.sqrt(candidate_number)) + 1` (gain de performance majeur).
- Exclure `1` et ajouter `2` explicitement dans les résultats du rang 0.
- Utiliser `prime.py` (sans LED) pour tout benchmark de performance sur le cluster.

---

## 3. Exécution de `prime.py` sur le cluster via SLURM
Pour exécuter `prime.py` sur **2 nœuds Raspberry Pi 5** (8 cœurs au total) avec `end_number = 50000`, notre serveur Flask génère le script `sbatch` suivant dans `/home/groupe3/scripts/` :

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

*Résultat attendu dans `mpi_prime.out` :*
```text
Find all primes up to: 50000
Nodes: 8
Time elasped: <temps> seconds
Primes discovered: 5133
```
