# Projet SOAP avec Apache CXF

Ce projet démontre la création d'un service SOAP avec Apache CXF, incluant la sérialisation JAXB et la sécurité WS-Security.

## Structure du projet

```
soap-cxf-service/
├── src/main/java/com/acme/cxf/
│   ├── api/
│   │   └── HelloService.java          # Interface JAX-WS
│   ├── impl/
│   │   └── HelloServiceImpl.java      # Implémentation du service
│   ├── model/
│   │   └── Person.java                # POJO JAXB
│   ├── security/
│   │   └── UTPasswordCallback.java    # Callback WS-Security
│   ├── client/
│   │   └── ClientDemo.java            # Client Java
│   ├── Server.java                    # Serveur CXF non-sécurisé
│   └── SecureServer.java              # Serveur CXF sécurisé
├── pom.xml                             # Configuration Maven
└── README.md
```

## Prérequis

- Java 17 ou supérieur
- Maven 3.8+
- Port 8080 disponible

## Compilation

```bash
mvn clean package
```

## Démarrage des serveurs

### Serveur non-sécurisé

```bash
java -cp target/soap-cxf-service-1.0-SNAPSHOT.jar com.acme.cxf.Server
```

Le service sera disponible à : http://localhost:8080/services/hello

WSDL : http://localhost:8080/services/hello?wsdl

### Serveur sécurisé

```bash
java -cp target/soap-cxf-service-1.0-SNAPSHOT.jar com.acme.cxf.SecureServer
```

Le service sécurisé sera disponible à : http://localhost:8080/services/hello-secure

WSDL sécurisé : http://localhost:8080/services/hello-secure?wsdl

## Test avec le client Java

Lancez d'abord un serveur (non-sécurisé), puis exécutez :

```bash
java -cp target/soap-cxf-service-1.0-SNAPSHOT.jar com.acme.cxf.client.ClientDemo
```

## Test avec SoapUI

1. Importez le WSDL dans SoapUI
2. Pour le service sécurisé, configurez WS-Security :
   - Username: `student`
   - Password: `secret123`
   - Type: `Text`

## Opérations disponibles

### SayHello
- **Entrée** : `name` (String)
- **Sortie** : `greeting` (String)

### FindPerson
- **Entrée** : `id` (String)
- **Sortie** : `person` (Person)

## Sécurité WS-Security

Le serveur sécurisé utilise UsernameToken avec :
- Action: UsernameToken
- Type: PasswordText
- Utilisateurs configurés: `student/secret123`

## Technologies utilisées

- **Apache CXF 4.0.3** : Framework SOAP
- **JAX-WS** : Annotations de service web
- **JAXB 4.0.3** : Sérialisation XML/Objet
- **WS-Security (WSS4J)** : Sécurité au niveau message
- **Maven** : Gestion de dépendances
- **Java 17** : Plateforme cible

## Architecture

1. **Contrat (WSDL)** : Généré automatiquement par CXF
2. **API** : Interface JAX-WS avec annotations
3. **Implémentation** : Logique métier
4. **Modèle** : POJOs JAXB pour la sérialisation
5. **Sécurité** : Intercepteurs CXF pour WS-Security
6. **Transport** : HTTP via Jetty embarqué
