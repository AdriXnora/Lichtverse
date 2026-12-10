# 🕯️ Lichtverse — Biblioteca y comunidad de Novelas Visuales

**Lichtverse** es una aplicación web desarrollada con **Django** para descubrir, jugar, reseñar y llevar un seguimiento personal de novelas visuales. Además, cuenta con una sección de novelas originales creadas por nuestro equipo y disponibles para descarga.

Un refugio digital para desconectarse de la rutina por un rato, explorar nuevas historias y compartir experiencias.

> **Proyecto ABP – Tercero de Informática**  
> **Asignatura:** Programación y Base de Datos  
> **Institución:** Unidad Educativa Academia Naval Almirante Illingworth – Sección Femenina  
> **Docente:** Ing. Ernesto Robles  
> **Año lectivo:** 2026 – 2027

### 👩‍💻 Integrantes

- Lisette Solis
- Alisson Pinoargotty
- Mateo Chelsea
- Cedillo Nora
- Zambrano Damarys
- Aumala Domenika

---

# 1. Descripción del proyecto y problemática

## Contexto

Los estudiantes y jóvenes viven con altos niveles de estrés académico y exposición constante a las redes sociales. Las novelas visuales son videojuegos narrativos interactivos en los que el jugador lee una historia, toma decisiones y descubre diferentes finales según sus elecciones.

Este tipo de entretenimiento ofrece una alternativa de distracción y descanso, permitiendo explorar otros mundos, personajes e historias durante el tiempo libre.

## Problemática

Actualmente, los jugadores pueden encontrar algunas dificultades:

- No cuentan con un espacio centralizado en español para descubrir novelas visuales según sus géneros o ambientes preferidos.
- Pierden el control de las novelas que ya completaron, dejaron pendientes o desean jugar.
- Las opiniones y calificaciones se encuentran dispersas en diferentes plataformas, dificultando la elección de nuevas historias.
- Los creadores independientes, especialmente los estudiantes, no siempre disponen de una plataforma sencilla para compartir sus propias creaciones.

## Solución propuesta

**Lichtverse**, cuyo nombre proviene de la palabra alemana *Licht* (luz), propone una plataforma web que centraliza la información de diferentes novelas visuales mediante un catálogo organizado.

Cada novela cuenta con información como título, sinopsis, portada, género, desarrollador y año de publicación, además de un enlace externo para acceder a la plataforma donde se encuentra disponible.

La aplicación también incorpora una sección de **novelas originales de Lichtverse**, desarrolladas por nuestro equipo y disponibles para descarga directa.

Los usuarios registrados pueden organizar sus propias listas de juego, publicar reseñas y calificar las novelas. De esta manera, se facilita la búsqueda, organización y difusión de historias interactivas en un mismo espacio digital.

---

# 2. Características clave del sitio

1. **Catálogo de novelas visuales:** muestra títulos, sinopsis, portadas, años, géneros y desarrolladores.
2. **Novelas originales de Lichtverse:** permite descargar directamente los juegos creados por el equipo.
3. **Enlaces externos:** facilita el acceso a novelas disponibles en plataformas como Steam e itch.io.
4. **Registro e inicio de sesión:** utiliza el sistema de autenticación de Django para gestionar las cuentas.
5. **Lista personal de juego:** permite clasificar las novelas en cuatro estados:
   - Quiero jugar.
   - Jugando.
   - Completada.
   - Abandonada.
6. **Reseñas y calificaciones:** permite publicar opiniones y asignar puntuaciones del 1 al 5.
7. **Validaciones personalizadas:** controla la longitud mínima de los comentarios y evita que un usuario publique más de una reseña por novela.
8. **Búsqueda y filtros:** permite localizar novelas por título, género, desarrollador y tipo de publicación.
9. **Panel de administración:** facilita la gestión de novelas, géneros, desarrolladores y archivos.
10. **Plantillas reutilizables:** utiliza la herencia de plantillas de Django mediante `base.html`.
11. **Formularios:** procesa los datos ingresados por los usuarios y presenta mensajes de validación.
12. **Gestión de archivos:** almacena las portadas y los archivos descargables en el directorio `media/`.

---

# 3. Diagrama de arquitectura cliente-servidor

Lichtverse utiliza una arquitectura **cliente-servidor**, en la que el navegador web funciona como cliente y Django como servidor encargado de procesar las solicitudes.

El cliente se encarga de mostrar la interfaz y permitir la interacción con el usuario. Por otro lado, el servidor recibe las peticiones HTTP, ejecuta la lógica correspondiente, se comunica con la base de datos y devuelve los resultados.

## 3.1. Representación gráfica de la arquitectura

El siguiente diagrama representa los componentes que intervienen en la comunicación y el recorrido de la información dentro de Lichtverse.

