Equipos:
* Equipo 1: 
* Equipo 2: 
* Equipo 3: 
* Equipo 4: Javier Fernández Castillo y Marta Pineda Gisbert
* Equipo 5: 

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
Estos endpoints fueron descartados debido al abandono del equipo 2 durante el transcurso del proyecto. Los últimos días antes de la entrega trataron de hacer algo, pero insuficiente como para poder realizar la integración para recoger las publicaciones de su microservicio.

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

## Descripción de los Servicios Externos del Microservicio Feeds and Chats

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

![infrastructure](https://github.com/user-attachments/assets/e4dbaeea-17d9-4298-af6e-aaa41d8a9111)



