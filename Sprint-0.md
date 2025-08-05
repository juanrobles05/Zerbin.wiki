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
| Juan Pablo Rúa Cartagena       | jpruac@eafit.edu.co           | Diseñador de producto / UX    |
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


## Descripción del proceso de interacción


**Ciudadano**
**Paso a paso:**

**1.**	Abre la aplicación móvil en su dispositivo.

**2.**	Se le solicita permiso para acceder a la cámara y a la ubicación.

**3.**	Toma una fotografía con la app (por ejemplo, escombros sobre un jardín).

**4.**	La app obtiene automáticamente su ubicación usando el GPS.

**5.**	El ciudadano confirma el envío.

**6.**	La app envía la imagen y coordenadas al backend por medio de la API REST.

**7.**	El usuario recibe una notificación o mensaje de confirmación.

<img width="339" height="614" alt="Imagen2" src="https://github.com/user-attachments/assets/0c304f6c-108a-496b-877a-b8bc3d0bd87a" />


**Administrador**
**Paso a paso:**

**1.**	Ingresa al sistema del backend desde una interfaz sencilla.

**2.**	Se autentica.

**3.**	Consulta los registros enviados por los ciudadanos (imágenes + ubicación).

**4.**	Puede visualizar estadísticas, descargar evidencias o revisar logs.

**5.**	Realiza acciones de mantenimiento, revisión o exportación de datos.

<img width="286" height="669" alt="Imagen3" src="https://github.com/user-attachments/assets/fd0c42ce-ebd3-4b82-ac1d-6b3ea82ce5d9" />

## Glosario de términos

- **Aplicación móvil multiplataforma:** aplicación que puede ejecutarse en múltiples sistemas operativos móviles (Android, iOS) utilizando un único código base. En este caso, se desarrolla con React Native.

- **React Native:** framework de JavaScript desarrollado por Meta para crear aplicaciones móviles multiplataforma. Permite escribir una sola base de código que se ejecuta tanto en Android como en iOS, accediendo a funcionalidades nativas del dispositivo como cámara y GPS.

- **Backend en Python:** parte del sistema que opera en el servidor. Gestiona la lógica de negocio, almacenamiento de datos y manejo de solicitudes provenientes de la aplicación. Se desarrolla usando un framework de Python como Django, Flask o FastAPI.

- **Captura de imágenes:** funcionalidad de la app que permite al usuario tomar una fotografía usando la cámara del dispositivo. Esta imagen será enviada al servidor para su almacenamiento o procesamiento.

- **Geolocalización:** proceso mediante el cual se obtiene la ubicación geográfica (latitud y longitud) del dispositivo móvil del usuario, utilizando sensores como el GPS. Permite registrar el lugar donde fue tomada la fotografía.

- **API REST:** estilo de arquitectura para el diseño de servicios web. Permite que la app móvil se comunique con el backend mediante solicitudes HTTP (GET, POST, etc.) para enviar o recibir datos.

- **Permisos del sistema:** autorizaciones solicitadas al usuario por parte de la aplicación para acceder a recursos sensibles del dispositivo, como la cámara, la ubicación o el almacenamiento.

- **Administrador del sistema:** persona encargada de supervisar, mantener y gestionar la plataforma desde el backend. Tiene acceso a los datos enviados por los usuarios y puede analizarlos o exportarlos.

- **Servidor:** computadora o instancia en la nube donde se aloja el backend. Recibe datos desde la app móvil, los procesa y los almacena, y responde a las solicitudes del usuario o administrador.

- **Base de datos:** sistema que almacena estructuradamente la información enviada por los usuarios, como las imágenes capturadas, coordenadas GPS, fechas y demás datos relevantes.

- **Comunicación cliente-servidor:** modelo en el que la app móvil (cliente) envía solicitudes al backend (servidor) para guardar o consultar información. El backend procesa estas solicitudes y devuelve respuestas.

# Sección 2. Determinación de necesidades 

## Requisitos funcionales

**1.	Información General**

