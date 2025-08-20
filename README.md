# Literatura - Proyecto de Arrayaluisina

Este es un proyecto de consola desarrollado en Java utilizando Spring Boot. Permite interactuar con una base de datos de libros y autores, además de consumir la API de Gutendex para buscar información sobre libros.

## Funcionalidades

1. **Buscar libro por título**:  
   Permite buscar un libro en la API de Gutendex, registrar su información en la base de datos y mostrar los detalles en consola.

2. **Listar libros registrados**:  
   Muestra todos los libros almacenados en la base de datos.

3. **Listar autores registrados**:  
   Muestra todos los autores registrados en la base de datos.

4. **Listar autores vivos en un año específico**:  
   Permite ingresar un año y muestra los autores que estaban vivos en ese momento.

5. **Listar libros por idioma**:  
   Permite buscar libros registrados en la base de datos según su idioma (por ejemplo, `ES`, `EN`, `FR`, `PT`).

## Requisitos

- **Java 17** o superior.
- **Maven** para la gestión de dependencias.
- **PostgreSQL** como base de datos.
- Conexión a internet para consumir la API de Gutendex.

## Configuración

1. Clona este repositorio:
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd literatura

2. Configura las variables de entorno para la base de datos en el archivo `application.properties`:
   ```properties
   spring.datasource.url=jdbc:postgresql://${DB_HOST}/literatura
   spring.datasource.username=${DB_USER}
   spring.datasource.password=${DB_PASSWORD}
   ```

3. Instala las dependencias:
   ```bash
   mvn clean install
   ```

4. Ejecuta la aplicación:
   ```bash
   mvn spring-boot:run
   ```

## Uso

La aplicación es interactiva y funciona en la consola. Al ejecutarla, se mostrarán las opciones disponibles para interactuar con la base de datos y la API.

## API utilizada

Este proyecto utiliza la API de Gutendex para buscar información sobre libros. Más información en [Gutendex API](https://gutendex.com).

