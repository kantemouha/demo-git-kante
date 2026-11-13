# Journal du TP 04

## Etape 3 - Prediction
13/11/2026 10:29:05 - Je prévois une avance rapide sans commit de fusion, car main est ancetre de feature-a.

* 1ee42d8 (HEAD -> main, feature-a) Ajoute une ligne sur feature-a
* 53188c3 Ajoute le fichier initial

## Etape 4 - Explication
Main ne contenait aucun nouveau commit depuis la feature-a. Git a simplement avancé main vers le commit de feature-a.

## Etape 6 - Parents du commit de fusion
Le commit de fusion possède deux parents, le dernier commit de main avant la fusion et le dernier commit de feature-b.

## Etape 7 - Graphe apres fusion
*   d6f32de (HEAD -> main) Fusionne feature-b dans main
|\  
| * c613c11 (feature-b) Ajoute une ligne sur feature-b
* | 98503ce Ajoute les notes sur main
|/  
* 1ee42d8 (feature-a) Ajoute une ligne sur feature-a
* 53188c3 Ajoute le fichier initial

## Etape 9 - Messages exacts de Git
```text
Auto-merging fichier.txt
CONFLICT (content): Merge conflict in fichier.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### Fichier en conflit avant resolution
```text
Projet de fusion
<<<<<<< HEAD
Version de main
=======
Version de feature-c
>>>>>>> feature-c
Fin du fichier
Ajout de feature-a
Ajout de feature-b
```

## Etape 10 - Resolution
Après correction manuelle du fichier, git add fichier.txt marque le conflit comme résolu. La commande git termine la fusion. Si on oublie git add, Git considère le fichier comme non résolu et refuse le commit.

## Etape 11 - Graphe final
Le commit bfe458c termine la fusion de feature-c. Ses parents sont c542d78 et e83abfd.
```text
*   bfe458c (HEAD -> main) R├®sous le conflit entre main et feature-c
|\  
| * e83abfd (feature-c) Modifie la version sur la feature-c
* | c542d78 Modifie la version sur main
|/  
*   d6f32de Fusionne feature-b dans main
|\  
| * c613c11 (feature-b) Ajoute une ligne sur feature-b
* | 98503ce Ajoute les notes sur main
|/  
* 1ee42d8 (feature-a) Ajoute une ligne sur feature-a
* 53188c3 Ajoute le fichier initial
```
