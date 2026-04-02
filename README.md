🤖 Telegram Bot con PHP usando Webhook (Fly.io / Hosting)

Este proyecto corresponde a la implementación de un bot de Telegram desarrollado en PHP, el cual utiliza webhooks para recibir mensajes y responder automáticamente a los usuarios.

El bot está pensado como un ejemplo básico de automatización y comunicación entre Telegram → Servidor → Telegram, utilizando la API oficial de Telegram.

📌 ¿Cómo funciona el bot?

El bot trabaja mediante el mecanismo de Webhook, lo que significa que Telegram envía los mensajes directamente a una URL configurada en nuestro servidor cada vez que un usuario interactúa con el bot.

El flujo es el siguiente:

Un usuario envía un mensaje al bot en Telegram.
Telegram envía ese mensaje (en formato JSON) a la URL configurada (bot.php).
El archivo bot.php procesa el mensaje.
El servidor responde a Telegram usando la API (sendMessage).
Telegram entrega la respuesta al usuario.
🔑 ¿Qué es el token del bot y para qué se usa?

El token es una clave única entregada por Telegram al crear el bot con BotFather.

❌ No se usa para recibir mensajes
✅ Se usa para enviar mensajes a la API de Telegram

El token permite autenticar al servidor para realizar acciones como:

Enviar mensajes (sendMessage)
Configurar el webhook (setWebhook)
Consultar información del bot
🔗 ¿Qué es setWebhook y por qué es importante?

La ruta:

https://api.telegram.org/bot<TOKEN>/setWebhook?url=https://tuservidor/bot.php

es fundamental porque:

Le indica a Telegram a qué URL debe enviar los mensajes del bot cada vez que un usuario interactúa con él.

Sin ejecutar setWebhook:

Telegram no sabe dónde enviar los mensajes
El bot no recibe ninguna interacción
El código PHP nunca se ejecuta

En resumen, setWebhook conecta Telegram con nuestro servidor.

🔍 ¿Qué hace getWebhookInfo?

La ruta:

https://api.telegram.org/bot<TOKEN>/getWebhookInfo

permite verificar el estado del webhook, por ejemplo:

La URL configurada
Si hay mensajes pendientes
La IP del servidor

Es una herramienta de diagnóstico muy útil para detectar errores.

🐳 ¿Para qué sirve el Dockerfile en Fly.io?

El archivo Dockerfile define cómo debe ejecutarse el proyecto en Fly.io.

Su función principal es:

Indicar qué versión de PHP usar
Copiar los archivos del proyecto
Definir qué archivo se ejecuta
Levantar un servidor para escuchar el webhook

En este proyecto, el Dockerfile permite que Fly.io sepa que debe ejecutar PHP y usar bot.php como punto de entrada.

Ejemplo de Dockerfile usado:

FROM php:8.2-cli

WORKDIR /app
COPY . .

EXPOSE 8080

CMD ["php", "-S", "0.0.0.0:8080", "bot.php"]
📄 ¿Qué hace el archivo bot.php?

El archivo bot.php es el corazón del bot. Sus funciones principales son:

Leer el mensaje enviado por Telegram (php://input)
Convertir el JSON recibido a un arreglo PHP
Obtener el chat_id y el texto del mensaje
Evaluar el contenido del mensaje
Enviar una respuesta usando la API de Telegram
Registrar logs para depuración
💬 Respuestas configuradas en el bot

El bot reconoce algunos mensajes básicos:

/start → Mensaje de bienvenida
hola → Saludo
como me ira en la sumativa? → Respuesta motivacional
Cualquier otro mensaje → Respuesta por defecto
