# Generador TSP – Diseño de Modas IDC

Aplicación web de una sola página para elaborar, validar y exportar el **Trabajo de Suficiencia Profesional (TSP)** del programa de Diseño de Modas del IDC. El sistema guía al usuario mediante un formulario por pasos, incorpora ayudas de redacción asistida, genera referencias en formato APA y permite exportar el contenido a Word y PowerPoint desde plantillas integradas en la propia aplicación.[file:1]

## Descripción

El archivo `index.html` contiene toda la aplicación en un único documento HTML, incluyendo estructura, estilos, lógica JavaScript y recursos incrustados. La interfaz presenta un flujo guiado de 8 pasos, desde los datos institucionales hasta conclusiones y recomendaciones, con barra de progreso, validaciones por campo, tablas dinámicas y almacenamiento local automático.[file:1]

## Funcionalidades principales

- Formulario guiado en 8 pasos para construir el TSP de Diseño de Modas.[file:1]
- Validación de campos obligatorios, límites de palabras, formato de DNI, año y palabras clave.[file:1]
- Guardado automático en `localStorage` para recuperar el avance del usuario.[file:1]
- Sugerencias de redacción asistida por IA en pestañas de requisitos, prompt y ejemplo.[file:1]
- Generador de citas y referencias en formato APA para distintos tipos de fuente.[file:1]
- Tablas dinámicas para funciones, hallazgos y plan de mejora.[file:1]
- Exportación del informe a `.docx` desde plantilla institucional embebida.[file:1]
- Exportación de presentación `.pptx` de 15 diapositivas con reemplazo automático de contenido.[file:1]
- Soporte para instalación como aplicación web y funcionamiento orientado a uso local/offline.[file:1]

## Estructura del formulario

La aplicación organiza el contenido académico en las siguientes secciones:[file:1]

1. Carátula y datos institucionales.[file:1]
2. Dedicatoria y agradecimientos.[file:1]
3. Resumen ejecutivo e introducción.[file:1]
4. Capítulo 1: marco teórico.[file:1]
5. Capítulo 2: contexto laboral.[file:1]
6. Capítulo 3: desarrollo de la actividad profesional.[file:1]
7. Capítulo 4: análisis de productos, hallazgos y plan de mejora.[file:1]
8. Conclusiones, recomendaciones y referencias.[file:1]

## Tecnologías utilizadas

- HTML5 para la estructura de la aplicación.[file:1]
- CSS3 embebido para el sistema visual, componentes y diseño responsivo.[file:1]
- JavaScript vanilla para validaciones, persistencia, generación documental y manejo de interfaz.[file:1]
- `localStorage` para persistencia local de datos del formulario.[file:1]
- `JSZip` cargado dinámicamente para la generación de archivos PowerPoint.[file:1]
- Google Fonts para la tipografía de la interfaz (`Bricolage Grotesque`, `Manrope` y `JetBrains Mono`).[file:1]

## Uso

1. Abrir `index.html` en un navegador moderno.[file:1]
2. Completar los campos del formulario en el orden propuesto.[file:1]
3. Utilizar los botones de ayuda IA o de cita APA cuando sea necesario.[file:1]
4. Añadir registros en las tablas dinámicas para funciones, hallazgos y mejoras.[file:1]
5. Revisar el progreso y corregir los campos marcados como incompletos o inválidos.[file:1]
6. Exportar el contenido final a Word o PowerPoint.[file:1]

## Consideraciones

- La aplicación fue diseñada específicamente para el contexto académico del TSP de Diseño de Modas del IDC.[file:1]
- Los textos generados por los asistentes integrados se presentan como referencias guía y deben ser reemplazados por la experiencia real del egresado.[file:1]
- El archivo concentra una gran cantidad de lógica y recursos en un solo documento, por lo que su mantenimiento puede beneficiarse de una futura modularización en archivos separados (`html`, `css`, `js` y plantillas).[file:1]

## Archivo principal

- `index.html`: contiene toda la aplicación, incluidas la interfaz, la lógica de negocio, los validadores, las plantillas de exportación y los asistentes de redacción.[file:1]