-	**Fecha de reunión:** 02 de Agosto de 2025 a las 10:00 a.m.

-	**Participantes:** 

**- Cliente:** Juan Gui Flórez G.

**-** Lorena Goez Ruiz
 
**-** Santiago Palacios García
 
**-** Juan Manuel Montoya Arango
 
**-** Juan Diego Robles de la Ossa

-	**Modalidad:** Reunión virtual por Google meet

-	**Objetivo:** Información general del proyecto y levantamiento de requisitos de la aplicación.

-	**Nota:** La reunión fue grabada y compartida al resto de miembros del equipo para hacerlos conocedores de la información tratada en la misma.

**2.	Técnicas de Elicitación Usadas**

| Técnica                     | Descripción                                                       | Aplicación                                                                                      |
|----------------------------|-------------------------------------------------------------------|--------------------------------------------------------------------------------------------------|
| Entrevista                 | Reunión directa con el cliente para hacer preguntas clave y recoger ideas. | Se hizo una reunión virtual donde se conversó sobre funcionalidades esperadas de la app. Se tomaron notas en vivo. |
| Exploración de antecedentes| Comparación con otras apps similares.                             | Se revisaron apps como Litterati y TrashOut para identificar funcionalidades comunes y diferenciales. |


**3.	Requisitos Funcionales Identificados**

| ID   | Requisito Funcional                                                                 | Prioridad | Observaciones                                                                 |
|------|--------------------------------------------------------------------------------------|-----------|-------------------------------------------------------------------------------|
| RF1  | El sistema permite al usuario tomar fotos de los residuos con su dispositivo móvil  | ALTA      | Confirmado por el cliente                                                    |
| RF2  | El sistema captura automáticamente la ubicación geográfica del usuario              | ALTA      | Puede usar GPS del dispositivo                                               |
| RF3  | El sistema permite al usuario seleccionar manualmente una ubicación                 | MEDIA     | Útil cuando el usuario sube foto luego                                       |
| RF4  | El sistema envía la información del residuo y ubicación a una base de datos         | ALTA      | Integración con la base de datos definida                                    |
| RF5  | El sistema envía una notificación a los encargados de recoger el residuo            | MEDIA     | Dependerá de integración con entidades públicas                              |
| RF6  | El sistema puede clasificar el tipo de residuo usando un modelo de IA               | ALTA      | Cliente interesado en automatizar el reconocimiento                          |
| RF7  | El sistema debe dar prioridad a los residuos según variables como tipo, tamaño y ubicación | ALTA | Requiere lógica adicional en backend                                          |
| RF8  | Se debe dar mayor prioridad a residuos de rápida descomposición                     | MEDIA     | Puede usar clasificación previa como input                                   |
| RF9  | El sistema debe tener un sistema de recompensas (cupones, puntos, etc.)             | MEDIA     | Cliente quiere motivar la participación ciudadana                            |
| RF10 | Se enviarán notificaciones push al usuario con avisos de recolección                | BAJA      | Opcional, pero mejora la experiencia                                          |
| RF11 | El usuario puede ver un dashboard con todos sus reportes pasados                    | BAJA      | Puede ser una vista tipo historial simple                                    |
| RF12 | El sistema permite subir fotos ya existentes y darles ubicación manual              | MEDIA     | Útil para reportes diferidos                                                 |
| RF13 | El sistema permite reportar sin registro, pero sin acceder a recompensas            | BAJA      | Requiere lógica condicional según usuario                                    |

## Exploración de Antecedentes

•	**Litterati:**

URL: <https://www.litterati.org/>
Pantallas: 

<img width="458" height="198" alt="Imagen4" src="https://github.com/user-attachments/assets/3b475ab7-07ef-414f-83b9-16adcaffe226" />
<img width="1050" height="486" alt="Imagen5" src="https://github.com/user-attachments/assets/b1ee2a02-3358-45d7-bbb0-092d089cad8e" />
<img width="1050" height="351" alt="Imagen6" src="https://github.com/user-attachments/assets/1313560e-9929-4218-b1d6-4420ad213a6c" />



