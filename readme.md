# Cours Complet : Manipulation des Chaînes de Caractères en C++

## 1. Les Caractères en C++

### Déclaration et Représentation
En C++, un caractère est stocké dans une variable de type `char` sur **1 octet (8 bits)**.

```cpp
char lettre = 'A';        // Caractère simple entre apostrophes
char chiffre = '7';
char special = '$';
```

### Table ASCII
Chaque caractère correspond à un code numérique selon la table ASCII :
- 'A' = 65, 'B' = 66, ...
- 'a' = 97, 'b' = 98, ...
- '0' = 48, '1' = 49, ...
- Espace = 32

## 2. Les Chaînes de Caractères Style C

### Définition
Une chaîne de caractères style C est un **tableau de char** terminé par le caractère **nul `'\0'** (valeur 0).

```cpp
// Différentes façons de déclarer des chaînes style C
char prenom[20] = "Jean";          // Tableau de 20 caractères
char nom[] = "Dupont";             // Taille automatique (7 caractères : 6 + '\0')
char message[] = {'B', 'o', 'n', 'j', 'o', 'u', 'r', '\0'};  // Manuellement
```

### Caractère Nul `'\0'`
- **Indique la fin** de la chaîne
- **Valeur numérique 0**
- **Nécessaire** pour toutes les fonctions de manipulation
- **Obligatoire** à la fin de chaque chaîne style C

## 3. Caractères d'Échappement

Les caractères d'échappement commencent par `\` et représentent des caractères spéciaux :

```cpp
char nouvelle_ligne = '\n';        // Retour à la ligne
char tabulation = '\t';            // Tabulation
char retour_arriere = '\b';        // Backspace
char double_quote = '\"';          // Guillemet
char simple_quote = '\'';          // Apostrophe
char anti_slash = '\\';            // Backslash
char caractere_nul = '\0';         // Caractère nul (fin de chaîne)
```

### Exemple d'utilisation :
```cpp
std::cout << "Bonjour\tMonde!\n";        // Affiche: Bonjour   Monde! (avec tabulation)
std::cout << "Chemin: C:\\Documents\\\n"; // Affiche: Chemin: C:\Documents\
```

## 4. Pointeurs et Chaînes de Caractères

### Pointeurs vers des chaînes
```cpp
char chaine[] = "Hello";
char *ptr = chaine;                // Pointeur vers le premier caractère

// Accès via pointeur
std::cout << "Premier caractère: " << *ptr << std::endl;      // 'H'
std::cout << "Deuxième caractère: " << *(ptr+1) << std::endl; // 'e'
```

### Parcours d'une chaîne avec pointeur
```cpp
char *parcours = "Bonjour";
while (*parcours != '\0') {
    std::cout << *parcours;
    parcours++;  // Avance au caractère suivant
}
std::cout << std::endl;
```

---

# Exercice : Réimplémentation des Fonctions de Manipulation Style C

## Partie 1 : Fonctions Fondamentales de Chaînes

### 1. `LongueurChaine` - Calcul de la longueur
```cpp
/**
 * Calcule la longueur d'une chaîne de caractères style C
 * @param chaine: Pointeur vers la chaîne à mesurer (ne sera pas modifié grâce à const)
 * @return: Le nombre de caractères avant le caractère nul '\0'
 */
size_t LongueurChaine(const char* chaine) {
    // Sauvegarde du pointeur initial vers le début de la chaîne
    // On stocke cette adresse pour pouvoir calculer la différence plus tard
    const char* debut = chaine;
    
    // Boucle qui parcourt la chaîne caractère par caractère
    // *chaine déréférence le pointeur pour obtenir le caractère pointé
    // La condition s'arrête quand on rencontre le caractère nul '\0' (fin de chaîne)
    while (*chaine != '\0') {
        // Incrémentation du pointeur : on le fait avancer d'une position en mémoire
        // chaine++ fait passer au caractère suivant dans la chaîne
        // En C++, l'arithmétique des pointeurs tient compte de la taille du type
        // donc chaine++ avance exactement de sizeof(char) = 1 octet
        chaine++;
    }
    
    // Calcul de la longueur par différence d'adresses mémoire
    // chaine pointe maintenant sur le '\0' à la fin de la chaîne
    // debut pointe toujours sur le premier caractère
    // La soustraction donne le nombre d'éléments (char) entre les deux adresses
    // C'est exactement la longueur de la chaîne sans compter le '\0'

    // Exemple concret avec la chaîne "Hello" :
    // Mémoire : [H][e][l][l][o][\0]
    //            ↑           ↑
    //          debut       chaine (après boucle)
          
    // Distance : chaine - debut = 5 (longueur de "Hello")
    return chaine - debut;
}
```

### 2. `CopierChaine` - Copie une chaîne
```cpp
/**
 * Copie une chaîne source dans une destination
 * @param destination: Pointeur vers la zone de destination
 * @param source: Pointeur vers la chaîne source (constante)
 * 
 * Copie tous les caractères de source vers destination
 * Ajoute automatiquement le '\0' à la fin
 * Suppose que destination a assez d'espace
 * Gère le chevauchement des zones mémoire
 */
