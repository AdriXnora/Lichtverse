# 🕯️ Lichtverse — Biblioteca y comunidad de Novelas Visuales

Aplicación web desarrollada con **Django** para descubrir, jugar, reseñar y llevar el seguimiento de **novelas visuales**, con una sección de **novelas originales** creadas por el equipo y disponibles para descarga. Un refugio digital para desconectarse de la rutina por un rato.

> **Proyecto ABP – Tercero de Informática**
> Asignatura: Programación y Base de Datos
> Unidad Educativa Academia Naval Almirante Illingworth – Sección Femenina
> Docente: Ing. Ernesto Robles · Año lectivo 2026 – 2027

### 👩‍💻 Integrantes
- Lisette Solis
- Alisson Pinoargotty
- Mateo Chelsea
- Cedillo Nora
- Zambrano Damarys
- Aumala Domenika

---

## 1. Descripción del proyecto y problemática

### Contexto
Los estudiantes y jóvenes viven con altos niveles de estrés académico y exposición constante a redes sociales. Las novelas visuales son juegos narrativos interactivos en los que el jugador lee la historia, toma decisiones y descubre distintos finales. Ofrecen un espacio de descanso mental y de distracción saludable, donde es posible sumergirse en otros mundos por un rato.

### Problemática
- Los jugadores no cuentan con un lugar único y en español para **encontrar novelas visuales** según el género o el ambiente que buscan (relajante, romance, misterio, fantasía).
- Quienes las usan como refugio o descanso **pierden el control** de cuáles ya jugaron, cuáles dejaron a medias y cuáles quieren jugar.
- Las opiniones y calificaciones están dispersas en foros y redes, lo que dificulta decidir qué novela elegir.
- Los creadores independientes, en especial los estudiantes, **no tienen una vitrina sencilla** para compartir sus propias novelas visuales con otras personas.

### Solución propuesta
**Lichtverse** (del alemán *Licht*, luz) es una plataforma web que reúne en una base de datos un catálogo de novelas visuales. Cada ficha incluye género, desarrollador, sinopsis y un enlace a la plataforma donde se puede jugar. Además, cuenta con una sección de **novelas originales de Lichtverse**, creadas por el equipo, que los usuarios pueden descargar directamente.

Cada usuario registrado puede armar su lista personal de juego y publicar reseñas con calificación. Así se **automatiza** la organización de la información y se ofrece un espacio ordenado para encontrar, jugar y compartir historias que sirvan de pausa saludable frente a la rutina diaria.

---

## 2. Características clave

1. **Catálogo de novelas visuales** con título, sinopsis, portada, año, género(s) y desarrollador.
2. **Novelas originales de Lichtverse** con descarga directa del juego exportado, creadas por el equipo.
3. **Enlace a la plataforma de juego** (Steam, itch.io u otra) para las novelas de otros creadores.
4. **Registro e inicio de sesión** de usuarios con el sistema de autenticación de Django.
5. **Lista personal de juego** con estados: _Quiero jugar_, _Jugando_, _Completada_ y _Abandonada_.
6. **Reseñas y calificaciones (1 a 5)** con validaciones personalizadas (longitud mínima del comentario y una sola reseña por usuario y novela).
7. **Búsqueda y filtros** por título, género, desarrollador y tipo (original o externa).
8. **Panel de administración** para gestionar géneros, desarrolladores, novelas y archivos de descarga.
9. **Plantillas con herencia** (`base.html`) y diseño reutilizable.
10. **Formularios de Django** con mensajes de error claros y redirección tras un envío exitoso.

---

## 3. Arquitectura cliente-servidor

El navegador (cliente) envía peticiones HTTP a Django (servidor), que consulta la base de datos mediante el ORM y devuelve una respuesta HTML. Cuando el usuario descarga una novela original, Django entrega el archivo almacenado en la carpeta `media/`.

```mermaid
flowchart LR
    subgraph Cliente
        A["🌐 Navegador web<br/>(HTML, CSS, JS)"]
    end
    subgraph Servidor
        B["⚙️ Servidor Django<br/>(URLs · Views · Templates)"]
        C["🔗 ORM de Django<br/>(Models)"]
        F["📁 Carpeta media/<br/>(portadas y novelas originales)"]
    end
    subgraph Datos
        D[("🗄️ Base de datos<br/>SQLite")]
    end

    A -- "1. Petición HTTP (GET/POST)" --> B
    B -- "2. Consulta Python" --> C
    C -- "3. Consulta SQL" --> D
    D -- "4. Resultados" --> C
    C -- "5. Objetos Python" --> B
    B -. "Lee archivos" .-> F
    B -- "6. Respuesta HTTP (HTML o descarga)" --> A
```

**Leyenda**

| Paso | Descripción |
|------|-------------|
| 1 | El usuario escribe una URL, envía un formulario o pulsa "Descargar". |
| 2–3 | Django usa el ORM, que traduce el código Python a SQL. |
| 4–5 | La base de datos devuelve filas, que se convierten en objetos Python. |
| 6 | Django genera el HTML (o entrega el archivo) y lo envía al navegador. |

