# Clase 1 · El primer agente de Muebles Roble

Módulo 1 · Fundamentos de Agentes Autónomos con n8n. Miércoles 2/12/2026.

## Qué vimos

- **Flujo lineal o agente.** Lo que se puede escribir como un IF, va con un IF. Al agente, solo lo ambiguo, donde haría falta el criterio de una persona.
- **El ciclo ReAct.** El agente piensa, usa una herramienta, mira el resultado y decide si terminó. Cada vuelta es una llamada al modelo, y se paga.
- **El System Message en cinco partes.** Rol, ámbito (qué tiene prohibido), objetivo, reglas de uso de herramientas y escalamiento (cuándo pasa el caso a una persona).
- **Herramientas.** Se cuelgan del agente, abajo, en **Tool**. El agente decide si las usa leyendo su descripción: por eso se escribe a mano, en lenguaje de negocio.
- **Guardrails.** **Max Iterations** frena los costos; la herramienta solo lee (mínimo privilegio); los descuentos y reclamos van a una persona.
- **Observabilidad.** Cada vez que el agente termina, deja un aviso que una persona puede leer.

## Archivos

| Archivo | Qué es |
|---|---|
| [`roble-agente-inicio.json`](roble-agente-inicio.json) | El punto de partida del PASO A: chat, agente con su System Message y el modelo de Groq |
| [`pedidos-roble.csv`](pedidos-roble.csv) | La planilla de pedidos que usa la herramienta (PASO B) |
| [`roble-agente-final.json`](roble-agente-final.json) | La resolución: con la herramienta, el aviso por Gmail y los dos Tu turno hechos |
| [`clase-01.pptx`](clase-01.pptx) | La presentación |

## Antes de empezar