void CopierChaine(char* destination, const char* source) {
    // À implémenter :
    // 1. Tant que le caractère source n'est pas '\0'
    // 2. Copier le caractère source vers destination
    // 3. Avancer les deux pointeurs
    // 4. Ajouter '\0' à la fin de destination
}
```

### 3. `ConcatenerChaines` - Concaténation
```cpp
/**
 * Concatène deux chaînes : ajoute source à la fin de destination
 * @param destination: Chaîne à laquelle on ajoute (sera modifiée)
 * @param source: Chaîne à ajouter (constante)
 * 
 * Trouve d'abord la fin de destination
 * Puis copie source à la suite
 * Ajoute le '\0' final
 * Suppose que destination a assez d'espace
 */
void ConcatenerChaines(char* destination, const char* source) {
    // À implémenter :
    // 1. Trouver la position du '\0' dans destination
    // 2. À partir de cette position, copier source
    // 3. S'arrêter au '\0' de source et l'ajouter
}
```

## Partie 2 : Fonctions de Recherche

### 4. `TrouverCaractere` - Recherche linéaire
```cpp
/**
 * Recherche la première occurrence d'un caractère dans une chaîne
 * @param chaine: Chaîne dans laquelle chercher (constante)
 * @param caractere: Caractère à rechercher
 * @return: Pointeur vers la première occurrence, ou nullptr si non trouvé
 * 
 * Parcourt la chaîne jusqu'à trouver le caractère ou atteindre '\0'
 * Utilise l'arithmétique des pointeurs pour le parcours
 * Retourne nullptr si le caractère n'est pas trouvé
 */
char* TrouverCaractere(const char* chaine, char caractere) {
    // À implémenter :
    // 1. Tant que le caractère actuel n'est pas '\0'
    // 2. Si le caractère actuel correspond à celui recherché
    // 3. Retourner le pointeur vers cette position
    // 4. Si non trouvé, retourner NULL
    return nullptr;
}
```

### 5. `CompterOccurrences` - Comptage
```cpp
/**
 * Compte le nombre d'occurrences d'un caractère dans une chaîne
 * @param chaine: Chaîne à analyser (constante)
 * @param caractere: Caractère à compter
 * @return: Nombre d'occurrences trouvées (size_t)
 * 
 * Parcourt toute la chaîne et incrémente un compteur à chaque match
 * Continue jusqu'au caractère nul
 * Compte toutes les occurrences, pas seulement la première
 */
size_t CompterOccurrences(const char* chaine, char caractere) {
    // À implémenter :
    // 1. Initialiser un compteur à 0
    // 2. Pour chaque caractère jusqu'au '\0'
    // 3. Si caractère correspond, incrémenter compteur
    // 4. Retourner le compteur final
    return 0;
}
```

## Partie 3 : Fonctions de Manipulation Mémoire

### 6. `CopierMemoire` - Copie de blocs
```cpp
/**
 * Copie un bloc mémoire d'une zone à une autre
 * @param destination: Pointeur vers la zone de destination
 * @param source: Pointeur vers la zone source (constante)
 * @param taille: Nombre d'octets à copier
 * 
 * Utilise des pointeurs de type unsigned char* pour copier octet par octet
 * Gère la copie même si les zones se chevauchent
 * Plus sûr que CopierChaine car utilise une taille explicite
 */
