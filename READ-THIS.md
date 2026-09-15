BPM & Offset Analyzer — Manual de Usuario
# 1.
Bienvenido a la documentación oficial de BPM & Offset Analyzer, una herramienta modular de análisis de audio desarrollada específicamente para optimizar el flujo de trabajo de los mappers de osu!.

Índice de Contenidos
[Introducción y Características]

[Guía de Instalación y Primer Uso]

[Cómo Funciona el Análisis]

[Manual Paso a Paso]

[Preguntas Frecuentes y Soporte]

1. Introducción y Características
Esta aplicación automatiza la detección de cambios de BPM y offsets directamente desde archivos de audio, permitiendo a los creadores de mapas ahorrar tiempo en la sincronización rítmica.

Interfaz intuitiva: Diseñada bajo un entorno oscuro minimalista.

Procesamiento local: Todo el análisis se realiza de manera interna en tu PC mediante scripts optimizados en Python.

Compatibilidad: Diseñado para integrarse perfectamente con las necesidades de mapeo en osu!.

2. Guía de Instalación y Primer Uso
Dirígete a la sección de Releases del repositorio y descarga el archivo comprimido .zip correspondiente a la versión Alpha.

Descomprime el archivo en cualquier ubicación de tu preferencia.

Abre la carpeta resultante y busca el archivo ejecutable (main.exe) dentro de la carpeta main/.

Consulta el archivo README.txt incluido en la raíz del paquete si necesitas referencias rápidas en distintos idiomas.

3. Cómo Funciona el Análisis
El motor de la app examina los transitorios de audio y la densidad espectral para estimar los puntos de golpe (beats) principales y las variaciones de tempo, arrojando una lista detallada de marcas de tiempo (offsets) y pulsaciones por minuto (BPM).

4. Manual Paso a Paso
Inicia la aplicación ejecutando el archivo principal.

Carga el archivo de audio del tema que deseas analizar.

Ejecuta el análisis y aguarda a que el sistema procese las métricas.

Revisa la lista de resultados generada en pantalla con los cambios de BPM y sus respectivos tiempos exactos.

5. Preguntas Frecuentes y Soporte
¿Qué hago si el análisis difiere ligeramente del ritmo?: (Próximamente sección de ajuste manual).

¿Dónde reportar errores?: Puedes abrir un Issue directamente en el repositorio de GitHub del proyecto.
