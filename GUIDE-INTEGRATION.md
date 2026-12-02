# Guide d'intégration du jar `partner-jar`

Ce guide s'adresse aux équipes partenaires de l'itération 3. Il explique comment importer le jar du contrat `/api/partner` dans votre projet, puis comment l'utiliser pour **exposer** vos produits et commandes, et pour **appeler** les autres boutiques.

---

## 1. Ce que contient le jar

| Élément | Emplacement | Rôle |
|---|---|---|
| DTO du contrat | `fr.uga.miage.partner.model` | Les objets échangés en JSON entre boutiques |
| Chemins de l'API | `fr.uga.miage.partner.PartnerApiPaths` | Les URL du contrat, en constantes |
| Contrat OpenAPI | `/contrat-partenaires.yaml` (ressource du classpath) | La référence : en cas de doute, c'est lui qui fait foi |

Le jar ne contient **que** le format des échanges. Chaque équipe garde son propre modèle, ses contrôleurs et son client HTTP.

### Les DTO

| DTO | Utilisé dans |
|---|---|
| `ProductDto` | Réponse de `GET /products` (une liste) |
| `OrderRequestDto` | Corps de `POST /orders` |
| `OrderLineRequestDto` | Une ligne de `OrderRequestDto.lines` |
| `DeliveryDto` | Adresse de livraison de `OrderRequestDto.delivery` |
| `OptionsDto` | Options de toute la commande (`express`) |
| `OrderDto` | Réponse de `POST /orders`, `GET /orders/{id}` et `POST /orders/{id}/cancel` |
| `OrderLineDto` | Une ligne de `OrderDto.lines` |
| `OrderStatusDto` | `VALIDATED`, `IN_PREPARATION`, `SHIPPED`, `DELIVERED`, `CANCELLED` |
| `CurrencyDto` | `EUR` |
| `ErrorDto` | Corps de toute réponse d'erreur : `{ "message": "..." }` |

### Les chemins

| Constante | Valeur |
|---|---|
| `PartnerApiPaths.BASE` | `/api/partner` |
| `PartnerApiPaths.PRODUCTS` | `/api/partner/products` |
| `PartnerApiPaths.ORDERS` | `/api/partner/orders` |
| `PartnerApiPaths.ORDER` | `/api/partner/orders/{id}` |
| `PartnerApiPaths.ORDER_CANCEL` | `/api/partner/orders/{id}/cancel` |

---

## 2. Prérequis

- **Java 21 ou plus.** Le jar est compilé en Java 21 : un projet en Java 17 refusera de le charger.
- **Jackson** et **`jakarta.annotation-api`** fournis par votre projet. Spring Boot 3 ou 4 les fournit déjà, il n'y a rien à ajouter.
- **Accès à Internet au moment du build**, y compris dans un build Docker, pour télécharger le jar.

---

## 3. Importer le jar

Le jar est publié sur **JitPack**, sans compte ni jeton.

### Maven

