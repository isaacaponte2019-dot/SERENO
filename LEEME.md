# Sereno: app para el control del sueño

Aplicación móvil y sitio web enlazados, pensados desde la psicología de la sensación y la percepción.

## Qué contiene

| Carpeta / archivo | Qué es |
|---|---|
| `index.html` | Sitio web de presentación. Su botón **Abrir la app** lleva a `app/`. |
| `app/` | La aplicación (PWA): se usa en el navegador y se instala en el celular. Funciona sin internet. |
| `app/manifest.webmanifest`, `app/sw.js` | Lo que la hace instalable y offline. |
| `android/` | Proyecto Android nativo (Capacitor) que empaqueta la misma app como APK. |
| `.github/workflows/` | Publican el sitio en GitHub Pages y generan el APK automáticamente. |

## Probarla en tu computadora

```bash
npm run serve        # abre http://localhost:8080
```

## Publicar el sitio y la app (gratis, con GitHub Pages)

1. Crea un repositorio en GitHub y sube esta carpeta.
2. En el repositorio: **Settings → Pages → Source: GitHub Actions**.
3. Cada vez que subas cambios, la acción **Sitio web** publica todo en `https://TU_USUARIO.github.io/NOMBRE_REPO/`.
4. Desde el celular abre esa dirección, entra a la app y elige **Instalar app** (Android) o **Agregar a pantalla de inicio** (iPhone).

## Generar el APK de Android

**Opción A, automática:** al subir el proyecto a GitHub, la acción **Android APK** genera `app-debug.apk`. Descárgalo en la pestaña **Actions → la última ejecución → Artifacts**, pásalo al celular e instálalo (permite "instalar apps de origen desconocido").

**Opción B, en tu computadora** (requiere Android Studio):

```bash
npm install
npm run android:sync   # copia la app web al proyecto Android
npm run android:open   # abre Android Studio → Build → Build APK(s)
```

Si cambias algo en `app/index.html`, vuelve a ejecutar `npm run android:sync`.

## Datos

Los registros se guardan solo en el dispositivo (localStorage). Desde **Progreso → Ajustes** se pueden exportar e importar en un archivo JSON para pasarlos a otro dispositivo.

## Pantallas

- **Inicio:** horas en un anillo; verde agua con 8 h o más y mensaje de refuerzo, naranja entre 7 y 8 h, rojo con menos de 7 h.
- **Registrar:** horario, ambiente sensorial (luz, ruido, temperatura) y percepción (sensación al despertar, estrés).
- **Aprender:** ondas beta, alfa, theta y delta; hipnograma con ciclos de 90 min; fases N1, N2, N3 y REM.
- **Progreso:** horas por noche contra la meta de 8 h, deuda de sueño, relación ambiente y sueño, registros y ajustes.
- **Relajarse:** respiración 4-7-8, ruido rosa y marrón, rutina antes de dormir y modo nocturno sin luz azul.

Sereno no reemplaza la consulta médica.

## Abrirlo en Visual Studio Code

1. **Archivo → Abrir carpeta** y elige la carpeta `sereno`.
2. Instala la extensión recomendada **Live Server** (VS Code la sugiere al abrir la carpeta).
3. Clic derecho sobre `index.html` → **Open with Live Server**. Se abre el sitio en `http://127.0.0.1:5500` y desde ahí **Abrir la app**.
