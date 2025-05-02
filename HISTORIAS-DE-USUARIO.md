## BackLog de arquitectura

|ID                      |NOMBRE                        |RESUMEN                                              |RESPONSABLE                                             |
|------------------------|------------------------------|-----------------------------------------------------|-----------------------------------------------------|
|HU001                   |Registro de turistas          |Como turista, quiero poder registrarme en la página web y la app móvil para acceder a información personalizada y guardar mis sitios favoritos.|Sebastián castellanos|
|HU002                   |Visualización de sitios ecoturísticos|Como usuario, quiero poder ver un listado de los sitios ecoturísticos disponibles en Risaralda con sus fotos y descripciones para elegir los que más me interesan.|Sebastián Castellanos|
|HU003                   |Filtro por categoría          |Como usuario, quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco.|Luisa Coy|
|HU004                   |Búsqueda de sitios            |Como usuario, quiero poder buscar un sitio ecoturístico por nombre o ubicación para encontrarlo fácilmente.|Luisa Coy|
|HU005                   |Geolocalización de sitios     |Como usuario, quiero poder visualizar los sitios ecoturísticos en un mapa interactivo para ubicar su localización exacta y planear mi visita.|Sebastián Castellanos|
|HU006                   |Detalle del sitio ecoturístico|Como usuario, quiero poder ver la información detallada de un sitio ecoturístico (horarios, tarifas, recomendaciones) para planificar mejor mi experiencia.|Juan Manuel Rios|
|HU007                   |Calificación y comentarios    |Como turista, quiero poder calificar y dejar comentarios sobre los sitios ecoturísticos que visité para ayudar a otros usuarios a tomar decisiones.|Luisa Coy|
|HU008                   |Guardar sitios favoritos      |Como turista registrado, quiero poder guardar en una lista mis sitios ecoturísticos favoritos para acceder fácilmente a ellos después.|Luisa Coy|
|HU009                   |Registro de operadores turísticos|Como operador turístico, quiero poder registrarme en la plataforma para promocionar los sitios ecoturísticos que administro.|Sebastian Castellanos|
|HU010                   |Publicación de eventos ecoturísticos|Como operador turístico, quiero poder publicar eventos y actividades especiales relacionadas con los sitios ecoturísticos para atraer más visitantes.|Juan Manuel Rios|
|HU011                   |Compartir sitio en redes sociales|Como usuario, quiero poder compartir información de los sitios ecoturísticos directamente en mis redes sociales para invitar a otros a conocerlos.|Luisa Coy|
|HU012                   |Notificaciones personalizadas|Como usuario registrado, quiero recibir notificaciones sobre nuevos sitios, eventos o promociones para estar siempre informado.|Luisa Coy|
|HU013                   |Multiplataforma (Web y Móvil)|Como usuario, quiero poder acceder a la información desde la página web y la app móvil para mayor comodidad y disponibilidad.|Todos|
|HU014                   |Accesibilidad e inclusión|Como usuario con discapacidad, quiero que la plataforma sea accesible y fácil de navegar para poder informarme y disfrutar de los sitios ecoturísticos.|por definir|
|HU015                   |Estadísticas de visitas      |Como administrador de la plataforma, quiero poder visualizar estadísticas sobre los sitios más visitados y los comentarios para tomar decisiones de promoción.|por definir|


