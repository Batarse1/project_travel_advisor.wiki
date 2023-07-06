# Manual Técnico

## Introducción

Bienvenido al Manual Técnico de TripForecast. Este manual ha sido creado para proporcionar información detallada sobre la implementación, configuración y uso del software, con el objetivo de ayudar a los usuarios y desarrolladores a comprender su funcionamiento y aprovechar al máximo sus características.

En este manual, encontrarás instrucciones paso a paso, ejemplos prácticos y consejos útiles que te guiarán a través de diferentes aspectos del software, desde los requisitos del sistema necesarios para su instalación hasta la resolución de problemas comunes.

El software TripForecast está orientada a brindar recomendaciones de viaje y actuar como un enlace entre el cliente y las distintas compañías,locales o empresas que brindan algún tipo de servicio. Las personas cuando viajan o visitan otro país desean conocer lugares nuevos y degustar de la gastronomía del país donde se encuentran, es así como un Travel Advisor les beneficia, siendo su mejor opción. Ellos podrán localizar, contactar, reservar, obtener información, ver recomendaciones, comparar y sobre todo encontrar el mejor precio entre todos los lugares alrededor de ellos. De igual forma se encuentra la opción de revisar el estado del clima en tiempo real de cualquier ciudad, esto ayudando a los viajeros en consultar las condiciones del clima para estar preparados en su viaje. Algunas de las funcionalidades importantes a destacar del proyecto son: la geolocalización, integración de Google Maps, búsqueda de lugares, obtención de restaurantes, hoteles y atracciones según la ubicación, consulta del clima para cualquier ciudad que se desea visitar. El área es tanto Social como de Sistemas de Información Geográfica, donde la idea principal es agregar funcionalidades que vengan a favorecer ambas temáticas y corregir ciertos problemas o errores que el proyecto existente contenga. Ya sea que seas un usuario nuevo que busca aprender a utilizarlo o un desarrollador interesado en contribuir al proyecto, este manual te proporcionará la información necesaria para comenzar.

Esperamos que encuentres este manual claro, completo y fácil de seguir. Si tienes alguna pregunta adicional o necesitas soporte técnico, no dudes en ponerte en contacto con nuestro equipo a través de la información de contacto proporcionada al final de este manual.

¡Gracias por utilizar TripForecast y esperamos que encuentres esta guía técnica útil en tu experiencia con el software!


## Requisitos del Sistema
Para iniciar el servidor de desarrollo asegúrate de utilizar la versión 9.7.1 de npm y la versión 16.6.0 de node.

## Instalación
Para poder ejecutarlo debes de seguir 2 simples pasos: ejecutar `npm i && npm run start`

## Guía de Uso
### Estructura del proyecto

El proyecto contiene la siguiente estructura:

- `.github`: Esta carpeta puede contener archivos y configuraciones relacionadas con la integración y la entrega continua (CI/CD) utilizando servicios de GitHub, como acciones y flujos de trabajo.
- `node_modules`: Esta carpeta es generada automáticamente por el sistema de gestión de paquetes npm o Yarn, y contiene todas las dependencias de terceros necesarias para que el proyecto funcione. Estos paquetes son descargados y almacenados localmente aquí.
- `public`: Esta carpeta contiene archivos estáticos que se servirán directamente al cliente, como el archivo HTML principal, imágenes y otros recursos públicos.
- `src`: Esta carpeta es donde se encuentra el código fuente principal de la aplicación.
  - `api`: Aquí se pueden ubicar los archivos relacionados con la comunicación con una API externa o servicios web. Podrían incluirse definiciones de funciones o clases para realizar solicitudes y manejar las respuestas.
  - `components`: En esta carpeta se almacenan los componentes reutilizables de la aplicación.
  - `App.css`: Este archivo es un archivo CSS que contiene estilos específicos para el componente principal de la aplicación.
  - `App.js`: Este archivo es el componente principal de la aplicación. Aquí se define la estructura y el comportamiento de la interfaz de usuario.
  - `index.js`: Este archivo es el punto de entrada de la aplicación. Es donde se vincula el componente principal (`App.js`) al archivo HTML principal y se inicia la aplicación.
  - `mapStyles.js`: Este archivo podría contener estilos personalizados o configuraciones relacionadas con mapas.