---

## 4. Patrón MVT (Model – View – Template)

Django implementa una variante de MVC llamada **MVT**:

- **Model:** define la estructura de los datos y se comunica con la base de datos.
- **View:** contiene la lógica; recibe la petición, pide datos al modelo y elige la plantilla.
- **Template:** archivo HTML que presenta los datos al usuario.

### Flujo de una petición

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario (Navegador)
    participant URL as urls.py (Enrutador)
    participant V as View (views.py)
    participant M as Model (models.py)
    participant DB as Base de datos
    participant T as Template (HTML)

    U->>URL: Request: GET /catalogo/novela/5/
    URL->>V: Coincide con la ruta y llama a la vista
    V->>M: Novela.objects.get(pk=5)
    M->>DB: SELECT * FROM catalogo_novela WHERE id=5
    DB-->>M: Fila resultante
    M-->>V: Objeto Novela
    V->>T: render(request, "detalle.html", {"novela": novela})
    T-->>V: HTML generado con los datos
    V-->>U: Response: HTTP 200 (HTML)
```

**Explicación del flujo**
1. El navegador envía el **request** a una URL.
2. `urls.py` busca la ruta que coincide y llama a la **vista** correspondiente.
3. La **vista** solicita los datos al **modelo**.
4. El **modelo** consulta la **base de datos** y devuelve objetos Python.
5. La vista envía esos datos a la **plantilla**, que se renderiza como HTML.
6. Django devuelve el **response** al navegador.

---

## 5. Estructura del proyecto

```
lichtverse/
├── manage.py
├── lichtverse/           # Configuración del proyecto (settings, urls)
├── catalogo/             # App 1: novelas, géneros y desarrolladores
├── usuarios/             # App 2: registro, login y perfil
├── resenas/              # App 3: reseñas y lista de juego
├── templates/
│   └── base.html         # Plantilla base (herencia)
├── static/
├── media/                # Portadas y novelas originales (no se sube a Git)
├── requirements.txt
└── README.md
```

### Modelos de datos (relaciones)

```mermaid
erDiagram
    DESARROLLADOR ||--o{ NOVELA : "desarrolla (ForeignKey)"
    GENERO }o--o{ NOVELA : "clasifica (ManyToMany)"
    USUARIO ||--o{ RESENA : "escribe (ForeignKey)"
    NOVELA ||--o{ RESENA : "recibe (ForeignKey)"
    USUARIO ||--o{ LISTA_JUEGO : "tiene (ForeignKey)"
    NOVELA ||--o{ LISTA_JUEGO : "aparece en (ForeignKey)"

    DESARROLLADOR {
        int id
        string nombre
        string pais
    }
    GENERO {
        int id
        string nombre
    }
    NOVELA {
        int id
        string titulo
        text sinopsis
        int anio
        image portada
        boolean es_original
        file archivo_descarga
        url enlace_externo
    }
    RESENA {
        int id
        int calificacion
        text comentario
        date fecha
    }
    LISTA_JUEGO {
        int id
        string estado
    }
```

---

## 6. Instalación y ejecución

El proyecto se desarrolla en **Visual Studio Code** con **Django**.

### Requisitos previos
- [Python 3](https://www.python.org/) (marcar la casilla **"Add Python to PATH"** al instalar)
- [Visual Studio Code](https://code.visualstudio.com/) con la extensión **Python** de Microsoft
- [Git](https://git-scm.com/)

### Pasos
Abrir la carpeta del proyecto en VS Code (**Archivo → Abrir carpeta**), abrir la terminal integrada (**Ctrl + Ñ**) y ejecutar:

```bash
# 1. Clonar el repositorio
git clone https://github.com/AdriXnora/lichtverse.git
cd lichtverse

# 2. Crear y activar entorno virtual
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux / macOS

# 3. Instalar dependencias
pip install -r requirements.txt

# 4. Aplicar migraciones
python manage.py migrate

# 5. Crear superusuario
python manage.py createsuperuser

# 6. Ejecutar el servidor
python manage.py runserver
```

Abrir en el navegador: <http://127.0.0.1:8000/>

### Creación inicial del proyecto (referencia)
Así se creó la base del proyecto y sus 3 aplicaciones:

```bash
pip install django
django-admin startproject lichtverse .
python manage.py startapp catalogo
python manage.py startapp usuarios
python manage.py startapp resenas
```

> **Nota:** los archivos de las novelas originales se guardan en la carpeta `media/` y no se incluyen en el repositorio por su tamaño. Se cargan desde el panel de administración.

---

## 7. Tecnologías y herramientas

- Python 3
- Django
- SQLite
- HTML5 y CSS3 (plantillas de Django)
- Visual Studio Code (editor de código)
- Git y GitHub (control de versiones y trabajo en equipo)

---

## 8. Autoras

Estudiantes de Tercero de Informática: Lisette Solis, Alisson Pinoargotty, Mateo Chelsea, Cedillo Nora, Zambrano Damarys y Aumala Domenika.