## Historias implementadas
### HU001: Registro de turistas
|ELEMENTO                               |DESCRIPCION                                                    |
|---------------------------------------|---------------------------------------------------------------|
|Registro de turistas                   |Como turista, quiero poder registrarme en la página web para acceder a información personalizada y guardar mis sitios favoritos.|
|Criterios de aceptación                |- El usuario invitado puede ver mínimo el nombre, descripción, imagen, ubicación de cada sitio.|
| ""                 ""                 |- El registro será con un Username y un Password o con opciones de hacerlo por cuentas creadas (redes sociales).|
| ""                 ""                 |- La interfaz debe ser responsive, adaptable a diferentes tamaños de pantalla (móviles, tablets y escritorio) sin perder funcionalidad.|
| ""                 ""                 |- La interfaz debe ser accesible para que sea utilizada por el mayor número de personas, independientemente de sus capacidades y discapacidades.|
| ""          ""                        |- El usuario registrado tendrá su interfaz de perfil, donde contará con un espacio de  las notificaciones recibidas de los descuentos y su espacio de favoritos.|
| ""              ""                    |- El usuario Empresa además de tener su propia interfaz puede visualizar el resto de las interfaces. |
|Prototipo de la información| 


|CRITERIO                          |REVISIÓN                        |
|----------------------------------|--------------------------------|
|Independiente                     |La funcionalidad de HU es totalmente independiente, no necesita tener implementada otra HU.|
|Negociable                        |La HU puede ser negociable en el diseño, en cómo se presenta la información (estilo visual).|
|Valiosa                           |La HU es importante para los usuarios que deseen acceder a ciertos beneficios de usuarios registrados.|
|Estimable                         |La HU puede ser desarrollada en un tiempo estimado de 24 hrs, aunque podría requerir ajustes que podrían tomar más tiempo o menos tiempo del que está estipulado.|
|Pequeña                           |*******|
|Testeable                         |La HU puede ser probada fácilmente en seguridad, funcionalidad y usabilidad, comprobando su correcto despliegue en diferentes dispositivos.|

### HU002: Visualización de sitios ecoturísticos

|ELEMENTO                           |DESCRIPCIÓN                                         |
|-----------------------------------|----------------------------------------------------|
|Visualización de sitios turísticos |Como turista, quiero poder visualizar todos los sitios Ecoturísticos de cada uno de los municipios de Risaralda. Poder observar qué actividades, sitios más representativos|
|Criterios de aceptación            |- El usuario puede ver mínimo el nombre e imagen del municipio, el cual contará con un botón llamado “descubre más”. al dar click en dicho botón desplegará una modal de información con las actividades más frecuentes y representativas del municipio seleccionado junto con un redireccionamiento a la sección de paquetes .|
| ""              ""                |La sección debe tener un menú que cuenta con el redireccionamiento a reservas, paquetes, contacto, nosotros. |
| ""              ""                |El usuario no debe tener ningún tipo de dificultad a la hora de escoger el municipio que desea visualizar.|
| ""              ""                |La sección debe ser completamente funcional y cómoda visualmente tanto en ordenador como en dispositivo móvil.|
| ""              ""                |La sección debe contar con accesibilidad para ser utilizada por el mayor número de personas posible, independientemente de sus capacidades y/o discapacidades |
|Prototipo de la información detallada de los sitios Ecoturísticos|                                               |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es completamente independiente del funcionamiento general de la página concreta, ya que para el objetivo que se tiene previsto no es necesario la intervención de ninguna otra HU. |
|Negociable                 |La información que se le anexa a los municipios puede aumentar o disminuir.|
|Valiosa                    |La HU es importante para los usuarios que desean explorar todos los municipios de risaralda y conocer sus diferentes características y actividades |
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 24 horas, aunque podría estar sujeta a diversos cambios mínimos. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente utilizando los datos de los municipios y corroborando el correcto despliegue en diferentes dispositivos.|

### HU003: Filtro por categoría
|ELEMENTO                  |DESCRIPCIÓN                                |
|--------------------------|-------------------------------------------|
|Filtro por categoria      |Como usuario, quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco.|
|Criterios de aceptación   |                                           |

|ELEMENTO                  |DESCRIPCIÓN                                |
|--------------------------|-------------------------------------------|
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

