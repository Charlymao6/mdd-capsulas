# FisicTech: Cápsulas de Aprendizaje para Educación Física

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2FCharlymao6%2FcapsulasFisicTechMDD)

**FisicTech** es un Material Didáctico Digital (MDD) diseñado bajo un enfoque de **microaprendizaje (micro-learning)** y fundamentado en la **Teoría del Aprendizaje Experiencial de Kolb**. Su propósito fundamental es ayudar a los estudiantes universitarios y jóvenes (16 a 28 años) a optimizar su técnica corporal, evitar lesiones biomecánicas y fomentar un acondicionamiento físico reflexivo y autónomo.

Este proyecto ha sido desarrollado por **Carlos Manuel Alpuche Ortiz** como parte de la *Maestría en Tecnologías para el Aprendizaje y el Conocimiento* de la **Universidad Juárez Autónoma de Tabasco (UJAT)**, División Académica de Ciencias y Tecnologías de la Información (DACYTI).

---

## 🚀 Características Principales

*   **Contraste Visual Postural:** Videos cortos (<2 min) en formato de pantalla dividida (*split-screen*) que contrastan la postura correcta frente al error biomecánico común.
*   **Aprendizaje Experiencial (Kolb):** Conexión inmediata entre la teoría biomecánica y el esquema corporal a través del análisis activo.
*   **Rúbrica e Instrumento de Autoevaluación:** Un panel interactivo que incluye un cronómetro de práctica y un contador de repeticiones para que el alumno monitoree su progreso en tiempo real.
*   **Diseño Web Responsivo:** Optimizado para dispositivos móviles, facilitando su uso directamente en el lugar de entrenamiento.

---

## 📂 Contenido del Catálogo

La biblioteca incluye tres módulos/cápsulas clave de acondicionamiento y pilates:
1.  **The Hundred (El Cien):** Enfoque en calentamiento y estabilidad central (Core).
2.  **El Roll Up:** Enfocado en el estiramiento al frente y articulación de la columna.
3.  **El Teaser (La V):** Estabilidad del Core y postura fundamental avanzada.

---

## 🛠️ ¿Cómo subir y desplegar este proyecto en GitHub Pages?

Para publicar este material y hacerlo accesible a tus alumnos o profesores de forma gratuita en la web mediante **GitHub Pages**, sigue estos sencillos pasos desde la terminal de tu computadora:

### Paso 1: Configurar el Repositorio de Git
Si aún no has iniciado sesión en Git o no has añadido tus archivos a Git, ejecuta los siguientes comandos en la terminal dentro de esta carpeta:

```bash
# 1. Asegurar que Git está inicializado (ya lo hemos preparado por ti)
git status

# 2. Agregar todos los archivos al área de preparación (stage)
git add .

# 3. Crear el primer commit con el proyecto preparado
git commit -m "Initial commit: FisicTech preparado para despliegue"
```

### Paso 2: Crear el repositorio en tu cuenta de GitHub
1. Entra a tu cuenta en [GitHub](https://github.com/) y haz clic en **New** (Nuevo Repositorio).
2. Nombra tu repositorio (por ejemplo: `FisicTech` o `MDD`).
3. Elige que sea **Público** (es un requisito para usar GitHub Pages de forma gratuita).
4. No selecciones añadir README, .gitignore o licencia (ya los tenemos listos).
5. Haz clic en **Create repository** (Crear repositorio).

### Paso 3: Vincular y subir tu proyecto a GitHub
GitHub te mostrará unos comandos en pantalla similares a los siguientes. Cópialos y ejecútalos en la terminal de tu proyecto:

```bash
# Vincular el repositorio local con el de GitHub (reemplaza con tu usuario y nombre de repo)
git remote add origin https://github.com/TU_USUARIO/NOMBRE_DEL_REPOSITORIO.git

# Renombrar la rama principal a 'main'
git branch -M main

# Subir los archivos a GitHub
git push -u origin main
```

*(Nota: Como los videos pesan entre 14MB y 40MB, la primera subida puede tardar unos minutos dependiendo de la velocidad de tu internet).*

### Paso 4: Habilitar GitHub Pages
Una vez que tus archivos estén en GitHub:
1. Entra a tu repositorio en el sitio web de GitHub.
2. Ve a la pestaña **Settings** (Configuración) en el menú superior.
3. En la barra lateral izquierda, busca la sección **Code and automation** y haz clic en **Pages**.
4. En la sección **Build and deployment**, bajo **Source**, asegúrate de que esté seleccionado **Deploy from a branch**.
5. Bajo **Branch**, selecciona la rama `main` y la carpeta `/ (root)`. Haz clic en **Save** (Guardar).
6. ¡Listo! Espera alrededor de 1 a 2 minutos. GitHub generará un enlace público en la parte superior de esa misma sección con una estructura similar a:
   `https://TU_USUARIO.github.io/NOMBRE_DEL_REPOSITORIO/`

---

## ⚡ ¿Cómo desplegar en Vercel?

Vercel detecta automáticamente este proyecto como una aplicación estática y la despliega al instante de forma gratuita con cabeceras de seguridad y optimización de caché ya configuradas.

### Método Rápido (Un solo clic)
1. Haz clic en el botón **Deploy with Vercel** al inicio de este archivo.
2. Inicia sesión con tu cuenta de GitHub.
3. Asigna un nombre al repositorio que se creará en tu cuenta (o vincula el existente).
4. Haz clic en **Create** (Crear) y Vercel se encargará del resto.

### Método Manual desde el Dashboard de Vercel
1. Entra a tu panel de **[Vercel](https://vercel.com/)** y haz clic en **Add New...** -> **Project**.
2. Selecciona e importa tu repositorio de GitHub `capsulasFisicTechMDD`.
3. En la configuración de construcción (*Build and Development Settings*), deja todo por defecto (Vercel detectará el archivo `index.html` automáticamente).
4. Haz clic en **Deploy**.
5. Vercel te proporcionará un enlace permanente y gratuito de producción (ej. `https://capsulas-fisic-tech-mdd.vercel.app`).

---

## 📄 Requisitos Técnicos
El proyecto está construido completamente con tecnologías web nativas y estáticas:
- **HTML5** para la estructura semántica y reproductores de video locales.
- **CSS3 Vanilla** para el diseño premium y animaciones fluidas (sin frameworks externos).
- **JavaScript ES6+** para el control del cronómetro, contador de repeticiones y la navegación de cápsulas.