void CopierMemoire(void* destination, const void* source, size_t taille) {
    // À implémenter :
    // 1. Convertir les pointeurs en unsigned char*
    // 2. Pour chaque octet de 0 à taille-1
    // 3. Copier l'octet source vers destination
    // 4. Avancer les deux pointeurs
}
```

### 7. `InitialiserMemoire` - Remplissage
```cpp
/**
 * Remplit une zone mémoire avec une valeur spécifique
 * @param zone: Pointeur vers la zone à initialiser
 * @param valeur: Valeur à écrire dans chaque octet
 * @param taille: Nombre d'octets à initialiser
 * 
 * Parcourt la zone octet par octet et écrit la valeur
 * Utile pour initialiser des tableaux ou structures
 * Peut être utilisé pour mettre des zéros ou d'autres valeurs
 */
void InitialiserMemoire(void* zone, unsigned char valeur, size_t taille) {
    // À implémenter :
    // 1. Convertir zone en unsigned char*
    // 2. Pour chaque octet de 0 à taille-1
    // 3. Écrire la valeur dans l'octet
    // 4. Avancer le pointeur
}
```

## Partie 4 : Fonctions Avancées

### 8. `ExtraireSousChaine` - Extraction
```cpp
/**
 * Extrait une portion d'une chaîne
 * @param destination: Buffer où stocker la sous-chaîne
 * @param source: Chaîne source (constante)
 * @param debut: Indice de départ de l'extraction
 * @param longueur: Nombre de caractères à extraire
 * 
 * Vérifie que debut et longueur sont valides
 * Copie les caractères de [debut] à [debut+longueur-1]
 * Ajoute toujours le '\0' final
 * Tronque si on dépasse la fin de la source
 */
void ExtraireSousChaine(char* destination, const char* source, 
                       size_t debut, size_t longueur) {
    // À implémenter :
    // 1. Vérifier que debut est dans les limites de source
    // 2. Pour chaque caractère de 0 à longueur-1
    // 3. Copier source[debut+i] vers destination[i]
    // 4. S'arrêter si on rencontre '\0' dans source
    // 5. Ajouter '\0' à la fin de destination
}
```

### 9. `DiviserChaine` - Découpage
```cpp
/**
 * Divise une chaîne en sous-chaînes selon un séparateur
 * @param chaine: Chaîne à diviser (constante)
 * @param separateur: Caractère séparateur
 * @param resultat: Tableau 2D pour stocker les résultats
 * @param max_resultats: Taille maximale du tableau résultat
 * @return: Nombre de sous-chaînes extraites
 * 
 * Parcourt la chaîne et découpe à chaque séparateur
 * Ignore les séparateurs consécutifs
 * Stocke chaque partie dans le tableau résultat
 * Retourne le nombre réel de sous-chaînes trouvées
 */
size_t DiviserChaine(const char* chaine, char separateur, 
                    char resultat[][100], size_t max_resultats) {
    // À implémenter :
    // 1. Initialiser compteur_resultats = 0, index_courant = 0
    // 2. Pour chaque caractère de chaine jusqu'au '\0'
    // 3. Si caractère = séparateur OU fin de chaîne
    // 4.   Copier la sous-chaîne dans resultat[compteur_resultats]
    // 5.   Incrémenter compteur_resultats
    // 6.   Réinitialiser index_courant
    // 7. Sinon ajouter le caractère à la sous-chaîne courante
    // 8. Retourner compteur_resultats
    return 0;
}
```

## Partie 5 : Fonctions Supplémentaires

### 10. `ComparerChaines` - Comparaison lexicographique
```cpp
/**
 * Compare deux chaînes de caractères lexicographiquement
 * @param chaine1: Première chaîne à comparer (constante)
 * @param chaine2: Deuxième chaîne à comparer (constante)
 * @return: 
 *   - 0 si les chaînes sont identiques
 *   - <0 si chaine1 < chaine2 (dans l'ordre alphabétique)
 *   - >0 si chaine1 > chaine2 (dans l'ordre alphabétique)
 * 
 * Compare caractère par caractère jusqu'à trouver une différence
 * ou atteindre la fin d'une des chaînes
 * La comparaison est sensible à la casse
 */