### HU004: Búsqueda de sitios
|ELEMENTO                  |DESCRIPCIÓN                                |
|--------------------------|-------------------------------------------|
|Geolocalización de sitios |Como usuario, quiero poder filtrar los sitios ecoturísticos por categorías (ríos, montañas, senderismo, reservas naturales) para encontrar más rápido lo que busco.|
|Criterios de aceptación   |La barra de búsqueda debe ser completamente visible en la parte superior de cada sección para fácil utilización. |
|""             ""         |Debe ser funcional en cualquier sección en la cual se encuentre el usuario. |
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                  |REVISIÓN                                   |
|--------------------------|-------------------------------------------|
|Independiente             |Esta HU es independiente, pero su funcionamiento es un complemento para facilitar las búsquedas que desee el usuario que visite la página. |
|Negociable                |En este HU es negociable la posición, tamaño y si es desplegable o no.|
|Valiosa                   |La HU es importante para los usuarios que desean simplificar su búsqueda a algo más concreto, así limitando su búsqueda a alguna característica en específico. |
|Estimable                 |La HU puede ser desarrollada en un tiempo estipulado de 2 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                   |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                 |La HU puede ser testeada sin ningún inconveniente buscando cualquier tipo de información relacionada a los municipios y lo que los compone.|


### HU005: Geolocalización de sitios
|ELEMENTO                  |DESCRIPCIÓN                                |
|--------------------------|-------------------------------------------|
|Geolocalización de sitios |Como usuario, quiero poder visualizar los sitios ecoturísticos en un mapa interactivo para ubicar su localización exacta y planear mi visita.|
|Criterios de aceptación   |Se contará con un mapa del municipio el cual podrá mostrar las rutas, ríos, senderos y más junto con otra sección que complementará la información que se pueda encontrar en el mapa.|
|""                     "" |Se contará con un botón llamado “descubre más” el cual redireccionará al usuario a la sección en donde se encontrarán con el mapa del municipio seleccionado y la información más relevante del mismo.|
| ""                    "" |El botón se encontrará en la sección de municipios, en cada uno de ellos, para mayor comodidad del usuario.|
| ""                   ""  |El botón debe ser completamente funcional tanto en dispositivos móviles, como en ordenadores. y debe mantener su posición original.|
| ""                   ""  |El mapa será interactivo para mayor comodidad del usuario.|
| ""                   ""  |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador  |
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es independiente, pero está enlazada a otra sección la cual complementa la totalidad de su funcionamiento. |
|Negociable                 |En este HU será negociable la posición del botón y la del mapa con la respectiva información.|
|Valiosa                    |La HU es importante para los usuarios que desean complementar su información, así como poder visualizar en el mapa del municipio las posibles actividades e información del municipio.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 32 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente seleccionando el municipio a elección y visualizando el mapa y su utilidad.|

### HU006: Detalle del sitio ecoturístico
|ELEMENTO                   |DESCRIPCIÓN                               |
|---------------------------|------------------------------------------|
|Detalle del sitio ecoturístico|Como usuario, quiero poder ver la información detallada de un sitio ecoturístico (horarios, tarifas, recomendaciones) para planificar mejor mi experiencia.|
|Criterios de aceptación    |La información específica de cada sitio ecoturístico los sitios más relevantes se encontraran bien organizados en una sección|
| ""                    ""  |Se contará con un botón llamado “descubre más” el cual redireccionará al usuario a la sección en donde se encontrarán con el mapa del municipio seleccionado y la información más relevante del mismo así como sus tarifas, horarios y más|
|  ""                    "" | El botón se encontrará en la sección de municipios, en cada uno de ellos, para mayor comodidad del usuario|
| ""                     "" |El botón debe ser completamente funcional tanto en dispositivos móviles, como en ordenadores. y debe mantener su posición original|
| ""                     "" |La información será la más actualizada posible.| 
| ""                    ""  |La información estará dividida por categorías organizadas.|
| ""                     "" |La información será clara y concisa para hacer más amena la experiencia del usuario.|
| ""                     "" |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador |
| ""                     "" |Se detallarán las especificaciones junto con imágenes de referencia para mejor experiencia al usuario.|
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es independiente, pero está enlazada a otra sección la cual complementa la totalidad de su funcionamiento. |
|Negociable                 |En este HU será negociable la cantidad de información establecida.|
|Valiosa                    |La HU es importante para los usuarios que desean complementar su información,las posibles actividades y lugares más recomendados del municipio.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 32 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia.|
|Testeable                  |La HU puede ser testeada sin ningún inconveniente seleccionando el municipio a elección y visualizando el mapa y su utilidad junto con la información más relevante del municipio seleccionado.|


