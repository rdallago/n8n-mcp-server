# Asistente de audios de WhatsApp con n8n

Un chat local que transcribe audios de WhatsApp y sugiere una respuesta para copiar y pegar. Corre en tu PC con Docker y usa solo planes gratuitos. No usa la API de WhatsApp.

## Cómo funciona

```
Chat → Frenos → Groq (transcribe) → OpenRouter (sugiere la respuesta) → Resultado
```

- Si mandás **texto solo**, devuelve lo mismo sin llamar a ningún modelo.
- Si mandás un **audio**, devuelve la transcripción y una respuesta sugerida. El texto que escribas junto con el audio se usa como indicación, por ejemplo `respondé más formal`.

## Requisitos

- Docker Desktop
- Una API key gratuita de [Groq](https://console.groq.com/keys)
- Una API key gratuita de [OpenRouter](https://openrouter.ai/keys)

## Instalación

1. Levantá n8n con `docker compose up -d`.
2. Abrí `http://localhost:5678` y creá tu usuario.
3. En un workflow nuevo, elegí **Import from File** y seleccioná `chatbot-audios.json`.
4. Cargá tus keys en los nodos **Transcribir con Groq** y **Modelo gratis de OpenRouter**.
5. Tocá **Publish** y abrí la dirección que muestra el nodo **Chat**.

## Frenos

El workflow va en línea recta, sin ciclos. Además tiene estos controles en el nodo **Frenos**:

| Situación | Qué hace |
|---|---|
| 3 fallas seguidas | Se pausa 10 minutos (circuit breaker) |
| 40 audios en el día | Deja de responder hasta el día siguiente |
| Un modelo que no es gratuito | Lo bloquea antes de hacer el pedido |
| Un archivo que no es audio | Lo rechaza |

## Privacidad

Las keys se guardan dentro de n8n, en el volumen `n8n_data`, y no están en este repositorio. Los audios se envían a Groq, y su transcripción a OpenRouter. La página del chat no tiene contraseña: no la expongas a internet.
