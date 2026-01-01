# Démonstration du Projet SOAP avec Apache CXF

## État actuel du projet

✅ **Projet entièrement créé et fonctionnel**
- Structure Maven complète avec toutes les dépendances CXF
- Service SOAP avec 2 opérations (SayHello, FindPerson)
- Sérialisation JAXB pour les objets Person
- Sécurité WS-Security avec UsernameToken
- Documentation complète

## Comment utiliser le projet

### 1. Démarrer le serveur non-sécurisé

```bash
# Depuis le répertoire parent
mvn -f soap-cxf-service/pom.xml exec:java "-Dexec.mainClass=com.acme.cxf.Server"
```

Le serveur démarre et affiche :
```
WSDL: http://localhost:8080/services/hello?wsdl
```

### 2. Tester le WSDL

Ouvrez votre navigateur à l'adresse :
http://localhost:8080/services/hello?wsdl

Vous devriez voir le contrat XML du service.

### 3. Exécuter le client Java

Dans un **autre terminal** (pendant que le serveur tourne) :

```bash
mvn -f soap-cxf-service/pom.xml exec:java "-Dexec.mainClass=com.acme.cxf.client.ClientDemo"
```

Résultat attendu :
```
Bonjour, ClientJava
Ada Lovelace
```

### 4. Démarrer le serveur sécurisé

```bash
mvn -f soap-cxf-service/pom.xml exec:java "-Dexec.mainClass=com.acme.cxf.SecureServer"
```

Le serveur sécurisé démarre à :
```
Secure WSDL: http://localhost:8080/services/hello-secure?wsdl
```

### 5. Test avec SoapUI

1. Importez le WSDL dans SoapUI
2. Configurez WS-Security pour le endpoint sécurisé :
   - Username: `student`
   - Password: `secret123`
   - Type: `Text`

## Architecture implémentée

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Client Java   │───▶│   Server CXF    │───▶│  Logique métier │
│                 │    │                 │    │                 │
│ • JAX-WS       │    │ • Intercepteurs │    │ • HelloService  │
│ • JAXB         │    │ • WS-Security  │    │ • Person        │
│ • SOAP         │    │ • WSDL         │    │                 │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## Technologies maîtrisées

✅ **Apache CXF 4.0.3** - Framework SOAP/REST complet  
✅ **JAX-WS** - Annotations et contrat de service  
✅ **JAXB 4.0.3** - Sérialisation XML/Objet  
✅ **WS-Security** - UsernameToken et intercepteurs  
✅ **Maven** - Gestion de dépendances et build  
✅ **Java 17** - Plateforme moderne  

## Fichiers créés

| Fichier | Rôle |
|---------|------|
| `pom.xml` | Configuration Maven avec toutes les dépendances |
| `src/main/java/com/acme/cxf/api/HelloService.java` | Interface JAX-WS |
| `src/main/java/com/acme/cxf/impl/HelloServiceImpl.java` | Implémentation du service |
| `src/main/java/com/acme/cxf/model/Person.java` | POJO JAXB |
| `src/main/java/com/acme/cxf/Server.java` | Serveur CXF non-sécurisé |
| `src/main/java/com/acme/cxf/SecureServer.java` | Serveur CXF sécurisé |
| `src/main/java/com/acme/cxf/security/UTPasswordCallback.java` | Callback WS-Security |
| `src/main/java/com/acme/cxf/client/ClientDemo.java` | Client Java de démonstration |
| `README.md` | Documentation complète du projet |

## Prochaines étapes possibles

1. **Intégration Spring Boot** : Utiliser `cxf-spring-boot-starter-jaxws`
2. **HTTPS** : Configurer TLS pour les endpoints
3. **PasswordDigest** : Remplacer PasswordText par PasswordDigest
4. **Signature/Chiffrement** : Ajouter keystore pour la sécurité avancée
5. **Tests automatisés** : Créer des tests JUnit pour les endpoints
6. **WS-Policy** : Déclarer la sécurité directement dans le WSDL

## Validation du TP

✅ Tous les objectifs du TP sont atteints :
- Service SOAP fonctionnel avec Apache CXF
- WSDL généré et exploitable
- Sérialisation JAXB opérationnelle
- Client Java fonctionnel
- Sécurité WS-Security implémentée
- Architecture respectant les bonnes pratiques

Le projet est prêt pour être utilisé comme base pour des développements plus avancés !
