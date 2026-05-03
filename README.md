# 🎟️ Fix Wireless — Generador de Fichas Hotspot

Herramienta web profesional para generar fichas (vouchers) de Mikrotik
Hotspot y cargarlas directamente en el router vía REST API.

## ✨ Características

- 🔐 **Login de acceso restringido** (protección básica)
- 🎨 Logo Fix Wireless integrado en la interfaz e impresión
- 🔌 **Conexión remota al Mikrotik** (probar + crear fichas directo)
- 📊 Barra de progreso al crear las fichas en batch
- 💾 Credenciales guardadas solo en el navegador (localStorage)
- ⚙️ Perfiles predefinidos + opción **Personalizado** para perfiles propios
- 🎟️ Vista previa imprimible con logo
- 🖨️ Modo impresión limpio (sin botones ni controles)
- 📱 Diseño responsive (funciona en celular, tablet y PC)
- 🔒 Campos vacíos por defecto (privacidad / seguridad)

## 🔐 Acceso

La herramienta tiene un login básico para evitar accesos no autorizados:

- **Usuario**: `admin`
- **Contraseña**: (solicitar al administrador)

La sesión dura **12 horas**. Al cerrarla puedes usar el botón "🚪 Salir".

> ⚠️ La validación es del lado del cliente (contraseñas hasheadas con
> SHA-256). Protege del 99% de accesos casuales. Para seguridad robusta
> server-side se puede integrar con el backend Fix Pagos.

## 🚀 Cómo desplegar en GitHub Pages (gratis)

### Paso 1: Crear un repositorio en GitHub

1. Ir a https://github.com
2. Click en **"+"** (arriba derecha) → **"New repository"**
3. Nombre sugerido: `fixw-pagos-hotspot-generator`
4. Marcar **"Public"** ✅ (obligatorio para Pages gratis)
5. **NO** marcar "Add README" (ya tienes uno)
6. Click **"Create repository"**

### Paso 2: Subir los archivos

**Opción A — Desde la web (más fácil):**

1. En el repo recién creado, click en **"uploading an existing file"**
2. Arrastrar `index.html` y `README.md`
3. Abajo en "Commit changes" escribir: `Initial commit`
4. Click **"Commit changes"**

### Paso 3: Activar GitHub Pages

1. En el repo, ir a **Settings** (arriba)
2. En el menú izquierdo, click **"Pages"**
3. En **Source**, elegir **"Deploy from a branch"**
4. En **Branch**, elegir **"main"** y dejar **"/ (root)"**
5. Click **"Save"**
6. Esperar 1-2 minutos

### Paso 4: Tu URL pública

Aparecerá algo como:
```
https://TU-USUARIO.github.io/fixw-pagos-hotspot-generator/
```

Esa es tu URL permanente, gratis y 24/7.

## 📌 Arquitectura

```
Navegador (GitHub Pages — gratis)
        │
        ▼ POST /api/vpn-proxy
Backend Fix Pagos (Emergent — 50 créditos/mes)
        │
        ▼ HTTPS / REST
Mikrotik Hotspot
```

El proxy del backend es necesario porque RouterOS v7 no expone cabeceras
CORS. El navegador no puede hablar directo con el Mikrotik.

## 🔧 Uso básico

1. Abrir la URL pública y hacer login
2. Configurar tu Mikrotik en la sección superior:
   - URL (ej: `http://192.168.88.1` o `https://mi-chr.com:8080`)
   - Usuario API (ej: `admin`)
   - Contraseña
   - Click **"Guardar"** → **"Probar Conexión"** → debe salir ✅ verde
3. Configurar los parámetros de las fichas:
   - Cantidad, tipo de código (PIN solo o usuario+password)
   - Perfil (usa el listado o **Personalizado** para escribir tu propio nombre)
   - Tiempo de uso y límite de tráfico
   - Precio y mensaje para imprimir
4. Click **"Generar Fichas"** → aparece la vista previa
5. **"🚀 Crear en Mikrotik"** → las fichas se crean directamente en el router
6. **"🖨️ Imprimir"** → versión lista para imprimir con tu logo

## 💡 Perfil Personalizado

Si tu Mikrotik tiene perfiles con nombres personalizados (ej: `Hotspot-2H`,
`Plan-Diario`, `Cafeteria-Rapido`, etc.), selecciona **"Personalizado..."**
en el dropdown de Perfil Mikrotik y escribe el nombre exacto tal como aparece
en tu router (`/ip hotspot user profile`).

## 🔄 Actualizar el generador

Cada vez que modifiques `index.html`:

- Abre el archivo en tu repo → botón de lápiz (✏️) → edita → Commit changes
- O sube el archivo nuevo reemplazando el viejo

El cambio se refleja en ~1 minuto en tu URL pública.

## 💼 Dominio personalizado (opcional)

Si quieres usar un dominio propio como `fichas.fixwireless.mx`:

1. En tu proveedor de dominio, agregar un registro CNAME:
   ```
   fichas.fixwireless.mx  →  TU-USUARIO.github.io
   ```
2. En GitHub → Settings → Pages → **Custom domain**: escribir
   `fichas.fixwireless.mx`
3. Marcar **"Enforce HTTPS"**

## 📌 Notas

- **Gratis**: GitHub Pages es 100% gratis para repos públicos
- **Sin créditos Emergent**: el HTML en GitHub no consume nada
- **El proxy backend SÍ consume** créditos (50/mes del plan de producción)
- **Disponibilidad**: 99.9% según SLA de GitHub + Emergent

## 📞 Soporte

- WhatsApp: **+52 934-245-7633**
- © Fix Wireless 2026 · Todos los derechos reservados
