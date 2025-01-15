Equipos:
* Equipo 1: José Antonio Media García y Alex García Lanero
* Equipo 2: Antonio Cabrero García y Luis Alfonso de Alarcón Roldán
* Equipo 3: Manuel Otero Barbasán y Claudia Teresa Heredia Ceballos
* Equipo 4: Javier Fernández Castillo y Marta Pineda Gisbert
* Equipo 5: Ismael Mesa Zyout y Juan Quirós Portillo

## Nivel de acabado
| Categoría                           | Nivel de Acabado | 1-10 |
|-------------------------------------|------------------|------|
| Microservicio Individual (Appointments + Workshifts) | Avanzado         | 10   |
| Aplicación Completa                 | Avanzado         | 10   |

## Descripción de la aplicación
Horizon Clouds es un ecosistema social diseñado para optimizar la experiencia de planificación, interacción y descubrimiento de viajes. Con un enfoque modular y basado en microservicios, permite a los usuarios gestionar sus perfiles, compartir itinerarios personalizados, conectarse con amigos y explorar publicaciones y recomendaciones en tiempo real.

Los principales componentes de la aplicación incluyen:

**Equipo 1. Gestión de Usuarios**
Facilita la creación, autenticación y edición de perfiles, así como la conexión entre usuarios a través de sistemas de amistad, seguidores y notificaciones.

**Equipo 2. Creación y Personalización de Publicaciones**
Un espacio donde los usuarios comparten experiencias, fotografías y opiniones sobre destinos y viajes, con funcionalidades interactivas como comentarios, reacciones y reseñas.

**Equipo 3. Creación y Personalización de Itinerarios**
Herramientas para diseñar itinerarios detallados, consultar climatología en tiempo real y fomentar la interacción social mediante comentarios y reseñas.

**Equipo 4. Feeds y chat entre usuarios**
Un sistema dinámico de recomendaciones que muestra contenido relevante como publicaciones e itinerarios, utilizando algoritmos basados en preferencias. Además permite la interacción entre usuarios a través de un chat privado.

**Equipo 5. Análisis de Interacciones, Reportes y Notificaciones**
Proporciona estadísticas sobre los usuario. Permite realizar reportes sobre a otros usuarios y tener una bandeja de notificaciones.

## Descomposición en microservicios

