<!-- translation: Installation e4a43054fb9698ad -->
<!-- languages -->
[English](Installation) · [Eesti](Installation-et) · [Русский](Installation-ru) · [Español (Latinoamérica)](Installation-es-419) · **Español (España)** · [Français](Installation-fr) · [Italiano](Installation-it) · [日本語](Installation-ja) · [한국어](Installation-ko) · [Polski](Installation-pl) · [Português](Installation-pt) · [Deutsch](Installation-de) · [Türkçe](Installation-tr) · [Українська](Installation-uk) · [简体中文](Installation-zh-Hans) · [繁體中文](Installation-zh-Hant)
<!-- /languages -->

> [!NOTE]
> Esta página se ha traducido del inglés con ayuda de IA. La versión principal es la [versión en inglés](Installation); si difieren, prevalece la versión en inglés. Las correcciones son muy bienvenidas: [cómo ayudar](Translations-es#help-with-the-translations).

> [!IMPORTANT]
> Usa siempre la [última versión](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest).
> Todas las versiones anteriores siguen en GitHub para que el historial esté completo, pero sus instaladores tienen
> problemas de seguridad conocidos: consulta [Problemas conocidos de versiones anteriores](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/translations/es/SECURITY.md#known-problems-in-older-versions).

## <a name="requirements"></a>Requisitos

- Buckshot Roulette, **versión de Steam, en Windows** (probado con la V2.2.0).
- Tu propia copia del juego. El mod no contiene archivos del juego.

## <a name="install-with-the-setup-easiest"></a>Instalar con el instalador (lo más fácil)

1. Descarga `buckshot-roulette-modmenu-vX.Y.Z-setup.exe` de la
   [última versión](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) y ejecútalo.
2. El instalador encuentra el juego por sí solo, también en otras bibliotecas de Steam. Si muestra «No se ha encontrado Buckshot Roulette automáticamente.», haz clic en **Cambiar...** y elige `Buckshot Roulette.exe` en la carpeta del juego.
   Para encontrar la carpeta: en Steam, clic derecho en Buckshot Roulette → **Administrar** → **Explorar archivos locales**.
3. Haz clic en **Instalar**. Cuando diga «¡Listo!», haz clic en **Iniciar el juego** (o inícialo desde Steam) y pulsa
   **F1**. Puedes cerrar el instalador enseguida, no necesita quedarse abierto.

<p>
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup.png" width="49%" alt="El instalador ha encontrado el juego y está listo para instalar">
  <img src="https://raw.githubusercontent.com/Rheinwolf/buckshot-roulette-modmenu/main/docs/setup-done.png" width="49%" alt="El instalador ha terminado: inicia el juego y pulsa F1">
</p>

Abajo a la izquierda del menú principal del juego, la versión del juego ahora va seguida de
`- VX.Y.Z MOD MENU LOADED (BY RHEINWOLF)` (con la versión del mod que has instalado).

El instalador se abre en el idioma en el que juegas (o en el idioma de Windows, si todavía no has iniciado el juego). El botón con el globo arriba a la derecha cambia entre los 16 idiomas.

El instalador también funciona con el teclado: **Tab** pasa de un botón a otro, **Enter** inicia la acción
principal y **Esc** cierra la ventana.

### <a name="windows-protected-your-pc"></a>«Windows protegió su PC»

El instalador no tiene firma digital, así que Windows SmartScreen puede detenerlo la primera vez. Haz clic en **Más información**
y luego en **Ejecutar de todas formas**. Tu navegador también puede preguntarte si quieres conservar el archivo.

Para asegurarte de que el archivo es el auténtico, compara su suma de verificación con el SHA256 de las
[notas de la versión](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest):

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\buckshot-roulette-modmenu-vX.Y.Z-setup.exe"
```

El código fuente del instalador es [`setup/Setup.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Setup.cs)
en el repositorio, con sus textos en [`setup/Strings.cs`](https://github.com/Rheinwolf/buckshot-roulette-modmenu/blob/main/setup/Strings.cs). Si prefieres no ejecutar ningún exe, usa el zip de más abajo.

### <a name="no-write-access-to-the-game-folder"></a>«No hay permiso de escritura en la carpeta del juego.»

Steam suele estar instalado en `C:\Program Files (x86)`, que necesita permisos de administrador. El instalador muestra entonces
un botón **Ejecutar como administrador**: haz clic en él y confirma la pregunta de Windows.

## <a name="install-with-the-zip-installbat"></a>Instalar con el zip (install.bat)

1. Descarga `buckshot-roulette-modmenu-vX.Y.Z.zip` de la
   [última versión](https://github.com/Rheinwolf/buckshot-roulette-modmenu/releases/latest) y descomprímelo.
2. Haz doble clic en **`install.bat`**. Encuentra la instalación de Steam automáticamente, también en otras bibliotecas
   de Steam.
3. Inicia el juego y pulsa **F1**.

### <a name="installbat-cant-find-the-game"></a>install.bat no encuentra el juego

Ejecuta el instalador desde PowerShell e indica la carpeta que contiene `Buckshot Roulette.exe`:

```powershell
.\install.ps1 -GamePath "D:\SteamLibrary\steamapps\common\Buckshot Roulette\Buckshot Roulette_windows"
```

### <a name="installbat-says-no-write-access-to-the-game-folder"></a>install.bat dice «No write access to the game folder»

Haz clic derecho en `install.bat` y elige **Ejecutar como administrador**.

## <a name="what-the-installers-change"></a>Qué cambian los instaladores

El instalador e `install.bat` hacen exactamente lo mismo:

| Dónde | Archivo | Qué es |
|---|---|---|
| Carpeta del juego | `mods\buckshot_modmenu.gd` | El mod en sí. |
| Carpeta del juego | `override.cfg` | Le dice al juego que cargue el mod al iniciar. |
| Carpeta del juego | `override.cfg.bak` | Solo si ya tenías un `override.cfg`: tu archivo anterior, que se restaura al desinstalar. |
| `%APPDATA%\Godot\app_userdata\Buckshot Roulette` | `buckshot_modmenu.cfg` | Tus ajustes del mod, creados cuando cambias una opción. |

No se cambia ningún archivo del juego, no se descarga nada y no se toca nada más en tu PC. Por seguridad, ambos
se niegan a trabajar si la carpeta del juego, la carpeta `mods` o uno de estos archivos es un enlace (un enlace simbólico,
una unión o un enlace físico), y mantienen las carpetas abiertas mientras trabajan, así nunca se los puede redirigir
para que escriban en otro lugar.

## <a name="update"></a>Actualizar

Descarga el instalador más reciente y ejecútalo: muestra la versión que tienes y ofrece **Actualizar a X.Y.Z**.
O descarga el zip nuevo y vuelve a ejecutar `install.bat`. En ambos casos solo se reemplaza el archivo del mod y tus
ajustes se conservan.

## <a name="uninstall"></a>Desinstalar

Ejecuta el instalador y haz clic en **Quitar el mod**, luego en **Sí, quitarlo**. O haz doble clic en **`uninstall.bat`** del
zip. Ambos eliminan `override.cfg` (solo si lo escribió este mod), restauran un
`override.cfg` respaldado y borran el archivo del mod, tus ajustes del mod y el registro de depuración.

A mano: cierra el juego y borra `override.cfg` y `mods\buckshot_modmenu.gd` en la carpeta del juego.

## <a name="manual-installation"></a>Instalación manual

1. En la carpeta del juego (donde está `Buckshot Roulette.exe`), crea una carpeta `mods` y copia
   `mods/buckshot_modmenu.gd` dentro.
2. Junto al exe, crea un archivo `override.cfg` (UTF-8 sin BOM). La ruta tiene que ser **absoluta** y usar
   barras normales `/`:

   ```ini
   [autoload]

   BuckshotModMenu="C:/Program Files (x86)/Steam/steamapps/common/Buckshot Roulette/Buckshot Roulette_windows/mods/buckshot_modmenu.gd"
   ```

Si ya tienes un `override.cfg` de otro mod, añade la línea `BuckshotModMenu=...` a su
sección `[autoload]` en lugar de reemplazar el archivo.

¿Sigues atascado? Consulta [Solución de problemas](Troubleshooting-es) o
[pregunta en Q&A](https://github.com/Rheinwolf/buckshot-roulette-modmenu/discussions/categories/q-a).
