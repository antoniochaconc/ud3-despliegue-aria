# Respuestas · UD3 Servidores de aplicaciones
Nombre y apellidos: Antonio Chacón Durán
Grupo: 2º DAW
Repositorio: https://github.com/antoniochaconc/ud3-despliegue-aria

1. ¿Qué diferencia hay entre un servidor web y uno de aplicaciones?
   Pon un ejemplo de contenido estático y otro dinámico de tu práctica.
   De las tres capas, ¿cuál no tiene un servidor propio y qué consecuencia tiene al reiniciar?

   Un servidor web entrega archivos tal cual están almacenados en disco, mientras que un servidor de aplicaciones ejecuta código en el servidor para generar cada respuesta. En esta práctica, `hola/index.html` es un ejemplo de contenido estático porque siempre devuelve exactamente el mismo texto (`09:00`), mientras que `hola/hora.jsp` es contenido dinámico porque ejecuta `java.time.LocalTime.now()` en cada petición y devuelve la hora actual sin enviar código Java al navegador. De las tres capas (presentación/aplicación/datos), en esta práctica no hay un servidor de base de datos propio: los productos de `Carta` y los pedidos de `pedidos-node` viven en memoria RAM, por lo que al reiniciar o parar la aplicación se pierden los pedidos guardados y el contador de visitas vuelve a empezar.

2. ¿Cuándo se ejecutaron init(), doGet() y destroy()? ¿Por qué el contador volvió a 1? ¿Qué relación hay entre una JSP y un servlet?

   En `CartaServlet`, `init()` se ejecutó una sola vez al recibir la primera petición a `/carta/productos`, `doGet()` se ejecutó en cada petición GET posterior (incrementando `visitas`), y `destroy()` se ejecutó una sola vez al detener o redesplegar la aplicación en Tomcat. Al parar y volver a arrancar la aplicación desde Tomcat Manager, la instancia anterior del servlet se destruyó y se creó una nueva en memoria, por lo que el contador `AtomicInteger` volvió a `1`. Una JSP se relaciona directamente con un servlet porque Tomcat la traduce a una clase Java (`hora_jsp.java` en la carpeta `work`) que hereda de un servlet y mapea su ciclo de vida a `_jspInit()`, `_jspService()` y `_jspDestroy()`.

3. ¿Qué hace mvn package antes de generar el WAR? ¿Por qué no se incluye en él la API de Servlets? ¿Para qué sirve web.xml?

   Antes de empaquetar el archivo `carta.war`, Maven ejecuta en orden las fases anteriores de su ciclo de vida: valida el POM (`validate`), compila el código fuente y los recursos con filtering (`compile`), compila las pruebas (`test-compile`) y ejecuta las pruebas unitarias con Surefire (`test`); si alguna prueba falla, se detiene y no genera el WAR. La API de Servlets (`jakarta.servlet-api`) tiene ámbito `provided` porque es necesaria para compilar, pero en ejecución la aporta el propio servidor Tomcat, evitando duplicar librerías dentro de `WEB-INF/lib`. El archivo `WEB-INF/web.xml` actúa como descriptor de despliegue: declara el servlet `CartaServlet`, lo mapea a la URL `/productos`, define `index.html` como página de bienvenida y configura `/error404.html` para los errores 404.

4. ¿Cómo llegó el error de la 1.1.0 a producción? ¿Por qué la corrección es la 1.1.1 y no la 1.2.0? ¿Qué habría cambiado con blue-green o con canary?

   El error del bocadillo a 45.00 € llegó a producción porque `mvn clean package` pasó las tres pruebas unitarias existentes, ya que ninguna comprobaba que los precios estuvieran dentro de un rango lógico. La corrección se numeró como `1.1.1` (PATCH) según el versionado semántico porque no añade ninguna funcionalidad nueva ni rompe compatibilidad, sino que únicamente corrige un fallo existente. Con una estrategia **blue-green** habríamos desplegado la `1.1.0` en un entorno paralelo sin corte de servicio y, al detectar el error, bastaría con redirigir el tráfico de vuelta al entorno anterior; con **canary**, solo un pequeño porcentaje de usuarios habría visto el precio erróneo antes de abortar el despliegue.

5. ¿Qué diferencia hay entre package.json y package-lock.json? ¿Qué cambió entre desarrollo y producción sin tocar el código? ¿Qué aportarían PM2 y Nginx?

   `package.json` define los metadatos, los scripts y los rangos de versiones permitidos de las dependencias (por ejemplo `^5.3.0`), mientras que `package-lock.json` registra las versiones exactas de todo el árbol de dependencias para garantizar instalaciones reproducibles con `npm ci`. Entre desarrollo (`desarrollo.env`) y producción (`produccion.env`), sin cambiar ni una línea de código, variaron las variables de entorno `PORT` (`3000` frente a `4000`) y `NODE_ENV` (`development` frente a `production`), haciendo que Express ocultara las trazas internas de error al cliente en producción. En un servidor real, **PM2** mantendría la API en segundo plano reiniciándola automáticamente si fallase, y **Nginx** actuaría como proxy inverso delante para gestionar HTTPS, archivos estáticos y reparto de carga.

6. ¿Tu pipeline hace distribución o implementación continua? ¿Por qué? ¿Qué habría que añadir para pasar de una a otra?

   El pipeline de `.github/workflows/ci.yml` hace **distribución continua** (Continuous Delivery), porque compila, ejecuta las pruebas de Java y Node.js y deja el artefacto `carta-war` validado y listo para descargar en el job `entrega`, pero no lo despliega automáticamente en ningún servidor de producción. Para pasar a **implementación continua** (Continuous Deployment) habría que añadir al job `entrega` los pasos que conecten con el servidor de producción (por ejemplo por SSH o usando la API de Tomcat Manager con secretos configurados en GitHub) para copiar o desplegar el `carta.war` y reiniciar o actualizar la API de Node.js automáticamente tras pasar todas las comprobaciones.
