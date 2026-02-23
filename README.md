# DroidKit

**Android Developer Kit** — Una librería de utilidades para Android que simplifica tareas comunes como carga de imágenes, peticiones HTTP, base de datos SQLite, criptografía, detección de gestos y más.

> Fork modernizado de [stepango/droidkit](https://github.com/stepango/droidkit), actualizado para ser compatible con **Android SDK 34**, **AndroidX** y **Gradle 9+**.

---

## Cambios respecto al original

- Migrado de `android.support.*` a **AndroidX**
- Eliminada dependencia de `org.apache.http` (obsoleta desde Android 6)
- Reemplazado `FloatMath` (eliminado en API 23) por `Math`
- `build.gradle` modernizado con Android Gradle Plugin 8.7.3
- Compatible con **JDK 17** y **Gradle 9.3+**

---

## Instalación

### Opción 1: Desde el `.aar` compilado

Copia `droidkit-release.aar` a la carpeta `libs/` de tu módulo y agrega en tu `build.gradle`:

```groovy
dependencies {
    implementation files('libs/droidkit-release.aar')
}
```

### Opción 2: Como módulo local

En `settings.gradle`:
```groovy
include ':app', ':droidkit'
project(':droidkit').projectDir = new File('../Droidkit')
```

En el `build.gradle` de tu app:
```groovy
dependencies {
    implementation project(':droidkit')
}
```

---

## Características

### 🖼️ Carga de imágenes asíncrona

Carga imágenes desde URLs directamente en un `ImageView`:

```java
DkImageView image = (DkImageView) findViewById(R.id.dk_image);
image.loadImage("https://ejemplo.com/foto.jpg");
```

La librería maneja automáticamente caché en memoria (`BitmapLruCache`), cancelación y reciclado de bitmaps.

---

### 🌐 Peticiones HTTP asíncronas

```java
Http.get(url).setCallback(new AsyncHttpCallback() {
    @Override
    public void onSuccess(int statusCode, Map<String, String> headers, InputStream content) {
        // procesar respuesta
    }

    @Override
    public void onError(HttpException e) {
        // manejar error
    }
}).send();
```

Soporta reintentos automáticos con `RetryPolicy`, cookies, caché HTTP y cabeceras personalizadas.

---

### 🗄️ SQLite simplificado

Define tu base de datos de forma declarativa:

```java
SQLiteHelper helper = new SQLiteHelper(context, "mi_db.db", 1) {
    @Override
    protected void onCreateSchema(SQLiteSchema schema) {
        schema.createTable("usuarios")
            .column(SQLiteColumn.integer("id").primaryKey())
            .column(SQLiteColumn.text("nombre").notNull())
            .create();
    }
};
```

Incluye soporte para: tablas, índices, triggers, claves únicas, tablas FTS (búsqueda full-text) y `ContentProvider`.

---

### 🔐 Criptografía

```java
// Hash SHA-256
String hash = Hash.sha256("mi texto");

// Encriptación AES
byte[] encrypted = Aes.encrypt("clave-secreta", data);

// Convertir bytes a hexadecimal
String hex = Hex.encode(bytes);
```

---

### 📱 Detección de movimiento

```java
ShakeDetector detector = new ShakeDetector(new ShakeDetector.OnShakeListener() {
    @Override
    public void onShake(ShakeDetector detector) {
        // el usuario sacudió el dispositivo
    }
});
detector.register(context);
```

---

### 📋 Intents comunes

```java
// Abrir enlace en el navegador
startActivity(CommonIntents.openLink("https://ejemplo.com"));

// Compartir texto
startActivity(CommonIntents.shareText("¡Hola mundo!"));

// Enviar email
startActivity(CommonIntents.sendEmail(new String[]{"correo@ejemplo.com"}, "Asunto", "Cuerpo"));

// Enviar SMS
startActivity(CommonIntents.sendSms("5551234567", "Hola"));
```

---

### 📝 Logging y reporte de errores

```java
// Capturar crashes automáticamente
CrashHandler.register(context);

// Recolectar logs y enviarlos por email al sacudir el dispositivo
ShakeLogCollector collector = new ShakeLogCollector(context, "soporte@ejemplo.com");
```

---

## Compilar el proyecto

### Requisitos
- JDK 17 o superior
- Android SDK con API 34
- Gradle 9+

### Comandos

```powershell
# Windows
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
$env:ANDROID_HOME = "C:\Users\TU_USUARIO\AppData\Local\Android\Sdk"
gradle assembleRelease
```

El archivo `.aar` se generará en:
```
build/outputs/aar/droidkit-release.aar
```

---

## Estructura del proyecto

```
src/main/java/com/lightydev/dk/
├── app/          # Intents comunes (CommonIntents, GoogleMapsIntents, etc.)
├── concurrent/   # Executor basado en núcleos de CPU
├── content/      # Carga y caché de imágenes
├── digest/       # Hash, AES, Hex
├── hardware/     # ShakeDetector
├── http/         # Cliente HTTP asíncrono
├── io/           # Utilidades de I/O con pool de memoria
├── json/         # Parsing de JSON simplificado
├── loader/       # AsyncHttpLoader, HttpCursorLoader
├── log/          # Logger, CrashHandler, ShakeLogCollector
├── os/           # BackgroundThread
├── sqlite/       # SQLite helpers y ContentProvider
├── util/         # Utilidades generales
├── view/         # CursorBinder, SwipeToDismissCallback
└── widget/       # DkImageView, ShareActionProvider, PagerCursorAdapter
```

---

## Licencia

```
Copyright 2013-2014 Daniel Serdyukov

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
