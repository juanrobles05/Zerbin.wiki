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
| RF13 | El sistema permite reportar sin registro, pero sin acceder a recompensas            | BAJA      | Requiere lógica condicional según usuario                                    
| RF14 | El usuario puede capturar múltiples fotos para un mismo reporte                     | BAJA     | Mejora el contexto visual del residuo                                        
| RF15 | El usuario puede editar un reporte que haya enviado previamente                     | MEDIA     | Útil para corregir errores o añadir info                                     |
| RF16 | El usuario puede cambiar manualmente la clasificación sugerida por el sistema      | MEDIA     | Importante para corregir errores de la IA                                    |
| RF17 | El usuario puede ver estadísticas personales sobre su impacto y participación      | MEDIA     | Motiva la continuidad del uso de la app                                      |
| RF18 | El sistema permite canjear puntos por recompensas del catálogo disponible          | MEDIA     | Requiere validación de stock y lógica de canje                               |
| RF19 | El usuario recibe actualizaciones sobre el estado del reporte de recolección       | MEDIA     | Aporta trazabilidad y mejora la confianza                                    |
| RF20 | El sistema debe permitir el inicio de sesión y registro de usuarios                | BAJA      | Necesario para funcionalidades personalizadas                                |

## Exploración de Antecedentes

•	**Litterati:**

URL: <https://www.litterati.org/>

Pantallas: 

<img width="458" height="198" alt="Imagen4" src="https://github.com/user-attachments/assets/3b475ab7-07ef-414f-83b9-16adcaffe226" />
<img width="1050" height="486" alt="Imagen5" src="https://github.com/user-attachments/assets/b1ee2a02-3358-45d7-bbb0-092d089cad8e" />
<img width="1050" height="351" alt="Imagen6" src="https://github.com/user-attachments/assets/1313560e-9929-4218-b1d6-4420ad213a6c" />


-	**Descripción:** Litterati es una aplicación móvil que permite a los usuarios tomar fotos de basura que encuentran en la calle y estos recogen para clasificarla y contribuir a una base de datos global sobre residuos.

-	**Diferenciador:** No notifica a servicios de recolección; se enfoca en campañas y análisis de datos.


•	**TrashOut:**

URL: <https://www.trashout.ngo/>

Pantallas:

<img width="1050" height="527" alt="Imagen7" src="https://github.com/user-attachments/assets/d9f0489a-4ff3-4243-a62b-52b04081a86a" />
<img width="1050" height="795" alt="Imagen8" src="https://github.com/user-attachments/assets/20ab240e-46c6-4070-b549-060f5da9465f" />


-	**Descripción:** Aplicación que permite reportar o enviar actualizaciones sobre vertederos ilegales o acumulaciones de basura. Los reportes son públicos y se comunican con ONGs y gobiernos.

-	**Diferenciador:** Está enfocada a sitios ilegales y a grandes acumulaciones de basura, no a residuos individuales en la vía pública como Zerbin.


# Sección 3. User Story Mapping y Backlog del Producto

## Story mapping

<img width="1352" height="748" alt="User Story Mapping" src="https://github.com/user-attachments/assets/93543b50-9094-44ee-8ad4-2eb454e35932" />

## Backlog

<img width="1918" height="953" alt="cap1" src="https://github.com/user-attachments/assets/77c8fdba-fd35-4ee4-8f96-f0f043a01ac4" />


<img width="736" height="366" alt="cap2" src="https://github.com/user-attachments/assets/268ba184-c4cd-4b48-88a4-92f65f69fb1b" />

## Sprint 1 Planning


<img width="1918" height="955" alt="sprint 1 plannin" src="https://github.com/user-attachments/assets/843c61d9-ecbb-41bb-a6a8-55fdd3e42d8d" />


# Sección 4. Diseño de La Arquitectura

## Alcance

