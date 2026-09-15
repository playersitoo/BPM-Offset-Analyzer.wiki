# BPM & Offset Analyzer — Manual de Usuario

Bienvenido a la documentación oficial de **BPM & Offset Analyzer**, una herramienta modular de análisis de audio diseñada específicamente para optimizar el flujo de trabajo de los mappers de *osu!*.

---

## Índice de Contenidos

1. **[Introducción y Características](#introducción-y-características)**
2. **[Guía de Instalación y Primer Uso](#guía-de-instalación-y-primer-uso)**
3. **[Cómo Funciona el Análisis](#cómo-funciona-el-análisis)**
4. **[Manual Paso a Paso](#manual-paso-a-paso)**
5. **[Preguntas Frecuentes y Soporte](#preguntas-frecuentes-y-soporte)**

---

## 1. Introducción y Características
Esta aplicación automatiza la detección de cambios de BPM y offsets directamente desde archivos de audio, permitiendo a los creadores ahorrar tiempo en la sincronización rítmica.

* **Interfaz intuitiva:** Diseñada bajo un entorno oscuro minimalista.
* **Procesamiento local:** Todo el análisis se realiza de forma interna en tu ordenador mediante scripts optimizados en Python.
* **Compatibilidad:** Diseñada para integrarse perfectamente con las necesidades de mapeo en *osu!*.

---

## 2. Guía de Instalación y Primer Uso
1. Dirígete a la sección de **Releases** del repositorio y descarga el archivo comprimido `.zip` correspondiente a la versión Alfa.
2. Descomprime el archivo en la ubicación que prefieras.
3. Abre la carpeta resultante y busca el archivo ejecutable (`main.exe`) dentro de la carpeta `main/`.
4. Consulta el archivo `README.txt` incluido en la raíz del paquete si necesitas referencias rápidas en distintos idiomas.

---

## 3. Cómo Funciona el Análisis
El motor de la app examina los transitorios de audio y la densidad espectral para estimar los puntos de golpe (*beats*) principales y las variaciones de tempo, arrojando un listado detallado de marcas de tiempo (*offsets*) y pulsaciones por minuto (BPM).

---

## 4. Manual Paso a Paso
1. **Inicia la aplicación** ejecutando el archivo principal.
2. **Carga el archivo de audio** del tema que desees analizar.
3. **Ejecuta el análisis** y espera a que el sistema procese las métricas.
4. **Revisa la lista de resultados** generada en pantalla con los cambios de BPM y sus respectivos tiempos exactos.

---

## 5. Preguntas Frecuentes y Soporte
* **¿Qué hago si el análisis difiere ligeramente del ritmo?** *(Próximamente sección de ajuste manual)*.
* **¿Dónde reportar errores?** Puedes abrir una incidencia (*Issue*) directamente en el repositorio de GitHub del proyecto.