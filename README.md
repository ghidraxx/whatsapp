<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0a,100:e50914&height=220&section=header&text=WhatsApp%20Fake%20Chat&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=M%C3%B3dulo%20LSPosed%20by%20Ghidraxx&descSize=20&descAlignY=60" width="100%" alt="header" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1200&color=E50914&center=true&vCenter=true&width=640&lines=Tus+mensajes+aparecen+del+lado+del+otro;Chats+privados+y+grupos;Nada+se+transmite%3A+solo+tu+base+local;Probado+con+WhatsApp+2.26.47.82" alt="typing" />

<br/>

![Android](https://img.shields.io/badge/Android-8%2B-0a0a0a?style=for-the-badge&logo=android&logoColor=e50914)
![LSPosed](https://img.shields.io/badge/LSPosed-Zygisk-e50914?style=for-the-badge)
![Root](https://img.shields.io/badge/Root-Magisk-0a0a0a?style=for-the-badge)
![WhatsApp](https://img.shields.io/badge/WhatsApp-2.26.47.82-e50914?style=for-the-badge&logo=whatsapp&logoColor=white)

<a href="https://whatsapp.com/channel/0029VbEl5mqBVJl8w6B41v2i"><img src="https://img.shields.io/badge/WhatsApp-Sigue%20el%20canal%20de%20DARK%20SOURCE-e50914?style=for-the-badge&logo=whatsapp&logoColor=white" alt="Canal de DARK SOURCE en WhatsApp" /></a>

</div>

## Qué hace

Módulo LSPosed que hace que tus mensajes aparezcan del lado del otro en WhatsApp.

- **Chats privados:** todo lo que escribes se voltea automáticamente.
- **Grupos:** eliges quién lo "escribió" con una mención `@miembro `.
- **Local:** nada se transmite, el mensaje queda solo en tu base local.
- **Sesión intacta:** es un módulo, no un APK repackeado.

## Descarga

| Archivo | Qué es |
| :--- | :--- |
| `FakeChat.apk` | La APK del módulo, lista para instalar. |
| `whatsapp.xapk` | El mismo archivo con extensión `.xapk`. Bytes idénticos (SHA-256 igual). Renómbralo a `.apk` si tu instalador no lo acepta. |

SHA-256:

```text
43aea98b774b99c3e38008a38557ed6ebb785376f77f14570e5ef5bb35fc8665
```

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

<details>
<summary><b>Chats privados</b></summary>

Escribe y envía. El mensaje se guarda como recibido (`from_me=0`), sin mención ni nada extra.

</details>

<details>
<summary><b>Grupos</b></summary>

Escribe:

```text
@miembro mensaje
```

Elige al miembro de la lista de menciones de WhatsApp, deja un espacio y escribe el mensaje. El módulo:

- toma el participante mencionado como remitente,
- quita el token `@...` del texto,
- guarda la fila como recibida de ese miembro.

Sin mención, el mensaje del grupo se envía normal (no se falsea).

</details>

## Importante

- Mientras está **ON**, el envío real está bloqueado: el mensaje no le llega a nadie.
- La burbuja que acabas de mandar se ve de tu lado hasta que sales y vuelves a entrar al chat; ahí WhatsApp relee la base y la muestra del lado correcto (con el nombre del miembro en grupos).
- Apagar el módulo (`Fake chat off`) vuelve al comportamiento normal.

## Compilar

El código vive en el repo `FakeChatModule` del entorno de desarrollo, no en este repo. La APK publicada está firmada y verificada.

## Licencia

Uso gratuito y no comercial. No es open source: no se puede vender, empaquetar ni monetizar esta herramienta sin autorizacion. La licencia cubre solo este modulo, no WhatsApp. Detalles en [LICENSE](LICENSE). Uso comercial: Telegram [@ghidraxxx](https://t.me/ghidraxxx).

## Aviso

Es un módulo de modificación local. Úsalo en tu propio dispositivo y con tu propia cuenta. Actualizar WhatsApp puede romper los hooks; si eso pasa, hay que recompilar contra la nueva versión.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:e50914,100:0a0a0a&height=100&section=footer" width="100%" alt="footer" />
