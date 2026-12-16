# AI Automation Avanzado · Comisión 97505

Material de las clases en vivo. Cada clase se publica acá el mismo día, con su punto de partida, los archivos que se copian, la resolución y una guía paso a paso.

Todo el curso gira alrededor de un mismo negocio: **Muebles Roble**, una mueblería familiar de Córdoba con taller, showroom y tienda online. Marta es la dueña, Julián atiende a los clientes (60 consultas por día, siete de cada diez repetidas) y Ezequiel hace las entregas. Si tenés tu propio negocio, podés hacer cada pre-entrega con el tuyo.

## Clases

| Clase | Fecha | Tema | Carpeta |
|---|---|---|---|
| 1 | Mié 2/12 | El primer agente: System Message, una herramienta, Max Iterations y el aviso de "Tarea completada" | [`clase-01/`](clase-01/) |
| 2 | Mié 9/12 | De un agente a un equipo: un Manager que clasifica y delega en especialistas (sub-workflows) | [`clase-02/`](clase-02/) |
| 3 | Lun 14/12 | Que el equipo recuerde: memoria de corto plazo por conversación y una ficha por cliente en Google Sheets | [`clase-03/`](clase-03/) |
| 4 | Mié 16/12 | El equipo atiende la casilla: Gmail, HubSpot y Slack alrededor del Worker de Postventa | [`clase-04/`](clase-04/) |

## Lo que necesitás

| Qué | Dónde | Para qué |
|---|---|---|
| n8n | [n8n.io](https://n8n.io) (prueba gratuita de Cloud, 14 días) | Construir los agentes. Al final de cada clase, **Export JSON**: la prueba borra todo cuando vence |
| Clave de Groq | [console.groq.com/keys](https://console.groq.com/keys) | El modelo de lenguaje (plan gratuito) |
| Cuenta de Google | | Planillas y Gmail |
| Cuenta de GitHub | [github.com](https://github.com) | Las pre-entregas en JSON |

## Cómo importar un workflow

Abrí el enlace del JSON que figura en la guía de la clase (se ve el workflow como texto) y copialo entero: **Ctrl + A** y **Ctrl + C** (**Cmd** en Mac). En n8n: **Overview** > **Create workflow** > clic en el lienzo vacío > **Ctrl + V**, y ponele al workflow el nombre que indica la guía. Las cuentas nuevas de n8n ya no tienen **Import** > **From URL**. Los JSON no traen credenciales: después de importar, abrí cada nodo con un triángulo rojo y elegí la tuya en **Credential to connect with**.

## Problemas frecuentes

| Síntoma | Qué hacer |
|---|---|
| Triángulo rojo en un nodo después de importar | Elegí tu credencial en **Credential to connect with** |
| **The service is receiving too many requests from you** | Límite del plan gratuito de Groq: esperá un minuto |
| No aparece **Sign in with Google** | Estás en n8n local: la conexión con un clic es solo de n8n Cloud |
| Venció la prueba de n8n Cloud | Abrí otra cuenta e importá tu último JSON exportado |
