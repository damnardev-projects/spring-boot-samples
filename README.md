# Spring Boot Sample

Ce projet contient des exemples de code Spring Boot. Il utilise Gradle pour gérer le cycle de vie du projet et les dépendances.

## Structure du projet

Ci-dessous, vous trouverez des informations sur les fichiers et répertoires importants du projet.

Le fichier `settings.gradle` déclare les modules du projet.

Le fichier `build.gradle` configure SonarQube et l'agrégation des rapports JaCoCo.

Le fichier `gradle/libs.versions.toml` centralise les versions des dépendances et des plugins.

Le répertoire `buildSrc/` contient les plugins de convention partagés par les modules.

- `CommonConventionsPlugin` (alias `common-conventions`) : applique les conventions communes à tous les modules.
    - `PluginConventions` : configure les plugins communs à tous les modules. Le plugin `io.spring.dependency-management` est appliqué pour gérer les versions des dépendances Spring Boot.
    - `JavaConventions` : configure la version de Java à utiliser pour le projet. Cette version est récupérée dans l'entrée `java` de la section `[versions]` du fichier `gradle/libs.versions.toml`.
    - `DependenciesConventions` : configure les contraintes de dépendances et les versions centralisées. Les versions des dépendances sont récupérées dans le fichier `gradle/libs.versions.toml`.
    - `RepositoriesConventions` : configure le dépôt à utiliser pour résoudre les dépendances.
    - `JUnitConventions` : configure la plateforme de test JUnit.
- `LibraryConventionsPlugin` (alias `library-conventions`) : applique les conventions spécifiques aux modules de bibliothèque.
    - `java-library` : applique le plugin `java-library`. Cette convention permet d'avoir un module de type bibliothèque.
    - `common-conventions` : applique les conventions communes à tous les modules.
- `ApplicationConventionsPlugin` (alias `application-conventions`) : applique les conventions spécifiques aux modules exécutables.
    - `application` : applique le plugin `application`. Cette convention permet d'avoir un module exécutable.
    - `common-conventions` : applique les conventions communes à tous les modules.
    - `org.springframework.boot` : applique le plugin Spring Boot. Cette convention permet de configurer un module en tant qu'application Spring Boot.

Le répertoire `projects/` contient les exemples. Chaque exemple est un module Gradle indépendant, et possède son propre `README.md` avec une description de l'exemple et les commandes pour lancer le projet.

## Installation

Une fois le projet cloné, exécutez la commande `./gradlew build` pour télécharger les dépendances, compiler le projet et lancer les vérifications.

## Commandes utiles

- `./gradlew clean` : supprime les fichiers générés
- `./gradlew build` : compile le projet, exécute les tests et assemble les artefacts
- `./gradlew test` : exécute les tests unitaires
- `./gradlew aggregate` : génère le rapport de couverture agrégé JaCoCo dans `build/reports/jacoco/aggregate/`
- `./gradlew sonar` : envoie les données d'analyse et de couverture à SonarQube (nécessite les variables d'environnement `SONAR_URI` et `SONAR_TOKEN`)

## GitHub

Par défaut, le projet est configuré pour lancer Dependabot à 21 h afin de vérifier les mises à jour des dépendances Gradle et des GitHub Actions.

De plus, deux GitHub Actions sont configurées dans ce projet. La première, `compile-verify`, se lance à la création d'une pull request et lors des push sur la branche `develop`. La seconde, `sonar`, se lance après un push sur la branche `develop` afin d'analyser la qualité du code.

## SonarQube

Pour configurer SonarQube sur votre projet, vous devez éditer le fichier `build.gradle` et modifier la valeur de `sonar.projectKey`. Vous devez également ajouter dans GitHub une variable `SONAR_URI` contenant l'URL de votre serveur, ainsi qu'un secret `SONAR_TOKEN` contenant votre token.
