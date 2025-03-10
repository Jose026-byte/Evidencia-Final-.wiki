Welcome to the Evidencia-Final- wiki!
# IMC Web App

## Descripción
IMC Web App es una aplicación web desarrollada con **Jakarta EE 10**, **GlassFish 7** y **NetBeans**, diseñada para calcular el Índice de Masa Corporal (IMC). La aplicación sigue el patrón **MVC** e implementa autenticación con usuario y contraseña. También permite almacenar y visualizar el historial de cálculos de IMC en una base de datos MySQL y expone estos datos mediante un servicio web REST.

## Características
- **Autenticación de usuarios** con almacenamiento seguro de contraseñas.
- **Cálculo del IMC** a partir de peso y estatura.
- **Validaciones** de entrada para edad, estatura y peso.
- **Historial de mediciones** almacenado en una base de datos MySQL.
- **Servicio web REST** para exponer el historial de mediciones.
- **Interfaz responsiva** utilizando **Twitter Bootstrap**.
- **Internacionalización** con **JSTL y Resource Bundles**.

## Tecnologías Utilizadas
- **Lenguaje:** Java (Jakarta EE 10)
- **Servidor de Aplicaciones:** GlassFish 7.0.15
- **Base de Datos:** MySQL 8
- **Frameworks y Librerías:**
  - Jakarta Servlet API
  - JSP y JSTL
  - Bootstrap para la interfaz gráfica
  - JDBC para la conexión a la base de datos
  - BCrypt para el cifrado de contraseñas

## Instalación y Configuración
### 1. Prerrequisitos
- Java JDK 17 o superior
- Servidor de aplicaciones **GlassFish 7**
- MySQL 8 instalado y configurado
- NetBeans con soporte para Jakarta EE 10

### 2. Configuración de la Base de Datos
Ejecuta los siguientes comandos en MySQL:
```sql
CREATE DATABASE imc_db;
USE imc_db;

CREATE TABLE usuario (
    id INT PRIMARY KEY AUTO_INCREMENT,
    nombre_completo VARCHAR(100) NOT NULL,
    nombre_usuario VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(100) NOT NULL,
    edad INT,
    sexo ENUM('Masculino', 'Femenino') NOT NULL,
    estatura DOUBLE
);

CREATE TABLE imc_historial (
    id INT PRIMARY KEY AUTO_INCREMENT,
    usuario_id INT,
    peso FLOAT CHECK (peso > 0),
    imc FLOAT,
    estado VARCHAR(20),
    fecha DATE DEFAULT (CURDATE()),
    FOREIGN KEY (usuario_id) REFERENCES usuario(id)
);
```

### 3. Configuración del Servidor GlassFish
- Agregar un recurso JDBC en `domain.xml`:
```xml
<jdbc-resource pool-name="IMCPool" jndi-name="jdbc/imc_db" />
```
- Agregar un **JDBC Connection Pool** para la base de datos MySQL.

### 4. Despliegue de la Aplicación
1. Clonar el repositorio:
   ```bash
   git clone https://github.com/tu_usuario/imc-web-app.git
   ```
2. Construir y empaquetar la aplicación con Maven:
   ```bash
   mvn clean package
   ```
3. Desplegar el archivo `.war` en GlassFish:
   ```bash
   asadmin deploy target/IMCWebApp-1.0-SNAPSHOT.war
   ```
4. Acceder a la aplicación en:
   ```
http://localhost:8080/IMCWebAppCorrecto
   ```

## API REST
La aplicación expone un **servicio REST** para consultar el historial de IMC:

### **Obtener historial de mediciones**
- **Endpoint:** `/api/imc/historial/{usuario_id}`
- **Método:** `GET`
- **Respuesta:**
```json
[
    {
        "id": 1,
        "usuario_id": 1,
        "peso": 75.5,
        "imc": 24.7,
        "estado": "Normal",
        "fecha": "2025-03-10"
    }
]
```

## Capturas de Pantalla
### Página de Registro de Usuario
![Registro de Usuario](docs/screenshots/registro_usuario.png)

### Página de Cálculo de IMC
![Cálculo IMC](docs/screenshots/calculo_imc.png)

## Contribuciones
Si deseas contribuir a este proyecto, sigue los siguientes pasos:
1. **Fork** el repositorio.
2. Crea una nueva rama: `git checkout -b feature-nueva-funcionalidad`
3. Realiza tus cambios y confirma los cambios: `git commit -m 'Añadir nueva funcionalidad'`
4. Sube los cambios a tu fork: `git push origin feature-nueva-funcionalidad`
5. Abre un **Pull Request** en el repositorio principal.

## Autores
- **Jose Francisco Rosas Rodriguez**
- **Equipo de Desarrollo**

## Licencia
Este proyecto está bajo la licencia **MIT**. Puedes ver más detalles en el archivo `LICENSE` del repositorio.

