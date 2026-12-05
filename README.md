*This project has been created as part of the 42 curriculum by hrhalmi.*

# 🖨️ ft_printf

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)
![School](https://img.shields.io/badge/42-Curriculum-black?style=for-the-badge)

## 📖 Description

**ft_printf** est un projet du cursus 42 dont l'objectif est de recoder la célèbre fonction `printf()` de la bibliothèque standard C (`libc`).

Ce projet permet d'apprendre à concevoir une architecture de code modulable et extensible, tout en découvrant le fonctionnement des **fonctions variadiques** en C (`va_list`, `va_start`, `va_arg`, `va_end`). Une fois validée, la bibliothèque produite (`libftprintf.a`) peut être intégrée directement à la `libft` pour être réutilisée dans l'ensemble des projets suivants.

### 🎯 Conversions supportées

Le prototype de la fonction est :
```c
int ft_printf(const char *format, ...);
```

La fonction reproduit le comportement original de `printf()` (sans la gestion du buffer interne) pour les spécificateurs de format suivants :

| Spécificateur | Type d'argument | Description |
| :--- | :--- | :--- |
| `%c` | `int` (`char`) | Affiche un seul caractère. |
| `%s` | `char *` | Affiche une chaîne de caractères (ou `(null)` si le pointeur est `NULL`). |
| `%p` | `void *` | Affiche l'adresse d'un pointeur au format hexadécimal précédé de `0x` (ou `(nil)` si `NULL`). |
| `%d` | `int` | Affiche un nombre décimal signé (base 10). |
| `%i` | `int` | Affiche un entier en base 10. |
| `%u` | `unsigned int` | Affiche un nombre décimal non signé (base 10). |
| `%x` | `unsigned int` | Affiche un nombre en hexadécimal (base 16) en minuscules (`0-9a-f`). |
| `%X` | `unsigned int` | Affiche un nombre en hexadécimal (base 16) en majuscules (`0-9A-F`). |
| `%%` | *Aucun* | Affiche le symbole pourcentage `%`. |

---

## ⚙️ Algorithme et Architecture des Données

### 1. Structure de données : `va_list` et parcours séquentiel
Pour gérer un nombre variable d'arguments dont les types ne sont connus qu'à l'exécution, l'algorithme s'appuie sur le type `va_list` de la bibliothèque `<stdarg.h>` :
* **`va_start`** initialise le pointeur d'arguments juste après le paramètre fixe `const char *format`.
* **`va_arg`** extrait dynamiquement chaque argument de la pile selon le type attendu par le spécificateur rencontré.
* **`va_end`** nettoie proprement la structure `va_list` avant le retour de la fonction.

Plutôt que d'allouer un buffer intermédiaire complexe (non requis par le sujet), chaque caractère et chaque conversion sont écrits directement sur la sortie standard (`fd = 1`) via l'appel système `write()`, tout en incrémentant un compteur d'octets (`int count`) retourné à la fin de l'exécution.

### 2. Algorithme de parsing et de dispatch
L'algorithme parcourt la chaîne `format` caractère par caractère en $O(n)$ :
1. **Caractère standard :** S'il ne s'agit pas d'un `%`, le caractère est écrit immédiatement et le compteur total est incrémenté de `1`.
2. **Détection d'un `%` :** Le curseur avance sur le caractère suivant (le spécificateur) et le transmet à une fonction de routage (*dispatcher*) qui appelle la routine de conversion dédiée.
3. **Conversions numériques (récursivité) :** Les conversions en base 10 (`%d`, `%i`, `%u`) et en base 16 (`%x`, `%X`, `%p`) utilisent des fonctions récursives de division euclidienne (`/ base` et `% base`) permettant d'afficher les chiffres du poids fort au poids faible sans allocation dynamique inutile (`malloc`), éliminant ainsi tout risque de fuite mémoire (*memory leak*).

```mermaid
flowchart TD
    Start(["ft_printf(format, ...)"]) --> Init["va_start(args, format)<br/>count = 0"]
    Init --> Loop{"Fin de format ?"}
    Loop -- Oui --> End["va_end(args)<br/>return count"]
    Loop -- Non --> Check{"Caractère == '%' ?"}
    Check -- Non --> WriteChar["write(1, &c, 1)<br/>count++"]
    WriteChar --> Loop
    Check -- Oui --> Dispatch["Lecture du spécificateur<br/>(c, s, p, d, i, u, x, X, %)"]
    Dispatch --> Convert["Extraction via va_arg()<br/>& écriture formatée"]
    Convert --> AddCount["count += caractères écrits"]
    AddCount --> Loop
```

---

## 🛠️ Instructions

### 1. Compilation
Le projet est compilé avec `cc` et les flags `-Wall -Wextra -Werror`, puis archivé via `ar` pour générer `libftprintf.a` à la racine du dépôt :

* **Compiler la bibliothèque :**
  ```bash
  make
  ```
* **Nettoyer les fichiers objets (`.o`) :**
  ```bash
  make clean
  ```
* **Nettoyer les fichiers objets et l'archive `libftprintf.a` :**
  ```bash
  make fclean
  ```
* **Recompiler entièrement le projet :**
  ```bash
  make re
  ```

### 2. Utilisation dans un projet C
Pour utiliser `ft_printf()` dans votre code, incluez le header `ft_printf.h` et liez l'archive `libftprintf.a` lors de la compilation :

```c
#include "ft_printf.h"

int main(void)
{
    int ret;

    ret = ft_printf("Projet : %s | Base 16 : %x | Pointeur : %p\n", "ft_printf", 42, &ret);
    ft_printf("Caractères imprimés : %d\n", ret);
    return (0);
}
```

```bash
cc -Wall -Wextra -Werror main.c libftprintf.a -o test_printf
./test_printf
```

---

## 📚 Resources

### 📖 Documentation & Références
* **Pages de manuel Linux (`man`) :** `man 3 printf`, `man 3 stdarg`, `man 2 write`.
* **Fonctionnement des fonctions variadiques en C :** Documentation sur la convention d'appel et l'accès aux arguments sur la pile via `<stdarg.h>`.
* **La Norme 42 :** Contraintes d'écriture et de découpage des fonctions en C.

### 🤖 Utilisation de l'IA
* **Compréhension des concepts :** Assimilation du fonctionnement interne des macros variadiques (`va_start`, `va_arg`, `va_copy`, `va_end`) et des promotions de types par défaut en C (ex. `char` promu en `int` dans `va_arg`).
* **Débogage et cas limites (*edge cases*) :** Vérification du comportement exact de la `libc` face aux cas particuliers (affichage de `NULL` pour `%s` et `%p`, gestion de `INT_MIN` et `ULONG_MAX` pour les pointeurs, chaînes vides ou `%` isolé en fin de chaîne).