Dans le `pom.xml` (ou dans le `pom.xml` parent d'un projet multi-modules, les modules en héritent) :

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Puis dans `<dependencies>` du module qui déclare vos endpoints :

```xml
<dependency>
    <groupId>com.github.l3miage-kernoub</groupId>
    <artifactId>partner-jar</artifactId>
    <version>1.0.1</version>
</dependency>
```

### Gradle (Kotlin DSL)

```kotlin
repositories {
    mavenCentral()
    maven { url = uri("https://jitpack.io") }
}

dependencies {
    implementation("com.github.l3miage-kernoub:partner-jar:1.0.1")
}
```

### Vérifier l'import

- **IntelliJ** : *Reload All Maven Projects* (ou *Reload Gradle Project*). `partner-jar-1.0.1.jar` doit apparaître dans *External Libraries*.
- **Ligne de commande** :

  ```
  mvn dependency:tree -Dincludes=com.github.l3miage-kernoub
  ```

---

## 4. Exposer l'API (vous êtes le vendeur)

Les autres boutiques appellent **vos** routes sous `/api/partner`. Vous traduisez votre modèle vers les DTO du jar.

### Interface (Kotlin)

```kotlin
@RequestMapping(PartnerApiPaths.BASE)
interface PartnerEndpoints {

    @GetMapping("/products")
    fun getProducts(): List<ProductDto>

    @PostMapping("/orders")
    fun createOrder(@RequestBody request: OrderRequestDto): ResponseEntity<OrderDto>

    @GetMapping("/orders/{id}")
    fun getOrder(@PathVariable id: String): OrderDto

    @PostMapping("/orders/{id}/cancel")
    fun cancelOrder(@PathVariable id: String): OrderDto
}
```

### Contrôleur (Java)

```java
@RestController
@RequestMapping(PartnerApiPaths.BASE)
public class PartnerController {

    @GetMapping("/products")
    public List<ProductDto> getProducts() { ... }

    @PostMapping("/orders")
    public ResponseEntity<OrderDto> createOrder(@RequestBody OrderRequestDto request) { ... }

    @GetMapping("/orders/{id}")
    public OrderDto getOrder(@PathVariable String id) { ... }

    @PostMapping("/orders/{id}/cancel")
    public OrderDto cancelOrder(@PathVariable String id) { ... }
}
```

### Construire une réponse

Les DTO se construisent avec des méthodes chaînées :

```kotlin
ProductDto()
    .id(produit.id.toString())
    .name(produit.nom)
    .description(produit.description)
    .category(produit.categorie.nom)
    .price(produit.prix)
    .currency(CurrencyDto.EUR)
    .availableQuantity(stock)
    .imageUrl("http://<votre-vm>/images/clavier.jpg")
```

```kotlin
OrderDto()
    .id(commande.id.toString())
    .reference(commande.reference)
    .status(OrderStatusDto.VALIDATED)
    .lines(lignes.map {
        OrderLineDto().productId(it.produitId).quantity(it.quantite).unitPrice(it.prix).giftWrap(it.emballage)
    })
    .discount(remise)
    .total(total)
    .currency(CurrencyDto.EUR)
```

### Vérifier les champs obligatoires reçus

Les DTO **n'imposent pas** les champs obligatoires : si l'appelant oublie `delivery`, vous recevrez `null`, pas une erreur. Contrôlez vous-mêmes `reference`, `lines`, `delivery` et ses champs, et répondez **400** s'il en manque un :

```kotlin
val livraison = request.delivery ?: throw BadRequestException("Le champ delivery est obligatoire.")
```

### Codes de réponse attendus

| Route | Codes |
|---|---|
| `GET /products` | 200, 500 |
| `POST /orders` | **201** créée, **200** si la `reference` a déjà été reçue avec le même contenu, 400, 404 (produit inconnu), 409 (stock insuffisant, produit indisponible, référence déjà utilisée avec un autre contenu), 500 |
| `GET /orders/{id}` | 200, 404, 500 |
| `POST /orders/{id}/cancel` | 200 (statut `CANCELLED`), 404, 409 (déjà expédiée, livrée ou annulée), 500 |

Toute erreur renvoie un `ErrorDto` :

```kotlin
ErrorDto().message("Stock insuffisant pour le produit Clavier mécanique.")
```

---

## 5. Appeler un partenaire (vous êtes la boutique vitrine)

Vous appelez les routes `/api/partner` des **autres** boutiques. Exemple avec le `RestClient` de Spring et le délai de **3 secondes** fixé par le contrat :

```kotlin
val restClient = RestClient.builder()
    .baseUrl("http://<ip-vm-partenaire>:<port>")
    .requestFactory(SimpleClientHttpRequestFactory().apply {
        setConnectTimeout(Duration.ofSeconds(3))
        setReadTimeout(Duration.ofSeconds(3))
    })
    .build()
```

### Lire le catalogue

```kotlin
val produits: Array<ProductDto> = restClient.get()
    .uri(PartnerApiPaths.PRODUCTS)
    .retrieve()
    .body(Array<ProductDto>::class.java)
    ?: emptyArray()
```

### Passer une commande

```kotlin
val demande = OrderRequestDto()
    .reference("LAB-128")
    .promoCode(null)
    .lines(listOf(
        OrderLineRequestDto().productId("42").quantity(2).giftWrap(true)
    ))
    .delivery(DeliveryDto()
        .recipientName("Jean Dupont")
        .address("5 avenue Alsace-Lorraine")
        .postalCode("38000")
        .city("Grenoble")
        .country("France"))
    .options(OptionsDto().express(false))

val commande: OrderDto? = restClient.post()
    .uri(PartnerApiPaths.ORDERS)
    .contentType(MediaType.APPLICATION_JSON)
    .body(demande)
    .retrieve()
    .body(OrderDto::class.java)
```

### Suivre et annuler

```kotlin
restClient.get().uri(PartnerApiPaths.ORDER, idCommande).retrieve().body(OrderDto::class.java)
restClient.post().uri(PartnerApiPaths.ORDER_CANCEL, idCommande).retrieve().body(OrderDto::class.java)
```

### Lire le message d'erreur d'un partenaire

```kotlin
try {
    ...
} catch (e: RestClientResponseException) {
    val message = e.getResponseBodyAs(ErrorDto::class.java)?.message
}
```

### Comportement attendu si le partenaire ne répond pas

| Appel | Que faire |
|---|---|
| `GET /products` en erreur ou sans réponse | Afficher votre catalogue **sans** les produits de ce partenaire, sans bloquer |
| `POST /orders` sans réponse | Renvoyer le **même** POST avec la **même** `reference` ; si ça échoue encore, annuler votre commande et ne pas facturer le client |
| `POST /orders/{id}/cancel` sans réponse | Réessayer ; un 409 « déjà annulée » confirme l'annulation |
| Réponse 500 | Considérer le partenaire comme indisponible |

---

## 6. Règles du contrat à respecter

- **Identifiants** : des chaînes, sans format imposé (`"42"`, un UUID…).
- **Prix** : en euros, sans taxe, deux décimales. Le `total` vaut produits moins `discount`, sans frais de livraison ni options. En cas d'écart avec `GET /products`, ce sont `unitPrice` et `total` de la réponse qui font foi.
- **`reference`** : le préfixe de votre boutique, un tiret, puis votre numéro de commande (`LAB-128`). Elle est unique. Un même envoi répété ne doit jamais créer deux commandes.
- **Lignes** : un même produit ne peut apparaître deux fois que si `giftWrap` diffère.
- **Options** : `giftWrap` (par ligne) et `express` (pour toute la commande) sont exécutés par le vendeur, **sans être facturés** : c'est la boutique vitrine qui les facture à son client.
- **Code promo** : `promoCode` est un code **du vendeur**, appliqué par lui.
- **Client** : il n'est pas partagé, seule l'adresse de livraison est transmise.
- **`imageUrl`** : une URL **complète** (`http://...`), joignable depuis le navigateur des clients des autres boutiques.

Hors contrat : annulation partielle, modification d'une commande passée, authentification, règlement entre boutiques, notifications.

---

## 7. Sans Java

Les équipes qui n'utilisent pas Java (ou Kotlin) n'ont pas besoin du jar : elles utilisent directement `contrat-partenaires.yaml`, à la main ou avec un générateur OpenAPI pour leur langage. Le JSON échangé est exactement le même.

Le yaml est disponible dans le dépôt : `src/main/resources/contrat-partenaires.yaml`, ou dans le jar lui-même :

```kotlin
val contrat = PartnerApiPaths::class.java.getResourceAsStream(PartnerApiPaths.CONTRACT_RESOURCE)
```

---

## 8. Problèmes fréquents

| Symptôme | Cause et solution |
|---|---|
| `Could not find artifact com.github.l3miage-kernoub:partner-jar` | Le dépôt `jitpack.io` n'est pas déclaré dans `<repositories>`, ou le build n'a pas accès à Internet |
| Premier téléchargement très lent | JitPack construit la version à la première demande : attendre une à deux minutes, puis relancer |
| `class file has wrong version 65.0, should be 61.0` | Votre projet est en Java 17 : passez en Java 21, ou demandez une version du jar compilée en Java 17 |
| `NullPointerException` sur un champ reçu | Le champ était absent du JSON : contrôlez les champs obligatoires (voir section 4) |
| Le partenaire reçoit `"promoCode": null` | Normal : les champs facultatifs vides sont envoyés à `null`, ce que le contrat accepte |

---

## 9. Versions

| Version | Contenu |
|---|---|
| `1.0.1` | Version à utiliser : contrat 1.0.0, DTO et chemins |
| `1.0.0` | Version cassée (build JitPack en échec) : ne pas l'utiliser |

Toute modification du contrat se décide entre les équipes. Elle donne lieu à une nouvelle version du jar, annoncée sur le canal de l'itération 3.