| **Nombre del Microservicio** | **Puerto** | **Descripción**                           | **Pareja Asociada**          |
|------------------------------|------------|-------------------------------------------|------------------------------|
| API Gateway                  | 6900       | Punto de entrada a los microservicios.    | -                            |
| Frontend                     | 6902       | Interfaz de usuario del sistema.          | -                            |
| Logger                       | 6901       | Registro centralizado de eventos.         | -                            |
| Feeds [link](https://github.com/HorizonClouds/feeds)                        | 6101       | Gestión de contenido y actualizaciones.   | Javier y Marta               |
| Chats [link](https://github.com/HorizonClouds/chats)                       | 6103       | Sistema de mensajería en tiempo real.     | Javier y Marta               |
| Users                        | 6201       | Gestión de usuarios y autenticación.      | José y Alex                  |
| Analytics-Reports            | 6301       | Generación de reportes y análisis.        | Ismael y Juan                |
| Notifications                | 6303       | Envío de notificaciones.                  | Ismael y Juan                |
| Itineraries                  | 6401       | Gestión de itinerarios de viaje.          | Claudia y Manuel             |
| Meteo                        | 6403       | Servicio de información meteorológica.    | Claudia y Manuel             |
| Publications                 | 6501       | Gestión de publicaciones.                 | Luis y Antonio               |

## Diagrama de arquitectura de la infraestructura
![INFRAS drawio](https://github.com/user-attachments/assets/8e051b79-3397-44a2-9c66-e87f5c73fa5e)



## Customer Agreement
En este enlace se puede encontrar en CA de la aplicación: [link](https://github.com/HorizonClouds/horizon-infrastructure/wiki/Customer-Agreement-Horizon)
## Descripción de las APIs Rest del equipo 3
### Feeds
#### Descripción General
El microservicio Feeds API es responsable de gestionar los filtros de intereses y los feeds de itinerarios personalizados para los usuarios, facilitando una experiencia altamente personalizada en la plataforma. Permite a los usuarios crear, consultar, actualizar y eliminar filtros de intereses, que definen sus preferencias en categorías como naturaleza, cultura, aventura, entre otras. Asimismo, ofrece funcionalidades para manejar feeds de itinerarios, asegurando que cada usuario reciba contenido relevante y acorde a sus intereses.

#### Endpoints para InterestFilter
1. **POST /interestFilter**  
Función: Crear un nuevo filtro de intereses.  

2. **GET /interestFilter/{userId}**  
Función: Recuperar un filtro de intereses específico por userId.  

3. **PUT /interestFilter/{userId}**  
Función: Actualizar un filtro de intereses existente por userId.  

4. **DELETE /interestFilter/{id}**  
Función: Eliminar un filtro de intereses existente por ID.  

#### Endpoints para ItinerariesFeed
5. **POST /itinerariesFeed**  
Función: Crear un nuevo itinerario.  

6. **GET /itinerariesFeed/{userId}**  
Función: Recuperar un itinerario específico por userId.  

7. **PUT /itinerariesFeed/{userId}**  
Función: Actualizar un itinerario existente por userId.

#### Endpoints para PublicationsFeed
Estos endpoints fueron descartados debido a que el equipo 2 entregó su microservicio completado el día de la entrega, lo que no dio lugar a realizar la integración.

#### Características del microservicio
(Endpoints en los que se aplica entre paréntesis)
- Autenticación con JWT (1, 2, 3, 4, 5, 7, 8)
- Uso de Throttling para gestionar la cantidad de peticiones entrantes (*)
- Integración y conexión con la API de Itineraries de (Manuel y Claudia) para generar los itinerariesFeed (5, 7)
- Uso de caché para no optimizar el acceso a los datos (5, 7)
- Uso de Circuit Breakers para gestionar fallos en la conexión con la API externa (5, 7)
- Uso de Rate Limit para gestionar y limitar el número de peticiones que se hacen hacia la API itineraries (5, 7)
- Front-end con rutas y navegación integrado con el equipo (*)
- Pruebas de integración con base de datos y componentes (*)
- Pruebas de integración automatizadas con el microservicio itineraries (1, 5)
- Uso de API Gateway con throttling y autenticación con JWT (*)
- Sistema de comunicación asíncrono con cola de mensajes, microservicio llamado logger (*)
- Documentación de API disponible con swagger (*)

#### Requisitos de Información del microservicio
| Código      | Descripción                                                                                                                              |
|-------------|------------------------------------------------------------------------------------------------------------------------------------------|
| **RI-F-001** | El modelo `InterestFilter` debe almacenar los datos `userId` (identificador del usuario) y `categoryList` (lista de categorías de interés). |
| **RI-F-002** | El modelo `ItinerariesFeed` debe almacenar los datos `userId` (identificador del usuario), `creationDate` (fecha de creación) e `itineraryList` (lista de itinerarios). |

#### Diagrama UML del microservicio
A continuación se muestra un diagrama que representa el funcionamiento del microservicio.
![feedsmic](https://github.com/user-attachments/assets/f0aaca74-f7bd-496c-accc-2d33117b9fca)

### Chats
#### Descripción General
El microservicio Chats API se encarga de gestionar la comunicación entre usuarios mediante mensajes y chats en la plataforma, asegurando una interacción fluida y eficiente. Ofrece funcionalidades para crear, consultar, actualizar y eliminar mensajes, además de recuperar conversaciones completas entre usuarios específicos. Este servicio permite manejar el estado de los mensajes, como "leído" o "no leído", y proporciona una experiencia segura gracias a la autenticación mediante JWT.

#### Endpoints para message y chat
1. POST /message  
Función: Crear un nuevo mensaje.  

2. DELETE /message/{id}  
Función: Eliminar un mensaje específico por ID.  

3. PUT /message/messageStatus/{id}  
Función: Actualizar el estado de un mensaje.  

4. GET /chat/{writerUserId}/{receiverUserId}  
Función: Recuperar el chat entre dos usuarios específicos.  

#### Características del microservicio
(Endpoints en los que se aplica entre paréntesis)
- Autenticación con JWT (*)
- Integración y conexión con la API de Notifications de (Ismael y Juan) para generar notificaciones al crear un mensaje(1)
- Uso de Throttling para gestionar la cantidad de peticiones entrantes (*)
- Front-end con rutas y navegación (*)
- Implementación de feature toggle para activar y desactivar la funcionalidad de chat (1, 2, 3)
- Front-end con rutas y navegación integrado con el equipo (*)
- Pruebas de integración con base de datos y componentes (*)
- Uso de API Gateway con throttling y autenticación con JWT (*)
- Sistema de comunicación asíncrono con cola de mensajes, microservicio llamado logger (*)
- Documentación de API disponible con swagger (*)

#### Requisitos de Información del microservicio
| Código      | Descripción                                                                                                                                |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| **RI-C-001** | El modelo `Message` debe almacenar los datos `_id` (identificador del mensaje), `writerUserId` (ID del usuario que envía el mensaje), `receiverUserId` (ID del usuario que recibe el mensaje), `messageContent` (contenido del mensaje), `shippingDate` (fecha de envío del mensaje) y `messageStatus` (estado del mensaje). |

#### Diagrama UML del microservicio
A continuación se muestra un diagrama que representa el funcionamiento del microservicio.
![chats-mic](https://github.com/user-attachments/assets/fda75cb7-5e54-4ee3-815a-f84d9ef7ef73)

## Descripción de los microservicios comunes y comunicación entre microservicios

Los microservicio Feeds y Chats interactúan con varios microservicios internos a la infraestructura que garantizan la modularidad y la escalabilidad. Estos servicios permiten ampliar sus funcionalidades y facilitar su integración en un ecosistema más amplio. Los servicios principales son:

### 1. API Gateway:
- Sirve como un único punto de acceso a todos los microservicios de la infraestructura.

### 2. Logger:
- Sistema de comunicación asíncrono con cola de mensajes utilizando Kafka.
- Sirve como punto común de logs de todos los microservicios.

### 3. Front-end:
- Interfaz de usuario en React con Vite para consumir las APIs de los microservicios.

### Diagrama de comunicación entre microservicios
A continuación se muestra un diagrama que representa la comunicación entre los microservicios comunes (Logger, Front-end y API-Gateway), los de otros equipos (Notifications y Itineraries) y los nuestros (Feeds y Chats).

![infrast](https://github.com/user-attachments/assets/cacea62b-a794-461e-9238-1d525555524a)

## Justificación de los microservicios
### Microservicio Básico

| **Criterio**                                | **Cumplido** | **Evidencia**            |
|---------------------------------------------|--------------|---------------------------|
| API REST: GET, POST, PUT y DELETE           | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/api/oas.yaml) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/api/oas.yaml)|
| Autenticación                               | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/middlewares/authMiddelwares.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/middlewares/authMiddelwares.js)|
| Frontend                                    | ✅            | [CAPTURAS AL FINAL](https://github.com/HorizonClouds/feeds/wiki/Equipo-4:-Javier-Fernández-y-Marta-Pineda#capturas-del-front-end)      |
| Desplegado y accesible                      | ✅            | [DESPLIEGUE](http://48.217.134.54:6900/api/v1/frontend/)                    |
| Versionado                                  | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/api/oas.yaml) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/api/oas.yaml)                   |
| Documentación de la API                     | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/api/oas.yaml) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/api/oas.yaml)                       |
| MongoDB                                     | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/connection.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/connection.js)   |
| Validación de los datos                     | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/models/itinerariesFeedModel.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/models/messageModel.js)                |
| GitFlow                                     | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/tree/develop) [CHATS](https://github.com/HorizonClouds/chats/tree/develop)   |
| GitHub Actions                              | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/actions) [CHATS](https://github.com/HorizonClouds/chats/actions)     |
| Dockerfile                                      | ✅            | [FEEDS](https://hub.docker.com/r/javifdez7/horizon-feeds/tags) [CHATS](https://hub.docker.com/repository/docker/javifdez7/horizon-chats/tags)   |
| Pruebas de componente                       | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/test/component/itinerariesFeed.test.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/test/component/message.test.js)                   |
| Pruebas de integración con la BDD           | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/test/integration/itinerariesFeed.test.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/test/integration/message.test.js)                   |

