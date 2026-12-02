# Plan de despliegue · carta 1.1.0

1. Planificación
   - Qué cambia: Se añade un nuevo producto ("Bocadillo") a la carta en `Carta.java` y se actualiza la versión del proyecto a `1.1.0` (MINOR) en `pom.xml`.
   - Día y hora, y por qué: A las 21:15 (justo después del cierre de la cafetería a las 21:00) o entre las 14:00 y las 17:00 fuera de la hora punta (8:00 a 11:00), porque es cuando hay menos o ningún usuario conectado y todavía hay personal técnico disponible para supervisar y actuar.
   - Quién supervisa y puede arreglarlo: El responsable de despliegue (alumno/equipo de operaciones) junto con el desarrollador de la aplicación Java.
2. Desarrollo (en qué entorno se hace el cambio): En el entorno local (`ud3-despliegue-aria/carta-java`), nunca editando directamente en el servidor de producción (`C:\tomcat`).
3. Pruebas (qué se comprueba antes de producción): Ejecutar `mvn clean package` para verificar que compila sin errores, pasan todas las pruebas unitarias de JUnit y se genera correctamente `target/carta.war`.
4. Despliegue
   - Estrategia elegida y qué efecto tiene en los usuarios: Estrategia **recreate** (se retira/sustituye la versión anterior `1.0.0` por la nueva `1.1.0` copiando el nuevo WAR en `webapps`), lo que produce un breve corte de servicio mientras Tomcat redespliega la aplicación y reinicia la memoria del servlet.
   - Pasos:
     1. Guardar el artefacto anterior (`carta-1.0.0.war`) y etiquetar la nueva versión (`v1.1.0`).
     2. Construir `target/carta.war` con `mvn clean package` y guardar copia en `artefactos/carta-1.1.0.war`.
     3. Copiar `target/carta.war` a `C:\tomcat\webapps\carta.war`.
5. Supervisión (qué se revisa justo después): Revisar en la terminal de Tomcat (terminal A) los mensajes de `destroy()` y `init() version 1.1.0` sin excepciones, y abrir `http://localhost:8080/carta/productos` para comprobar la lista de productos, los precios y la versión mostrada.

Rollback
   - Qué situación lo activa: Error en la aplicación (código 500), fallo en el despliegue o datos/precios incorrectos detectados durante la supervisión.
   - Qué artefacto se restaura y cómo: Se restaura el artefacto anterior `artefactos/carta-1.0.0.war` copiándolo sobre `C:\tomcat\webapps\carta.war` para que Tomcat vuelva a desplegar la versión `1.0.0` estable de forma inmediata.
