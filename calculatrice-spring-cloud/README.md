# TP5 Spring Cloud : configuration centralisée de la Calculatrice (Spring Cloud Config)

Matière : Architecture MicroServices, MPSRCC1, FSS

## Description
Au TP4, chaque microservice embarquait son `application.properties` (réglages Eureka recopiés trois fois,
valeurs figées dans le `.jar`). Ce TP ajoute un serveur de configuration, **config-service** (Spring Cloud
Config Server), qui lit les propriétés dans un dépôt Git (`calculatrice-config-repo`) et les sert aux
microservices au démarrage. Les réglages communs sont écrits une seule fois, les profils `dev` / `prod`
changent la limite des opérandes et la taille de l'historique, et `POST /actuator/refresh` recharge la
configuration sans redémarrage.

## Modules
| Module | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire (inchangé) |
| config-service | 9999 | **Nouveau** : serveur de configuration, lit le dépôt Git |
| calcul-service | 8081 et 8083 | Client de config ; `calcul.max-operande` (`@Value` + `@RefreshScope`), `GET /calcul/config` |
| historique-service | 8082 | Client de config ; `historique.*` (`@ConfigurationProperties`), `GET /operations/config` |
| gateway-service | 8888 | Passerelle, routes dynamiques `/<nom-du-service>/**` |

Ordre de lancement : eureka → config-service → calcul (8081, puis 8083) → historique → gateway.

## Mise en route
1. Placer le dossier `calculatrice-config-repo` dans un chemin **sans espace ni accent** (ex. `C:/dev/`).
2. Dans `config-service/src/main/resources/application.properties`, adapter la ligne
   `spring.cloud.config.server.git.uri` (ex. `file:///C:/dev/calculatrice-config-repo`).
3. Ouvrir le `pom.xml` racine dans IntelliJ (Open as Project), puis lancer les 5 applications dans l'ordre ci-dessus.
4. Seconde instance de calcul-service : copier la configuration d'exécution, arguments `--server.port=8083`.
   Profils (partie F) : `--spring.profiles.active=dev` (8081, historique) et `--server.port=8083 --spring.profiles.active=prod`.
5. Si `mvn package` est lancé en ligne de commande : ajouter `-DskipTests` si besoin.

## Manipulations (dépôt `calculatrice-config-repo`)
- **E.1** : dans `calcul-service.properties`, mettre `calcul.max-operande=2000` et
  `calcul.message=Limite relevee a 2000 (modification E.1)`, puis
  `git add . && git commit -m "Limite de calcul-service relevee a 2000"`.
- **E.3** : dans `historique-service.properties`, mettre `historique.max-operations=2` et
  `historique.message=Limite abaissee a 2 (modification E.3)` ; dans `application.properties`,
  `calculatrice.equipe=Equipe Calculatrice - FSS (modification E.3)`, puis
  `git add . && git commit -m "Limite d'historique-service abaissee a 2, nom d'equipe modifie"`.
- Après chaque commit : `POST /actuator/refresh` sur chaque instance concernée.
- Rendu : `git log --oneline` du dépôt de configuration (au moins 3 commits) et archive `.zip` du dossier avec son `.git`.

## Captures (résultats finaux)
1. Tableau de bord Eureka : CALCUL-SERVICE (2 instances), CONFIG-SERVICE, GATEWAY-SERVICE, HISTORIQUE-SERVICE.
2. `http://localhost:9999/calcul-service/dev` (trois sources de propriétés).
3. `POST /actuator/refresh` (E.2) et `GET /calcul/config` avant / après.
4. Deux réponses consécutives de `GET :8888/calcul-service/calcul/config` (profils dev et prod).
5. `git log --oneline` du dépôt de configuration.