Nota: la estrategia de ramas que se ha seguido ha sido una rama develop para desarrollo y main para versión de producción en los repositorios del equipo, ya que aumentar la ramificación no era muy útil teniendo en cuenta el tamaño reducido del equipo. Sin embargo, en el repositorio de front-end común hemos trabajado por ramas debido a que cada pareja debía implementar su parte.

### Microservicio Avanzado

| **Característica**                          | **Cumplido** | **Evidencia**                  |
|---------------------------------------------|--------------|---------------------------------|
| Frontend con rutas y navegación             | ✅            | [CAPTURAS AL FINAL](https://github.com/HorizonClouds/feeds/wiki/Equipo-4:-Javier-Fernández-y-Marta-Pineda#capturas-del-front-end)          |
| Pruebas en interfaz de usuario              | [ ]           |                                 |
| Materialized view para otros microservicios | [ ]            |                  |
| Cachés u optimización de acceso a datos     | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/services/cacheService.js)                          |
| Consumo de API externa                      | [ ]            |                 |
| Autenticación JWT                           | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/middlewares/authMiddelwares.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/middlewares/authMiddelwares.js)                     |
| Circuit breaker                             | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/utils/circuitBreaker.js)                 |
| Serverless adicional                        | [ ]           |                                 |
| Gestión de capacidad (throttling)  | ✅           |  [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/app.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/app.js)                               |
| Adicional: Rate limiter  | ✅           |  [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/utils/rateLimiter.js)                               |

