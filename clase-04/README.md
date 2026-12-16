# Clase 4 · El equipo atiende la casilla

Módulo 4 · Ecosistema de Herramientas e Integraciones. Miércoles 16/12/2026.

## Qué vimos

- **El ecosistema en cuatro capas.** Herramientas (Gmail, HubSpot, Slack: las que la tienda ya usa), integración (n8n, el pegamento), proceso (qué decide el agente y en qué orden) y gobernanza (permisos mínimos, credenciales y una persona que aprueba).
- **Integrar antes que construir.** Ante cada necesidad: construir a medida (Build), comprar (Buy) o conectar lo que ya existe (Integrate). En automatización sin código, la primera respuesta suele ser Integrate.
- **La casilla es otra puerta al mismo equipo.** `Roble - Casilla de soporte` no tiene un agente propio: le pasa el correo limpio al Worker de Postventa de la Clase 3. La llave de su memoria (`sessionId`) es el correo del cliente.
- **Human-in-the-loop.** La respuesta queda como **borrador** en Gmail (Create Draft): la IA prepara, una persona aprueba y envía.
- **El bucle de respuestas automáticas.** Si la tienda le contesta a un "Fuera de la oficina", el robot vuelve a contestar y así sin fin. Un IF determinista (sin IA) deja pasar solo los correos escritos por una persona.
- **El pasillo de la muerte y el error 400.** Un correo trae decenas de campos. `Limpiar el correo` deja solo cuatro: quién escribe, su nombre, el asunto y el texto.
- **Buscar antes de crear y el error 409.** Antes de crear un contacto en HubSpot, se busca por el correo: si ya está, no se crea otra vez. Cada dato tiene un solo dueño (**fuente única de verdad**): el cliente es de HubSpot; los pedidos, de la planilla.
- **Observabilidad.** El aviso en Slack le muestra al equipo qué hizo el sistema, sin abrir n8n.

## Archivos

| Archivo | Qué es |
|---|---|
| [`roble-casilla-soporte-paso-a.json`](roble-casilla-soporte-paso-a.json) | La casilla después del PASO A (Gmail, limpieza, Worker y borrador) |
| [`roble-casilla-soporte-tu-turno-1.json`](roble-casilla-soporte-tu-turno-1.json) | Después del Tu turno 1 (el IF que corta el bucle) |
| [`roble-casilla-soporte-paso-b.json`](roble-casilla-soporte-paso-b.json) | Después del PASO B (HubSpot: buscar antes de crear) |
| [`roble-casilla-soporte.json`](roble-casilla-soporte.json) | La resolución: el Tu turno 2 (Slack) incluido |
| [`clase-04.pptx`](clase-04.pptx) | La presentación |

Para importar un workflow: abrí el enlace del archivo, botón **Raw**, **Ctrl + A** y **Ctrl + C**; en n8n, **Overview** > **Create workflow**, clic en el lienzo vacío y **Ctrl + V**. Ponele el nombre `Roble - Casilla de soporte`, elegí tus credenciales en los nodos con triángulo rojo y, en `Llamar a Postventa`, tu Worker en **Workflow** > **From list**.

## Antes de empezar: la cuenta nueva de n8n Cloud

La prueba gratuita de n8n Cloud dura 14 días: si la abriste en la primera clase, venció el 16/12 y borró tus workflows. Si usás n8n en tu computadora, abrí igual la prueba de Cloud: Gmail y HubSpot se conectan con un clic solo en Cloud. Son 10 minutos.

