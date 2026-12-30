# Analyse et documentation MPI : `cluster-prime`
Projet SAE S5 - Cluster Raspberry Pi (Groupe 3 - INFI3)

Pour cette SAE, les enseignants nous ont passé un petit projet Python de référence (`cluster-prime`, tiré du tutoriel *MagPi #87*) afin de tester MPI sur nos 5 Raspberry Pi 5. Le but n'est pas juste de lancer le script, mais de comprendre comment il répartit les calculs entre les nœuds, comment il gère la mémoire et le réseau, et où se situent ses limites.

On y trouve deux scripts presque identiques : `prime.py`, qui fait uniquement le calcul des nombres premiers jusqu'à une borne donnée, et `prime-blinkt.py`, qui ajoute l'affichage en direct sur un bandeau LED *Pimoroni Blinkt!*.


## 1. Point d'entrée et logique globale

Le script se lance en ligne de commande avec la borne supérieure de recherche (`end_number`, notée $N$) passée via `sys.argv[1]`. Pas d'interface ni de fichier de config : chaque processus lit directement ce paramètre et cherche les nombres premiers par divisions successives dans l'intervalle $[1, N[$.

On voit tout de suite que l'algorithme est volontairement basique. Pour tester un nombre, la boucle interne essaie de le diviser par tous les entiers de `2` jusqu'à `candidate_number - 1`. Une fois le travail terminé, seul le processus de rang `0` (le maître) affiche le bilan : la borne demandée, le nombre de processus utilisés, le temps total et le nombre de nombres premiers trouvés.


## 2. Structure du code et rôles des processus

Le script est purement procédural et suit un modèle SPMD (*Single Program, Multiple Data*) : tout le monde exécute exactement le même fichier en parallèle, et c'est l'identifiant unique du processus (`my_rank = comm.Get_rank()`) qui dicte sa part de travail.

Concrètement :
- Tous les processus (de `0` à `cluster_size - 1`) calculent sur leur propre série de nombres.
- Le processus `0` récupère en plus les listes de tous les autres à la fin, les fusionne, les trie et mesure le temps total.

Sur `prime-blinkt.py`, la fonction `set_blinkt(val)` convertit simplement chaque chiffre du nombre testé en une couleur sur les LED du Raspberry Pi.


## 3. Stratégie de parallélisation et répartition de la charge

Ce qui est bien pensé dans ce script, c'est la façon dont il découpe le travail. S'il avait coupé `[1, N]` en gros blocs qui se suivent, le dernier nœud aurait récupéré tous les plus grands nombres (beaucoup plus longs à tester) pendant que le premier aurait fini très tôt. À la place, il utilise une distribution cyclique entrelacée sur les nombres impairs :

```python
start_number = (my_rank * 2) + 1
for candidate_number in range(start_number, end_number, cluster_size * 2):
```

Avec 4 processus (`cluster_size = 4`), le pas est de `8`. Le rang 0 teste `1, 9, 17, 25…`, le rang 1 teste `3, 11, 19, 27…`, le rang 2 teste `5, 13, 21, 29…` et le rang 3 teste `7, 15, 23, 31…`. Ça mélange naturellement petits et grands nombres sur chaque cœur, donc tout le monde termine à peu près en même temps sans avoir besoin de répartiteur dynamique.

On est sur une granularité grossière : chaque processus déroule toute sa boucle dans son coin du début à la fin, sans jamais s'arrêter pour échanger avec les autres.


## 4. Mémoire distribuée et communications

Comme on est en MPI (mémoire distribuée) et pas en threads Java (mémoire partagée), chaque processus garde sa propre liste locale `primes = []`. Aucune variable n'est partagée pendant la boucle : pas de risque de *race condition*, pas besoin de verrous (`Lock` ou `AtomicInteger`) qui viendraient ralentir le calcul.

Toute la communication réseau tient en une seule ligne à la toute fin :

```python
results = comm.gather(primes, root=0)
```

Cet appel est bloquant et synchronise tout le monde : le processus `0` attend proprement que chaque nœud ait fini et renvoyé sa liste avant de stopper le chrono et d'afficher le résultat. Pas de boucle d'attente active qui fait tourner le CPU pour rien.


## 5. Analyse critique : performances, bugs et scalabilité

Le gros point fort de `prime.py`, c'est qu'il ne sature pas le réseau. Avec un seul `gather` final pour des millions de divisions locales, le temps de transfert Ethernet entre les Raspberry Pi 5 est négligeable dès que `N` est assez grand. La scalabilité forte est donc bonne : à `N` fixe, doubler le nombre de cœurs divise presque le temps par deux. En revanche, si `N` est trop petit, le temps de démarrage d'OpenMPI finit par dépasser la durée du calcul.

Sur la scalabilité faible (quand on augmente `N` en même temps que le nombre de cœurs), ça se dégrade plus vite à cause de l'algorithme : comme la boucle interne va jusqu'à `candidate_number - 1` au lieu de s'arrêter à $\sqrt{\text{candidate\_number}}$, doubler `N` multiplie environ la charge totale par quatre.

En relisant le code, on repère aussi quelques défauts à garder en tête :
- **Bug mathématique sur `1` et `2` :** la boucle démarre à `1`, et comme `range(2, 1)` est vide, le script ajoute `1` comme s'il était premier. À l'inverse, comme on saute les nombres pairs, `2` n'est jamais testé et manque à l'appel.
- **Lenteur des LED dans `prime-blinkt.py` :** appeler `set_blinkt()` à chaque tour fait des accès GPIO très lents. C'est pratique pour montrer visuellement que les cartes tournent en parallèle, mais à éviter totalement pour des tests de performance.
- **Pas de vérification d'argument :** si on oublie de passer `N` au lancement, le script plante directement sur une `IndexError` (`sys.argv[1]`).

Pour corriger et accélérer le code sans le compliquer, il suffirait de stopper la boucle interne à `int(math.sqrt(candidate_number)) + 1`, de commencer les tests à `3` en rajoutant `2` côté rang 0, et de ne lancer que `prime.py` pour nos mesures.


## 6. Lancement sur notre cluster via SLURM

Pour l'intégrer dans notre plateforme sans que les chercheurs aient à se connecter en SSH, le serveur Flask génère un script `sbatch` dans `/home/groupe3/scripts/`. Voici ce que ça donne pour `N = 50 000` sur 2 Raspberry Pi 5 (8 cœurs au total) :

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

Une fois le job terminé, le site récupère `mpi_prime.out` pour afficher le résultat, et `mpi_prime.err` s'il y a eu un problème.
