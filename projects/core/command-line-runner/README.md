# Spring Command Line Runner

Une application Spring Boot simple qui démarre le contexte et exécute un `CommandLineRunner` pour afficher des messages.

## Description

L'exemple montre comment exécuter du code au démarrage d'une application Spring Boot, une fois le contexte initialisé, grâce à l'interface [`CommandLineRunner`](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/CommandLineRunner.html).

## Les classes principales

La classe `Startup` est le point d'entrée de l'application. Elle est annotée avec [`@SpringBootApplication`](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/autoconfigure/SpringBootApplication.html) et sa méthode `main` démarre le contexte Spring Boot avec `SpringApplication.run(Startup.class, args)`.

La classe `HelloWorldRunner` est un composant Spring (`@Component`) qui implémente `CommandLineRunner`. Une fois le contexte démarré, sa méthode `run` est appelée. Elle écrit `Hello World` dans les logs, puis les arguments reçus, ou `No arguments provided` si aucun argument n'est fourni.

## Configuration

Le fichier `application.yml` désactive la bannière Spring Boot (`spring.main.banner-mode: off`) et le fichier `logback-spring.xml` configure le format des logs.

## Lancer l'application

```bash
# Lancer l'application
./gradlew :projects:core:command-line-runner:bootRun

# Lancer avec des arguments
./gradlew :projects:core:command-line-runner:bootRun --args="Foo Bar"
```