- `.env.local`: Este archivo podría ser utilizado para almacenar variables de entorno específicas de la aplicación, como claves de API o configuraciones personalizadas. El archivo `.env.local` se utiliza para ambientes locales de desarrollo.
- `.eslintrc.js`: Este archivo es utilizado para configurar las reglas de ESLint, una herramienta que ayuda a mantener un código JavaScript más consistente y libre de errores.
- `.gitignore`: Este archivo se utiliza para especificar los archivos y directorios que deben ser ignorados por Git, el sistema de control de versiones utilizado para el proyecto.
- `LICENSE`: Este archivo puede contener la licencia bajo la cual se distribuye el proyecto. Define los derechos y restricciones de uso del código.
- `package-lock.json`: Este archivo es generado automáticamente por npm y se utiliza para controlar las versiones exactas de las dependencias del proyecto. Asegura que todos los miembros del equipo utilicen las mismas versiones de las dependencias.
- `package.json`: Este archivo es el descriptor del proyecto en formato JSON. Contiene metadatos sobre el proyecto, así como las dependencias y scripts de construcción necesarios.
- `README.md`: Este archivo es un documento de texto en formato Markdown que proporciona información sobre el proyecto, cómo configurarlo, ejecutarlo y cualquier otra información relevante para los desarrolladores o usuarios.
- `TraveForecast.jpeg`: Imagen de muestra de la aplicación

### A continuación, se explicarán más a detalle lo que contiene la carpeta de `api` y `components`

### `api`

`travelAdvisorAPI.js`: En este archivo se exporta una función `getPlacesData()` que es responsable de obtener los datos de lugares de interés dentro de un área geográfica específica utilizando la API de Travel Advisor. Toma tres parámetros: type para el tipo de lugar deseado, sw para las coordenadas de la esquina suroeste del mapa, y ne para las coordenadas de la esquina noreste del mapa. Esta función utiliza la biblioteca axios para realizar una llamada a la API de Travel Advisor al endpoint list-in-boundary, pasando los parámetros necesarios. Retorna una promesa que se resuelve con un array de objetos que representan los datos de los lugares de interés, o se rechaza con un error. En caso de error, la función devuelve un array vacío.

### `components`

#### `Footer`

`footer.js`: Contiene el componente de pie de página que muestra información adicional en la aplicación. Se importa React y el hook `makeStyles` de Material-UI para definir estilos personalizados. El componente `Footer` utiliza el hook `useStyles` para aplicar los estilos definidos. Se renderiza en el componente `App` para mostrar el contenido del pie de página con los estilos correspondientes.

#### `Header`

`header.js`: Contiene el componente de encabezado que muestra el logo, el nombre de la aplicación, la barra de búsqueda y el interruptor de modo. Se importan los componentes y hooks necesarios, se definen los estilos personalizados utilizando el hook `makeStyles`, y se definen las constantes y funciones necesarias para el funcionamiento del encabezado. El componente `Header` incluye funciones para buscar información, cerrar la ventana modal y manejar los eventos de clic. Se renderiza el código JSX correspondiente para mostrar el encabezado con la estructura y los elementos necesarios.

`styles.css`: Agrega estilos al componente Header

`styles.js`: Agrega estilos al componente Header

#### `List`

`List.js`: contiene un componente funcional llamado `List` que muestra una lista de lugares y opciones de filtrado. El componente utiliza los componentes y hooks necesarios de React y Material-UI. Se define un estado para las referencias a los elementos de la lista y se aplican estilos personalizados. El componente renderiza la lista de lugares, permitiendo filtrar por tipo y calificación. Muestra indicadores de carga cuando los datos están siendo cargados. El componente `List` es exportado por defecto para ser utilizado en otros componentes y aplicaciones.

`styles.js`: Agrega estilos al componente List

#### `Map`

`Map.js`: El archivo `Map.js` contiene un componente `Map` que muestra un mapa utilizando Google Maps y muestra marcadores.El componente utiliza componentes y hooks necesarios de React y Material-UI para el estilo y la funcionalidad. Se importan las bibliotecas y estilos necesarios, y se define el componente `Map` que renderiza el mapa y los marcadores correspondientes. Este componente es exportado por defecto para ser utilizado en otros componentes y aplicaciones.

`styles.js`: Agrega estilos al componente Map

#### `PlaceDetails`

`PlaceDetails.js`: Contiene el componente `PlaceDetails` que muestra los detalles de un lugar, como su nombre, calificación, precio, ranking y premios. También muestra la dirección y el número de teléfono del lugar, si están disponibles. El componente utiliza componentes y estilos de Material-UI para la presentación visual. Además, proporciona enlaces para visitar el perfil del lugar en Trip Advisor y su sitio web. El componente `PlaceDetails` es exportado por defecto para ser utilizado en otros componentes y aplicaciones.

`styles.js`: Agrega estilos al componente PlaceDetails

## Configuración Avanzada
Instrucciones adicionales para configurar el software de manera avanzada, incluyendo opciones de personalización y ajustes específicos.

## Resolución de Problemas
La bitácora de la resolución de errores presentes ya resueltos son los siguientes:

* Fecha: 01/07/2023 18:16
Descripción del error: Errores por extensiones
Pasos para reproducir el error:
Clonar el repositorio desde el enlace proporcionado
Ejecutar el comando npm i && npm start con la versión 16.6.0 de node
Impacto en el proyecto: Errores en consola por incompatibilidad con extensiones del navegador.
Solución propuesta: Eliminar extensiones.
Estado: Resuelto

