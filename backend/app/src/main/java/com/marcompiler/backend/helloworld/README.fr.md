# Backend - App - Main - Java - HelloWorld

## Description

Le classique **["Hello world"](https://fr.wikipedia.org/wiki/Hello_world)**.
*Il fallait évidemment qu'il soit présent dans un projet de prise en main tel que celui-ci*.

Ce répertoire permet de **rapidement prendre en main les différents concepts** fréquemment manipulés au sein d'une API où chacun a un rôle qui lui est propre :

- Les **entités avec [`HelloWorld.java`](./HelloWorld.java)**. Elles représentent les **structures de données**.
- Les **controllers avec [`HelloWorldController.java`](./HelloWorldController.java)**. Ils exposent les **points d'entrée HTTP (endpoints)** qui permettent d'accéder aux fonctionnalités de l'application depuis l'extérieur (ex: navigateur, autre service).
- Les **services avec [`HelloWorldService.java`](./HelloWorldService.java)**. Ils contiennent la **logique métier**, les vérifications et les traitements des données avant leur persistance (*via les repositories*) ou après leur récupération.
- Les **repositories avec [`HelloWorldRepository.java`](./HelloWorldRepository.java)**. C'est par eux que l'API doit passer pour **interagir directement avec la base de données**.
- Un **initialiseur de données [`HelloWorldDataInitializer.java`](./HelloWorldDataInitializer.java)**. On l'utilise généralement pour le premier démarrage de l'application afin que celle-ci puisse être **déployée avec des données** au sein de la base de données, celles **nécessaires** au bon fonctionnement et/ou à l'utilisation de base de l'application par les utilisateurs.

## Comment utiliser

Vous pouvez **vérifier** que les données sont initialisées par [`HelloWorldDataInitializer.java`](./HelloWorldDataInitializer.java) **lors du démarrage de l'API**.

**Une fois l'API démarrée**, il est possible de **manipuler/récupérer les [entités](./HelloWorld.java)** au travers du [controller](./HelloWorldController.java) qui va faire appel au [service](./HelloWorldService.java) qui lui-même appellera le [repository](./HelloWorldRepository.java) pour modifier/récupérer les données sauvegardées.

Pour ce faire, **authentifiez-vous au sein du SSO**, **récupérez le [Json Web Token (JWT)](https://fr.wikipedia.org/wiki/JSON_Web_Token)** et **passez-le avec votre requête** vers l'un des endpoints de l'API tels que, dans ce cas-ci :

```sh
http://localhost:8081/api/helloworld
```

Vous obtiendrez alors une **réponse HTTP 200 (OK) : "`Hello world`"**.
Celle-ci vous permet de savoir que **votre API est bien démarrée et est accessible au travers de l'authentification**.
