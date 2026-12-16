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

     *Por qué: es el Worker final de la Clase 3, con su memoria y su ficha: la casilla de hoy lo llama.*

   - **Ctrl + A** y **Ctrl + C**.
   - En n8n, **Overview** > **Create workflow**.
   - Clic en el lienzo vacío y **Ctrl + V**.
3. Ponele el nombre:
   - Clic en el nombre del workflow (arriba a la izquierda) y escribí:

     ```text
     Roble - Worker Postventa
     ```

     *Por qué: en el PASO A lo vas a elegir por este nombre en **From list**.*

   - **Enter**.
   - **Ctrl + S**.
4. Groq (dos nodos: `Groq Chat Model` y `Modelo económico`):
   - Creá una clave en [console.groq.com/keys](https://console.groq.com/keys) > **Create API Key**, y copiala.
   - Doble clic en `Groq Chat Model` > **Credential to connect with** > **Create new credential**. *Por qué: las claves no viajan en el JSON: cada persona conecta las suyas.*
   - En **API Key**, pegá la clave > **Save**.
   - Cerrá la ventana de la credencial y el nodo.
   - Doble clic en `Modelo económico` > **Credential to connect with**: la misma credencial. Cerrá el nodo. *Por qué: una sola clave de Groq sirve para los dos modelos.*
5. Google Sheets (tres nodos):
   - Doble clic en `consultar_pedido` > **Credential to connect with** > **Create new credential** > **Sign in with Google**, con la cuenta de las planillas. *Por qué: es la herramienta con la que el Worker consulta los pedidos en tu planilla.*
   - **Document**: **From list** > `Pedidos Roble`. **Sheet**: **From list** > la única hoja. Cerrá el nodo.
   - Doble clic en `Leer ficha`: la misma credencial; **Document**: `Memoria Roble`; **Sheet**: la única hoja. Cerrá el nodo. *Por qué: lee la ficha del cliente que armamos en la Clase 3.*
   - Doble clic en `Guardar ficha`: lo mismo (`Memoria Roble`). Cerrá el nodo. *Por qué: guarda la ficha actualizada en la misma planilla.*
   - Si no tenés las planillas: `Pedidos Roble` sale de [pedidos-roble.csv](https://github.com/leanaraque/ai-automation-avanzado-97505-estudiantes/blob/main/clase-01/pedidos-roble.csv) y `Memoria Roble` de [memoria-roble.csv](https://github.com/leanaraque/ai-automation-avanzado-97505-estudiantes/blob/main/clase-03/memoria-roble.csv): [sheets.new](https://sheets.new) > **Archivo** > **Importar** > **Subir**.
6. Gmail (un nodo):
   - Doble clic en `Avisar tarea completada` > **Credential to connect with** > **Create new credential** > **Sign in with Google**. *Por qué: es el aviso por correo que manda el Worker al terminar (Clase 1).*
   - En **To**, borrá el correo que trae y escribí el tuyo. *Por qué: el aviso te tiene que llegar a vos, no a la dirección del ejemplo.*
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
   - **Overview** > **Create workflow**. *Por qué: la casilla es un workflow aparte; el Worker de Postventa no se toca.*
   - Clic en el nombre (arriba a la izquierda) y escribí:

     ```text
     Roble - Casilla de soporte
     ```

     *Por qué: es el mismo nombre de los JSON de cada paso.*

   - **Enter**.
2. Agregá el disparador de Gmail:
   - Clic en **Add first step**.
   - Buscá **Gmail** y, en **Triggers**, elegí **On message received**. *Por qué: un disparador arranca el workflow solo: este revisa tu Gmail cada minuto y arranca cuando llega un correo nuevo.*
   - **Credential to connect with** > **Create new credential** > **Sign in with Google**, con tu cuenta. Cerrá la ventana de la credencial. *Por qué: es OAuth2 (lo que pide la rúbrica): n8n entra a tu Gmail con tu permiso, sin guardar tu contraseña.*
3. Configurá qué correos lee:
   - **Simplify**: apagalo. *Por qué: encendido, n8n trae solo un resumen del texto y el remitente en una sola línea; apagado, llega el texto completo y el correo y el nombre por separado.*
   - **Filters** > **Add Filter** > **Search**, y escribí:

     ```text
     Roble -from:me
     ```

     *Por qué: **Search** usa el buscador de Gmail: n8n lee solo los correos que cumplen la búsqueda (el detalle, en el desplegable).*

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

     *Por qué: dice Roble, así pasa el filtro de **Search**.*

   - **Texto**:

     ```text
     Hola, soy Carla Gómez. ¿Me dicen cuándo llega mi pedido 4512?
     Gracias,
     Carla
     ```

     *Por qué: pregunta por el pedido 4512, que el Worker busca en la planilla `Pedidos Roble`.*

5. Traelo a n8n:
   - Esperá a verlo en tu Gmail. *Por qué: si todavía no llegó, n8n no tiene nada que traer.*
   - En el nodo, clic en **Fetch Test Event**. A la derecha aparece el correo, con decenas de campos. *Por qué: trae ya el último correo que cumple el filtro, sin esperar la revisión de cada minuto, y muestra sus campos para usarlos después.*
   - Cambiá el nombre del nodo por:

     ```text
     Correo nuevo en la casilla
     ```

     *Por qué: el lienzo se lee como un recorrido: quien abra tu JSON (y la rúbrica) entiende qué hace cada nodo.*

   - Cerrá el nodo.
6. Agregá la limpieza:
   - A la derecha de `Correo nuevo en la casilla`, clic en **+**.
   - Buscá y elegí **Edit Fields (Set)**. *Por qué: arma un dato nuevo solo con los campos que le indiques: el resto del correo queda afuera.*
   - Cambiá el nombre del nodo por:

     ```text
     Limpiar el correo
     ```

     *Por qué: los nodos siguientes leen el correo por este nombre: tiene que quedar exacto.*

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

        *Por qué: es la llave de la memoria del Worker y el dato con el que se busca al cliente en HubSpot.*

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

        *Por qué: para cargar al cliente en HubSpot y nombrarlo en el aviso de Slack.*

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

        *Por qué: el borrador responde con el mismo asunto (`Re: ...`), así el cliente reconoce su consulta.*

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

        *Por qué: es lo que escribió el cliente: la pregunta que responde el Worker.*

   Cuando estén los cuatro, cerrá el nodo.

   <details>
   <summary>Qué es <code>{{ $json.from.value[0].address }}</code></summary>

   Se lee así: "del correo que llegó, el campo `from`, su lista `value`, el primero (`[0]`), y de ese, `address`". Un correo puede tener varios remitentes en una lista; `[0]` es el primero. No hace falta escribirlo: si arrastrás `address` desde el panel **INPUT** (dentro de `from` > `value` > `0`) hasta **value**, n8n escribe exactamente eso.

   </details>

8. Agregá la llamada al Worker:
   - A la derecha de `Limpiar el correo`, clic en **+**.
   - Buscá y elegí **Execute Sub-workflow**. Si aparece una lista de acciones, elegí **Execute a Sub-Workflow**. *Por qué: es el mismo nodo con el que el Manager llama a sus Workers (Clase 2).*
   - **Workflow**: **From list** > `Roble - Worker Postventa`. *Por qué: el Worker de la Clase 3, con su memoria y su ficha: no se arma otro agente. En **Workflow Inputs** aparecen los dos campos que espera recibir.*
   - En **Workflow Inputs**, en `chatInput`, pegá:

     ```text
     {{ $('Limpiar el correo').item.json.BodyText }}
     ```

     *Por qué: el texto del correo es la pregunta del cliente.*

   - En `sessionId`, pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

     *Por qué: el correo del cliente es la llave de su memoria: cada vez que escriba, el Worker lo recuerda.*

   - **Options** > **Add option** > **Wait For Sub-Workflow Completion**, activado. *Por qué: la casilla espera la respuesta del Worker; sin esperarla, el borrador no tendría texto.*
   - Cambiá el nombre del nodo por:

     ```text
     Llamar a Postventa
     ```

     *Por qué: el mismo nombre que tiene este nodo en el Manager de la Clase 2.*

   - Cerrá el nodo.

   <details>
   <summary>Qué es <code>{{ $('Limpiar el correo').item.json.BodyText }}</code></summary>

   Se lee así: "del nodo `Limpiar el correo`, el campo `BodyText`". Es la idea de la llave de la memoria en la Clase 3: nombramos el nodo de donde sale el dato, en lugar de `$json` ("lo que trae el nodo anterior"). En el PASO B va HubSpot entre la limpieza y esta llamada: con el nombre, la llamada sigue leyendo el correo limpio.

   El `sessionId` es el correo del cliente: cada vez que escribe, el Worker abre su cajón de memoria.

   </details>

9. Agregá el borrador:
   - A la derecha de `Llamar a Postventa`, clic en **+**.
   - Buscá **Gmail** y elegí **Create a draft**. *Por qué: un borrador, no un envío: la respuesta la aprueba una persona (Human-in-the-loop).*
   - **Credential to connect with**: la de Gmail del paso 2. *Por qué: el borrador queda en la misma casilla que recibió el correo.*
   - **Subject**: pegá:

     ```text
     Re: {{ $('Limpiar el correo').item.json.Subject }}
     ```

     *Por qué: `Re:` y el asunto original: se ve como la respuesta a ese correo.*

   - **Email Type**: **Text**. *Por qué: el Worker devuelve texto simple, sin formato HTML.*
   - **Message**: pegá:

     ```text
     {{ $json.output }}
     ```

     *Por qué: `output` es la respuesta que devolvió el Worker (el nodo anterior).*

   - **Options** > **Add option** > **To Email**, y pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

     *Por qué: el borrador ya sale dirigido al cliente: la persona solo revisa y envía.*

   - Cambiá el nombre del nodo por:

     ```text
     Guardar borrador en Gmail
     ```

     *Por qué: el nombre deja claro que guarda, no que envía.*

   - Cerrá el nodo.
   - **Ctrl + S**.
10. Probá:
    - Abajo del lienzo, clic en **Execute workflow**. *Por qué: corre el workflow completo con el último correo que cumple el filtro.*
    - En Gmail, **Borradores**: una respuesta para tu otra dirección, con el asunto `Re: Consulta Muebles Roble: mi pedido 4512`, que dice que el pedido 4512 está en camino.
11. Ahora una respuesta automática. Mandá, desde tu otra dirección:
    - **Asunto**:

      ```text
      Respuesta automática: Fuera de la oficina (Re: Consulta Muebles Roble)
      ```

      *Por qué: tiene Roble (pasa el filtro) y la marca típica de una respuesta automática.*

    - **Texto**:

      ```text
      Estoy fuera de la oficina hasta el lunes 4 de enero. Voy a responder tu mensaje a mi regreso.
      ```

    - Cuando llegue, **Execute workflow**.
    - Resultado: otro borrador. El Worker le contesta a un robot. Eso se corrige en el Tu turno 1.

Si no llegaste: importá [`roble-casilla-soporte-paso-a.json`](roble-casilla-soporte-paso-a.json).

## Tu turno 1

**Un IF que deja pasar solo los correos escritos por una persona.** Va entre `Correo nuevo en la casilla` y `Limpiar el correo`. Si el asunto no tiene ninguna marca de respuesta automática y el remitente no es un `no-reply`, sigue (**true**). Si no, va a `No responder` (**false**).

1. Agregá el IF:
   - Pasá el mouse por la flecha entre `Correo nuevo en la casilla` y `Limpiar el correo` y clic en **+**. *Por qué: el IF queda antes de la limpieza, y n8n deja `Limpiar el correo` en su salida **true** sin mover flechas.*
   - Buscá y elegí **If**. *Por qué: la regla es clara (contiene o no contiene): un IF decide siempre igual, sin IA y sin gastar tokens.*
   - Cambiá el nombre del nodo por:

     ```text
     ¿Lo escribió una persona?
     ```

     *Por qué: el nombre es la pregunta: **true** quiere decir "sí, lo escribió una persona".*

2. Armá las cinco condiciones (la primera fila ya está):

   1. Condición 1:
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.subject }}
        ```

        *Por qué: las marcas de respuesta automática vienen en el asunto del correo.*

      - En el operador, elegí **String** > **does not contain**. *Por qué: la condición se cumple cuando la marca **no** está; si están todas así, lo escribió una persona y sale por **true**.*
      - En el campo de la derecha, escribí:

        ```text
        Auto-reply
        ```

        *Por qué: la marca de las respuestas automáticas en inglés.*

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

        *Por qué: el aviso de ausencia (vacaciones, licencia) en inglés.*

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

        *Por qué: el rebote del servidor cuando un correo no se pudo entregar.*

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

        *Por qué: la marca de las respuestas automáticas en español (la del correo de prueba).*

   5. Condición 5:
      - Hacé clic en **Add condition**.
      - En el campo de la izquierda, pegá:

        ```text
        {{ $json.from.value[0].address }}
        ```

        *Por qué: esta vez se mira el remitente, no el asunto.*

      - En el operador, elegí **String** > **does not contain**.
      - En el campo de la derecha, escribí:

        ```text
        no-reply
        ```

        *Por qué: las direcciones de sistemas que nadie lee (avisos, facturas): no tiene sentido responderles.*

3. Que no distinga mayúsculas:
   - Abajo, **Options** > **Add option** > **Ignore Case**, activado. *Por qué: así "Out of Office" y "out of office" se frenan igual.*
   - Dejá **AND** arriba de las condiciones (ya viene así): tienen que cumplirse todas. *Por qué: con que falle una (el correo tiene alguna marca), sale por **false**.*
   - Cerrá el nodo.
4. Lo que no sigue:
   - A la derecha de la salida **false**, clic en **+**. *Por qué: por **false** salen las respuestas automáticas.*
   - Buscá y elegí **No Operation, do nothing**. *Por qué: no hace nada, pero en la ejecución se ve que el correo se frenó a propósito.*
   - Cambiá el nombre del nodo por:

     ```text
     No responder
     ```

     *Por qué: quien mire el lienzo entiende qué pasa con esos correos.*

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
   - Pasá el mouse por la flecha entre `Limpiar el correo` y `Llamar a Postventa` y clic en **+**. *Por qué: el cliente queda cargado en HubSpot antes de que el Worker responda.*
   - Buscá **HubSpot** y elegí **Search contacts**. *Por qué: primero se busca (Look up); crear viene después, y solo si hace falta.*
2. Conectá HubSpot:
   - **Authentication**: **OAuth2**. *Por qué: es la opción de **Connect my account**: un clic, sin copiar claves (lo que pide la rúbrica).*
   - **Credential to connect with** > **Create new credential** > **Connect my account**.
   - En la ventana de HubSpot, elegí tu cuenta y clic en **Connect app**. *Por qué: le das permiso a n8n para leer y crear contactos en tu cuenta.*
   - Cerrá la ventana de la credencial.
3. Filtrá por el correo:
   - **Filter Groups** > **Add Filter Group**. *Por qué: la búsqueda necesita un filtro: qué dato tiene que coincidir.*
   - Dentro, **Filters** > **Add Filter**.
   - **Property Name or ID**: **Email**. Si dice **Error fetching options**, cerrá y volvé a abrir el nodo. *Por qué: el correo no se repite entre clientes; el nombre, sí.*
   - **Operator**: **Equal** (ya viene así). *Por qué: busca el correo exacto, no uno parecido.*
   - **Value**: pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

     *Por qué: el correo del cliente, leído de `Limpiar el correo` por su nombre.*

4. Que un cliente nuevo no corte el flujo:
   - Pestaña **Settings** > **Always Output Data**, activado. *Por qué: si no encuentra a nadie, HubSpot no devuelve nada y el flujo se cortaría; así sigue con un dato vacío.*
   - Cambiá el nombre del nodo por:

     ```text
     Buscar contacto en HubSpot
     ```

     *Por qué: en el lienzo se lee el control "buscar antes de crear" que pide la rúbrica.*

   - Cerrá el nodo.
5. La pregunta:
   - Pasá el mouse por la flecha entre `Buscar contacto en HubSpot` y `Llamar a Postventa` y clic en **+**. *Por qué: la pregunta va entre la búsqueda y el Worker: decide si hay que crear al cliente.*
   - Buscá y elegí **If**.
   - En el campo de la izquierda, pegá:

     ```text
     {{ $json.id }}
     ```

     *Por qué: si la búsqueda encontró al cliente, trae su `id`; si no, viene vacío.*

   - En el operador, elegí **String** > **exists**. *Por qué: pregunta si el `id` está: **true**, el cliente ya existe; **false**, es nuevo.*
   - Cambiá el nombre del nodo por:

     ```text
     ¿Ya está en HubSpot?
     ```

     *Por qué: el nombre es la pregunta: **true** quiere decir "sí, ya está".*

   - Cerrá el nodo.

   <details>
   <summary>Qué es <code>{{ $json.id }}</code> y "exists"</summary>

   Cada contacto de HubSpot tiene un número de identificación, el `id`. Si la búsqueda encontró al cliente, trae su `id`; si no, gracias a **Always Output Data** sigue con un dato vacío, sin `id`. "exists" pregunta si ese campo está. Acá `$json` sirve porque lo que queremos mirar es justo lo que trae el nodo anterior: la búsqueda.

   </details>

6. Crear solo si no está:
   - A la derecha de la salida **false** de `¿Ya está en HubSpot?`, clic en **+**. *Por qué: se crea solo cuando la búsqueda no lo encontró: así no hay duplicados (el error 409).*
   - Buscá **HubSpot** y elegí **Create or update a contact**. *Por qué: carga al cliente nuevo con los datos del correo.*
   - **Authentication**: **OAuth2**.
   - **Credential to connect with**: la de HubSpot del paso 2. *Por qué: la misma conexión de la búsqueda.*
   - **Email**: pegá:

     ```text
     {{ $('Limpiar el correo').item.json.From }}
     ```

     *Por qué: es el dato con el que HubSpot identifica al contacto.*

   - **Additional Fields** > **Add Field** > **First Name**, y pegá:

     ```text
     {{ $('Limpiar el correo').item.json.Nombre }}
     ```

     *Por qué: así el contacto aparece en HubSpot con el nombre del cliente.*

   - Cambiá el nombre del nodo por:

     ```text
     Crear contacto en HubSpot
     ```

     *Por qué: en el lienzo se lee qué pasa por la rama **false**.*

   - Cerrá el nodo.
7. Que después de crear siga al Worker:
   - Arrastrá desde el círculo de salida de `Crear contacto en HubSpot` hasta la entrada de `Llamar a Postventa`. *Por qué: sin esta flecha, un cliente nuevo quedaría en HubSpot pero nunca recibiría respuesta.*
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

     *Por qué: dice "el rack que compré" sin decir cuál: el Worker lo sabe por la memoria de esta clienta.*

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
   - A la derecha de `Guardar borrador en Gmail`, clic en **+**. *Por qué: el aviso sale cuando el borrador ya existe.*
   - Buscá **Slack** y elegí **Send a message**.
   - **Authentication**: **OAuth2**. *Por qué: el tercer servicio con OAuth2 que pide la rúbrica.*
   - **Credential to connect with** > **Create new credential** > **Connect my account** > **Allow**. *Por qué: le das permiso a n8n para escribir en tu espacio de Slack.*
   - Cerrá la ventana de la credencial.
3. Configurá el mensaje:
   - **Send Message To**: **Channel**. *Por qué: el canal lo lee todo el equipo; un mensaje directo, una sola persona.*
   - **Channel**: **From list** > `operaciones`. *Por qué: elegido de la lista, el nombre no puede quedar mal escrito.*
   - **Message Text**: pegá:

     ```text
     Correo nuevo en la casilla de soporte
     Cliente: {{ $('Limpiar el correo').item.json.Nombre }} ({{ $('Limpiar el correo').item.json.From }})
     Asunto: {{ $('Limpiar el correo').item.json.Subject }}
     Borrador listo para revisar en Gmail.
     ```

     *Por qué: nombre, correo y asunto, leídos del correo limpio; el texto del correo no va, porque puede tener datos personales.*

   - Cambiá el nombre del nodo por:

     ```text
     Avisar en Slack
     ```

     *Por qué: en el lienzo se lee el último paso del recorrido.*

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