* Fecha: 01/07/2023 19:16
Descripción del error: Advertencia por “default center” en “map”
Pasos para reproducir el error:
Clonar el repositorio desde el enlace proporcionado
Ejecutar el comando npm i && npm start con la versión 16.6.0 de node
Impacto en el proyecto: Advertencia en consola y posible error si no se obtienen bien las coordenadas del usuario
Solución propuesta: Colocar un objeto con latitud y longitud por defecto.
Estado: Resuelto

* Fecha: 01/07/2023 19:16
Descripción del error: Error por obtener “Google Maps JavaScript API” múltiples veces
Pasos para reproducir el error:
Clonar el repositorio desde el enlace proporcionado
Ejecutar el comando npm i && npm start con la versión 16.6.0 de node
Impacto en el proyecto: Advertencias y errores en consola que pueden ocasionar que la API de Google maps no funcione de la manera deseada
Solución propuesta: Eliminar el script del index.html ya que se está utilizando un paquete de npm “@react-google-maps/api” para gestionar el mapa y lo correcto según la documentación es utilizar un hook que trae la librería. Por lo que se tuvo que mover la lógica del script al hook.
Estado: Resuelto

* Fecha: 01/07/2023 20:00
Descripción del error: Error en consola relacionados con Google Maps
Pasos para reproducir el error:
Clonar el repositorio desde el enlace proporcionado
Ejecutar el comando npm i && npm start con la versión 16.6.0 de node
Impacto en el proyecto: Errores y advertencias en consola indicando que no se está utilizando de manera correcta la librería de google-map-react
Solución propuesta: Crear un componente para desplegar los “places” debido a que no es correcto que un div tenga un atributo lat o lng y son necesarios para que el componente de “GoogleMapReact” realice el mapeo.
Estado: Resuelto

## Contribuciones
Agradecemos y alentamos las contribuciones al proyecto TripForecast. Si estás interesado en colaborar, sigue los pasos a continuación:

1. Realiza un fork del repositorio TripForecast en GitHub.
2. Crea una rama (branch) con un nombre descriptivo para tu contribución.
3. Realiza los cambios y mejoras en tu rama local.
4. Asegúrate de escribir pruebas unitarias adecuadas para tus modificaciones.
5. Realiza un commit de tus cambios con un mensaje claro y descriptivo.
6. Envía una solicitud de extracción (pull request) desde tu rama hacia la rama principal del repositorio TripForecast.
7. Nuestro equipo revisará tu solicitud de extracción y proporcionará comentarios y sugerencias si es necesario. Trabajaremos juntos para asegurarnos de que tu contribución se integre de manera adecuada.
8. Una vez aprobada, tu contribución se fusionará con el repositorio principal y se acreditará tu aporte en el historial de cambios.

¡Gracias de antemano por tu interés en contribuir al proyecto TripForecast! Valoramos y apreciamos cualquier ayuda que puedas brindar para mejorar la aplicación.

## Licencia
En nuestro proyecto se ha utilizado la Licencia MIT, ya que es una licencia de software de código abierto ampliamente utilizada y reconocida. Algunos de los puntos claves de esta licencia son:

* Permiso para usar, copiar, modificar y distribuir: La Licencia MIT otorga a los usuarios la libertad de utilizar, copiar, modificar y distribuir el software, tanto en su forma original como en versiones modificadas.

* Sin garantía: La licencia se proporciona "tal cual", sin ninguna garantía expresa o implícita. Los usuarios utilizan el software bajo su propio riesgo, y el titular de los derechos de autor no se hace responsable de cualquier daño o reclamación derivada del uso del software.

* Inclusión de derechos de autor y renuncia: Se requiere que se incluya el aviso de derechos de autor y la renuncia de responsabilidad en todas las copias del software y su documentación.

* Sin restricciones adicionales: La Licencia MIT no impone restricciones adicionales a los usuarios. Permite combinar el software con otros programas bajo diferentes licencias y no exige que los programas derivados se distribuyan bajo la misma licencia.

* Reconocimiento del origen: Se espera que se reconozca al autor o titular de los derechos de autor original del software, pero no se requiere que los usuarios obtengan permiso previo o se pongan en contacto con el titular de los derechos para utilizar, modificar o distribuir el software.

## Contacto
Si tienes alguna pregunta, sugerencia, o necesitas soporte adicional, no dudes en ponerte en contacto con nosotros. Puedes comunicarte con nuestro equipo por medio de sus correos electrónicos institucionales:

Correos electrónicos: 
* Fernando Daniel González Batarsé [00014419@uca.edu.sv]
* Carlos Enrique Guzman Espinoza [00031119@uca.edu.sv]
* Gabriela Beatriz Solórzano Nuila [00185119@uca.edu.sv]
* Melissa Yaneeth Guardado Espinoza [00033719@uca.edu.sv]
* Guillermo Daniel López Henríquez [00026018@uca.edu.sv]

Estamos aquí para ayudarte y responder a cualquier inquietud que puedas tener. No dudes en contactarnos en cualquier momento.
