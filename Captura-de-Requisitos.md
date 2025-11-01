## Requisitos Funcionales (RF)

RF01: Creación y Edición de Diagramas de Clases La herramienta debe permitir al
usuario crear, modificar y gestionar visualmente diagramas de clases (clases,
atributos, métodos, relaciones y multiplicidades).

RF02: Colaboración en Tiempo Real La herramienta debe permitir que múltiples
usuarios editen el mismo diagrama de clases de forma simultánea en un entorno
colaborativo.

RF03: Edición Asistida por IA (Lenguaje Natural) La herramienta debe permitir la
edición incremental del diagrama mediante comandos de lenguaje natural (voz o
texto), facilitando la adición de clases y relaciones.

RF04: Importación por Reconocimiento de Imagen (IA) La herramienta debe permitir
al usuario importar un diagrama de clases (foto o imagen digital) y
transformarlo en un modelo editable mediante reconocimiento de imágenes asistido
por IA.

RF05: Generación de Artefactos de Código La herramienta debe generar el código
fuente completo de un backend y un frontend móvil a partir del diagrama de
clases diseñado.

RF06: Dominio de Aplicación Específico La herramienta y su capacidad de
generación de código se limitarán exclusivamente al dominio de sistemas de
gestión.

## Requisitos No Funcionales (RNF)

RNF01: Plataforma de Acceso La aplicación debe ser una herramienta basada en
web, accesible a través de un navegador web estándar.

RNF02: Adherencia al Estándar UML El modelado de diagramas de clases debe
adherirse a la especificación UML 2.5.

RNF03: Stack Tecnológico (Backend) El código fuente del backend generado debe
utilizar el framework Spring Boot (Java) e implementar la capa de persistencia
mediante un ORM.

RNF04: Stack Tecnológico (Frontend) El código fuente del frontend móvil generado
debe utilizar el SDK de Flutter.

RNF05: Documentación de API Generada El backend generado debe incluir
automáticamente una especificación OpenAPI (Swagger) para facilitar las pruebas
y el consumo de la API.

RNF06: Cobertura del Código Generado Los artefactos generados deben proveer una
implementación funcional que cubra, como mínimo, el 90% del código requerido por
el sistema de gestión, restando al desarrollador solo configuraciones o lógica
de negocio específica.

## Modelo de Casos de Uso

### Gestión de proyectos UML

<img width="853" height="633" alt="image" src="https://github.com/user-attachments/assets/747de435-8e93-499c-8825-699781986378" />

### Diagramador de clases UML

<img width="1026" height="699" alt="image" src="https://github.com/user-attachments/assets/b5b18409-6e4f-4280-88c9-0d569b5924d4" />

### Autenticación

<img width="498" height="530" alt="image" src="https://github.com/user-attachments/assets/11469f6a-467a-4b56-8ca7-8f17ad8a6bbc" />


