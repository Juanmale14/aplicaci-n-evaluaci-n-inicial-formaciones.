📊 Encuesta de Evaluación Inicial - Formación IA

Una aplicación web interactiva en tiempo real para recopilar, analizar y proyectar las respuestas de la evaluación inicial de los participantes en cursos de formación sobre Inteligencia Artificial y Competencia Digital.

🚀 Características Principales

Sincronización en Directo: Conexión mediante API JSON ligera con Google Sheets y Google Forms a través de Google Apps Script.

Paneles Visuales e Interactivos (Chart.js):

Bloque 1: Frecuencia y distribución de las herramientas de IA más utilizadas en el día a día + Nube dinámica de herramientas.

Bloque 2: Autoevaluación en escala (0 a 10) de Conocimientos de IA vs. Competencia Digital, cálculo automático de medias y brecha digital.

Bloque 3: Buscador inteligente por palabras clave en las expectativas y propuestas de los alumnos.

Modo Proyección (Pantalla Grande):

Presentación tipo diapositivas diseñada para proyecciones en aula o conferencias.

Navegación fluida por teclado (flechas ◄ ► y espacio) o controles táctiles.

Panel de Administración Protegido:

Acceso mediante PIN de seguridad.

Gestión de enlaces directos a Google Forms y Google Sheets.

Código de Google Apps Script integrado listo para copiar y pegar.

Exportación de Informes:

PDF: Generación automática de un informe visual completo de varias páginas con estadísticas, tablas de frecuencia por nivel y gráficos integrados.

Excel (.xlsx): Descarga estructurada de todas las respuestas recolectadas.

Interfaz de Usuario Moderna:

Paleta de colores Pastel Blue adaptada.

Selector de Modo Claro / Modo Oscuro (Dark Mode).

Diseño 100% responsive optimizado para proyectores, portátiles, tablets y móviles.

📁 Estructura del Proyecto

.
├── index.html                       # Aplicación web completa (Single File App)
├── Guia_Conexion_Google_Sheets.md   # Guía paso a paso para configurar Apps Script
└── README.md                        # Documentación del proyecto


🛠️ Tecnologías Utilizadas

Frontend: HTML5, CSS3 (Variables CSS, Flexbox, Grid), JavaScript (Vanilla ES6+).

Tipografía e Iconos: Plus Jakarta Sans, FontAwesome 6.

Visualización de Datos: Chart.js.

Exportación: jsPDF y SheetJS (xlsx).

Backend Serverless: Google Sheets + Google Apps Script (Web App Endpoint JSON).

🏁 Modo de Uso Rápido

Abrir la Aplicación:
Abre el archivo index.html en cualquier navegador web moderno. No requiere servidores locales ni instalaciones adicionales.

Conectar con tu Google Sheet:
Sigue las instrucciones detalladas en la Guía de Conexión con Google Sheets para publicar tu hoja de cálculo mediante Apps Script.

Configurar la App:

Haz clic en la pestaña Administración.

Pega la URL generada por Google Apps Script en el campo de configuración.

Proyectar y Analizar:

Regresa a la Pestaña Usuarios.

Haz clic en "Modo Proyección" para presentar los resultados a los alumnos durante la sesión de formación.


✒️ Autor y Créditos

Desarrollado por El loco de la mochila (2026). https://blogsaverroes.juntadeandalucia.es/ellocodelamochila/