int ComparerChaines(const char* chaine1, const char* chaine2) {
    // À implémenter :
    // 1. Tant que chaine1 et chaine1 ne sont pas '\0'
    // 2. Si les caractères courants sont différents
    // 3. Retourner la différence (chaine1 - chaine2)
    // 4. Si fin des deux chaînes, retourner 0
    // 5. Sinon retourner la différence de longueur
    return 0;
}
```

### 11. `ConvertirMinuscules` - Conversion en minuscules
```cpp
/**
 * Convertit une chaîne en minuscules (modifie la chaîne originale)
 * @param chaine: Chaîne à convertir (sera modifiée)
 * 
 * Parcourt la chaîne et convertit chaque majuscule en minuscule
 * Utilise la table ASCII : 'A'=65, 'a'=97 (différence de 32)
 * Laisse les caractères non-alphabétiques inchangés
 */
void ConvertirMinuscules(char* chaine) {
    // À implémenter :
    // 1. Pour chaque caractère jusqu'au '\0'
    // 2. Si le caractère est entre 'A' et 'Z'
    // 3. Ajouter 32 pour le convertir en minuscule
    // 4. Sinon le laisser inchangé
}
```

### 12. `EstChaineNumerique` - Vérification numérique
```cpp
/**
 * Vérifie si une chaîne représente un nombre entier
 * @param chaine: Chaîne à vérifier (constante)
 * @return: true si la chaîne est numérique, false sinon
 * 
 * Vérifie que chaque caractère est un chiffre ('0' à '9')
 * Accepte également un signe '-' au début
 * Rejette les nombres à virgule et autres caractères
 */
bool EstChaineNumerique(const char* chaine) {
    // À implémenter :
    // 1. Si premier caractère est '-', avancer d'une position
    // 2. Pour chaque caractère jusqu'au '\0'
    // 3. Si caractère n'est pas entre '0' et '9', retourner 0
    // 4. Si tous les caractères sont valides, retourner 1
    return false;
}
```

## Programme Principal de Test Complet

```cpp
#include <iostream>

// Prototypes des fonctions
size_t LongueurChaine(const char* chaine);
void CopierChaine(char* destination, const char* source);
void ConcatenerChaines(char* destination, const char* source);
char* TrouverCaractere(const char* chaine, char caractere);
size_t CompterOccurrences(const char* chaine, char caractere);
void CopierMemoire(void* destination, const void* source, size_t taille);
void InitialiserMemoire(void* zone, unsigned char valeur, size_t taille);
void ExtraireSousChaine(char* destination, const char* source, 
                       size_t debut, size_t longueur);
size_t DiviserChaine(const char* chaine, char separateur, 
                    char resultat[][100], size_t max_resultats);
int ComparerChaines(const char* chaine1, const char* chaine2);
void ConvertirMinuscules(char* chaine);
bool EstChaineNumerique(const char* chaine);

int main() {
    std::cout << "=== TEST DES FONCTIONS DE MANIPULATION DE CHAINES STYLE C ===" << std::endl;
    std::cout << "Compilé avec C++ et CLang++" << std::endl << std::endl;
    
    // Test 1: Longueur de chaîne
    char message[] = "Bonjour le monde";
    std::cout << "1. Longueur de '" << message << "': " << LongueurChaine(message) << std::endl;
    
    // Test 2: Copie de chaîne
    char copie[50];
    CopierChaine(copie, message);
    std::cout << "2. Copie: '" << copie << "'" << std::endl;
    
    // Test 3: Concaténation
    char salutation[100] = "Hello ";
    ConcatenerChaines(salutation, "World!");
    std::cout << "3. Concaténation: '" << salutation << "'" << std::endl;
    
    // Test 4: Recherche de caractère
    char* position = TrouverCaractere(message, 'j');
    if (position != nullptr) {
        std::cout << "4. Caractère 'j' trouvé à la position: " << (position - message) << std::endl;
    } else {
        std::cout << "4. Caractère 'j' non trouvé" << std::endl;
    }
    
    // Test 5: Comptage d'occurrences
    std::cout << "5. Occurrences de 'o' dans '" << message << "': " 
              << CompterOccurrences(message, 'o') << std::endl;
    
    // Test 6: Extraction de sous-chaîne
    char sous_chaine[20];
    ExtraireSousChaine(sous_chaine, message, 3, 5);
    std::cout << "6. Sous-chaîne (pos 3, longueur 5): '" << sous_chaine << "'" << std::endl;
    
    // Test 7: Division de chaîne
    char phrase[] = "pomme,orange,banane,kiwi";
    char fruits[10][100];
    size_t nb_fruits = DiviserChaine(phrase, ',', fruits, 10);
    
    std::cout << "7. Division de '" << phrase << "':" << std::endl;
    for (size_t i = 0; i < nb_fruits; i++) {
        std::cout << "   [" << i << "] " << fruits[i] << std::endl;
    }
    
    // Test 8: Fonctions mémoire
    char zone1[10] = "ABCDEFGHI";
    char zone2[10];
    CopierMemoire(zone2, zone1, 5);
    zone2[5] = '\0';
    std::cout << "8. Copie mémoire (5 octets): '" << zone2 << "'" << std::endl;
    
    char zone3[10];
    InitialiserMemoire(zone3, 'X', 5);
    zone3[5] = '\0';
    std::cout << "9. Initialisation mémoire: '" << zone3 << "'" << std::endl;
    
    // Test 10: Comparaison de chaînes
    char chaineA[] = "apple";
    char chaineB[] = "banana";
    int resultat_comparaison = ComparerChaines(chaineA, chaineB);
    std::cout << "10. Comparaison '" << chaineA << "' vs '" << chaineB << "': " 
              << resultat_comparaison << std::endl;
    
    // Test 11: Conversion minuscules
    char mixte[] = "Hello World!";
    std::cout << "11. Avant conversion: '" << mixte << "'" << std::endl;
    ConvertirMinuscules(mixte);
    std::cout << "    Après conversion: '" << mixte << "'" << std::endl;
    
    // Test 12: Vérification numérique
    char numerique[] = "12345";
    char non_numerique[] = "12a45";
    std::cout << "12. '" << numerique << "' est numérique: " 
              << (EstChaineNumerique(numerique) ? "OUI" : "NON") << std::endl;
    std::cout << "    '" << non_numerique << "' est numérique: " 
              << (EstChaineNumerique(non_numerique) ? "OUI" : "NON") << std::endl;
    
    return 0;
}