```mermaid
flowchart TB
    subgraph CLIENTE["CLIENTE - NAVEGADOR WEB"]
        direction TB
        U["USUARIO"]
        UI["Interfaz de Lichtverse<br/>HTML + CSS"]
        ACT["Acciones del usuario<br/>Buscar · Registrarse · Reseñar · Descargar"]
        U --> UI
        UI --> ACT
    end

    subgraph SERVIDOR["SERVIDOR - FRAMEWORK DJANGO"]
        direction TB
        HTTP["Recepción de peticiones HTTP"]
        URL["Sistema de enrutamiento<br/>urls.py"]
        VIEW["Vistas<br/>views.py"]
        LOGIC["Procesamiento de solicitudes<br/>Validaciones · Autenticación · Lógica"]
        ORM["Django ORM<br/>Conversión de operaciones Python a SQL"]
        TEMPLATE["Motor de plantillas<br/>Generación de HTML"]
        MEDIA["Gestión de archivos<br/>Directorio MEDIA"]

        HTTP --> URL
        URL --> VIEW
        VIEW --> LOGIC
        LOGIC --> ORM
        VIEW --> TEMPLATE
        VIEW --> MEDIA
    end

    subgraph ALMACENAMIENTO["ALMACENAMIENTO"]
        direction LR
        DB[("BASE DE DATOS SQLITE<br/>Usuarios · Novelas · Géneros<br/>Reseñas · Listas personales")]
        FILES[("ARCHIVOS MULTIMEDIA<br/>Portadas · Novelas originales")]
    end

    ACT -->|"1. Petición HTTP"| HTTP
    ORM <-->|"2. Consultas SQL / Resultados"| DB
    TEMPLATE -->|"3. Respuesta HTML"| UI
    MEDIA <-->|"4. Acceso a archivos"| FILES
    MEDIA -->|"5. Archivo descargable"| UI

    classDef client fill:#dceeff,stroke:#3976a8,color:#17324d
    classDef server fill:#eee3ff,stroke:#8060b0,color:#30204c
    classDef storage fill:#e0f2e5,stroke:#4d9361,color:#173d25

    class U,UI,ACT client
    class HTTP,URL,VIEW,LOGIC,ORM,TEMPLATE,MEDIA server
    class DB,FILES storage
```

## 3.2. Explicación del funcionamiento

La comunicación entre el navegador, Django y la base de datos se desarrolla mediante las siguientes etapas:

1. **Interacción del usuario:** el usuario realiza una acción desde el navegador, como buscar una novela, iniciar sesión, enviar una reseña o descargar un juego.
2. **Solicitud HTTP:** el navegador envía una petición al servidor Django con la información necesaria para ejecutar la operación.
3. **Enrutamiento:** Django recibe la solicitud y consulta `urls.py` para identificar la dirección y la vista correspondiente.
4. **Procesamiento en el servidor:** la vista ejecuta la lógica necesaria, realiza validaciones y comprueba los permisos o la autenticación cuando corresponde.
5. **Comunicación con la base de datos:** cuando se necesita consultar o modificar información, Django utiliza su ORM para traducir las operaciones Python a consultas SQL que SQLite puede ejecutar.
6. **Obtención de información:** SQLite devuelve los registros solicitados y el ORM los convierte en objetos Python para que Django pueda utilizarlos.
7. **Generación de respuesta:** Django procesa los resultados y genera una respuesta HTML mediante sus plantillas. En el caso de una descarga, gestiona la entrega del archivo almacenado en `media/`.
8. **Respuesta al navegador:** el servidor devuelve el contenido solicitado y el navegador lo presenta al usuario.

**Importancia de la arquitectura:** permite separar la interfaz del procesamiento interno y del almacenamiento de información, facilitando la organización, el mantenimiento y el funcionamiento de la aplicación.

---

# 4. Diagrama del patrón MVT (Model – View – Template)

Django utiliza el patrón arquitectónico **MVT (Model – View – Template)**, una estructura que permite organizar el funcionamiento de una aplicación web mediante la separación de responsabilidades.

Cada componente cumple una función específica y trabaja en conjunto para procesar las solicitudes del usuario.

## 4.1. Componentes del patrón MVT

| Componente | Función | Aplicación en Lichtverse |
|---|---|---|
| **Model (Modelo)** | Define la estructura de los datos y permite interactuar con la base de datos. | Gestiona la información de las novelas, géneros, desarrolladores, reseñas y listas personales. |
| **View (Vista)** | Recibe las solicitudes, ejecuta la lógica y coordina el acceso a los datos. | Procesa búsquedas, registros, inicio de sesión, reseñas y solicitudes de descarga. |
| **Template (Plantilla)** | Presenta la información al usuario mediante documentos HTML. | Muestra el catálogo, los detalles de las novelas, formularios y perfiles. |

