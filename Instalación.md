## Instalación
Para comenzar a trabajar con **Web-IT-UCA**, sigue los pasos a continuación para configurar y ejecutar la aplicación en tu entorno local.
### Requisitos previos
Antes de comenzar, asegúrate de tener los siguientes requisitos instalados:
- **JDK 17** o superior: Asegúrate de tener instalada la versión de Java correcta. Puedes verificar tu versión de Java con el siguiente comando:
  ```
  java -version
  ```
- Maven 3.8.1 o superior: Ve a la página de descargas de Maven: https://maven.apache.org/download.cgi Descarga el archivo binario ZIP de la última versión de Maven. Para instalar Maven, extrae el contenido del archivo ZIP descargado en una ubicación de tu elección, por ejemplo, `C:\Program Files\Apache\Maven`. Puedes verificar si tienes Maven instalado  con:
  ```bash
  mvn -v
  ```
- MySQL 8.0.26 o superior: Este proyecto utiliza una base de datos MySQL. Asegúrate de tener MySQL instalado y en funcionamiento. Verifica la instalación con:
  ```bash
  mysql --version
  ```
- Node.js y npm: Como se utiliza Vaadin para la interfaz de usuario, es necesario tener Node.js y npm instalados. Puedes verificar si están instalados con:
  ```bash
  node -v
  npm -v
  ```
### Configuración de la base de datos
Crea una base de datos en MySQL llamada `webituca-database` o el nombre que prefieras. Puedes hacerlo ejecutando el siguiente comando en MySQL:
  ```bash
  CREATE DATABASE webituca-database;
  ```
Luego, configura las credenciales de la base de datos en el archivo de configuración de tu aplicación. Asegúrate de actualizar la configuración del archivo `application.properties` (ubicado en `src/main/resources/application.properties`) con tus credenciales de la base de datos MySQL:
  ```
  spring.datasource.url=jdbc:mysql://localhost:3306/webituca
  spring.datasource.username=your-username
  spring.datasource.password=your-password
  spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
  spring.jpa.database-platform=org.hibernate.dialect.MySQL8Dialect
  ```
Nota: Cambia `your-username` y `your-password` con tus datos reales de acceso a MySQL.
### Clonar el repositorio
Clona el repositorio de GitHub a tu máquina local:
  ```
  git clone https://github.com/usuario/repositorio.git
  cd repositorio
  ```
Reemplaza `usuario/repositorio` con la URL correcta de tu repositorio en GitHub.
### Compilación y ejecución
Navega al directorio del proyecto y ejecuta Maven para descargar las dependencias:
  ```
  mvn clean install
  ```
Una vez completada la instalación de las dependencias, ejecuta la aplicación:
  ```
  mvn spring-boot:run
  ```
Esto iniciará el servidor de la aplicación en http://localhost:8080 por defecto.
### Configuración de variables de entorno y del Frontend (Vaadin)
Para las variables de entorno:
- Abre el Panel de Control y ve a Sistema y seguridad > Sistema > Configuración avanzada del sistema.
- Haz clic en el botón Variables de entorno. En la sección Variables del sistema, busca la variable Path y haz clic en Editar.
- Añade la ruta al directorio bin de Maven, por ejemplo, `C:\Program Files\Apache\Maven\bin`.
- Crea una nueva variable de entorno llamada `MAVEN_HOME` y establece su valor en la ruta donde instalaste Maven, por ejemplo, `C:\Program Files\Apache\Maven`.
### Acceso a la aplicación
Una vez que la aplicación esté en funcionamiento, abre tu navegador y navega a: `http://localhost:8080`
Inicia sesión con las credenciales predeterminadas o las que hayas configurado para probar la aplicación.
### Ejecutar pruebas:
Para ejecutar las pruebas automatizadas (unitarias, de integración, etc.), puedes usar el siguiente comando:
  ```
  mvn test
  ```
Esto ejecutará las pruebas y generará un informe detallado de los resultados.