El producto mínimo viable de Zerbin se centrará en facilitar la recolección de residuos mal ubicados de Medellín, lo que permitirá a los ciudadanos reportarlos a través de la app. El objetivo inmediato es apoyar a las empresas recolectoras identificando la ubicación y el tipo de residuo mediante el uso de algoritmos, para luego emitir una alerta que permita actuar con rapidez. Las funcionalidades básicas que se cubrirán en este MVP son: captura de imagen del residuo, geolocalización automática, envío de los datos al backend, clasificación automática del tipo de residuo mediante IA y alerta a la entidad recolectora.

## Dimensiones del sistema y Requisitos no funcionales

| ID   | Requisito No Funcional                                                                                  | Prioridad |
|------|----------------------------------------------------------------------------------------------------------|-----------|
| RNF1 | El sistema debe dar una respuesta al usuario en menos de 2 segundos tras enviar un reporte.             | ALTA      |
| RNF2 | Debe soportar al menos 10 peticiones simultáneas sin degradar el rendimiento.                           | ALTA      |
| RNF3 | Los datos del usuario deben ser tratados de forma segura y confidencial.                                | ALTA      |
| RNF4 | El sistema debe tener una disponibilidad del 99% durante horarios diurnos.                              | MEDIA     |
| RNF5 | La interfaz de usuario debe ser intuitiva y accesible para personas sin conocimientos técnicos.         | ALTA      |
| RNF6 | La app debe ser compatible con dispositivos Android e iOS (multiplataforma).                            | ALTA      |
| RNF7 | El sistema debe ser escalable para atender un crecimiento en el número de usuarios.                     | MEDIA     |

## Modelado de Dominio

-	**Usuario:** Ciudadano que reporta la basura. Puede tomar fotos, permitir acceso al GPS y enviar reportes al sistema.

-	**Reporte:** Registro que contiene la imagen del residuo, su ubicación, fecha, hora y tipo de residuo detectado.

-	**Residuo:** Elemento que ha sido clasificado por el sistema (orgánico, plástico, escombro, etc.).

-	**Administrador:** Persona encargada de gestionar los reportes, consultar estadísticas y coordinar la recolección.

-	**Sistema de recompensas:** Mecanismo que entrega puntos o cupones a usuarios registrados por participar activamente.

-	**Ubicación:**  Datos geográficos asociados al reporte (latitud, longitud, dirección aproximada).

-	**Notificación:** Mensaje enviado al administrador o al usuario, ya sea para alertar sobre un nuevo reporte o confirmar la acción.

**Diagrama UML**

