# Procédure : exporter les ACL d'un serveur avec PowerShell

Cette procédure explique **à quoi sert le script**, **comment le lancer**, et surtout **ce que fait chaque commande et chaque argument**.

---

## Sommaire

1. [À quoi sert ce script ?](#1-à-quoi-sert-ce-script-)
2. [Les notions à connaître](#2-les-notions-à-connaître)
3. [Le script complet](#3-le-script-complet)
4. [Le schéma du script](#4-le-schéma-du-script)
5. [Explication, bloc par bloc](#5-explication-bloc-par-bloc)
   - [Bloc 1 : les variables](#bloc-1--les-variables)
   - [Bloc 2 : lister les dossiers à analyser](#bloc-2--lister-les-dossiers-à-analyser)
   - [Bloc 3 : traiter les dossiers un par un](#bloc-3--traiter-les-dossiers-un-par-un)
   - [Bloc 4 : lire les permissions du dossier](#bloc-4--lire-les-permissions-du-dossier)
   - [Bloc 5 : fabriquer une ligne de résultat](#bloc-5--fabriquer-une-ligne-de-résultat)
   - [Bloc 6 : écrire le fichier CSV](#bloc-6--écrire-le-fichier-csv)
6. [Lancer le script, pas à pas](#6-lancer-le-script-pas-à-pas)
7. [Lire le résultat](#7-lire-le-résultat)
8. [Problèmes fréquents](#8-problèmes-fréquents)
9. [Résumé en une phrase](#9-résumé-en-une-phrase)

---

## 1. À quoi sert ce script ?

Il parcourt les dossiers d'un lecteur ou d'un partage (ici le disque `P:`) et **écrit dans un fichier CSV qui a accès à quoi**.

- Il **lit** seulement les permissions : il ne modifie **rien**.
- Il s'arrête à **3 niveaux de sous-dossiers** pour ne pas générer un fichier énorme.
- Le résultat s'ouvre dans Excel, où on peut filtrer et trier.

---

## 2. Les notions à connaître

| Terme | Signification | Exemple |
|---|---|---|
| **ACL** (*Access Control List*) | La liste des permissions d'un dossier. | Les droits du dossier `Compta` |
| **ACE** (*Access Control Entry*) | **Une ligne** de cette liste : un utilisateur ou groupe + un droit. | « Le groupe Compta peut modifier » |
| **Héritage** | Un dossier reprend les droits de son dossier parent. | `Compta\2026` hérite de `Compta` |
| **Pipeline** `\|` | Envoie le résultat d'une commande à la commande suivante. | `commande1 \| commande2` |

> **À retenir :** un dossier avec 4 ACE donnera **4 lignes** dans le CSV.

---

## 3. Le script complet

```powershell
$racine = "P:\"                    # dossier de départ à analyser
$sortie = "C:\Temp\acl_export.csv" # fichier CSV qui sera créé

# La racine + ses sous-dossiers sur 3 niveaux
$dossiers = @(Get-Item -Path $racine) +
            @(Get-ChildItem -Path $racine -Recurse -Depth 2 -Directory -ErrorAction SilentlyContinue)

$dossiers | ForEach-Object {
    $chemin = $_.FullName
    (Get-Acl -Path $chemin).Access | ForEach-Object {
        [PSCustomObject]@{
            Chemin   = $chemin
            Identite = $_.IdentityReference
            Droits   = $_.FileSystemRights
            Type     = $_.AccessControlType
            Herite   = $_.IsInherited
        }
    }
} | Export-Csv -Path $sortie -NoTypeInformation -Encoding UTF8 -Delimiter ";"
```

---

## 4. Le schéma du script

```
Liste des dossiers (racine + sous-dossiers)
        │
        ▼
Pour CHAQUE dossier  ──►  on lit son ACL  ──►  on obtient une liste d'ACE
                                                      │
                                                      ▼
                                       Pour CHAQUE ACE : on crée une ligne
                                       (Chemin, Identité, Droits, Type, Hérité)
                                                      │
                                                      ▼
                                          Toutes les lignes → fichier CSV
```

---

## 5. Explication, bloc par bloc

### Bloc 1 : les variables

```powershell
$racine = "P:\"
$sortie = "C:\Temp\acl_export.csv"
```

| Élément | Explication |
|---|---|
| `$racine` | Une **variable** (le `$` signale une variable). Elle contient le dossier de départ. Pour analyser un autre lecteur, change seulement cette ligne. |
| `$sortie` | Variable qui contient l'emplacement du fichier CSV à créer. |
| `=` | Range la valeur à droite dans la variable à gauche. |
| `"..."` | Les guillemets indiquent du **texte**. |
| `#` | Début d'un **commentaire** : PowerShell ignore la fin de la ligne. |

> **Attention :** le dossier `C:\Temp` doit **exister**, sinon l'export échouera. Pour le créer : `New-Item -ItemType Directory -Path C:\Temp -Force`

---

### Bloc 2 : lister les dossiers à analyser

```powershell
$dossiers = @(Get-Item -Path $racine) +
            @(Get-ChildItem -Path $racine -Recurse -Depth 2 -Directory -ErrorAction SilentlyContinue)
```

Cette instruction fabrique une **liste** (`$dossiers`) à partir de deux morceaux.

**Morceau 1 : la racine elle-même**

| Élément | Explication |
|---|---|
| `Get-Item` | Récupère **un seul élément** (ici le dossier `P:\`). |
| `-Path $racine` | Indique **quel** élément on veut : celui dont le chemin est dans `$racine`. |

> Sans ce morceau, l'ACL de `P:\` lui-même serait **oubliée** : `Get-ChildItem` ne liste que ce qu'il y a *dedans*.

**Morceau 2 : les sous-dossiers**

| Élément | Explication |
|---|---|
| `Get-ChildItem` | Liste le **contenu** d'un dossier (équivalent de `dir` ou `ls`). |
| `-Path $racine` | Le dossier à explorer. |
| `-Recurse` | Descend aussi **dans les sous-dossiers**. Sans lui, seul le premier niveau serait listé. |
| `-Depth 2` | **Limite** la descente à **3 niveaux** de sous-dossiers. Il s'utilise **avec** `-Recurse` (PowerShell 5.0 minimum). |
| `-Directory` | Ne garde que les **dossiers** (pas les fichiers). |
| `-ErrorAction SilentlyContinue` | Si une erreur survient (accès refusé, par exemple), **on la cache et on continue** au lieu d'arrêter le script. |

**Comment comprendre `-Depth`**

| Valeur | Niveaux de sous-dossiers analysés |
|---|---|
| `-Depth 0` | 1 niveau (juste dans la racine) |
| `-Depth 1` | 2 niveaux |
| `-Depth 2` | **3 niveaux** (valeur du script) |

**Pour assembler les deux morceaux**

| Élément | Explication |
|---|---|
| `@( ... )` | Force le résultat à être une **liste**, même s'il ne contient qu'un seul élément. |
| `+` | **Colle** les deux listes bout à bout. |
| Retour à la ligne après `+` | Permet de couper une longue ligne sans changer son sens. |

---

### Bloc 3 : traiter les dossiers un par un

```powershell
$dossiers | ForEach-Object {
    $chemin = $_.FullName
    ...
}
```

| Élément | Explication |
|---|---|
| `\|` (**pipeline**) | Envoie les dossiers, **un par un**, à la commande suivante. |
| `ForEach-Object { ... }` | Exécute le bloc `{ ... }` **pour chaque** élément reçu. |
| `$_` | Variable automatique : désigne **l'élément en cours** (ici, le dossier traité). |
| `.FullName` | Propriété du dossier : son **chemin complet** (ex. `P:\Compta\2026`). |
| `$chemin = ...` | On **mémorise** le chemin, car `$_` va changer de sens dans le bloc suivant. |

---

### Bloc 4 : lire les permissions du dossier

```powershell
(Get-Acl -Path $chemin).Access | ForEach-Object { ... }
```

| Élément | Explication |
|---|---|
| `Get-Acl` | **Lit l'ACL** (les permissions) d'un dossier ou d'un fichier. |
| `-Path $chemin` | Le dossier dont on veut lire les permissions. |
| `( ... )` | Les parenthèses exécutent **d'abord** `Get-Acl`, pour pouvoir lire une propriété de son résultat. |
| `.Access` | Propriété qui contient la **liste des ACE** (une par ligne de permission). |
| `\| ForEach-Object { ... }` | On traite chaque ACE **une par une**. |

> **Attention à `$_` :** dans ce deuxième `ForEach-Object`, `$_` désigne maintenant **l'ACE en cours**, et non plus le dossier. C'est pour cela qu'on a mis le chemin de côté dans `$chemin`.

---

### Bloc 5 : fabriquer une ligne de résultat

```powershell
[PSCustomObject]@{
    Chemin   = $chemin
    Identite = $_.IdentityReference
    Droits   = $_.FileSystemRights
    Type     = $_.AccessControlType
    Herite   = $_.IsInherited
}
```

| Élément | Explication |
|---|---|
| `[PSCustomObject]` | Crée un **objet personnalisé** : une ligne avec des colonnes qu'on a nommées nous-mêmes. |
| `@{ ... }` | Une **table** de paires `Nom = Valeur`. Chaque paire devient une **colonne**. |

**Les 5 colonnes**

| Colonne | D'où vient la valeur | Signification | Exemples |
|---|---|---|---|
| `Chemin` | `$chemin` | Le dossier concerné | `P:\Compta` |
| `Identite` | `.IdentityReference` | **Qui** : l'utilisateur ou le groupe | `BUILTIN\Administrateurs`, `DOMAD\Compta` |
| `Droits` | `.FileSystemRights` | **Quoi** : le niveau de droit | `FullControl`, `Modify`, `ReadAndExecute` |
| `Type` | `.AccessControlType` | **Autorisé ou refusé** | `Allow`, `Deny` |
| `Herite` | `.IsInherited` | Droit **hérité du parent** (`True`) ou posé **directement** (`False`) | `True` / `False` |

**Les niveaux de droits les plus courants**

| Valeur | En clair |
|---|---|
| `FullControl` | Contrôle total (lire, écrire, supprimer, changer les permissions) |
| `Modify` | Modifier (lire, écrire, supprimer) |
| `ReadAndExecute` | Lecture et exécution |
| `Write` | Écriture |

> Parfois, `Droits` affiche un **nombre** (par exemple `268435456`) au lieu d'un nom : c'est un droit « générique », fréquent sur les entrées comme `CREATOR OWNER`. Ce n'est pas une erreur.

---

### Bloc 6 : écrire le fichier CSV

```powershell
| Export-Csv -Path $sortie -NoTypeInformation -Encoding UTF8 -Delimiter ";"
```

| Élément | Explication |
|---|---|
| `Export-Csv` | **Écrit** les lignes reçues dans un fichier CSV. |
| `-Path $sortie` | L'emplacement du fichier à créer. |
| `-NoTypeInformation` | N'écrit **pas** la ligne technique `#TYPE ...` en haut du fichier (utile avec Windows PowerShell 5.1 ; inoffensif sur les versions récentes). |
| `-Encoding UTF8` | Garde correctement les **accents** (é, è, à). |
| `-Delimiter ";"` | Sépare les colonnes par un **point-virgule**. C'est ce qu'Excel en français attend. Avec la virgule, tout se retrouverait dans une seule colonne. |

> Ce `|` se trouve à la **fin du grand bloc** `$dossiers | ForEach-Object { ... }` : il envoie **toutes** les lignes créées à `Export-Csv`.

---

## 6. Lancer le script, pas à pas

1. **Connecte-toi au serveur** (ou ouvre une session dessus).
2. Clique-droit sur PowerShell, puis **Exécuter en tant qu'administrateur**.
3. Vérifie que `C:\Temp` existe :
   ```powershell
   New-Item -ItemType Directory -Path C:\Temp -Force
   ```
4. **Colle le script** dans la console et appuie sur Entrée.
5. Attends la fin : sur un gros volume, ça peut prendre plusieurs minutes (aucun message ne s'affiche tant que c'est en cours).
6. Ouvre `C:\Temp\acl_export.csv` avec Excel.

**Si tu l'enregistres dans un fichier `.ps1`** et que Windows refuse de l'exécuter, autorise-le pour la session en cours seulement :

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\export_acl.ps1
```

---

## 7. Lire le résultat

Exemple de contenu du CSV :

| Chemin | Identite | Droits | Type | Herite |
|---|---|---|---|---|
| P:\Compta | BUILTIN\Administrateurs | FullControl | Allow | False |
| P:\Compta | DOMAD\Compta | Modify | Allow | False |
| P:\Compta | DOMAD\Direction | ReadAndExecute | Allow | False |
| P:\Compta\2026 | DOMAD\Compta | Modify | Allow | True |

**Astuces dans Excel**
- Filtre sur `Herite = False` : tu vois uniquement les droits **posés explicitement** sur un dossier. Ce sont souvent les plus intéressants pour un audit.
- Filtre sur `Type = Deny` : tu repères les **refus**, qui sont rares et souvent à vérifier.
- Filtre sur une `Identite` : tu vois **tous les dossiers** auxquels un groupe a accès.

---

## 8. Problèmes fréquents

| Symptôme | Cause probable | Solution |
|---|---|---|
| « Chemin introuvable » sur `P:\` | `P:` est un **lecteur réseau** non visible dans la session administrateur | Utilise le chemin réseau complet (`\\NOM-SERVEUR\Partage`) dans `$racine`, ou lance PowerShell sans élévation |
| Le CSV n'est pas créé | Le dossier `C:\Temp` n'existe pas | Crée-le (voir l'étape 3) |
| Des dossiers manquent dans le CSV | Accès refusé, caché par `SilentlyContinue` | Lance PowerShell en **administrateur** |
| Le script ne s'arrête pas | Volume très gros | Réduis `-Depth` ou choisis un sous-dossier comme `$racine` |
| Tout est dans une seule colonne dans Excel | Mauvais séparateur | Garde `-Delimiter ";"` |
| Erreur sur `-Depth` | PowerShell **antérieur à 5.0** | Vérifie la version avec `$PSVersionTable.PSVersion` |
| Chemins très longs ignorés | Limite historique de 260 caractères | Exécute le script directement sur le serveur |

---

## 9. Résumé en une phrase

> Le script **liste les dossiers** (`Get-Item`, `Get-ChildItem`), **lit les permissions de chacun** (`Get-Acl`), **transforme chaque permission en une ligne** (`[PSCustomObject]`) et **écrit le tout dans un CSV** (`Export-Csv`).
