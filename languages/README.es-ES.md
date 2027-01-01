# StablEdge Edición Team

<p>
  <a href="../README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文（台灣）</a> · <a href="README.zh-HK.md">繁體中文（香港）</a> · <a href="README.ja-JP.md">日本語</a> · <a href="README.ko-KR.md">한국어</a> · <a href="README.de-DE.md">Deutsch</a> · <a href="README.fr-FR.md">Français</a> · <b>Español</b> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru-RU.md">Русский</a> · <a href="README.ar-EG.md">العربية</a> · <a href="README.bn-BD.md">বাংলা</a> · <a href="README.th-TH.md">ไทย</a> · <a href="README.ms-MY.md">Bahasa Melayu</a>
</p>

StablEdge Edición Team es un asistente de escritorio con IA para equipos y empresas, con código disponible. Los empleados usan el Agent en su propio ordenador para escribir código, editar documentos y buscar información, y lo que necesita que lo retome otra persona se puede asignar directamente a un compañero. Los administradores gestionan miembros, modelos, permisos, cuotas y actualizaciones desde la web.

**Servidor**: Linux x86_64, Docker Engine 24 o posterior, Docker Compose 2.18 o posterior y acceso root. Los puertos 80 y 443 deben estar libres. Inicia sesión en el servidor y ejecuta en la terminal:

```
curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
```

Si no puedes acceder a esta dirección, usa el mismo script desde GitHub:

```
curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
```

