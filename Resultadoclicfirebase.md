¡Hola! Qué buen combo: **Flutter + Firebase**. Es la pareja ideal para crear apps robustas rápidamente. Aquí tienes la guía completa, directa y sin rodeos, para que configures tu entorno en Windows como un profesional.

---

## 1. Software necesario para Node.js y npm
Para instalar **npm** y **Node.js** de manera global en Windows, solo necesitas un instalador (que gestiona todo por ti).

* **Instalador Oficial:** Descarga la versión **LTS** (Long Term Support) desde [nodejs.org](https://nodejs.org/).
* **¿Por qué LTS?** Es la más estable para desarrollo. Al instalar Node.js, **npm** (su gestor de paquetes) se instala automáticamente.
* **Chocolatey (Opcional):** Si prefieres la consola, puedes usar el gestor de paquetes `choco install nodejs-lts`.

---

## 2. Verificación de instalación
Antes de instalar nada nuevo, verifica si ya lo tienes en tu sistema. Abre una terminal (**PowerShell** o **CMD**) y escribe:

* **Para Node.js:** `node -v`
* **Para npm:** `npm -v`

> **Resultado esperado:** Deberías ver algo como `v20.x.x` (para Node) y `10.x.x` (para npm). Si recibes un error de "comando no reconocido", procede al siguiente paso.

---

## 3. Instalación paso a paso (Si no lo tienes)

1.  **Descarga:** Ve a [nodejs.org](https://nodejs.org/) y descarga el instalador `.msi` para Windows (LTS).
2.  **Ejecución:** Abre el archivo y dale a "Next" en todo.
3.  **Configuración Crucial:** Asegúrate de que la opción **"Add to PATH"** esté seleccionada (viene marcada por defecto). Esto es lo que permite que sea "global".
4.  **Tools for Native Modules:** El instalador te preguntará si quieres instalar herramientas para módulos nativos (Chocolatey/Python). Dale que **sí** (marcando la casilla), ya que Firebase a veces lo requiere.
5.  **Reinicia la terminal:** Para que Windows reconozca los nuevos cambios en el PATH, cierra y vuelve a abrir tu consola.

---

## 4. Instalación de Firebase CLI (Global)
Ahora que tienes npm, instala las herramientas de Firebase para que Flutter pueda comunicarse con la consola. Ejecuta este comando en cualquier parte de tu terminal:

```bash
npm install -g firebase-tools
```
* El flag `-g` significa **global**, permitiéndote usar el comando `firebase` en cualquier carpeta de tu computadora.

---

## 5. Cómo usar Firebase Tools en Flutter

Una vez instalado, el comando base es `firebase`. Aquí tienes los más usados:

### Acceder a Firebase con tu Cuenta de Google
Para vincular tu terminal con tus proyectos de la consola:
1.  Escribe: `firebase login`
2.  Se abrirá automáticamente tu navegador. **Selecciona tu cuenta de Google** y acepta los permisos.
3.  Vuelve a la consola; verás un mensaje de éxito: *Success! Logged in as [tu-correo]*

### Comandos esenciales para tu flujo de trabajo:
* **Listar proyectos:** `firebase projects:list` (Muestra todos tus proyectos activos en la consola).
* **Inicializar proyecto:** `firebase init` (Para configurar Hosting, Firestore, o Cloud Functions en tu carpeta local).
* **Ayuda:** `firebase --help` (Tu mejor amigo cuando no recuerdas un comando).

---

## 6. Bonus: El toque final para Flutter
Para que Flutter reconozca todo automáticamente, te recomiendo activar el **FlutterFire CLI** (que usa las herramientas de Firebase que acabas de instalar):

```bash
dart pub global activate flutterfire_cli
```

Luego, dentro de la carpeta de tu proyecto Flutter, solo corres:
```bash
flutterfire configure
```
Esto creará el archivo `firebase_options.dart` automáticamente, ahorrándote horas de copiar y pegar IDs de la consola de Firebase.

¡Listo! Ya tienes el motor listo para despegar. ¿Hay algún servicio específico de Firebase (Firestore, Auth, etc.) que quieras implementar primero?
