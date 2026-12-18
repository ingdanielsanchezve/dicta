# Dicta

Dicta escribe lo que dices, en cualquier app del Mac. Mantienes pulsada la tecla **⌥ derecha**, hablas y sueltas: el texto aparece donde esté el cursor. Todo pasa en tu Mac, sin cuentas y sin enviar el audio a ningún sitio.

Si usas Claude Code, Dicta también puede leerte sus respuestas en voz alta.

**[⬇ Descargar Dicta](https://github.com/ingdanielsanchezve/dicta/releases/latest/download/Dicta.dmg)** · **[⬇ Download Dicta](https://github.com/ingdanielsanchezve/dicta/releases/latest/download/Dicta.dmg)**

*English below.*

## Instalar

Necesitas un Mac con chip de Apple (M1 o posterior) y macOS 14 o posterior.

1. Descarga **Dicta.dmg** con el enlace de arriba, ábrelo y arrastra **Dicta** a la carpeta **Applications**.
2. Abre Dicta desde Aplicaciones. La primera vez, el Mac te pregunta si quieres abrir una app descargada de internet: pulsa **Abrir**.
3. Sigue al asistente, pantalla a pantalla. Descarga el reconocimiento de voz (unos 550 MB, solo la primera vez) y te pide el **Micrófono** y permiso para **escribir por ti**: Ajustes se abre en el sitio justo; busca Dicta y enciéndela.

Dentro del .dmg está la guía «Cómo instalar Dicta», con dibujos de cada paso.

Dicta se actualiza sola.

**Si tenías la 0.1.4 o anterior:** el asistente te vuelve a pedir el **Micrófono** y el permiso para **escribir por ti**, una sola vez, porque desde la 0.1.5 la app va firmada y notarizada por Apple. **Si tenías la 0.1.5:** instala esta a mano una última vez; desde aquí Dicta se actualiza sola.

## Usar

- **Dictar:** mantén pulsada la **⌥ derecha**, habla y suelta. Habla en tu idioma: Dicta lo reconoce solo.
- Si la ⌥ derecha no te va bien, en el menú hay un atajo alternativo: mantener **⌃⌥D**.
- **Menú** (icono de la onda, arriba a la derecha): idioma de la traducción, modelo, «Conectar con Claude Code para que te lea sus respuestas…» (y, una vez conectada, lectura en voz alta, voz y velocidad), «Abrir al iniciar sesión», «Configurar de nuevo…» y Salir.

### Traducir al dictar

Mantén pulsadas **⌘ y ⌥ derechas** a la vez, habla en tu idioma y suelta: Dicta escribe el texto traducido. El idioma se elige en el menú, en **Traducir a** (por defecto, inglés; español si el Mac está en inglés). La primera vez, el Mac baja ese idioma: pulsa **Descargar** en el aviso. Todo pasa en el Mac, con la traducción de Apple. Si no se puede traducir, se escribe tal cual. Necesita **macOS 15 o posterior**; en macOS 14, ⌘ ⌥ dicta sin traducir.

### Claude Code (opcional)

Primero hay que conectar: en el menú de Dicta, **Conectar con Claude Code para que te lea sus respuestas…** instala el plugin y te avisa. Hasta entonces, «Leer respuestas de Claude en voz alta», la voz y la velocidad salen en gris. Ya conectada, el menú dice «✓ Conectado con Claude Code»: enciende la lectura ahí, o escribe `/voz on` en Claude Code (`/voz off` para apagarla), y reinicia Claude Code. Cuando envías un mensaje nuevo, la lectura se corta.

## Privacidad

El dictado y la lectura funcionan en tu Mac. El micrófono solo se abre mientras mantienes la tecla. Lo único que se descarga de internet es el modelo de reconocimiento de voz, una vez, y, si traduces, el idioma que baja el propio macOS la primera vez.

## Desinstalar

Sal de Dicta desde su menú y arrástrala de Aplicaciones a la Papelera. Si quieres borrar también el modelo, borra la carpeta `~/Library/Application Support/Dicta`.

## Si algo falla

- **No escribe nada:** menú de Dicta › **Configurar de nuevo…**. El asistente te enseña qué permiso falta.

---

## English

Dicta types what you say, in any Mac app. Hold the **right ⌥** key, talk, and let go: the text appears where your cursor is. Everything runs on your Mac, with no account and no audio sent anywhere. If you use Claude Code, Dicta can also read its replies aloud.

**Install** (Apple silicon, macOS 14+): open the .dmg and drag **Dicta** to **Applications**. Open it; the first time, your Mac asks whether you want to open an app downloaded from the internet: click **Open**. Then follow the helper: it downloads speech recognition (about 550 MB, once) and asks for the **Microphone** and for permission to **type for you**: Settings opens in the right place; find Dicta and turn it on. **Coming from 0.1.4 or earlier?** It asks for both permissions again, once, because since 0.1.5 it is signed and notarized by Apple. **From 0.1.5?** Install this one by hand one last time; from now on Dicta updates itself.

Dicta updates itself.

**Use:** hold the right ⌥, talk, let go. Speak your language: Dicta recognizes it on its own. The menu has the translation language, an alternative shortcut (hold ⌃⌥D), **Connect to Claude Code to hear its replies…**, **Open at login**, **Set up again…** and Quit.

**Translate as you dictate:** hold the **right ⌘ and ⌥** together, speak your language and let go: Dicta types it translated. Choose the language in the menu under **Translate into** (English by default; Spanish if your Mac is in English). The first time, your Mac downloads that language: click **Download** in the window that appears. It all happens on your Mac, with Apple’s translation; if it can’t translate, it types the original. Needs **macOS 15 or later**; on macOS 14, ⌘ ⌥ dictates without translating.

**Claude Code (optional):** connect first with **Connect to Claude Code to hear its replies…** in the menu. Until then, “Read Claude’s replies aloud”, the voice and the reading speed are grayed out. Once connected, the menu shows “✓ Connected to Claude Code”: turn reading on there, or type `/voz on` in Claude Code (`/voz off` to turn it off), and restart Claude Code.

**Uninstall:** quit Dicta and drag it to the Trash; delete `~/Library/Application Support/Dicta` to remove the model too.

**If something goes wrong:** menu › **Set up again…**.

