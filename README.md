# PPS Unidad 1 – Actividad Sandboxing

Este repositorio contiene la actividad de sandboxing de la Unidad 1 de Puesta en Producción Segura, en la que se ejecuta una aplicación de notas en Python dentro de un entorno controlado usando Firejail y entornos virtuales (`venv`).

---

## Contenido del repositorio

- `sandbox-notas.md`: Documento con todos los pasos y explicaciones para ejecutar la aplicación de notas en un sandbox de Firejail utilizando un entorno virtual de Python.
- `reflexion-lenguaje.md`: Reflexión teórica sobre el concepto de sandboxing, los riesgos que mitiga, ejemplos de uso y sus limitaciones.
- `notas/`: Código de la aplicación de notas, incluyendo `requirements.txt` y los scripts de Python necesarios para su ejecución.

---

## Resumen de la práctica

1. Se prepara un directorio en el sistema anfitrión (`~/firejail-home`) que contiene el proyecto `PPSUnidad1-ActividadSandboxingRRF`, incluyendo la aplicación de notas y su `requirements.txt`.  
2. Se lanza un entorno controlado con **Firejail** utilizando la opción `--private=~/firejail-home`, de forma que este directorio actúa como `$HOME` dentro del sandbox y limita la visibilidad del sistema de archivos.
3. Dentro del sandbox se crea un entorno virtual de Python (`python3 -m venv sandbox`), se activa y se instalan las dependencias de la aplicación mediante `pip install -r requirements.txt`. 
4. La aplicación de notas se ejecuta desde el entorno virtual, garantizando que tanto el acceso a recursos del sistema como las librerías de Python quedan bajo control dentro del entorno aislado. 

---

## Cómo reproducir la práctica

1. Clonar o descargar este repositorio en la máquina local.
2. Seguir las instrucciones paso a paso descritas en `sandbox-notas.md`.
3. Comprobar que la aplicación de notas funciona correctamente dentro del sandbox y que todas las capturas necesarias se guardan en la carpeta `capturas/`.

---

## Conclusiones

El uso combinado de Firejail y entornos virtuales de Python proporciona un enfoque práctico para probar aplicaciones en un entorno controlado, evitando que posibles errores o vulnerabilidades afecten al sistema anfitrión y manteniendo aisladas las dependencias del proyecto. 
