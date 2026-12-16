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

- Étape 7 — 13:44 — Je prévois une avance rapide, car j’ai ajouté un commit sur GitHub et je n’ai fait aucun nouveau commit sur mon PC depuis le dernier push.
PS C:\Users\USER\OneDrive\Documents\Esaip\IR4\merge-lab> git pull
remote: Enumerating objects: 5, done.
remote: Counting objects: 100% (5/5), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (3/3), 1.10 KiB | 40.00 KiB/s, done.
From https://github.com/kantemouha/demo-git-kante
   c959a71..e3e99cb  main       -> origin/main
Updating c959a71..e3e99cb
Fast-forward
 README.md | 1 +
 1 file changed, 1 insertion(+)

- Étape 8 — Je prévois que le nouveau commit sera visible sur origin/main. Ma branche locale main restera sur e3e99cb.
PS C:\Users\USER\OneDrive\Documents\Esaip\IR4\merge-lab> git log --oneline --all --graph --decorate
* 06c1db5 (origin/main, origin/HEAD) Update README with second modification note
* e3e99cb (HEAD -> main) Update README with modification note for TP 05Complète le README depuis GitHub
* c959a71 Ajoute le README
* 2c76267 Ajoute le journal du TP 04
*   bfe458c Résous le conflit entre main et feature-c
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

- Étape 13 — 14:08 — Je prévois un refus, car A connaît encore c9658c4 alors que GitHub a avancé jusqu’à e7f5010.
