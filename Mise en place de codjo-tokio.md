Cette page décrit comment installer et configurer la librairie tokio dans votre application.

## Dépendance 

Déclaration de la dépendance dans le ```pom.xml``` du module du projet
```xml
<dependency>
    <groupId>com.agf.tokio</groupId>
    <artifactId>codjo-tokio</artifactId>
    <scope>test</scope>
</dependency>
```


## Configuration de la connection 

La librairie ```tokio``` se base sur la couche ```database``` du framework, il faut dont avoir un fichier "database.properties" dans les ```resources-filtered``` de l'arborescence des tests contenant : 
```
database.hostname = ${databaseServer}
database.port = ${databasePort}
database.user = ${databaseUser}
database.password = ${databasePassword}
database.base = ${databaseBase}
database.catalog = ${databaseCatalog}
database.schema = ${databaseSchema}
database.engine = ${databaseType}
```