1. Abrí la cuenta:
   - Entrá a [n8n.io](https://n8n.io) > **Get started**.
   - Usá una dirección de correo que no hayas usado en n8n. Si usás Gmail, agregá `+clase4` antes de la arroba (por ejemplo, `tunombre+clase4@gmail.com`): te llega igual.
   - Completá el alta y confirmá el correo.
   - Si ves el panel de tu cuenta, clic en **Open instance**.
2. Importá el Worker de Postventa de la Clase 3:
   - Abrí este enlace:

     ```text
     https://raw.githubusercontent.com/leanaraque/ai-automation-avanzado-97505-estudiantes/main/clase-03/roble-worker-postventa.json
     ```

   - **Ctrl + A** y **Ctrl + C**.
   - En n8n, **Overview** > **Create workflow**.
   - Clic en el lienzo vacío y **Ctrl + V**.
3. Ponele el nombre:
   - Clic en el nombre del workflow (arriba a la izquierda) y escribí:

     ```text
     Roble - Worker Postventa
     ```

   - **Enter**.
   - **Ctrl + S**.
4. Groq (dos nodos: `Groq Chat Model` y `Modelo económico`):
   - Creá una clave en [console.groq.com/keys](https://console.groq.com/keys) > **Create API Key**, y copiala.
   - Doble clic en `Groq Chat Model` > **Credential to connect with** > **Create new credential**.
   - En **API Key**, pegá la clave > **Save**.
   - Cerrá la ventana de la credencial y el nodo.
   - Doble clic en `Modelo económico` > **Credential to connect with**: la misma credencial. Cerrá el nodo.
5. Google Sheets (tres nodos):
   - Doble clic en `consultar_pedido` > **Credential to connect with** > **Create new credential** > **Sign in with Google**, con la cuenta de las planillas.
   - **Document**: **From list** > `Pedidos Roble`. **Sheet**: **From list** > la única hoja. Cerrá el nodo.
   - Doble clic en `Leer ficha`: la misma credencial; **Document**: `Memoria Roble`; **Sheet**: la única hoja. Cerrá el nodo.
   - Doble clic en `Guardar ficha`: lo mismo (`Memoria Roble`). Cerrá el nodo.
   - Si no tenés las planillas: `Pedidos Roble` sale de [pedidos-roble.csv](https://github.com/leanaraque/ai-automation-avanzado-97505-estudiantes/blob/main/clase-01/pedidos-roble.csv) y `Memoria Roble` de [memoria-roble.csv](https://github.com/leanaraque/ai-automation-avanzado-97505-estudiantes/blob/main/clase-03/memoria-roble.csv): [sheets.new](https://sheets.new) > **Archivo** > **Importar** > **Subir**.
6. Gmail (un nodo):
   - Doble clic en `Avisar tarea completada` > **Credential to connect with** > **Create new credential** > **Sign in with Google**.
   - En **To**, borrá el correo que trae y escribí el tuyo.
   - Cerrá el nodo.
   - **Ctrl + S**.
7. HubSpot (lo usás en el PASO B):
   - Entrá a [app.hubspot.com/signup-hubspot/crm](https://app.hubspot.com/signup-hubspot/crm) > **Sign up with Google**, con tu cuenta de Google.
   - En las preguntas del alta, la opción más simple. Si ofrece la prueba de un plan pago, seguí con el gratuito.
   - Tenés que llegar a **CRM** > **Contacts**.

Listo cuando `Roble - Worker Postventa` no tiene ningún triángulo rojo.

## PASO A

**La casilla llama al Worker y deja un borrador.** Un workflow nuevo con cuatro nodos: el correo que llega, la limpieza, la llamada al Worker de Postventa y el borrador. El Worker no se toca.

Los correos de prueba los mandás **desde otra dirección tuya** (otra Gmail, Outlook o la del trabajo) a la Gmail que conectás en n8n.

1. Creá el workflow:
   - **Overview** > **Create workflow**.
   - Clic en el nombre (arriba a la izquierda) y escribí:

     ```text
     Roble - Casilla de soporte
     ```

   - **Enter**.
2. Agregá el disparador de Gmail:
   - Clic en **Add first step**.
   - Buscá **Gmail** y, en **Triggers**, elegí **On message received**.
   - **Credential to connect with** > **Create new credential** > **Sign in with Google**, con tu cuenta. Cerrá la ventana de la credencial.
3. Configurá qué correos lee:
   - **Simplify**: apagalo.
   - **Filters** > **Add Filter** > **Search**, y escribí:

     ```text
     Roble -from:me
     ```

   <details>
   <summary>Por qué ese filtro</summary>

   `Roble`: en clase, solo correos que dicen Roble, para no procesar tu correo personal. En una casilla real de soporte, esa palabra se borra.

   `-from:me`: que no los hayas mandado vos. El Worker de Postventa, al terminar, te manda un aviso por Gmail que dice "Muebles Roble". Sin este filtro, la casilla leería ese aviso, llamaría al Worker, que mandaría otro aviso... un bucle.

   </details>

4. Mandá el primer correo, desde tu otra dirección a tu Gmail:
   - **Asunto**:

     ```text
     Consulta Muebles Roble: mi pedido 4512
     ```

   - **Texto**:

     ```text
     Hola, soy Carla Gómez. ¿Me dicen cuándo llega mi pedido 4512?
     Gracias,
     Carla
     ```

5. Traelo a n8n:
   - Esperá a verlo en tu Gmail.
   - En el nodo, clic en **Fetch Test Event**. A la derecha aparece el correo, con decenas de campos.
   - Cambiá el nombre del nodo por:

     ```text
     Correo nuevo en la casilla
     ```

   - Cerrá el nodo.
6. Agregá la limpieza:
   - A la derecha de `Correo nuevo en la casilla`, clic en **+**.
   - Buscá y elegí **Edit Fields (Set)**.
   - Cambiá el nombre del nodo por:

     ```text
     Limpiar el correo
     ```

7. Agregá los cuatro campos, uno por uno (al pegar algo que empieza con `{{`, el campo pasa solo a **Expression**):

   1. Campo `From`:
      - Hacé clic en **Add Field**.
      - En **name**, escribí:

        ```text
        From
        ```

      - En **value**, pegá:

        ```text
        {{ $json.from.value[0].address }}
        ```

   2. Campo `Nombre`:
      - Hacé clic en **Add Field**.
      - En **name**, escribí:

        ```text
        Nombre
        ```

      - En **value**, pegá:

        ```text
        {{ $json.from.value[0].name }}
        ```

   3. Campo `Subject`:
      - Hacé clic en **Add Field**.
      - En **name**, escribí:

        ```text
        Subject
        ```

      - En **value**, pegá:

        ```text
        {{ $json.subject }}
        ```

   4. Campo `BodyText`:
      - Hacé clic en **Add Field**.
      - En **name**, escribí:

        ```text
        BodyText
        ```

      - En **value**, pegá:

        ```text
        {{ $json.text }}
        ```

   Cuando estén los cuatro, cerrá el nodo.

   <details>
   <summary>Qué es <code>{{ $json.from.value[0].address }}</code></summary>

   Se lee así: "del correo que llegó, el campo `from`, su lista `value`, el primero (`[0]`), y de ese, `address`". Un correo puede tener varios remitentes en una lista; `[0]` es el primero. No hace falta escribirlo: si arrastrás `address` desde el panel **INPUT** (dentro de `from` > `value` > `0`) hasta **value**, n8n escribe exactamente eso.

   </details>

8. Agregá la llamada al Worker:
   - A la derecha de `Limpiar el correo`, clic en **+**.
   - Buscá y elegí **Execute Sub-workflow**. Si aparece una lista de acciones, elegí **Execute a Sub-Workflow**.
   - **Workflow**: **From list** > `Roble - Worker Postventa`.
   - En **Workflow Inputs**, en `chatInput`, pegá:

     ```text
     {{ $('Limpiar el correo').item.json.BodyText }}
     ```

   - En `sessionId`, pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

   - **Options** > **Add option** > **Wait For Sub-Workflow Completion**, activado.
   - Cambiá el nombre del nodo por:

     ```text
     Llamar a Postventa
     ```

   - Cerrá el nodo.

   <details>
   <summary>Qué es <code>{{ $('Limpiar el correo').item.json.BodyText }}</code></summary>

   Se lee así: "del nodo `Limpiar el correo`, el campo `BodyText`". Es la idea de la llave de la memoria en la Clase 3: nombramos el nodo de donde sale el dato, en lugar de `$json` ("lo que trae el nodo anterior"). En el PASO B va HubSpot entre la limpieza y esta llamada: con el nombre, la llamada sigue leyendo el correo limpio.

   El `sessionId` es el correo del cliente: cada vez que escribe, el Worker abre su cajón de memoria.

   </details>

9. Agregá el borrador:
   - A la derecha de `Llamar a Postventa`, clic en **+**.
   - Buscá **Gmail** y elegí **Create a draft**.
   - **Credential to connect with**: la de Gmail del paso 2.
   - **Subject**: pegá:

     ```text
     Re: {{ $('Limpiar el correo').item.json.Subject }}
     ```

   - **Email Type**: **Text**.
   - **Message**: pegá:

     ```text
     {{ $json.output }}
     ```

   - **Options** > **Add option** > **To Email**, y pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

   - Cambiá el nombre del nodo por:

     ```text
     Guardar borrador en Gmail
     ```

   - Cerrá el nodo.
   - **Ctrl + S**.
10. Probá:
    - Abajo del lienzo, clic en **Execute workflow**.
    - En Gmail, **Borradores**: una respuesta para tu otra dirección, con el asunto `Re: Consulta Muebles Roble: mi pedido 4512`, que dice que el pedido 4512 está en camino.
11. Ahora una respuesta automática. Mandá, desde tu otra dirección:
    - **Asunto**:

      ```text
      Respuesta automática: Fuera de la oficina (Re: Consulta Muebles Roble)
      ```

    - **Texto**:

      ```text
      Estoy fuera de la oficina hasta el lunes 4 de enero. Voy a responder tu mensaje a mi regreso.
      ```

    - Cuando llegue, **Execute workflow**.
    - Resultado: otro borrador. El Worker le contesta a un robot. Eso se corrige en el Tu turno 1.

## Tu turno 1

**Un IF que deja pasar solo los correos escritos por una persona.** Va entre `Correo nuevo en la casilla` y `Limpiar el correo`. Si el asunto no tiene ninguna marca de respuesta automática y el remitente no es un `no-reply`, sigue (**true**). Si no, va a `No responder` (**false**).

1. Agregá el IF:
   - Pasá el mouse por la flecha entre `Correo nuevo en la casilla` y `Limpiar el correo` y clic en **+**.
   - Buscá y elegí **If**.
   - Cambiá el nombre del nodo por:

     ```text
     ¿Lo escribió una persona?
     ```

2. Armá las cinco condiciones (la primera fila ya está):

   1. Condición 1:
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.subject }}
        ```

      - En el operador, elegí **String** > **does not contain**.
      - En el campo de la derecha, escribí:

        ```text
        Auto-reply
        ```

   2. Condición 2:
      - Hacé clic en **Add condition**.
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.subject }}
        ```

      - En el operador, elegí **String** > **does not contain**.
      - En el campo de la derecha, escribí:

        ```text
        Out of office
        ```

   3. Condición 3:
      - Hacé clic en **Add condition**.
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.subject }}
        ```

      - En el operador, elegí **String** > **does not contain**.
      - En el campo de la derecha, escribí:

        ```text
        Undeliverable
        ```

   4. Condición 4:
      - Hacé clic en **Add condition**.
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.subject }}
        ```

      - En el operador, elegí **String** > **does not contain**.
      - En el campo de la derecha, escribí:

        ```text
        Respuesta automática
        ```

   5. Condición 5:
      - Hacé clic en **Add condition**.
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.from.value[0].address }}
        ```

      - En el operador, elegí **String** > **does not contain**.
      - En el campo de la derecha, escribí:

        ```text
        no-reply
        ```

3. Que no distinga mayúsculas:
   - Abajo, **Options** > **Add option** > **Ignore Case**, activado.
   - Dejá **AND** arriba de las condiciones (ya viene así): tienen que cumplirse todas.
   - Cerrá el nodo.
4. Lo que no sigue:
   - A la derecha de la salida **false**, clic en **+**.
   - Buscá y elegí **No Operation, do nothing**.
   - Cambiá el nombre del nodo por:

     ```text
     No responder
     ```

   - Cerrá el nodo.
   - **Ctrl + S**.
5. Probá:
   - **Execute workflow** (el último correo sigue siendo la respuesta automática).
   - Resultado: `Correo nuevo en la casilla` > `¿Lo escribió una persona?` > `No responder` en verde, y nada más. Ningún borrador nuevo.

¿Y los correos con "RE:" en el asunto, que sugiere el material? No se frenan: cuando un cliente contesta tu correo, su asunto empieza con "Re:". Se frenan las respuestas automáticas, no las de personas.

Si no llegaste: importá [`roble-casilla-soporte-tu-turno-1.json`](roble-casilla-soporte-tu-turno-1.json).

## PASO B

**HubSpot: buscar antes de crear.** Entre `Limpiar el correo` y `Llamar a Postventa`: se busca al cliente por su correo y se crea solo si no está.

1. Agregá la búsqueda:
   - Pasá el mouse por la flecha entre `Limpiar el correo` y `Llamar a Postventa` y clic en **+**.
   - Buscá **HubSpot** y elegí **Search contacts**.
2. Conectá HubSpot:
   - **Authentication**: **OAuth2**.
   - **Credential to connect with** > **Create new credential** > **Connect my account**.
   - En la ventana de HubSpot, elegí tu cuenta y clic en **Connect app**.
   - Cerrá la ventana de la credencial.
3. Filtrá por el correo:
   - **Filter Groups** > **Add Filter Group**.
   - Dentro, **Filters** > **Add Filter**.
   - **Property Name or ID**: **Email**. Si dice **Error fetching options**, cerrá y volvé a abrir el nodo.
   - **Operator**: **Equal** (ya viene así).
   - **Value**: pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

4. Que un cliente nuevo no corte el flujo:
   - Pestaña **Settings** > **Always Output Data**, activado.
   - Cambiá el nombre del nodo por:

     ```text
     Buscar contacto en HubSpot
     ```

   - Cerrá el nodo.
5. La pregunta:
   - Pasá el mouse por la flecha entre `Buscar contacto en HubSpot` y `Llamar a Postventa` y clic en **+**.
   - Buscá y elegí **If**.
   - En el campo de la izquierda, pegá:

     ```text
     {{ $json.id }}
     ```

   - En el operador, elegí **String** > **exists**.
   - Cambiá el nombre del nodo por:

     ```text
     ¿Ya está en HubSpot?
     ```

   - Cerrá el nodo.

   <details>
   <summary>Qué es <code>{{ $json.id }}</code> y "exists"</summary>

   Cada contacto de HubSpot tiene un número de identificación, el `id`. Si la búsqueda encontró al cliente, trae su `id`; si no, gracias a **Always Output Data** sigue con un dato vacío, sin `id`. "exists" pregunta si ese campo está. Acá `$json` sirve porque lo que queremos mirar es justo lo que trae el nodo anterior: la búsqueda.

   </details>

6. Crear solo si no está:
   - A la derecha de la salida **false** de `¿Ya está en HubSpot?`, clic en **+**.
   - Buscá **HubSpot** y elegí **Create or update a contact**.
   - **Authentication**: **OAuth2**.
   - **Credential to connect with**: la de HubSpot del paso 2.
   - **Email**: pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

   - **Additional Fields** > **Add Field** > **First Name**, y pegá:

     ```text
     {{ $('Limpiar el correo').item.json.Nombre }}
     ```

   - Cambiá el nombre del nodo por:

     ```text
     Crear contacto en HubSpot
     ```

   - Cerrá el nodo.
7. Que después de crear siga al Worker:
   - Arrastrá desde el círculo de salida de `Crear contacto en HubSpot` hasta la entrada de `Llamar a Postventa`.
   - **Ctrl + S**.
8. Mandá el tercer correo, desde tu otra dirección:
   - **Asunto**:

     ```text
     Muebles Roble: garantía del rack
     ```

   - **Texto**:

     ```text
     Hola de nuevo. ¿Cuánto dura la garantía del rack que compré?
     Carla
     ```

9. Probá dos veces:
   - Cuando llegue, **Execute workflow**. `¿Ya está en HubSpot?` sale por **false** y se crea el contacto: en HubSpot, **Contacts** (recargá la página), aparece Carla Gómez con tu otra dirección.
   - Esperá unos 10 segundos (HubSpot tarda en encontrar un contacto recién creado) y **Execute workflow** otra vez. Ahora sale por **true**, `Crear contacto en HubSpot` queda gris y en HubSpot sigue habiendo un solo contacto.
   - Leé el borrador: el Worker sabe que compraste un rack, porque la llave de su memoria es tu correo.

La acción **Create or update** de n8n no duplica aunque no busques: actualiza por correo. Igual se busca antes, porque no todos los CRM ni todas las acciones hacen eso, porque saber si el cliente es nuevo es información, y porque la pre-entrega pide este control.

Si no llegaste: importá [`roble-casilla-soporte-paso-b.json`](roble-casilla-soporte-paso-b.json).

## Tu turno 2

**Que el equipo se entere en Slack.** Un mensaje después del borrador, al canal `operaciones`, con nombre, correo y asunto. El texto del correo no va a Slack: puede tener datos personales y el canal lo lee todo el equipo.

1. Si no tenés Slack, creá un espacio gratis:
   - Entrá a [slack.com/get-started#/createnew](https://slack.com/get-started#/createnew) con tu correo y confirmá el código que te llega.
   - Nombre del espacio: `Muebles Roble`.
   - Cuando pregunte en qué está trabajando tu equipo, escribí:

     ```text
     operaciones
     ```

   - Salteá las invitaciones y seguí con el plan gratuito.
   - Las pantallas del alta cambian seguido: si alguna no coincide, respondé lo más simple. Lo único que importa es tener un canal llamado `operaciones`. Si no se creó, en Slack: **Add channels** > **Create a new channel** > `operaciones`.
2. Agregá Slack en n8n:
   - A la derecha de `Guardar borrador en Gmail`, clic en **+**.
   - Buscá **Slack** y elegí **Send a message**.
   - **Authentication**: **OAuth2**.
   - **Credential to connect with** > **Create new credential** > **Connect my account** > **Allow**.
   - Cerrá la ventana de la credencial.
3. Configurá el mensaje:
   - **Send Message To**: **Channel**.
   - **Channel**: **From list** > `operaciones`.
   - **Message Text**: pegá:

     ```text
     Correo nuevo en la casilla de soporte
     Cliente: {{ $('Limpiar el correo').item.json.Nombre }} ({{ $('Limpiar el correo').item.json.From }})
     Asunto: {{ $('Limpiar el correo').item.json.Subject }}
     Borrador listo para revisar en Gmail.
     ```

   - Cambiá el nombre del nodo por:

     ```text
     Avisar en Slack
     ```

   - Cerrá el nodo.
   - **Ctrl + S**.
4. Probá:
   - **Execute workflow** (el último correo es el de la garantía).
   - En Slack, canal `operaciones`: "Correo nuevo en la casilla de soporte", con el nombre, el correo, el asunto y "Borrador listo para revisar en Gmail".

La resolución completa: [`roble-casilla-soporte.json`](roble-casilla-soporte.json).

## Desafío extra

**Que el aviso diga si el cliente es nuevo.** En `Avisar en Slack`, agregá una línea al mensaje:

```text
Cliente nuevo en HubSpot: {{ $('Crear contacto en HubSpot').isExecuted }}
```

`isExecuted` vale `true` si en esta ejecución se ejecutó `Crear contacto en HubSpot` (el cliente no estaba) y `false` si ya estaba.

## Pre-entrega del Módulo 4

`checkpoint4_nombre_apellido.json` en un repositorio público de GitHub. Se entrega el enlace al repositorio. Podés entregar la casilla de Muebles Roble o adaptarla a tu negocio.

### Qué busca la rúbrica, y dónde está

| Criterio | Peso | En tu workflow |
|---|---|---|
| **Conectividad segura y mínimo privilegio**: al menos 3 integraciones reales con **OAuth2**, en verde | 40% | Gmail (`Correo nuevo en la casilla` y `Guardar borrador en Gmail`), HubSpot (`Buscar contacto en HubSpot` y `Crear contacto en HubSpot`) y Slack (`Avisar en Slack`) |
| **Contención de bucles y mitigación de errores** (409 y 400) | 35% | `¿Lo escribió una persona?`, `Buscar contacto en HubSpot` + `¿Ya está en HubSpot?`, y `Limpiar el correo` |
| **Gobernanza operativa y HITL** | 25% | `Guardar borrador en Gmail` (Create Draft: nunca envía solo) |

### Los términos de la consigna, y dónde los hicimos

| La consigna dice | Qué es | En clase |
|---|---|---|
| **OAuth2** y "semáforo en verde" | Conectar una herramienta iniciando sesión en ella (**Sign in with Google**, **Connect my account**), sin copiar claves. "En verde": el nodo se ejecuta sin error | Las credenciales de Gmail, HubSpot y Slack |
| **Mínimo privilegio** | Cada pieza accede solo a lo que necesita | El filtro `Roble -from:me`, los cuatro datos limpios, y Slack sin el texto del correo |
| **Lectura (pasado) y escritura (futuro)** | Consultar antes de actuar y registrar después | Buscar en HubSpot (lectura); crear el contacto y el borrador (escritura) |
| **IF anti auto-reply** y **bucle infinito** | Cortar las respuestas automáticas antes de que entren | `¿Lo escribió una persona?`, inmediatamente después del disparador |
| **Look up** y **error 409** (duplicado) | Buscar antes de crear | `Buscar contacto en HubSpot` > `¿Ya está en HubSpot?` > `Crear contacto en HubSpot` |
| **Set de limpieza**, **payload** y **error 400** | El payload son los datos que viajan entre nodos. Limpiarlos evita pedidos mal armados (400) y datos de más | `Limpiar el correo`: From, Nombre, Subject y BodyText |
| **Create Draft** y **Human-in-the-loop** | La IA prepara, una persona aprueba | `Guardar borrador en Gmail` |
| **Set antes de Slack** | Que al canal llegue solo lo necesario | `Avisar en Slack` usa solo los datos de `Limpiar el correo`, nunca el texto del correo |
| **Test de regresión manual** | Volver a probar todo después de cada cambio | Los tres correos de prueba, con **Execute workflow**, antes de exportar |

La consigna dice que el workflow va del disparador al agente y del agente a la limpieza. En el nuestro, la limpieza va **antes**, para que el Worker y HubSpot reciban datos limpios: es el orden que recomienda el propio material en "Nodo Set de limpieza".

### Cómo entregarla

1. Exportá:
   - En `Roble - Casilla de soporte`, menú de tres puntos (arriba a la derecha) > **Export JSON**. La consigna dice "Workflow > Download": en esta versión de n8n se llama **Export JSON**.
   - En tu carpeta de descargas, cambiale el nombre por `checkpoint4_nombre_apellido.json`, con tu nombre y apellido.
2. Subilo:
   - Abrí el repositorio público de tu pre-entrega del Módulo 1. Si no tenés uno: [github.com/new](https://github.com/new) > nombre `ai-automation-avanzado` > **Public** > **Add a README file** > **Create repository**.
   - **Add file** > **Upload files** > arrastrá el JSON > **Commit changes**.
3. Copiá el enlace del repositorio: eso se entrega en la plataforma.

### Antes de entregar

- El JSON no lleva tus claves, solo el nombre de cada credencial. Si fijaste datos de prueba en algún nodo (**Pin data**), quitalos antes de exportar: tendrían correos reales.
- Exportá también `Roble - Worker Postventa`: la casilla lo llama y es parte del sistema. Y exportá todo al final de cada clase: la prueba de n8n Cloud borra todo cuando vence.
