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
Una descripción detallada de las funcionalidades y características del software, incluyendo instrucciones sobre cómo utilizarlo.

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
Instrucciones para que los colaboradores o usuarios puedan contribuir al proyecto, como por ejemplo, cómo realizar solicitudes de extracción o informar problemas.

## Licencia
Información sobre la licencia del software y cualquier otro detalle legal relevante.

## Contacto
Información de contacto para obtener soporte adicional o hacer preguntas sobre el software.
