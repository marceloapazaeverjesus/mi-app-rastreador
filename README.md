# Famaz Rastreo

Aplicación móvil para compartir la ubicación de una persona en tiempo real, con una API y un panel web con mapa. Es un proyecto personal en desarrollo.

**Demo del panel web:** https://mi-app-rastreador.vercel.app (por ahora muestra solo el mapa, ver [Estado del proyecto](#estado-del-proyecto))

## Qué problema resuelve

Cuando alguien necesita saber dónde está otra persona, lo habitual es pedirle que envíe su ubicación una y otra vez. La idea es que baste con abrir la app para que la posición se envíe sola y se pueda consultar en un mapa.

## Qué hace

- **App móvil:** pantalla de registro e inicio de sesión, y sesión guardada en el almacenamiento seguro del teléfono.
- **Seguimiento por GPS:** pide permiso de ubicación, muestra la posición en el mapa y la envía a la API a medida que la persona se mueve, mientras la app está abierta.
- **API:** registro, inicio de sesión con contraseñas cifradas con bcrypt y guardado de la última posición de cada usuario.
- **Panel web:** mapa centrado en Lima que consulta las ubicaciones cada 10 segundos.

## Tecnologías

| Parte | Tecnologías |
| --- | --- |
| App móvil | React Native 0.76, Expo SDK 52, `expo-location`, `expo-secure-store`, `react-native-maps` |
| API | Node.js, Express, JSON Web Tokens, `bcryptjs` |
| Base de datos | PostgreSQL con `@vercel/postgres` |
| Panel web | HTML, CSS, JavaScript, Leaflet y OpenStreetMap |
| Despliegue | Vercel (web y API) y configuración de EAS Build para generar el APK |

## Cómo ejecutarlo

Necesitas Node.js 20.6 o superior.

### App móvil

```bash
git clone https://github.com/marceloapazaeverjesus/mi-app-rastreador.git
cd mi-app-rastreador
npm install
npx expo start
```

Escanea el código QR con una versión de [Expo Go](https://expo.dev/go) compatible con el SDK 52, o pulsa `a` para abrir un emulador de Android.

La app usa la API publicada en Vercel. Para usar otra, cambia la dirección en `screens/LoginScreen.js` y `screens/MapScreen.js`.

### API en local

1. Instala las dependencias de la API, que todavía no están en `package.json`:

   ```bash
   npm install --no-save express cors jsonwebtoken
   ```

2. Crea un archivo `.env` con la conexión a una base de datos PostgreSQL de Vercel o Neon:

   ```env
   POSTGRES_URL=tu_cadena_de_conexion
   JWT_SECRET=un_valor_largo_y_aleatorio
   ```

3. Crea las tablas e inicia la API en el puerto 3000:

   ```bash
   node init_db.js
   node --env-file=.env -e "require('./api/index.js').listen(3000)"
   ```

## Estructura

```text
App.js        Decide si mostrar el inicio de sesión o el mapa
screens/      Pantallas de la app
tasks/        Tarea de ubicación en segundo plano (sin conectar)
api/          API
init_db.js    Creación de las tablas
index.html    Panel web
```

## Estado del proyecto

El código de la app, la API y el panel está escrito, pero falta integrarlo. Pendiente:

- [ ] Añadir las dependencias de la API a `package.json` y unificar sus rutas para que funcione en Vercel. Hasta entonces, el registro y el inicio de sesión no funcionan con la API publicada.
- [ ] Conectar el panel con la API: consulta `/api/get-locations`, una ruta que aún no existe.
- [ ] Activar el seguimiento en segundo plano.

## Autor

Jesús Marcelo · [GitHub](https://github.com/marceloapazaeverjesus)