### HU007: Calificación y comentarios
|ELEMENTO                   |DESCRIPCIÓN                        |
|---------------------------|-----------------------------------|
|Calificación y comentarios |Como turista, quiero poder calificar y dejar comentarios sobre los sitios ecoturísticos que visité para ayudar a otros usuarios a tomar decisiones.| 
|Criterios de aceptación    |Un contenedor con los comentarios de usuarios anteriores.|
| ""          ""            |se clasificaron por aceptación de la más alta (5 estrellas) a la más baja (0 estrellas).|
| ""          ""            |Un carrusel se encargará de mostrar la mayoría de los comentarios y la calificación dependiendo el filtro que decida el cliente.|
| ""          ""            |Se detallarán los perfiles de aquellos usuarios que dejaron su opinión y se le mostrará su foto de perfil.|
| ""          ""            |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador |
|Prototipo de la información detallada de los sitios Ecoturísticos| |

|CRITERIO                   |REVISIÓN                           |
|---------------------------|-----------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU será negociable la visualización de la información de los usuarios.|
|Valiosa                    |La HU es importante para los usuarios que desean conocer la opinión de aquellos usuarios que ya pasaron por la experiencia, así generando un matiz de seguridad y confianza para los nuevos usuarios que ingresan.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 4 horas, si no se requiere de alguna funcionalidad adicional.|
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia.|
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende el usuario podrá visualizar opiniones y calificaciones de anteriores visitantes.|

### HU008: Guardar sitios favoritos
|ELEMENTO                   |DESCRIPCIÓN                        |
|---------------------------|-----------------------------------|
|Guardar sitios favoritos   |Como turista registrado, quiero poder guardar en una lista mis sitios ecoturísticos favoritos para acceder fácilmente a ellos después.|
|Criterios de aceptación    |Un checkbox el cual al seleccionar alguna actividad y/o paquete de preferencia, automáticamente guardará en tu sección de favoritos en el perfil.|
| ""           ""           |Se guardarán en una sección de manera alfabética o por orden de fecha. |
| ""           ""           |Podrá administrar y editar su sección de favoritos.|
| ""           ""           |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador  |
| ""           ""           |Se detallarán los perfiles de aquellos usuarios que dejaron su opinión y se le mostrará su foto de perfil.|
|Prototipo de la información detallada de los sitios Ecoturísticos| |

|CRITERIO                   |REVISIÓN                           |
|---------------------------|-----------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU será negociable la visualización de la información de los usuarios.|
|Valiosa                    |La HU es importante para los usuarios que desean conocer la opinión de aquellos usuarios que ya pasaron por la experiencia, así generando un matiz de seguridad y confianza para los nuevos usuarios que ingresan.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 4 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende el usuario podrá visualizar opiniones y calificaciones de anteriores visitantes.|


### HU009: Registro de operadores turísticos
|ELEMENTO                   |DESCRIPCIÓN                               |
|---------------------------|------------------------------------------|
|Registro de operadores turísticos|Como operador turístico, quiero poder registrarme en la plataforma para promocionar los sitios ecoturísticos que administro.|
|Criterios de aceptación    |En la sección de login se contará con dos opciones de registro, los cuales serán para empresa o emprendimiento y un usuario normal.|
| ""                  ""    |El registro contará con especificaciones para mayor seguridad y comprobación de la veracidad de dicha empresa. |
| ""                  ""    |Tendrán sección de negocio en su perfil para exponer su emprendimiento y editar si es necesario.|
| ""                  ""    |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador  |
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU será negociable la visualización de la información de las  empresas.|
|Valiosa                    |La HU es importante para las empresas las cuales se han registrado cuenten con una comodidad a la hora de añadir o quitar información de su negocio/empresa/emprendimiento.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 4 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende el usuario podrá visualizar opiniones y calificaciones de anteriores visitantes.|