## 4.2. Representación gráfica del patrón MVT

El siguiente diagrama muestra el recorrido de una petición desde que el usuario interactúa con Lichtverse hasta que recibe una respuesta. También representa la comunicación entre las vistas, los modelos y las plantillas.

```mermaid
flowchart TD
    A["USUARIO<br/>Realiza una acción"] 
    B["NAVEGADOR<br/>Envía petición HTTP"]
    C["URLS.PY<br/>Identifica la ruta"]
    D["VIEW - VISTA<br/>Recibe y procesa la solicitud"]

    A --> B
    B --> C
    C --> D

    subgraph PROCESAMIENTO["PROCESAMIENTO EN DJANGO"]
        direction TB
        E["Validación de datos<br/>Formularios y autenticación"]
        F{"¿Se necesita<br/>acceder a los datos?"}
        G["MODEL - MODELO<br/>Gestiona los datos mediante el ORM"]
        H[("BASE DE DATOS<br/>SQLite")]
        
        E --> F
        F -->|"Sí"| G
        G <-->|"Consultas y resultados"| H
        G -->|"Objetos Python"| D
        F -->|"No"| D
    end

    D --> E
    D -->|"Datos y contexto"| I["TEMPLATE - PLANTILLA<br/>Procesa la información"]
    I --> J["HTML GENERADO<br/>Respuesta del servidor"]
    J --> K["NAVEGADOR<br/>Presenta el resultado"]
    K --> A

    D -.->|"Solicitud de descarga"| L["MEDIA<br/>Localización del archivo"]
    L -.-> M["ENTREGA DEL ARCHIVO<br/>Descarga de novela original"]
    M -.-> K

    classDef user fill:#dceeff,stroke:#3976a8,color:#17324d
    classDef process fill:#eee3ff,stroke:#8060b0,color:#30204c
    classDef database fill:#e0f2e5,stroke:#4d9361,color:#173d25
    classDef output fill:#fff0d9,stroke:#bd8739,color:#553714

    class A,B,K user
    class C,D,E,F,G,I process
    class H database
    class J,L,M output
```

## 4.3. Explicación del flujo de una petición

El funcionamiento del patrón MVT se desarrolla mediante las siguientes etapas:

1. **Solicitud del usuario:** el proceso comienza cuando el usuario realiza una acción desde el navegador, como ingresar al catálogo o enviar una reseña.
2. **Enrutamiento (URLs):** Django recibe la petición y consulta el archivo `urls.py`, que identifica la ruta y determina qué vista debe ejecutarse.
3. **View (Vista):** recibe la solicitud y ejecuta la lógica correspondiente. También puede validar formularios, verificar la autenticación y determinar qué información necesita.
4. **Model (Modelo):** cuando la operación requiere información almacenada, la vista utiliza los modelos de Django para realizar consultas mediante el ORM.
5. **Base de datos:** SQLite almacena y proporciona los registros solicitados. Los resultados regresan al modelo y posteriormente a la vista como objetos Python.
6. **Template (Plantilla):** la vista envía los datos necesarios a una plantilla HTML, que organiza y presenta la información utilizando el sistema de plantillas de Django.
7. **Respuesta HTTP:** Django genera la respuesta final y la envía al navegador, donde el usuario puede visualizar el resultado de su operación.

**Caso especial: descarga de novelas originales.** Cuando el usuario solicita descargar una novela creada por el equipo, la vista correspondiente localiza el archivo almacenado en `media/` y gestiona su entrega al navegador.

## 4.4. Ejemplo práctico del patrón MVT en Lichtverse

Para comprender cómo trabajan juntos los componentes, podemos tomar como ejemplo la publicación de una reseña:

| Etapa | Componente | Funcionamiento |
|---|---|---|
| 1 | Usuario | Ingresa una calificación y un comentario. |
| 2 | URLs | Dirige la solicitud hacia la vista de reseñas. |
| 3 | View | Recibe los datos y verifica la autenticación del usuario. |
| 4 | Model | Gestiona la información de la reseña. |
| 5 | SQLite | Almacena la reseña si cumple las validaciones y restricciones correspondientes. |
| 6 | Template | Presenta la reseña y el mensaje de confirmación. |
| 7 | Navegador | Muestra el resultado al usuario. |

**Importancia del patrón MVT:** permite mantener el código organizado, separar la lógica de la presentación y facilitar futuras modificaciones de la aplicación sin tener que reconstruir todo el sistema.

---

**Lichtverse — Un lugar para descubrir historias, crear mundos y encontrar un poco de luz.** 🕯️
