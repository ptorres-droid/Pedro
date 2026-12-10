## RA5 viaje

Nombre: Pedro Torres Escobedo

Gmail: ptorres@elpuig.xeill.net

Asignatura: SMX 0228 Aplicacions web


# Fase 1
## El correo
## 1. Herramientas de Google
Google ofrece varias herramientas que sirven para gestionar información, mantener el contacto con otras personas y realizar tareas a través de Internet.

| Herramienta | Para qué sirve | Quién la utiliza |
|---|---|---|
| GitHub Repositories | Guardar y organizar proyectos de programación. | Programadores y estudiantes. |
| GitHub Pages | Crear y publicar páginas web. | Diseñadores y desarrolladores. |
| GitHub Actions | Automatizar tareas y pruebas de código. | Desarrolladores y empresas. |
| GitHub Issues | Registrar errores y organizar tareas pendientes. | Equipos de programación. |
| GitHub Discussions | Compartir ideas y resolver dudas sobre proyectos. | Comunidades y programadores. |
| GitHub Codespaces | Programar desde un entorno de trabajo en Internet. | Estudiantes y desarrolladores. |


## Diferencias entre IMAP y POP3
La diferencia entre IMAP y POP3 es que la IMAP guarda y sincroniza el correo en el servidor para verlos en varios dispositivos mientras que POP3 descarga el equipo local y los borra del servidor

## Etiqueta verde
<img width="1839" height="894" alt="Captura desde 2026-12-10 13-56-41" src="https://github.com/user-attachments/assets/cd3babe3-52de-4d41-bffc-f92042f58332" />

## 4.cinco filtros

| # | Criterio | Acción |
|---|---|---|
| 1 | Si el mensaje incluye `puig` | Añadir la etiqueta **institut**. |
| 2 | Si el mensaje contiene `publicitat` | No mostrarlo en Recibidos y guardarlo en **Promociones**. |
| 3 | Si el remitente es `juanmorote@elpuig.xeill.net` | Señalar el correo como **importante**. |
| 4 | Si el remitente es `caridadcastillo@elpuig.xeill.net` | Darle prioridad marcándolo como **importante**. |
| 5 | Si el remitente es `laldave@elpuig.xeill.net` | Marcar el correo con una **estrella**. |


**Puig:**
<img width="1839" height="894" alt="Captura desde 2026-12-10 14-01-41" src="https://github.com/user-attachments/assets/8f356e1a-96cc-4a61-bc5d-e2bd2cdde5c1" />

**Publicitat:**
<img width="1839" height="894" alt="Captura desde 2026-12-10 14-03-16" src="https://github.com/user-attachments/assets/88252e43-02eb-4166-ae2e-7704c4224246" />

**juanmorote@elpuig.xeill.net**
<img width="1839" height="894" alt="Captura desde 2026-12-10 14-04-50" src="https://github.com/user-attachments/assets/07efb999-a9ea-4c33-ae72-fe838794934c" />

**caridadcastillo@elpuig.xeill.net**
<img width="1839" height="894" alt="Captura desde 2026-12-10 14-05-31" src="https://github.com/user-attachments/assets/a099508b-3374-48f8-8ddb-034ebaa29fcb" />


**laldave@elpuig.xeill.net**
<img width="1839" height="894" alt="imagen" src="https://github.com/user-attachments/assets/a002aeb4-70b2-43d2-999d-6120cfb96a3a" />


## Respuesta automática
<img width="1839" height="894" alt="imagen" src="https://github.com/user-attachments/assets/af2ce9eb-a5bc-4717-b52b-bff3640ff816" />


# Fase 2
## Comprobar el acceso
## 1. Comprobar el acceso IMAP
IMAP es un sistema que permite consultar los correos electrónicos desde distintos dispositivos, manteniendo todos los mensajes sincronizados. Para comprobar sus opciones en Gmail, debemos entrar en **Configuración → Ver todos los ajustes → Reenvío y correo POP/IMAP**. En las versiones actuales de Gmail, esta función ya viene activada y disponible automáticamente.
<img width="1839" height="894" alt="imagen" src="https://github.com/user-attachments/assets/db08da32-042f-4c9d-834c-721580225de1" />

| Servicio | Servidor | Puerto | Tipo de seguridad | ¿Necesita autenticación? |
|---|---|---|---|---|
| IMAP (recibir correos) | `imap.gmail.com` | 993 | SSL/TLS | Sí, con el correo completo y la contraseña o una contraseña de aplicación. |
| POP3 (recibir correos) | `pop.gmail.com` | 995 | SSL/TLS | Sí, es necesario identificarse. |
| SMTP (enviar correos) | `smtp.gmail.com` | 465 / 587 | SSL / STARTTLS | Sí, requiere iniciar sesión. |

## 2-3 Prueba entre dos cuentas

Para verificar que el servicio de correo electrónico funciona bien, podemos hacer varias comprobaciones utilizando dos cuentas distintas. Primero, enviaremos un mensaje de una cuenta a otra y verificaremos que se recibe sin problemas. Después, responderemos al correo y comprobaremos que la contestación aparece dentro de la misma conversación. Por último, revisaremos que las etiquetas y los filtros se aplican correctamente.

Correo:
<img width="1839" height="894" alt="imagen" src="https://github.com/user-attachments/assets/edfc3a79-43cc-4312-86f6-013289758514" />

Mi respuesta:
<img width="1154" height="676" alt="imagen" src="https://github.com/user-attachments/assets/9b0f6ebd-150f-49c7-bc9e-062980ea0b04" />


**Respuesta automática**



## 4. Original de un mensaje: SPF, DKIM y DMARC




















































# Pedro viaje

1. **Ruta del viaje**
   - Mostrar un itinerario de 7 días.
   - Incluir las visitas turísticas de cada día.
   - Añadir medios de transporte y paradas.
   - Incluir enlaces a Google Maps.

2. **Presupuesto**
   - Transporte: 120 €.
   - Alojamiento: 480 €.
   - Comida: 245 €.
   - Transporte local: 70 €.
   - Actividades: 90 €.
   - Calcular automáticamente el presupuesto total.
   - Utilizar una función SI para indicar si se supera el presupuesto máximo de 1.100 €.

3. **Calendario**
   - Mostrar las actividades de cada uno de los siete días.
   - Incluir fecha, hora, lugar y descripción.
   - Añadir recordatorios.
   - Incluir un evento repetido con fecha de finalización.

4. **Lista de tareas**
   - Crear tareas para preparar el viaje.
   - Añadir fechas límite.
   - Permitir marcar las tareas como completadas.

5. **Compartir**
   - Añadir una sección para compartir el calendario.
   - Mostrar los permisos de visualización de los participantes.

DISEÑO:
- Colores modernos y agradables.
- Menú de navegación.
- Tarjetas para cada sección.
- Diseño adaptable a móviles y ordenadores.
- Iconos y botones interactivos.
- Todo el contenido debe estar en español.

IMPORTANTE:
- Crear todos los archivos necesarios.
- Separar HTML, CSS y JavaScript.
- El código debe funcionar correctamente.
- No utilizar datos ficticios como si fueran reservas confirmadas.
- Incluir comentarios en el código para facilitar su comprensión.