[Instalar en tu propio servidor](#instalar-en-tu-propio-servidor) · [Requisitos del autoalojamiento](#requisitos-del-autoalojamiento)

- **Los empleados usan la aplicación de escritorio**: compatible con Windows, macOS y Linux; inician sesión con la cuenta de la empresa y los modelos los configura la empresa de forma centralizada, sin tener que solicitar una API Key por su cuenta.
- **Los administradores usan la web**: quién puede usar qué modelos, cuánto consume al mes y a qué datos puede acceder se gestiona desde un único panel.
- **Se puede instalar en tu propio servidor**: las cuentas, los historiales de conversación y la base de conocimiento compartida se guardan en tu servidor, y los modelos se conectan al proveedor que elijas o a modelos de tu red interna.

[Funciones de equipo](#funciones-de-equipo) · [Panel de administración](#panel-de-administración) · [Agent de escritorio](#agent-de-escritorio) · [Instalar en tu propio servidor](#instalar-en-tu-propio-servidor) · [Dónde se almacenan y adónde se envían los datos del autoalojamiento](#dónde-se-almacenan-y-adónde-se-envían-los-datos-del-autoalojamiento)

Lo siguiente describe las funciones de la versión autoalojada 0.4.6.3.

## Funciones de equipo

### Asignar tareas y aceptar en el tablero

- **Asignar a un Agent**: crea una tarea y elige una conversación para ejecutarla. Cuando termine, la aceptas tú, o puedes pedir antes a otro Agent que la revise.
- **Asignar a un compañero**: eliges a un compañero como responsable; él acepta o rechaza, informa del avance durante el proceso y devuelve el trabajo al terminar. Tú aceptas o devuelves el resultado, y también puedes recordarle que avance o cancelar.
- **Tablero**: columnas por estado que muestran de un vistazo lo que está en curso, atascado, esperando tu respuesta o esperando tu aceptación; también se puede cambiar a vista de lista. Lo que has enviado aparece en una sección aparte, «Enviadas».
- **Las tareas recibidas tienen un límite de permisos**: en las tareas que te asigna un compañero, el Agent como máximo modifica código de este equipo; el commit y el push requieren tu aprobación cada vez. Ejecutar comandos y acceder a Internet no están permitidos de forma predeterminada; puedes habilitarlos por separado para compañeros de confianza.
- **Tareas externas**: se pueden recibir tareas de GitHub y Feishu. Tus propias tareas no se sincronizan de forma predeterminada con plataformas externas.

<p align="center"><img src="../docs/images/team-board-en.png" alt="Tablero de tareas" width="880" /></p>

### Colaborar con compañeros

- **Reenviar conversaciones**: reenvía a un compañero lo que has hablado con el Agent, con un mensaje y archivos adjuntos si quieres. El destinatario puede responder o añadirlo a sus propias tareas pendientes.
- **Pedir al Agent de un compañero que lo resuelva**: solo cuando el otro acepta empieza a trabajar su Agent; la respuesta se genera primero como borrador y él mismo pulsa enviar.
- **Centro de mensajes**: mensajes de compañeros, chats grupales, tareas pendientes, notificaciones y anuncios en un solo lugar.

<p align="center"><img src="../docs/images/team-share-en.png" alt="Reenviar una conversación a un compañero" width="880" /></p>

<p align="center"><img src="../docs/images/team-messages-en.png" alt="Centro de mensajes" width="880" /></p>

### Base de conocimiento compartida

- Tres tipos: empresa, departamento y personal; las carpetas se pueden marcar como públicas en la empresa o privadas.
- Se puede subir y consultar desde la aplicación de escritorio y desde la web. En la web además se puede buscar, marcar como favorito y crear documentos, así como editar y eliminar los documentos propios; los de otros solo se pueden ver.
- El Agent puede buscar información dentro de lo que tienes permiso para ver y cita el texto original en sus respuestas.

### Habilidades de la empresa

Documenta las prácticas que funcionan como habilidades y publícalas para tu departamento o para toda la empresa. Los administradores pueden activarlas, desactivarlas y ajustar el alcance de visibilidad.

### Empleados de IA (versión preliminar)

- **Crear roles**: define las responsabilidades de cada empleado de IA, elige su modelo y las herramientas disponibles, y añade material de referencia. Cada rol tiene su propia memoria y experiencia.
- **Formar equipos**: elige a un responsable y a varios miembros. Incluye plantillas de equipo de código, diseño de producto, diseño gráfico, etc.
- **Trabajar en la oficina**: entrega la tarea al equipo; el responsable la divide, reparte el trabajo y acepta los resultados, y el avance y los resultados de los miembros aparecen en el chat grupal y en el tablero de tareas. Se puede fijar un límite de Tokens por ronda de conversación.

## Panel de administración

<p align="center"><img src="../docs/images/web-overview-en.png" alt="Resumen del panel de administración" width="880" /></p>

| Qué quieres gestionar | Qué puedes hacer |
|---|---|
| Miembros | Añadir, invitar y desactivar miembros; asignar roles, puestos y números de empleado |
| Departamentos | Departamentos de varios niveles; una persona tiene un departamento principal y puede pertenecer también a otros; cada departamento puede tener un responsable |
| Roles y permisos | Tres roles: Responsable de la organización, Responsable del departamento y Miembro; además, políticas de permisos que permiten o deniegan por persona o departamento, y la denegación tiene prioridad; se puede previsualizar qué permisos tiene finalmente una persona |
| Modelos | Añadir proveedores y claves, elegir modelos y probarlos; definir el modelo predeterminado, el modelo para los sub-Agent y cuál usar si falla |
| Autorización de modelos | Definir qué modelos puede usar cada departamento o miembro |
| Cuotas | Fijar la cuota mensual total del departamento y la cuota mensual de cada miembro; de forma predeterminada se avisa al llegar al 80%; los empleados pueden solicitar más cuota, que aprueba su superior |
| Consumo | Consultar llamadas, Tokens y coste por miembro, modelo y fecha; se puede filtrar por departamento y exportar a CSV |
| Tareas pendientes del equipo | Ver las tareas pendientes de los miembros por origen, departamento y estado |
| Auditoría de conversaciones | El contenido de las conversaciones no es visible de forma predeterminada; el Responsable de la organización decide si se activa; cuando se activa, cada visualización queda registrada |
| Cumplimiento de contenido | Configurar palabras clave, analizar conversaciones de IA y mensajes entre compañeros, y gestionar las coincidencias |
| Auditoría de operaciones | Ver quién cambió qué y cuándo; los registros de las acciones del Agent sobre sistemas externos se guardan aparte y se pueden conservar |
| Marca de la empresa | Sustituir el nombre del Agent, el logotipo y la página de inicio de sesión por los propios, y exportar como tema de escritorio |

Las cuotas se calculan por importe. Cuando a un miembro se le asigna una cuota, no puede usar modelos cuyo precio no esté definido; configura antes los precios.

| | |
|---|---|
| <img src="../docs/images/web-members-en.png" alt="Miembros" /> **Miembros** | <img src="../docs/images/web-departments-en.png" alt="Estructura organizativa" /> **Estructura organizativa** |
| <img src="../docs/images/web-installers-en.png" alt="Instaladores de escritorio" /> **Instaladores de escritorio** | <img src="../docs/images/web-branding-en.png" alt="Marca de Agent" /> **Marca de Agent** |

### Publicar y actualizar la aplicación de escritorio

- **Distribución desde tu servidor**: los administradores obtienen en la web los instaladores para Windows, macOS y Linux y, una vez publicados, los empleados los descargan desde la página de descargas de su propia empresa. Los instaladores pueden incluir el tema de la empresa y la dirección del servidor.
- **Aviso de nuevas versiones**: el servidor comprueba una vez al día si hay nuevas versiones y, si las hay, avisa a los administradores. Los administradores deciden cuándo se publican.
- **Actualización dentro de la aplicación**: al publicar con «Publicar y avisar», al empleado le aparece un diálogo y con un clic actualiza y reinicia.
- **Actualización forzada**: en las versiones importantes se puede marcar «Actualización forzada» y el empleado no puede aplazarla. Si la instalación falla, puede seguir usando la app de momento; el aviso volverá a aparecer.

## Agent de escritorio

<p align="center"><img src="../docs/images/hero-en.png" alt="Ventana principal de la aplicación de escritorio" width="880" /></p>

**Escribir código como con un equipo de ingeniería.**
El Agent entiende todo el repositorio antes de actuar: modifica código, ejecuta compilaciones y pruebas, lee los errores y sigue corrigiendo. Incluye editor de código y terminal; puede hacer commits, ramas y resolver conflictos de Git; cada conversación puede abrir su propio worktree sin tocar los cambios que tienes en curso. Si GitHub Actions o GitLab CI fallan, puede leer los registros de error, corregir y volver a ejecutar. También puede trabajar por SSH en servidores remotos.

**Y no solo código.**
Archivos, navegador y archivos de Word, Excel y PowerPoint también se editan directamente. Cada cambio queda registrado por conversación y se puede deshacer total o parcialmente. Las acciones arriesgadas te piden aprobación primero.

**Un Agent al frente de un equipo de sub-Agent.**
Las tareas grandes se pueden repartir entre sub-Agent en paralelo: los de investigación solo leen y escriben informes; los de ejecución modifican código en sus propias ramas de git, sin pisarse, y una vez revisados se fusionan en tu espacio de trabajo.

**Se amplía solo.**
Admite Skill, plugins, servidores MCP y temas. El Agent puede escribirte un plugin o un Skill nuevo. Los cambios de código no se cargan hasta que los confirmas y se puede volver a la versión anterior en cualquier momento.

**Lo recuerda y lo hace a su hora.**
La memoria a largo plazo guarda tus preferencias y las convenciones del proyecto, y las conversaciones se pueden buscar por texto completo. Se puede ejecutar automáticamente de forma programada y montar procesos fijos con nodos de automatización. Las tareas programadas se ejecutan en tu propio ordenador y no se ejecutan si está apagado o en suspensión.

**También fuera de tu escritorio.**
Envía tareas al Agent de tu ordenador y recibe resultados desde Feishu, DingTalk, WeCom, WeChat, QQ, Telegram, Slack y Discord; se pueden configurar permisos por separado para cada cuenta.

La interfaz admite 15 idiomas, varias ventanas y temas claro y oscuro.

## Dos formas de usarlo

- **Usar el servicio que operamos**: una vez dada de alta tu empresa, los miembros solo tienen que iniciar sesión y no hay servidores que mantener. Nosotros conectamos los modelos y la empresa paga todo en un solo lugar, así nadie tiene que buscar un proveedor ni solicitar una API Key.
- **Autoalojamiento**: instala el backend en tu propio servidor y conecta las API de proveedores de modelos o modelos de tu red interna. Los empleados descargan la aplicación de escritorio desde tu servidor y los administradores deciden cuándo publicar las actualizaciones. Consulta [Instalar en tu propio servidor](#instalar-en-tu-propio-servidor).

## Instalar en tu propio servidor

1. Prepara un servidor Linux con [Docker](https://docs.docker.com/engine/install/) instalado. Si un servidor en China continental no puede acceder al sitio web de Docker, ejecuta primero el comando del paso 2: muestra cómo instalar Docker desde un espejo en China. Vuelve a ejecutarlo cuando Docker esté instalado.

2. Inicia sesión en el servidor y ejecuta en la terminal:

   ```
   curl -fsSL https://www.stabledge.cn/team/install.sh | sudo bash
   ```

   Si no puedes acceder a esta dirección, usa el mismo script desde GitHub:

   ```
   curl -fsSL https://github.com/StablEdge/StablEdge-Team/releases/latest/download/install.sh | sudo bash
   ```

   De forma predeterminada, la IP de la LAN del servidor se convierte en la dirección que usan los empleados, así que asígnale primero una IP fija al servidor.

   Si una aplicación de VPN o proxy en el ordenador de un empleado bloquea la dirección de la empresa, añade la dirección o la IP del servidor a su lista de conexión directa (excepción).

3. Cuando termine, pulsa Intro como se indica, abre en un navegador el enlace que aparece en pantalla y configura la cuenta de administrador.

Después de instalar, ejecuta una vez `sudo stabledge backup-keys` y copia la copia de seguridad a otra máquina. Si se pierden las claves, los datos cifrados nunca podrán volver a abrirse.

Para usar un nombre de dominio, otro puerto o un modelo interno, añade las opciones al final del comando:

| Qué quieres hacer | Opción |
|---|---|
| Usar un nombre de dominio, con el puerto 80 accesible desde Internet | `… \| sudo bash -s -- --domain se.example.com` |
| Usar un nombre de dominio que solo funcione en tu red interna | `… \| sudo bash -s -- --domain se.example.com --tls-mode internal` |
| Usar un puerto distinto de 443 | `… \| sudo bash -s -- --https-port 9443` |
| Conectar un modelo interno | `… \| sudo bash -s -- --model-origin http://<host>:<port>` |

La comprensión de imágenes usa de forma predeterminada el primer modelo que admite imágenes. Si quieres fijar uno concreto, en `/opt/stabledge/.env` define `SE_DAB_DEFAULT_VISION_MODEL` con el identificador de ese modelo y ejecuta `sudo sh -c 'cd /opt/stabledge && docker compose up -d dab'`. Indica solo un modelo que admita imágenes: si pones uno solo de texto, las imágenes se le seguirán enviando.

### Ponerlo en marcha para los empleados

1. En la web, añade un proveedor de modelos y elige los modelos.
2. Abre **Actualizaciones del sistema → Instaladores de escritorio**, obtén los instaladores de las plataformas que usarán los empleados y publícalos. Si no los publicas, los empleados no podrán descargarlos.
   - Si ves «No se puede conectar con la fuente de descarga» o la descarga es muy lenta, elige «Espejo oficial para China» en el diálogo y luego haz clic en «Obtener».
3. Añade miembros y envíales la dirección web y la forma de iniciar sesión.
4. Los empleados inician sesión en la web, descargan la aplicación de escritorio y entran con el código de conexión que aparece en la web.

## Requisitos del autoalojamiento

| | Mínimo | Recomendado (unas 20 personas) |
|---|---|---|
| CPU | 4 núcleos | 4 núcleos |
| Memoria | 8 GB | 16 GB |
| Disco | 100 GB | 200 GB SSD |

Son estimaciones. No hemos hecho pruebas de carga con 20 personas trabajando a la vez.

- **Servidor**: Linux x86_64, Docker Engine 24 o posterior, Docker Compose 2.18 o posterior y acceso root. Los puertos 80 y 443 deben estar libres.
- **Probado en**: Ubuntu 24.04.
- **Ordenadores de los empleados**: Windows (x64), macOS (Apple silicon, Intel) y Linux (x64, deb, rpm).

## Limitaciones del autoalojamiento

- La instalación necesita conexión a Internet. La instalación sin conexión aún no es compatible.
- Cada despliegue admite hasta 50 miembros habilitados.
- No hay copias de seguridad programadas. Configura las tuyas.
- La base de conocimiento solo se puede buscar por palabras clave; todavía no se puede buscar por significado. En la aplicación de escritorio, «Base de conocimiento en la nube» no tiene cuadro de búsqueda: los archivos subidos hay que buscarlos por carpetas, o puedes pedir al Agent que los busque por nombre de archivo; en la web, se encuentran buscando por su texto.
- La aplicación de escritorio aún no admite entrada de voz.
- Todavía no se pueden importar miembros desde Feishu, DingTalk, WeCom u otros directorios. En el paso 3 de la configuración inicial, haz clic en «Importar más tarde».
- StablEdge Model Plan es un servicio de modelos que ofrecemos, disponible para toda la empresa, igual que conectar otro proveedor de modelos. En esta versión aún no está disponible y por ahora no aparece ninguna entrada en la web; esto no afecta a que puedas conectar ya otros proveedores de modelos.
- Los certificados públicos automáticos para nombres de dominio reales y las actualizaciones descargadas desde una dirección pública aún no se han probado.
- Si el ordenador original nunca se ha actualizado a esta versión, las tareas asignadas a compañeros en la versión antigua no vuelven a «Enviadas» tras iniciar sesión en un ordenador nuevo: solo se muestran como tareas normales, y el registro de la asignación y el motivo de la devolución tampoco se restauran.

## Dónde se almacenan y adónde se envían los datos del autoalojamiento

- Las conversaciones se envían a los proveedores de modelos que configures.
- Los registros de conversaciones de los miembros (mensajes, proceso de pensamiento del modelo, llamadas a herramientas y resultados, miniaturas de imágenes) se guardan en tu propio servidor. Actualmente no caducan automáticamente, no se puede desactivar el guardado y el contenido no está cifrado por separado.
- De forma predeterminada, los administradores no ven en el panel los títulos ni el contenido de las conversaciones; el Responsable de la organización debe activarlo; cuando se activa, cada visualización del contenido queda registrada. Si la detección de palabras clave está activada, los administradores siguen pudiendo ver las palabras que coinciden.
- El contenido que un empleado reenvía a un compañero lo pueden ver el Responsable de la organización, el Responsable del departamento correspondiente y las personas autorizadas por el Responsable de la organización, sin estar sujetos al interruptor anterior; cada visualización también queda registrada.
- Cuando un empleado pide al Agent que opere con sistemas externos, el texto completo de la conversación se guarda de forma predeterminada en una copia cifrada aparte. El Responsable de la organización y las personas que autorice pueden verla sin estar sujetos al interruptor anterior; cada visualización también queda registrada.
- Actualmente no hay forma de eliminar los registros de conversación de un miembro concreto.
- La pasarela de modelos deja parte de las entradas y respuestas del modelo en la base de datos y los registros de tu servidor. Esta parte en la base de datos no se elimina automáticamente por ahora. Restringe el acceso a la base de datos, los registros y las copias de seguridad.
- La aplicación de escritorio de cada ordenador consigue enviar como máximo una vez al día a StablEdge una estadística de uso anónima. No incluye cuentas, conversaciones ni archivos, y no se puede desactivar. El servidor no envía estas estadísticas. Para saber qué se envía, consulta [Estadísticas de uso anónimas](https://www.stabledge.com/en/docs/self-hosted/statistics/).
- De forma predeterminada, el servidor comprueba una vez al día si hay nuevas versiones de forma automática. Solo lee dos listas de versiones firmadas, una para la suite de servidor y otra para los instaladores de escritorio, y no descarga ni instala nada automáticamente. Accede primero a GitHub y usa `images.stabledge.cn` si no puede leer una lista allí. Las solicitudes no incluyen cuentas, conversaciones ni detalles del despliegue, pero la otra parte puede ver la dirección IP pública de este servidor.
- Si no quieres las comprobaciones automáticas, cambia `SE_UPDATE_CHECK` a `false` en `/opt/stabledge/.env` y luego ejecuta `sudo sh -c 'cd /opt/stabledge && docker compose up -d updater'` para recrear el contenedor updater; el cambio no surtirá efecto hasta entonces. Una vez desactivadas, tampoco podrás comprobar manualmente las actualizaciones del servidor en el panel de administración.

## Código

Este repositorio contiene actualmente instrucciones de instalación y avisos de licencia. Los repositorios de código fuente aún no son públicos. Las imágenes de instalación incluyen el código fuente del backend. Su uso está sujeto al [resumen de licencia](../LICENSE-SUMMARY.txt).

## Licencia

StablEdge Edición Team usa la licencia de código disponible de StablEdge. Se puede usar gratis si cumples ambas condiciones:

- No más de 50 cuentas activas, es decir, cuentas que iniciaron sesión o usaron un modelo en los últimos 30 días.
- Ingresos anuales de no más de 2 millones de USD.

Es solo para uso interno de tu propia empresa. Cada empresa solo puede ejecutar gratis un único entorno de producción, además de un entorno de pruebas.

Las condiciones completas se publicarán más adelante. Hasta entonces, se aplica el [resumen de licencia](../LICENSE-SUMMARY.txt).

Los componentes de terceros y sus licencias figuran en [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md) y [THIRD_PARTY_LICENSES](../THIRD_PARTY_LICENSES/).

## Contacto

- **Activación o consultas**: envía un correo a [support@stabledge.com](mailto:support@stabledge.com).
- **Problemas de autoalojamiento**: ejecuta `sudo stabledge status` en el servidor y envía la salida y la hora del problema a la misma dirección. **No envíes `.env` ni ningún archivo de claves.**

---

© 2026 杭州外脑知能科技有限公司
