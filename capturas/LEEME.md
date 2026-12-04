# Capturas pendientes

Las capturas tienen que hacerse en tu equipo, con Tomcat (terminal A) y la API de
producción (terminal D) en marcha. Guarda las cinco imágenes en esta carpeta con
estos nombres exactos:

| Archivo         | Qué debe verse                                                    | Paso   |
| --------------- | ----------------------------------------------------------------- | ------ |
| `rollback.png`  | El navegador con la dirección y la carta en Versión 1.0.0 tras el rollback | 15 |
| `ciclo-vida.png`| La terminal A con `init()` y `doGet()` de la 1.1.0, `destroy()` e `init()` de la 1.0.0 | 15 |
| `ci-rojo.png`   | La pull request o su ejecución con el job `node` en rojo          | 23     |
| `ci-verde.png`  | La ejecución de `main` con los tres jobs en verde y el artefacto `carta-war` | 23 |
| `comprobar.png` | La terminal con las 15 comprobaciones y `Resultado: 15 de 15`     | 24     |

Cuando estén las cinco, borra este archivo: el `.zip` solo debe llevar las imágenes.
