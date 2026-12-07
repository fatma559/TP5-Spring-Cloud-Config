# TP5 Spring Cloud : configuration centralisée de la Calculatrice

Matière : Architecture MicroServices, MPSRCC1, FSS, Fatma Cherif

## Description
Ce TP ajoute à l'architecture du TP4 un serveur de configuration **config-service** (Spring Cloud Config)
qui lit les propriétés dans un dépôt Git (`calculatrice-config-repo`) et les sert aux microservices au démarrage.
- Les réglages Eureka communs sont écrits une seule fois (`application.properties` du dépôt).
- `calcul-service` lit `calcul.max-operande` (`@Value` + `@RefreshScope`) et refuse les opérandes hors limite.
- `historique-service` lit `historique.*` (`@ConfigurationProperties`) et refuse (409) les opérations au-delà de la limite.
- Les profils `dev` et `prod` donnent des limites différentes à la même application.
- `POST /actuator/refresh` recharge la configuration sans redémarrage.
- La passerelle utilise des routes dynamiques (`/<nom-du-service>/**`).

## Modules
| Module | Port | Rôle |
|---|---|---|
| eureka-service | 8761 | Annuaire |
| config-service | 9999 | Serveur de configuration (lit le dépôt Git) |
| calcul-service | 8081 / 8083 | Calculs, client de config |
| historique-service | 8082 | Historique, client de config |
| gateway-service | 8888 | Passerelle |

Ordre de lancement : eureka → config-service → calcul-service (8081, 8083) → historique-service → gateway-service.

## Lancement
1. Dézipper `calculatrice-config-repo.zip` (avec son `.git`) dans un chemin sans espace ni accent.
2. Adapter `spring.cloud.config.server.git.uri` dans `config-service/src/main/resources/application.properties`.
3. Ouvrir le `pom.xml` racine dans IntelliJ et lancer les 5 applications dans l'ordre.
4. Profils : `--spring.profiles.active=dev` (8081) et `--server.port=8083 --spring.profiles.active=prod` (8083).

## Captures
**1. Serveur de configuration, profil dev**
![config-server](captures/01-config-server.png)

**2. Rechargement de la configuration sans redémarrage**
Avant la modification dans Git (`calcul.max-operande=1000`) :
![avant](captures/02a-avant-refresh.png)

Après le commit dans le dépôt de configuration et `POST /actuator/refresh` (`calcul.max-operande=2000`), sans redémarrer calcul-service :
![apres](captures/02b-apres-refresh.png)

**3. Architecture complète dans l'annuaire Eureka**
![eureka](captures/eureka.png)


**Sortie de git log --oneline (calculatrice-config-repo)**

```
c2d7ff3 Nettoyage : le depot de configuration ne contient que les .properties
eb40ad5 Limite de calcul-service relevee a 2000
e7f4f15 Add files via upload
ef52f0f Update README.md
e147690 Update README.md
db6b29f Add files via upload
51362dc Create file
5ef656c Create README.md
9fe13b5 Configuration initiale de la calculatrice
```