// ajouter les code a implementer ci dessous
```

## Compilation avec CLang++

### Commandes de compilation

#### 1. Compilation de base
```bash
clang++ -o manipulation_chaines main.cpp
```

#### 2. Compilation avec tous les warnings
```bash
clang++ -Wall -Wextra -Wpedantic -o manipulation_chaines main.cpp
```

#### 3. Compilation avec debug symbols
```bash
clang++ -g -o manipulation_chaines main.cpp
```

#### 4. Compilation avec optimisations
```bash
clang++ -O2 -o manipulation_chaines main.cpp
```

#### 5. Compilation avec standard C++ moderne
```bash
clang++ -std=c++17 -o manipulation_chaines main.cpp
```

### Makefile pour le projet
```makefile
# Compilateur
CXX = clang++

# Options de compilation
CXXFLAGS = -Wall -Wextra -Wpedantic -std=c++17 -g

# Nom de l'exécutable
TARGET = manipulation_chaines

# Fichiers source
SOURCES = main.cpp

# Règle par défaut
all: $(TARGET)

$(TARGET): $(SOURCES)
	$(CXX) $(CXXFLAGS) -o $(TARGET) $(SOURCES)

# Nettoyage
clean:
	rm -f $(TARGET)

# Réinstallation
rebuild: clean all

# Exécution
run: $(TARGET)
	./$(TARGET)

# Débogage
debug: $(TARGET)
	lldb ./$(TARGET)

.PHONY: all clean rebuild run debug
```

### Commandes pratiques

```bash
# Compilation simple
clang++ main.cpp -o programme

# Compilation avec tous les warnings
clang++ -Wall -Wextra -Wpedantic main.cpp -o programme

# Compilation recommandée pour ce projet
clang++ -Wall -Wextra -Wpedantic -std=c++17 -g -o manipulation_chaines main.cpp

# Exécution
./manipulation_chaines

# Vérification de la version
clang++ --version

# Débogage avec LLDB
lldb ./manipulation_chaines
```

## Conseils d'Implémentation et Bonnes Pratiques

1. **Toujours terminer les chaînes** avec `'\0'`
2. **Vérifier les limites** des tableaux pour éviter les débordements
3. **Utiliser `const`** pour les paramètres qui ne sont pas modifiés
4. **Tester tous les cas particuliers** : chaînes vides, valeurs nulles, etc.
5. **Utiliser `nullptr`** au lieu de `NULL` en C++ moderne

Cet exercice complet permet de comprendre les bases de la manipulation mémoire et des chaînes style C tout en utilisant la puissance et la sécurité du C++ moderne !