# WhatsApp Fake Chat

Módulo LSPosed que hace que tus mensajes aparezcan del lado del otro en WhatsApp.

- Chats privados: todo lo que escribes se voltea automáticamente.
- Grupos: eliges quién lo "escribió" con una mención `@miembro `.
- Nada se transmite: el mensaje queda solo en tu base local.
- No toca tu sesión de WhatsApp (es un módulo, no un APK repackeado).

Probado con WhatsApp **2.26.47.82** (`com.whatsapp`).

## Archivos

| Archivo | Qué es |
| --- | --- |
| `FakeChat.apk` | La APK del módulo, lista para instalar. |
| `whatsapp.xapk` | El mismo archivo con extensión `.xapk`. Son bytes idénticos (SHA-256 igual). Renómbralo a `.apk` si tu instalador no lo acepta. |

SHA-256: `43aea98b774b99c3e38008a38557ed6ebb785376f77f14570e5ef5bb35fc8665`

## Requisitos

- Android 8 o superior.
- Root con Magisk.
- LSPosed (Zygisk) instalado y funcionando.
- WhatsApp instalado con sesión iniciada.

## Instalación

1. Descarga `FakeChat.apk` en el teléfono.
2. Instálala (abre el archivo o `pm install FakeChat.apk` como root).
3. Abre **LSPosed** → **Módulos** → activa **Fake Chat**.
4. Entra a **Alcance** del módulo y marca **WhatsApp**.
5. Reinicia el teléfono (o fuerza la detención de WhatsApp).

## Uso

1. Abre WhatsApp. En el menú de tres puntos (lista de chats o dentro de una conversación) aparece **"Fake chat off"** arriba de Ajustes.
2. Tócalo: cambia a **"Fake chat on"**. El estado se guarda.
3. Escribe normal.

### Chats privados

Escribe y envía. El mensaje se guarda como recibido (`from_me=0`), sin mención ni nada extra.

### Grupos

Escribe:

```
@miembro mensaje
```

Elige al miembro de la lista de menciones de WhatsApp, deja un espacio y escribe el mensaje. El módulo:

- toma el participante mencionado como remitente,
- quita el token `@...` del texto,
- guarda la fila como recibida de ese miembro.

Sin mención, el mensaje del grupo se envía normal (no se falsea).

### Importante

- Mientras está **ON**, el envío real está bloqueado: el mensaje no le llega a nadie.
- La burbuja que acabas de mandar se ve de tu lado hasta que sales y vuelves a entrar al chat; ahí WhatsApp relee la base y la muestra del lado correcto (con el nombre del miembro en grupos).
- Apagar el módulo (`Fake chat off`) vuelve al comportamiento normal.

## Compilar (opcional)

El código vive en el repo `FakeChatModule` del entorno de desarrollo, no en este repo. La APK publicada está firmada y verificada.

## Aviso

Es un módulo de modificación local. Úsalo en tu propio dispositivo y con tu propia cuenta. Actualizar WhatsApp puede romper los hooks; si eso pasa, hay que recompilar contra la nueva versión.
