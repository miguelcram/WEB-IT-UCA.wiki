## Instalación

Para comenzar a trabajar con **Web-IT-UCA**, sigue los pasos a continuación para configurar y ejecutar la aplicación en tu entorno local.

### Requisitos previos

Antes de comenzar, asegúrate de tener los siguientes requisitos instalados:

- **JDK 17** o superior: Asegúrate de tener instalada la versión de Java correcta. Puedes verificar tu versión de Java con el siguiente comando:

  ```bash
  java -version

Maven 3.8.1 o superior: Maven se utiliza para gestionar las dependencias del proyecto y para compilarlo. Puedes verificar si tienes Maven instalado con:

mvn -v

MySQL 8.0.26 o superior: Este proyecto utiliza una base de datos MySQL. Asegúrate de tener MySQL instalado y en funcionamiento. Verifica la instalación con:

mysql --version

Node.js y npm: Como se utiliza Vaadin para la interfaz de usuario, es necesario tener Node.js y npm instalados. Puedes verificar si están instalados con:

    node -v
    npm -v

Configuración de la base de datos

    Crea una base de datos en MySQL llamada webituca o el nombre que prefieras. Puedes hacerlo ejecutando el siguiente comando en MySQL:

CREATE DATABASE webituca;

Configura las credenciales de la base de datos en el archivo de configuración de tu aplicación. Asegúrate de actualizar la configuración del archivo application.properties (ubicado en src/main/resources/application.properties) con tus credenciales de la base de datos MySQL:

spring.datasource.url=jdbc:mysql://localhost:3306/webituca
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect

Nota: Cambia your-username y your-password con tus datos reales de acceso a MySQL.