# 🚀 Automatización de Pruebas **Full Stack** (UI & API) con Python

## ✨ Visión General del Proyecto

Este proyecto implementa un *framework* robusto de automatización de pruebas diseñado para abarcar la interfaz de usuario (UI) y los servicios de *backend* (API). El objetivo principal es asegurar la calidad de la aplicación *web* **"SauceDemo"** y validar la funcionalidad de la API **JSONPlaceholder**, utilizando **Python** como lenguaje principal y **Pytest** como *runner* de pruebas.

---

## 🎯 Objetivos Clave

* **Implementación de Page Object Model (POM):** Estructura modular y mantenible para la automatización de la interfaz de usuario con Selenium.
* **Manejo de Datos Externos:** Uso de archivos **CSV/JSON** y la librería **Faker** para la gestión dinámica de datos de prueba.
* **Generación de Evidencia:** Creación de **Reportes HTML** detallados, **Logging** completo de la ejecución y **Capturas de Pantalla** automáticas en caso de fallas.
* **Pruebas de API:** Validación de *endpoints* de la API (GET, POST, DELETE) utilizando la librería **Requests**, incluyendo la verificación de códigos de estado HTTP y la estructura de las respuestas JSON.

---

## 🛠️ Stack Tecnológico

| Categoría | Herramienta | Descripción |
| :--- | :--- | :--- |
| **Lenguaje** | Python 3.x | El núcleo del *framework*. |
| **Runner de Pruebas** | Pytest | Entorno flexible para la ejecución y gestión de pruebas. |
| **Web UI Testing** | Selenium WebDriver | Automatización de interacciones del navegador. |
| **API Testing** | Requests | Cliente HTTP para interactuar con los servicios API. |
| **Generación de Datos** | Faker | Generación de datos de prueba dinámicos y realistas. |
| **Data Management** | CSV / JSON | Fuentes externas para datos de prueba. |
| **Version Control** | Git & GitHub | Control de versiones y colaboración. |
| **Reportes** | Pytest-HTML | Extensión para generar reportes ricos en detalles. |
| **Logging** | Módulo `logging` de Python | Seguimiento y registro de la ejecución. |


## Instalación 
```
instalar VScode
instalar pyton en CScode
instalar pyton en windows
instalar manejador de paquetes PIP ---> pip install pip

instalar dependencias del proyecto ---> pip install -r requirements.txt
```


## Ejecución de pruebas 
Para iniciar la ejecución de las pruebas se debe ejecutar la siguiente línea:
```bash
python -m run_test.py -v
```


## Reportes
Al ejecutar `run_test.py`, se genera un archivo HTML en la carpeta raiz, se registra información en el archivo de logs y se realizan capturas de pantalla en caso de que la prueba falle.



- **Capturas de pantalla** para pruebas fallidas

- **Logging**: incluyen información sobre:
    - Mensajes de inicio y finalización de pruebas.
    - Errores encontrados durante la ejecución.
    - Interacciones con la interfaz de usuario y las APIs.


## Pruebas incluidas 
- test Login (faker)
- test carrito
- API (JSONPlaceholder): GET users, POST create user, DELETE user, validaciones de cádigos HTTP, validaciones de estructura JSON.


## Manejo de datos de prueba 
- En la carpeta `datos` se incluyen archivos como:
    - `data_login.csv` -> datos de usuarios válidos o inválidos
    - `productos.json` -> datos de productos para validación


## 🌐 Conclusión
Este proyecto establece una base escalable y mantenible para la automatización de QA, abarcando tanto el frontend como el backend. La implementación de POM, el manejo robusto de datos y la generación automática de reportes de calidad garantizan una solución de pruebas profesional y eficiente que puede ser fácilmente extendida para cubrir nuevos casos de prueba y configuraciones de entorno.