# Estructura del Proyecto

El proyecto está organizado en dos carpetas principales para separar claramente la lógica de la base de datos de la aplicación:

* **base_de_datos/**: Contiene todo lo relacionado con el diseño y los scripts de la base de datos.
    * **/docs/**: Documentación específica de la base de datos (diseño, modelo relacional).
    * **/scripts/**: Scripts SQL para la creación (`DDL`) y manipulación (`DML`) de datos.

* **programacion/**: Contiene todo el código fuente y la documentación de la aplicación de consola.
    * **/docs/**: Documentación específica de la aplicación (diagrama de clases, etc.).
    * **/src/**: Código fuente en Python, organizado en clases (`Usuario`, `GestorUsuarios`, `Sistema`).