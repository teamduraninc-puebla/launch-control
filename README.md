# Launch Control · Duran Inc

Tablero de seguimiento de lanzamientos: etapas con checklist, responsables, fechas, bloqueos, controles por turno, incidencias, decisiones comerciales e historial.

- **Acceso:** contraseña del equipo (se pide una vez por navegador) + el nombre de cada persona, que firma sus cambios.
- **Datos:** se guardan en Firebase Firestore (plan gratuito). No caducan: duran lo que dure el proyecto de Firebase.
- **Varias personas a la vez:** todos ven los mismos datos y los cambios aparecen en vivo.
- **Cada lanzamiento** guarda sus propias actividades, incidencias e historial. Los terminados se archivan y quedan consultables.

## Archivos

| Archivo | Para qué |
|---|---|
| `index.html` | La aplicación completa |
| `config.js` | Datos de conexión a Firebase (**lo único que hay que editar**) |
| `firestore.rules` | Reglas de la base de datos (se pegan en la consola de Firebase) |

---

## Puesta en marcha (una sola vez, ~10 min)

### 1. Crear la base de datos en Firebase (gratis, sin tarjeta)

1. Entra a <https://console.firebase.google.com> con la cuenta de Google del equipo.
2. **Crear un proyecto** → nombre, por ejemplo `launch-control-duraninc` → puedes desactivar Google Analytics → Crear.
3. En el menú izquierdo: **Compilación → Firestore Database → Crear base de datos**.
   - Ubicación: `nam5 (United States)` (o la más cercana).
   - Elige **modo de producción** → Crear.
4. Pestaña **Reglas**: borra lo que haya, pega el contenido de `firestore.rules` y pulsa **Publicar**.
5. Vuelve al inicio del proyecto (⚙ **Configuración del proyecto → General**), baja a **Tus apps** y pulsa el ícono **`</>`** (Web).
   - Apodo: `launch-control` → **Registrar app** (no hace falta Firebase Hosting).
   - Copia los valores de `firebaseConfig` y pégalos en `config.js`, en lugar de cada `PEGA_AQUI`.

### 2. Publicar en GitHub Pages

```bash
git add config.js
git commit -m "Configurar Firebase"
git push
```

En GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)` → Save**.
En 1–2 minutos queda en `https://<usuario>.github.io/<repositorio>/`.

### 3. Comprobar

Abre la URL, entra con la contraseña y tu nombre. En la barra lateral, abajo, debe decir
**"Datos compartidos del equipo (en la nube)"** con punto verde. Si dice **"Modo local"**, `config.js` aún no tiene los datos correctos.

---

## Uso diario

- **Nuevo lanzamiento:** barra lateral → *＋ Nuevo lanzamiento*. Puede partir de la plantilla (8 etapas) o duplicar la estructura de uno anterior.
- **Al terminar un lanzamiento:** *Editar → Archivar lanzamiento*. Pasa a «Históricos».
- **Respaldo:** *⋯ Opciones → Exportar respaldo JSON*. Recomendado al cerrar cada lanzamiento; se puede restaurar con *Importar respaldo JSON*.
- **Cerrar sesión / cambiar de nombre:** *⋯ Opciones*.

## Límites del plan gratuito de Firebase

50 000 lecturas y 20 000 escrituras al día, 1 GB de almacenamiento. Para un equipo pequeño sobra:
abrir la app lee unos cientos de documentos. Si algún día se alcanza el límite, la app avisa y se restablece al día siguiente.

## Seguridad (a propósito, sencilla)

Es una herramienta de seguimiento interno. La contraseña evita que alguien entre por accidente, pero no es protección fuerte:
quien tenga conocimientos técnicos y la URL podría leer los datos. **No registres datos personales ni financieros de clientes**;
enlaza a los archivos oficiales (Excel, Forms, dashboard) en su lugar.

Para cambiar la contraseña: calcula el SHA-256 de la nueva (en minúsculas) y reemplaza `PASS_HASH` en `index.html`.

```bash
printf 'nuevacontraseña' | sha256sum
```
