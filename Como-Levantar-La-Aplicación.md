Para levantar la aplicación se necesita instalar las siguientes cosas.

- [Node 12.18.0 (npm 6.14.4)](https://nodejs.org/es/download/)
- [MySQL 5.7 (O superior)](https://dev.mysql.com/downloads/windows/installer/5.7.html)
- [Maven (Si no se usa intellij, o un ide que lo incluya)](https://maven.apache.org/download.cgi)
- [Java 11 SDK](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) o [OpenJDK](https://openjdk.java.net/projects/jdk/11/)

Una vez instalados, se recomendar bajar tanto del Backend como del Frontend la Branch Develop para probar la aplicación.

Configurar BD:
Para entrar a mysql desde la consola de comandos "mysql -u USERNAME -p".

1. Se necesita crear la db "misaulasunq" (Se recomienda hacerlo desde workbench, en caso contrario ejecutando el comando 'CREATE DATABASE misaulasunq;' en mysql)
2. Crear el usuario que se utiliza en la aplicación. Se puede hacer por workbench o ejecutar el comando "use misaulasunq; create user 'jose'@'*' identified by 'jose';grant all privileges on misaulasunq.* to 'jose'@'%' identified by 'jose' with grant option;flush privileges;" (Puede que sea necesario reiniciar el servicio de mysql)


Backend:
- Desde consola de comando(Se necesita tener instalado Maven):
Ejecutar en la carpeta raíz del proyecto vía consola de comando los siguientes comando
1. Instalar las dependencias: mvn clean install 
2. Correr la aplicación: mvn spring-boot:run

- Desde intelliJ
1. Instalar las Dependencias: Ir al archivo pom.xml->click Derecho->Maven->Re import
2. Correr la aplicación: Click Derecho sobre "RestServiceApplication" -> Run

Frontend:
- Desde Consola de comandos:
Ejecutar en al raiz del proyecto los siguientes comandos
1. Instalar dependencias: npm install
2. Correr aplicacion de frontend: npm start