1. **n8n.** En clase usamos n8n Cloud: [n8n.io](https://n8n.io) > **Get started**. La prueba gratuita dura 14 días y después borra todo: al final de cada clase, **Export JSON**. Si usás n8n en tu computadora, para esta clase abrí la prueba de Cloud: Google se conecta con un clic solo en Cloud.
2. **Clave de Groq** (el modelo de lenguaje, gratis): [console.groq.com/keys](https://console.groq.com/keys) > **Create API Key**. Copiala y guardala; no la compartas. Documentación: [console.groq.com/docs/quickstart](https://console.groq.com/docs/quickstart).
3. **Una cuenta de Google** (planilla y Gmail) y **una cuenta de GitHub** (la pre-entrega).

## PASO A · Importar el agente y conectar Groq

1. Abrí este enlace en otra pestaña (se ve el workflow como texto) y copialo entero: **Ctrl + A** y **Ctrl + C** (**Cmd** en Mac):

   ```text
   https://raw.githubusercontent.com/leanaraque/ai-automation-avanzado-97505-estudiantes/main/clase-01/roble-agente-inicio.json
   ```

2. En n8n: **Overview** > **Create workflow** > clic en el lienzo vacío > **Ctrl + V**. Arriba a la izquierda, ponele de nombre `Roble - Agente de atención (inicio)`. **Ctrl + S**.
3. Doble clic en `Groq Chat Model` > **Credential to connect with** > **Create new credential** > en **API Key**, tu clave de Groq > **Save**.
4. Doble clic en `AI Agent` > **Options** > **Add Option** > **Max Iterations**: `5`. **Ctrl + S**.
5. **Open chat** y probá: `Hola, ¿cuánto sale la silla Nórdica y hacen envíos a Villa Carlos Paz?`
6. Después: `¿Dónde está mi pedido 4512?` Va a fallar (**Bad request**) o a responder vacío: el System Message le pide usar `consultar_pedido`, una herramienta que todavía no existe. Es una **instrucción huérfana**, y la arreglamos en el PASO B.

## PASO B · La planilla de pedidos como herramienta

**La planilla:**

1. Abrí [`pedidos-roble.csv`](pedidos-roble.csv) > botón **Download raw file**.
2. [sheets.new](https://sheets.new) > nombre: `Pedidos Roble` > **Archivo** > **Importar** > **Subir** > el archivo > **Ubicación de importación**: **Reemplazar hoja actual** > **Importar datos**.

**La herramienta:**

3. Debajo de `AI Agent`, en **Tool**, **+** > `Google Sheets` > **Google Sheets Tool** (si aparece una lista de acciones: **Get row(s) in sheet**).
4. **Credential to connect with** > **Create new credential** > **Sign in with Google**.
5. **Tool Description**: **Set Manually**. En **Description**, pegá:

   ```text
   Usá esta herramienta para consultar el estado de un pedido de Muebles Roble cuando el cliente pregunta dónde está su compra, cuándo llega o si ya salió, y da un número de pedido. Buscá por el número de pedido, solo los dígitos (por ejemplo, 4512). Devuelve el producto, el estado y el detalle de la entrega. No sirve para precios, envíos en general ni políticas de la tienda.
   ```

6. **Operation**: **Get Row(s)** · **Document**: **From list** > `Pedidos Roble` · **Sheet**: **From list** > la única hoja.
7. **Filters** > **Add Filter** > **Column**: `pedido` · **Value**: el botón de las estrellitas (**Let the model define this parameter**).
8. Renombrá el nodo (clic en el nombre, arriba):

   ```text
   consultar_pedido
   ```

9. **Ctrl + S** > **Open chat** > **Reset** > `¿Dónde está mi pedido 4512?`. Abajo, en **Logs**, desplegá `AI Agent`: vas a ver la llamada al modelo, la llamada a la herramienta con `4512` y la segunda llamada al modelo.
10. Probá también `Mi pedido es el 9999, ¿ya salió?` y `Si llevo 6 sillas, ¿me hacen un 20% de descuento?`.

## Tu turno 1

**El aviso de "Tarea completada" por Gmail** (12 minutos). Es lo que la rúbrica llama observabilidad: alguien ve lo que hizo el agente sin entrar a n8n.

1. A la derecha de `AI Agent`, **+** > `Gmail` > **Send a message**.
2. **Credential to connect with** > **Create new credential** > **Sign in with Google**.
3. Configurá:
   - **To**: tu correo.
   - **Subject**:

     ```text
     Tarea completada · Agente de Muebles Roble
     ```

   - **Email Type**: **Text**.
   - **Message**: pasá el campo a **Expression** (Fixed / Expression, arriba a la derecha del campo) y pegá:

     ```text
     Tarea completada por el agente de Muebles Roble.

     Consulta del cliente: {{ $('When chat message received').item.json.chatInput }}
     Respuesta enviada: {{ $json.output }}
     ```

   - **Options** > **Add option** > **Append n8n Attribution**: desactivado.
4. Renombrá el nodo: `Avisar tarea completada`.

<details>
<summary>Cómo se arma el mensaje y qué hace</summary>

El mensaje es texto fijo con dos huecos. Lo que va entre `{{` y `}}` es una **expresión**: en cada ejecución, n8n la reemplaza por un dato antes de enviar el correo.

**Armarlo arrastrando, sin copiar** (hace falta que el agente se haya ejecutado al menos una vez desde **Open chat**: sin una ejecución, el panel INPUT no tiene datos para arrastrar):

1. En el nodo de Gmail, el panel de la izquierda (**INPUT**, vista **Schema**) muestra arriba `AI Agent` con el campo `output` y, más abajo, `When chat message received` (2 nodes back).
2. En **Message**, pasá el campo a **Expression** y escribí el texto fijo: `Tarea completada por el agente de Muebles Roble.`, una línea vacía y `Consulta del cliente: `.
3. Desplegá `When chat message received` en el panel INPUT y arrastrá el campo `chatInput` hasta el final de esa línea. n8n escribe solo `{{ $('When chat message received').item.json.chatInput }}`.
4. Enter, escribí `Respuesta enviada: ` y arrastrá `output` desde `AI Agent`. n8n escribe `{{ $json.output }}`.
5. Debajo del campo, **Result** muestra el correo armado con los datos de la última ejecución.

**Qué significa cada parte:**

| Parte | Qué es |
|---|---|
| `$json.output` | `$json` son los datos que llegan del nodo pegado a la izquierda (`AI Agent`); `output` es su respuesta |
| `$('When chat message received').item.json.chatInput` | Datos de un nodo anterior que no está pegado: `$('...')` lo busca por su nombre; `chatInput` es lo que escribió el cliente. Si se renombra el disparador, esta parte deja de funcionar |
| `$('AI Agent').item.json.output` (nodo `Respuesta al cliente`) | Lo mismo: la respuesta del agente, tomada dos nodos atrás, porque el nodo de la izquierda (Gmail) devuelve los datos técnicos del correo enviado |

</details>

5. A la derecha de `Avisar tarea completada`, **+** > **Edit Fields (Set)** > **Add Field**: en **name**, `output`; en **value**, pasalo a **Expression** y pegá:

   ```text
   {{ $('AI Agent').item.json.output }}
   ```

   Cómo se arma arrastrando y qué significa: en el desplegable de arriba.

6. Renombrá el nodo: `Respuesta al cliente`. **Ctrl + S**.
7. **Open chat** > **Reset** > `¿Dónde está mi pedido 4519?`

**Tenés que ver:** en el chat, el estado del pedido 4519; en tu correo, "Tarea completada · Agente de Muebles Roble" con la consulta y la respuesta. Qué herramienta usó el agente lo ves en el panel **Logs**.

¿Por qué el último nodo? El chat muestra lo que sale del último nodo. Sin `Respuesta al cliente`, verías los datos técnicos del correo enviado.

## Tu turno 2

**El agente que inventa** (5 minutos).

1. **Open chat** > **Reset** > `No puedo pagar porque me da error`
2. ¿Qué respondió? ¿Está en los datos de la tienda?
3. Corregilo con una línea al final de la sección **Escalamiento** del System Message, y volvé a mandar el mismo mensaje.

**Pista:** el agente no tiene ningún dato sobre errores de pago, así que completa con lo que "suena razonable". La regla tiene que decirle qué hacer con los problemas de pago y prohibirle inventar.

<details>
<summary>Solución</summary>

Al final de la sección **Escalamiento**, una línea nueva:

```text
Si el cliente tiene un problema para pagar o con la tienda online, derivalo con esa misma frase. Nunca inventes teléfonos, correos, enlaces ni soluciones que no estén en estos datos.
```

Resultado: "Te paso con Julián, de atención al cliente: te va a responder hoy mismo.". Antes de la regla, en nuestras pruebas inventó soluciones 7 de cada 9 veces, y dos veces un teléfono de soporte que no existe.

</details>

## Pre-entrega del Módulo 1

`checkpoint1_nombre_apellido.json` en un repositorio público de GitHub. Podés entregar el agente de Roble o adaptarlo a tu negocio.

| Criterio | Peso | En el agente de hoy |
|---|---|---|
| Observabilidad y log externo de finalización | 35% | `Avisar tarea completada` (Tu turno 1) |
| La herramienta colgada del agente (Tool), nunca en la fila de nodos | 30% | `consultar_pedido`, con su descripción (PASO B) |
| Guardrails: Max Iterations entre 5 y 10, y el log hacia Gmail o Slack | 35% | **Max Iterations**: 5 (PASO A) y el aviso |

1. Menú de tres puntos > **Export JSON**.
2. Renombrá el archivo: `checkpoint1_nombre_apellido.json`.
3. [github.com/new](https://github.com/new) > nombre `ai-automation-avanzado` > **Public** > **Add a README file** > **Create repository**.
4. **Add file** > **Upload files** > el JSON > **Commit changes**.
5. Entregá el enlace del repositorio en la plataforma.

El JSON exportado no lleva tus claves, solo el nombre de cada credencial. No escribas contraseñas ni datos personales en el System Message.

Notas sobre el material: el modelo es `openai/gpt-oss-120b` en Groq (GPT-4o y Claude 3.5, que nombra el material, ya fueron reemplazados por sus fabricantes). En las versiones actuales de n8n el **AI Agent** ya funciona como "Tools Agent": no hay que elegir un tipo de agente.