Nota: en el throttling la librería se llama rateLimit pero actúa con un throttling al actuar como middleware para las peticiones que entran hacia el microservicio

### Aplicación Básica

| **Criterio**                               | **Cumplido** | **Evidencia**                 |
|--------------------------------------------|--------------|--------------------------------|
| Integración completa entre microservicios  | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/services/itinerariesService.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/utils/notificationProducer.js)                               |

### Aplicación Avanzada

| **Criterio**                                               | **Cumplido** | **Evidencia**                              |
|------------------------------------------------------------|--------------|--------------------------------------------|
| Frontend común que integre los frontends de microservicios | ✅            | [FRONTEND](https://github.com/HorizonClouds/horizon-frontend)                                   |
| Pruebas de integración entre microservicios en CI/CD       |  ✅            | [FEEDS](https://github.com/HorizonClouds/horizon-infrastructure/blob/main/docker-horizon/tests/feeds-itinerary.test.js)                                           |
| Uso de un API Gateway avanzado                             | ✅            | [API Gateway](https://github.com/HorizonClouds/api-gateway)                                |
| Sistema de comunicación asíncrona                          | ✅            | [Logger](https://github.com/HorizonClouds/logger)                                 |
| Mecanismo de deshacer transacciones distribuidas           |   [ ]          |          |

### Hasta 5 puntos

| **Criterio**                       | **Cumplido** | **Evidencia**                   |
|------------------------------------|--------------|----------------------------------|
| Microservicio básico               | ✅            | [Cumplido](https://github.com/HorizonClouds/feeds/wiki/Equipo-4:-Javier-Fernández-y-Marta-Pineda#microservicio-básico)           |
| CA de la aplicación                | ✅            | [CA](https://github.com/HorizonClouds/feeds/wiki/Equipo-4:-Javier-Fernández-y-Marta-Pineda#customer-agreement)              |
| Documentación del equipo | ✅            | [Wiki](https://github.com/HorizonClouds/feeds/wiki/Equipo-4:-Javier-Fernández-y-Marta-Pineda)                            |
| Clockify |    ✅          |  [ENLACE](https://app.clockify.me/shared/677dfb67060a2a4e14186ff2)  |
| Vídeo del microservicio o app funcionando |   ✅           |    [ENLACE](https://youtu.be/b2Yzp6781GA)                              |
| Presentación                       | ✅            | [Presentación](https://www.canva.com/design/DAGbikq7J2k/sG3Sp1NZHK1IK3zs97TgWg/view?utm_content=DAGbikq7J2k&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=h6306a098e4)                    |


### Hasta 7 puntos

| **Criterio**              | **Cumplido** | **Evidencia**           |
|---------------------------|--------------|-------------------------|
| Aplicación básica         | ✅            | Mostrado previamente    |
| 3 Microservicios avanzados | ✅            | Mostrado previamente    |

### Hasta 9 puntos

| **Criterio**                                   | **Cumplido** | **Evidencia**           |
|-----------------------------------------------|--------------|-------------------------|
| 20 pruebas implementadas (escenarios positivos y negativos) | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/tree/main/test) [CHATS](https://github.com/HorizonClouds/chats/tree/main/test)                 |
| API-REST con OpenAPI                          | ✅            | [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/api/oas.yaml) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/api/oas.yaml)                     |
| 5 Microservicios avanzados                    | ✅            | Mostrado previamente    |
| 3 Aplicaciones avanzadas                      | ✅            | Mostrado previamente    |

Nota: 54 tests en total entre casos positivos y negativos, de componente e integración. Además de 8 test de integración con microservicios en [FEEDS](https://github.com/HorizonClouds/horizon-infrastructure/blob/main/docker-horizon/tests/feeds-itinerary.test.js).

### Hasta 10 puntos

| **Criterio**               | **Cumplido** | **Evidencia**           |
|----------------------------|--------------|-------------------------|
| Feature toggles            | ✅            | Check Plan, Addons and Role [FEEDS](https://github.com/HorizonClouds/feeds/blob/main/src/middlewares/authMiddelwares.js) [CHATS](https://github.com/HorizonClouds/chats/blob/main/src/middlewares/authMiddelwares.js) [FUNCIONALIDAD RESTRINGIDA](https://github.com/HorizonClouds/chats/blob/main/src/routes/messageRoute.js)     |
| 6 Microservicios avanzados | ✅            | Mostrado previamente    |
| 4 Aplicaciones avanzadas   | ✅            | Mostrado previamente    |

Nota: Cuando un usuario realiza una petición al microservicio es necesario un token. Dicho token se consigue al hacer un login en el microservicio de usuarios. El token encripta la información sobre el rol del usuario, el plan de precio y los addons que tiene. Cuando la petición llega al microservicio el token se desencripta y se comprueba a través de un middleware si el usuario puede acceder a la funcionalidad. 

## Capturas del Front-end
![image](https://github.com/user-attachments/assets/391b4e75-8950-4e6e-8d4c-42d89f18062f)
![image](https://github.com/user-attachments/assets/7141b2a4-70b8-4249-ab57-2847c06f6331)
![image](https://github.com/user-attachments/assets/e0ca03de-b95d-4dd9-947c-7762003365e6)
![image](https://github.com/user-attachments/assets/0b2b6ae6-8ef2-4c15-b903-7c67ee585f90)

## Capturas del despliegue
![image](https://github.com/user-attachments/assets/fa151384-bfae-4078-a781-00c7bcdadb94)
![image](https://github.com/user-attachments/assets/dde8d444-13b4-4d4e-bfba-5b0a45402713)