![Imagen10](https://github.com/user-attachments/assets/2eaa6b2e-a634-4b57-8650-a7d351f7921f)

## Descripción de los componentes

**1.	Aplicación Móvil (Cliente)**

**Descripción:**

Es la interfaz principal del usuario. Permite capturar fotografías, obtener la ubicación mediante GPS y enviar los reportes a través de internet. Está diseñada para ser intuitiva, rápida y funcional en Android e iOS.

**Función:**

Permite al usuario capturar imágenes de residuos, obtener la ubicación geográfica, y enviar reportes al backend.

**Tecnología:**

**-**	React Native

**-**	React Navigation, Axios, Expo Camera, Expo Location

**-**	API REST

**2.	API REST (Backend / Servidor de Aplicación)**

**Descripción:**

Es el núcleo lógico del sistema. Aquí se reciben los datos enviados por los usuarios, se procesan, se almacenan en la base de datos y se generan respuestas o notificaciones.

**Función:**

Gestiona la lógica de negocio, recibe y procesa los reportes, almacena información, clasifica residuos con IA, y emite alertas.

**Tecnología:**

**-**	Python

**-**	FastAPI (o Django Rest Framework)

**-**	Middleware de autenticación JWT u OAuth2

**3.	Módulo de Inteligencia Artificial (Clasificador de Residuos)**

**Descripción:**

Este módulo procesa las imágenes enviadas para identificar el tipo de residuo. Utiliza redes neuronales entrenadas con un dataset de imágenes de basura para lograr una clasificación precisa.

**Función:**

Clasifica automáticamente el tipo de residuo en la imagen (orgánico, plástico, escombros, etc.).

**Tecnología:**

**-**	TensorFlow, PyTorch o Teachable Machine

**-**	Modelo CNN

**-**	Integración desde el backend

**4.	Base de Datos**

**Descripción:**

Sistema encargado de almacenar toda la información estructurada del sistema: usuarios, reportes, coordenadas, clasificaciones, fechas, y más.

**Función:**

Almacena usuarios, reportes, imágenes referenciadas, coordenadas, fechas, tipo de residuo, entre otros.

**Tecnología:**

**-**	PostgreSQL

**-**	ORM: SQLAlchemy o Django ORM

**-**	Cifrado de datos sensibles

**5.	Almacenamiento de Imágenes**

**Descripción:**

Almacén seguro para las imágenes enviadas por los usuarios. Se busca durabilidad, disponibilidad y facilidad de acceso para visualizarlas desde el panel de administración.

**Función:**

Guardar las fotografías enviadas por los usuarios.

**Tecnología:**

**-**	Amazon S3

**-**	Firebase Storage

**-**	Almacenamiento local (para pruebas)

**6.	Panel de Administración Web**

**Descripción:**

Aplicación web interna desde donde los administradores pueden visualizar los reportes, mapas, estadísticas, y controlar el sistema.

**Función:**

Permite a los administradores visualizar los reportes, estadísticas, mapas y gestionar la base de datos.

**Tecnología:**

**-**	React.js

**-**	Chart.js, Leaflet o Google Maps JS API

**7.	Servicios de Geolocalización**

**Descripción:**

Permiten identificar con precisión la ubicación donde se capturó la imagen, así como mostrar los reportes sobre un mapa.

**Función:**

Obtener latitud y longitud del usuario, mostrar puntos en mapa.

**Tecnología:**

**-**	Google Maps API

**-**	Mapbox

**-**	OpenStreetMap

**8.	Sistema de Notificaciones**

**Descripción:**

Subsistema encargado de enviar notificaciones push o correos electrónicos con avisos importantes al usuario o alertas al administrador.

**Función:**

Enviar notificaciones al usuario y alertas al administrador.

**Tecnología:**

**-**	Firebase Cloud Messaging (FCM)

**-**	SendGrid o SMTP

**9.	Módulo de Recompensas (Opcional/MVP+)**

**Descripción:**

Sistema de motivación ciudadana que otorga puntos, cupones o beneficios a quienes reporten de forma frecuente.

**Función:**

Asignar puntos o cupones a usuarios por reportes útiles.

**Tecnología:**

**-**	Lógica en backend (FastAPI/Django)

**-**	Tabla adicional en base de datos

## Diagrama de los componentes del sistema

<img width="1592" height="995" alt="captura" src="https://github.com/user-attachments/assets/0e15c030-b7d8-4f59-81a3-9b2c7a2c4a41" />

**Nota:** _Para una mejor visualización del diagrama_ - <https://www.canva.com/design/DAGvJqRvYns/aHey0XBB7sl84_tS4fyUNQ/edit?utm_content=DAGvJqRvYns&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton>


La arquitectura propuesta para Zerbin se basa en un modelo cliente-servidor modular, ideal para las necesidades del proyecto. El cliente, representado por la app móvil en React Native, permite a los usuarios capturar imágenes y ubicación desde su dispositivo y enviarlas al servidor backend, desarrollado con FastAPI y expuesto a través de una API REST.

El servidor se encarga de validar y procesar los datos, coordinar la base de datos PostgreSQL, el almacenamiento de imágenes en la nube y el módulo de inteligencia artificial, que clasifica automáticamente el tipo de residuo. Además, permite la gestión de reportes a través de un panel administrativo web y el envío de notificaciones push al usuario. Esta arquitectura es clara, escalable y eficiente, permitiendo integrar todos los componentes necesarios sin complicar el desarrollo, y dejando la puerta abierta para futuras mejoras o crecimiento del sistema.


## Tecnologías a emplear

| Componente              | Tecnología o Plataforma                       | Descripción                                                                 |
|-------------------------|-----------------------------------------------|-----------------------------------------------------------------------------|
| App móvil               | React Native                                  | Framework para desarrollo de apps móviles multiplataforma.                 |
| Backend                 | FastAPI / Django                              | Manejo de lógica de negocio, rutas API REST, y lógica de IA.              |
| Base de datos           | PostgreSQL                                    | Almacenamiento estructurado, robusto y escalable.                          |
| Clasificador IA         | TensorFlow / PyTorch                          | Reconocimiento y clasificación de residuos desde imágenes.                 |
| Almacenamiento imágenes | Amazon S3 / Firebase Storage                  | Almacenamiento de fotos subidas por usuarios.                              |
| Geolocalización         | Google Maps API / Mapbox                      | Ubicación geográfica del reporte.                                          |
| Panel Admin Web         | React.js / Vue.js                             | Gestión interna de los reportes y monitoreo.                               |
| Notificaciones push     | Firebase Cloud Messaging (FCM)                | Envío de alertas y confirmaciones a los usuarios.                          |
| Autenticación           | Firebase Auth / JWT / OAuth2                  | Control de acceso para usuarios y administradores.                         |
| Infraestructura         | AWS / Google Cloud / Railway / Vercel         | Despliegue del backend, frontend y servicios auxiliares.                   |


# Sección 5. Diseño de Interfaces

<img width="368" height="910" alt="Imagen1" src="https://github.com/user-attachments/assets/8d4f6474-4765-479a-9529-b183a9577c72" />

<img width="374" height="908" alt="Imagen2" src="https://github.com/user-attachments/assets/98acbcca-23ce-4a1d-858b-084a883f4520" />

<img width="364" height="948" alt="Imagen3" src="https://github.com/user-attachments/assets/fd85b608-34a0-4c84-acd1-b485422a3ae4" />

<img width="382" height="950" alt="Imagen4" src="https://github.com/user-attachments/assets/e17ab83b-1f5f-4626-bc09-fd984c76ca64" />

<img width="364" height="958" alt="Imagen9" src="https://github.com/user-attachments/assets/a95aa9be-6b46-4ee3-bc9d-cc706cc5d322" />

<img width="369" height="966" alt="Imagen10" src="https://github.com/user-attachments/assets/f3d755f9-b1d0-46b5-850f-fd861d88a7d2" />

<img width="369" height="969" alt="Imagen5" src="https://github.com/user-attachments/assets/13d0bd3e-1eb9-4c93-b1e5-39837f71b921" />

<img width="359" height="969" alt="Imagen6" src="https://github.com/user-attachments/assets/8373fd50-a852-4c7f-9055-2c61b7c82ff7" />

<img width="368" height="975" alt="Imagen7" src="https://github.com/user-attachments/assets/6568b71d-6735-415a-91f2-4197ce17e863" />

<img width="361" height="972" alt="Imagen8" src="https://github.com/user-attachments/assets/795e61de-c13d-4f71-88fa-0ef256e936db" />

# Conclusión 

El desarrollo del proyecto Zerbin ha permitido consolidar una propuesta tecnológica que busca abordar una de las problemáticas ambientales y urbanas más persistentes en la ciudad de Medellín: la presencia de residuos mal dispuestos en espacios públicos. Esta problemática, que afecta no solo la estética de la ciudad sino también la salud pública y el funcionamiento adecuado de su infraestructura (como los sistemas de alcantarillado), exige soluciones que trasciendan las campañas tradicionales para frenar este fenómeno. En este contexto, Zerbin surge como una herramienta que integra la tecnología, la participación ciudadana y la gestión urbana en una sola plataforma, con el propósito de generar un impacto positivo y medible en la calidad del entorno urbano.

El proceso de diseño y análisis arquitectónico del sistema ha permitido identificar los elementos fundamentales que darán soporte al correcto funcionamiento del software. Cada componente definido responde a necesidades específicas, desde la facilidad de uso para el ciudadano común hasta la capacidad del sistema para procesar y analizar grandes volúmenes de datos en tiempo real. La arquitectura del sistema modular, escalable y segura ha sido diseñada cuidadosamente para asegurar un desarrollo eficiente, una operación confiable y una evolución futura del producto. 

La elección de tecnologías modernas y ampliamente soportadas como React Native, FastAPI, PostgreSQL, Firebase y servicios de mapas como Google Maps o Mapbox, no solo garantiza la viabilidad técnica del proyecto, sino que también permite una integración eficiente entre todos los módulos. Además, estas herramientas ofrecen un ecosistema flexible que facilitará futuras actualizaciones del sistema, tales como la visualización avanzada de zonas críticas, y la gamificación mediante recompensas.

Más allá de su estructura técnica, Zerbin representa una visión de ciudad inteligente, donde la tecnología se convierte en una conexión entre el ciudadano y la administración pública para fomentar una cultura de corresponsabilidad ambiental. Al empoderar a los usuarios con una herramienta intuitiva y efectiva, se promueve un cambio en los hábitos cotidianos y se construye una red de vigilancia ciudadana que puede transformar progresivamente la forma en que se maneja el espacio urbano.

En conclusión, este proyecto no solo cumple con los requerimientos académicos del curso integrando conocimientos de diseño de software, arquitectura de sistemas, usabilidad y gestión de proyectos, sino que también plantea una solución con alto potencial de impacto real. Zerbin demuestra que la tecnología, cuando se orienta correctamente, puede convertirse en una gran herramienta de transformación social, ambiental y cultural.

# Referencias

Concejo de Medellín. (2023, 10 de octubre). El relleno sanitario La Pradera busca extender su vida útil con la construcción del vaso La Piñuela. <https://www.concejodemedellin.gov.co/blog/2023/10/10/el-relleno-sanitario-la-pradera-busca-extender-su-vida-util-con-la-construccion-del-vaso-la-pinuela/>

Telemedellín. (2024, 17 de mayo). Municipios llegaron a un acuerdo para manejar la carga de residuos en el relleno La Pradera. <https://telemedellin.tv/municipios-acuerdo-carga-relleno-la-pradera/694906//>

Unimedios Medellín – Universidad Nacional de Colombia. (2024, 15 de abril). El relleno sanitario La Pradera alcanzó su vida útil. <https://unimedios.medellin.unal.edu.co/bitacora/1345/>

El Colombiano. (2021, 26 de abril). Medellín es la ciudad que menos residuos produce. <https://www.elcolombiano.com/antioquia/medellin-es-la-ciudad-que-menos-residuos-produce-YE1431760/>

ACI Medellín. (2021, noviembre). Ruta Recicla – Medellín. <https://www.acimedellin.org/wp-content/uploads/2021/11/ruta-recicla.pdf/>

El Colombiano. (2024, 18 de julio). Basura: 29.000 toneladas no llegan a La Pradera este año, ¿dónde están?. <https://www.elcolombiano.com/medellin/basura-29000-toneladas-no-llegan-a-la-pradera-este-ano-donde-estan-OD25519575/>

IFM Noticias. (2024, 22 de julio). Medellín avanza en la gestión integral de residuos sólidos: más de 29.000 toneladas recuperadas en 2024. <https://ifmnoticias.com/medellin-avanza-en-la-gestion-integral-de-residuos-solidos-mas-de-29-000-toneladas-recuperadas-en-2024//>
