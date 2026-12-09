# 📖 Lichtverse — Biblioteca y comunidad de Novelas Visuales

Aplicación web desarrollada con **Django** para catalogar, reseñar y llevar el seguimiento de lectura de **novelas visuales** (visual novels): un refugio digital para desconectarse de la rutina por un rato.

> **Proyecto ABP – Tercero de Informática**
> Asignatura: Programación y Base de Datos · Unidad Educativa Academia Naval Almirante Illingworth – Sección Femenina
> Docente: Ing. Ernesto Robles · Año lectivo 2026 – 2027
> **Integrante(s):** _(escribe aquí tu nombre y el de tu equipo)_

---

## 1. Descripción del proyecto y problemática

### Contexto
Los estudiantes y jóvenes viven con altos niveles de estrés académico y exposición constante a redes sociales. Las novelas visuales son historias interactivas que ofrecen un espacio de descanso mental y distracción saludable, donde el lector se sumerge en otros mundos por un rato.

### Problemática
- Los lectores no cuentan con un lugar único y en español para **encontrar novelas visuales** según el género o el ambiente que buscan (relajante, romance, misterio, fantasía).
- Quienes las usan como refugio o descanso **pierden el control** de qué historias ya leyeron, cuáles dejaron a medias y cuáles quieren leer.
- Las opiniones y calificaciones están dispersas en foros y redes, lo que dificulta decidir qué historia elegir.

### Solución propuesta
**Lichtverse** (del alemán *Licht*, luz) es una plataforma web que reúne un catálogo de novelas visuales, permite guardar una lista personal de lectura y publicar reseñas con calificación. Así se **automatiza** la organización de la información y se ofrece un espacio ordenado para encontrar, seguir y compartir historias que sirvan de pausa saludable frente a la rutina diaria.

---

## 2. Características clave

1. **Catálogo de novelas visuales** con título, sinopsis, portada, año, género(s) y desarrollador.
2. **Registro e inicio de sesión** de usuarios con el sistema de autenticación de Django.
3. **Lista personal de lectura** con estados: _Quiero leer_, _Leyendo_, _Completada_ y _Abandonada_.
4. **Reseñas y calificaciones (1 a 5)** con validaciones personalizadas (longitud mínima, una reseña por usuario y novela).
5. **Búsqueda y filtros** por título, género y desarrollador.
6. **Panel de administración** para gestionar géneros, desarrolladores y novelas.
7. **Plantillas con herencia** (`base.html`) y diseño reutilizable.
8. **Formularios de Django** con mensajes de error claros y redirección tras envío exitoso.

---

## 3. Arquitectura cliente-servidor

El navegador (cliente) envía peticiones HTTP a Django (servidor), que consulta la base de datos mediante el ORM y devuelve una respuesta HTML.

```mermaid
flowchart LR
    subgraph Cliente
        A["🌐 Navegador web<br/>(HTML, CSS, JS)"]
    end
    subgraph Servidor
        B["⚙️ Servidor Django<br/>(URLs · Views · Templates)"]
        C["🔗 ORM de Django<br/>(Models)"]
    end
    subgraph Datos
        D[("🗄️ Base de datos<br/>SQLite")]
    end

    A -- "1. Petición HTTP (GET/POST)" --> B
    B -- "2. Consulta Python" --> C
    C -- "3. Consulta SQL" --> D
    D -- "4. Resultados" --> C
    C -- "5. Objetos Python" --> B
    B -- "6. Respuesta HTTP (HTML)" --> A
```

**Leyenda**
| Paso | Descripción |
|------|-------------|
| 1 | El usuario escribe una URL o envía un formulario. |
| 2–3 | Django usa el ORM, que traduce el código Python a SQL. |
| 4–5 | La base de datos devuelve filas, que se convierten en objetos. |
| 6 | Django genera el HTML y lo envía al navegador. |

---

## 4. Patrón MVT (Model – View – Template)

Django implementa una variante de MVC llamada **MVT**:

- **Model:** define la estructura de los datos y se comunica con la BD.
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
├── lichtverse/          # Configuración del proyecto (settings, urls)
├── catalogo/             # App 1: novelas, géneros y desarrolladores
├── usuarios/             # App 2: registro, login y perfil
├── resenas/              # App 3: reseñas y lista de lectura
├── templates/
│   └── base.html         # Plantilla base (herencia)
├── static/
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
    USUARIO ||--o{ LISTA_LECTURA : "tiene (ForeignKey)"
    NOVELA ||--o{ LISTA_LECTURA : "aparece en (ForeignKey)"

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
    }
    RESENA {
        int id
        int calificacion
        text comentario
        date fecha
    }
    LISTA_LECTURA {
        int id
        string estado
    }
```

---

## 6. Instalación y ejecución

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

---

## 7. Tecnologías

- Python 3
- Django
- SQLite
- HTML5 y CSS3 (plantillas de Django)
- Git y GitHub

---

## 8. Autor(es)

- _Tu nombre_ — Tercero de Informática