### HU010: Publicación de eventos ecoturísticos
|ELEMENTO                   |DESCRIPCIÓN                               |
|---------------------------|------------------------------------------|
|Publicación de eventos ecoturísticos|Como operador turístico, quiero poder publicar eventos y actividades especiales relacionadas con los sitios ecoturísticos para atraer más visitantes.|
|Criterios de aceptación    |La sección de perfil  de empresa contara con su espacio especifico .|
| ""                 ""     |La sección de perfil  de empresa contara con su espacio especifico .|
| ""                 ""     |Tendrán sección de negocio en su perfil para exponer su emprendimiento y editar si es necesario.|
| ""                 ""     |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador  |
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU será negociable la visualización de la información de las  empresas.|
|Valiosa                    |La HU es importante para las empresas las cuales se han registrado cuenten con una comodidad a la hora de añadir o quitar información de su negocio/empresa/emprendimiento.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 4 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende las empresas, emprendedores, podrán funcionar normalmente en la pagina.|

### HU011: Compartir sitio en redes sociales
|ELEMENTO                   |DESCRIPCIÓN                               |
|---------------------------|------------------------------------------|
|Compartir sitio en redes sociales|Como usuario, quiero poder compartir información de los sitios ecoturísticos directamente en mis redes sociales para invitar a otros a conocerlos.|
|Criterios de aceptación    |Contará con un pequeño apartado en algunas partes de paginas en la cual se dará entender que se podra compartir |
| ""                  ""    |Tendrá un buen diseño y proporcion para ser amigable a la vista |
| ""                  ""    |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador  |
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU no hay algo que pueda ser negociable.|
|Valiosa                    |La HU es importante para la visualización de la pagina, por ende esta sera una ayuda para dar mas vistas y visitas.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 1 hora, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia.|
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende las empresas, emprendedores, podrán funcionar normalmente en la pagina.|

### HU012: Notificaciones personalizadas
|ELEMENTO                   |DESCRIPCIÓN                               |
|---------------------------|------------------------------------------|
|Notificaciones personalizadas|Como usuario registrado, quiero recibir notificaciones sobre nuevos sitios, eventos o promociones para estar siempre informado.|
|Criterios de aceptación    |Tendrá funcionalidad una vez el usuario se registre |
| ""                ""      |Tendrá un buen diseño y proporción para ser amigable a la vista |
| ""                ""      |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador  |
| ""                ""      |Estará distribuida en el encabezado.|
| ""                ""      |Contará con su respectiva personalización en el apartado de perfil, opción de notificaciones.|
|Prototipo de la información detallada de los sitios Ecoturísticos|    |

|CRITERIO                   |REVISIÓN                                  |
|---------------------------|------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal.|
|Negociable                 |En este HU no hay algo que pueda ser negociable.|
|Valiosa                    |La HU es importante para ser más amena y mantener informado al usuario registrado de posibles cambios y promociones en la pagina|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 3 hora, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende las empresas, emprendedores, podrán funcionar normalmente en la pagina.|

### HU013: Multiplataforma (Web y Móvil)
|ELEMENTO                   |DESCRIPCIÓN                                 |
|---------------------------|--------------------------------------------|
|Multiplataforma (Web y Móvil)|Como usuario, quiero poder acceder a la información desde la página web y la app móvil para mayor comodidad y disponibilidad.|
|Criterios de aceptación    |Se contará con los dos diseños de página tanto para dispositivos móviles como ordenadores.|
| ""                   ""   |Se verá muy organizada la información por lo que el cliente no tendrá que hacer mucho esfuerzo para entender su funcionamiento.|
| ""                   ""   |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador. |
| ""                   ""   |Se adaptará de manera efectiva.             |
|Prototipo de la información detallada de los sitios Ecoturísticos|      |

