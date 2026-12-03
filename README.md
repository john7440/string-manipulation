# Manipulation de chaînes en Java

Solutions de l’exercice 5 sur les chaînes de caractères. Les deux programmes s’exécutent en console, sans dépendance externe.

## Exercices

| Exercice | Programme |
|---|---|
| 5.1 à 5.3 | [TestString](src/fr/str/TestString.java) : concaténer, chercher `beau` sans tenir compte de la casse, puis le remplacer par un mot saisi |
| 5.4 et 5.5 | [Palindrome](src/fr/str/Palindrome.java) : vérifier une phrase après normalisation des accents, de la casse et suppression des espaces et de la ponctuation |

## Compiler et lancer

Depuis la racine du dépôt, avec un JDK :

```bash
javac -encoding UTF-8 -d out src/fr/str/TestString.java src/fr/str/Palindrome.java
java -cp out fr.str.TestString
java -cp out fr.str.Palindrome
```

Pour le second programme, essayez `Élu par cette crapule`.
