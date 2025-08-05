# Sección 1. Generalidades del Proyecto

## Descripción del problema y su solución software


A lo largo de los años, la ciudad de Medellín se ha enfrentado a un problema creciente relacionado con la disposición inadecuada de los residuos sólidos. Aunque se han implementado campañas de concientización ciudadana e incluso sanciones económicas para quienes incumplen la normatividad, la situación continúa agravándose. 

La acumulación de basuras en lugares no autorizados ha generado consecuencias serias como la obstrucción de sistemas de alcantarillado, el aumento de riesgos para la salud pública, la proliferación de vectores, y el deterioro estético del espacio urbano. Este problema no solo compromete la calidad de vida de los habitantes, sino también la sostenibilidad ambiental y la operatividad de los sistemas de recolección y disposición final.

Según cifras recientes, Medellín produce diariamente entre 1.900 y 2.000 toneladas de residuos sólidos, los cuales son enviados al relleno sanitario La Pradera, ubicado en el municipio de Donmatías, al norte del Valle de Aburrá. Este sitio no solo recibe los desechos de Medellín, sino también de cerca de 40 municipios de Antioquia, acumulando un total regional que supera las 3.300 toneladas por día. Esta presión constante ha llevado a que La Pradera alcanzara su vida útil en abril del año 2024, situación que ha encendido las alarmas sobre la necesidad urgente de mejorar los procesos de gestión de residuos en la ciudad y en la región metropolitana.

De acuerdo con datos de la Alcaldía de Medellín y publicaciones en medios locales, cada habitante de la ciudad genera, en promedio, 0,57 kilogramos de residuos al día. Esto equivale a aproximadamente 1.600 toneladas diarias solo en el área urbana, lo cual representa una cifra considerable que evidencia la magnitud del problema. A lo largo de un año, la ciudad puede llegar a generar más de 600.000 toneladas de residuos, muchos de los cuales terminan en el relleno sanitario sin ningún tipo de proceso previo de clasificación o aprovechamiento.

A pesar de los esfuerzos institucionales por promover el reciclaje, la tasa de aprovechamiento en Medellín se mantiene alrededor del 15 al 16 %, lo que indica que una gran mayoría de los residuos sigue siendo tratada como basura común, sin distinguir entre materiales que podrían ser reutilizados o valorizados. Esto refleja no solo una debilidad en las estrategias de cultura ciudadana, sino también una limitación en las herramientas tecnológicas y operativas disponibles para las entidades encargadas de la gestión de residuos.

En un intento por reducir esta carga sobre el sistema, iniciativas como la de la Fundación Aburrá Verde han logrado evitar que más de 29.000 toneladas de residuos lleguen a La Pradera en lo corrido del año 2024, a través de procesos de reciclaje y clasificación. Sin embargo, este tipo de esfuerzos aún son insuficientes frente al volumen total de residuos generados en la ciudad. La presión sobre el sistema sigue aumentando y las consecuencias son visibles en diferentes puntos del territorio urbano, donde es común encontrar acumulaciones de basura en zonas verdes, andenes, quebradas, y esquinas transitadas, afectando directamente la salud y la imagen urbana.

Ante esta problemática, se evidencia la necesidad de adoptar soluciones que fortalezcan la capacidad de respuesta de las entidades públicas y privadas, al tiempo que se promueve la participación activa de la ciudadanía. En ese sentido, la propuesta de un sistema como Zerbin se enmarca como una herramienta tecnológica que busca integrar el uso de dispositivos móviles, la geolocalización y el reporte ciudadano como una estrategia efectiva para identificar puntos críticos de acumulación de residuos. 

Aunque esta sección se centra en el diagnóstico del problema, es importante señalar que la tecnología puede jugar un papel crucial en la detección, análisis y mitigación del impacto ambiental derivado de la mala disposición de basuras en Medellín.


## Personas y roles del proyecto

| Persona                         | Correo                        | Rol                        |
|---------------------------------|-------------------------------|----------------------------|
| Juan Diego Robles de la Ossa   | jdroblesl@eafit.edu.co        | Scrum Master               |
| Yasir Enrique Blandon Varela   | yeblandonv@eafit.edu.co       | Arquitecto de Software     |
| Santiago Palacio García        | spalaciog5@eafit.edu.co       | Tester                     |
| Juan Pablo Rúa Cartagena       | jpruac@eafit.edu.co           | Experiencia de Usuario     |
| Lorena Goez Ruiz               | lgoezr1@eafit.edu.co          | Desarrolladora de software |
| Juan Manuel Montoya Arango     | jmmontoya5@eafit.edu.co       | Desarrollador de software  |


## Público objetivo y contexto

**1.	Actores que interactúan con la aplicación.**

-	**Usuario final:** persona que utiliza la app móvil. Es un ciudadano que necesita capturar imágenes, registrar su ubicación y enviar los reportes a la entidad encargada para que acudan a recolectar las basuras que hay en el lugar.

**Características:**

Usa dispositivos móviles con iOS o Android.
No requiere conocimientos técnicos avanzados.
Busca facilidad de uso, respuesta rápida y confianza en el manejo de sus datos.

-	**Administrador del sistema:** persona encargada de gestionar los reportes que se realizan y monitorear el funcionamiento general del sistema.

**Características:**

Accede al servidor a través de una interfaz sencilla.
Gestiona logs, monitoreo y base de datos.
Puede estar involucrado en la toma de decisiones operativas.


**2.	Sistemas de software y hardware que interactúan.**

-	**Dispositivo Móvil del Usuario**

**Hardware:** teléfonos móviles con cámara, GPS y conexión a internet (4G/5G/Wi-Fi).
**Software:** sistema operativo (Android/iOS), app desarrollada en React Native.


-	**Servidor Backend**

**Hardware:** servidor físico o en la nube (AWS, Azure, GCP, etc.).
**Software:** backend en Python (Django/Flask/FastAPI), motor de base de datos (ej. PostgreSQL), servidor de archivos o almacenamiento de imágenes (S3, local o similar), API REST.


-	**Servicios Externos (opcional)**

**Servicios de mapas:** Google Maps, Mapbox u OpenStreetMap para ubicar puntos geográficos.
**Servicios de autenticación (si se requiere):** Firebase Auth, Auth0, OAuth, etc.

**3.	Diagrama de contexto**

![Imagen1](https://github.com/user-attachments/assets/db951b2a-0f20-4ecc-a2c3-809acbaa0373)