|CRITERIO                   |REVISIÓN                                    |
|---------------------------|--------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal.|
|Negociable                 |En este HU no hay algo que pueda ser negociable.|
|Valiosa                    |La HU es importante para ser más amena y proporcionar una comodidad a la hora de navegar en la web en cualquier dispositivo ya sea móvil u ordenador.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 12 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende las empresas, emprendedores, podrán funcionar normalmente en la página.|

### HU014: Accesibilidad e inclusión
|ELEMENTO                   |DESCRIPCIÓN                                 |
|---------------------------|--------------------------------------------|
|Accesibilidad e inclusión  |Como usuario con discapacidad, quiero que la plataforma sea accesible y fácil de navegar para poder informarme y disfrutar de los sitios ecoturísticos|
|Criterios de aceptación    |Será accesible para cualquier persona ya sea que tenga algún tipo de dificultad o no a la hora de utilizar el dispositivo para navegar.|
| ""                   ""   |Se verá muy organizada la información por lo que el cliente no tendrá que hacer mucho esfuerzo para entender su funcionamiento y tendra comodidad sin importar su condición|
| ""                   ""   |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador. |
| ""                   ""   |Se adaptará de manera efectiva.|
|Prototipo de la información detallada de los sitios Ecoturísticos|      |

|CRITERIO                   |REVISIÓN                                    |
|---------------------------|--------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU no hay algo que pueda ser negociable.|
|Valiosa                    |La HU es importante para ser más amena y proporcionar una comodidad a la hora de navegar en la web en cualquier dispositivo ya sea móvil u ordenador y permitir que todas las personas sin excepción puedan disfrutar de nuestra página.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 12 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeña                    |La HU está acotada y se puede usar sin ningún tipo de interferencia. |
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende las empresas, emprendedores, podrán funcionar normalmente en la página.|

### HU015: Estadísticas de visitas
|ELEMENTO                   |DESCRIPCIÓN                                 |
|---------------------------|--------------------------------------------|
|Estadísticas de visitas    |Como administrador de la plataforma, quiero poder visualizar estadísticas sobre los sitios más visitados y los comentarios para tomar decisiones de promoción..|
|Criterios de aceptación    |Una opcion de creacion de graficas para ver la fluctuación de la pagina|
| ""                ""      |Se verá muy organizada la información por lo que el cliente no tendrá que hacer mucho esfuerzo para entender su funcionamiento.|
| ""                ""      |La sección será completamente funcional en cualquier tipo de dispositivo móvil u ordenador. |
| ""                ""      |Se adaptará de manera efectiva.|
|Prototipo de la información detallada de los sitios Ecoturísticos|      |

|CRITERIO                   |REVISIÓN                                    |
|---------------------------|--------------------------------------------|
|Independiente              |Esta HU es independiente, por lo cual no necesita de ningún tipo de funcionamiento externo para su uso normal. |
|Negociable                 |En este HU no hay algo que pueda ser negociable.|
|Valiosa                    |La HU es conocer el funcionamiento de la página y saber si es rentable debido a la posibles visitas que reciba la misma.|
|Estimable                  |La HU puede ser desarrollada en un tiempo estipulado de 12 horas, si no se requiere de alguna funcionalidad adicional. |
|Pequeño                    |La HU está acotada y se puede usar sin ningún tipo de interferencia.|
|Testeable                  |La HU puede ser testeada sin ningún inconveniente, por ende las empresas, emprendedores, podrán funcionar normalmente en la página.|


## Impacto en
1. Seguridad:
2. Rendimiento:
3. Disponibilidad: