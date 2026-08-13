# VULPES — Tienda online

Proyecto Next.js listo para desplegar en Vercel, con Firebase (catálogo + fotos)
y Mercado Pago (cobro con cuotas).

## 1. Crear proyecto en Firebase

1. Andá a https://console.firebase.google.com → "Agregar proyecto"
2. Dentro del proyecto, activá:
   - **Firestore Database** (modo producción, región `southamerica-east1` recomendada)
   - **Storage** (para las fotos de productos)
   - **Authentication** → método "Correo electrónico/contraseña" → creá tu usuario admin (el email/contraseña con el que vas a entrar a `/admin`)
3. En "Configuración del proyecto" → "Tus apps" → creá una app web y copiá los valores del `firebaseConfig`.

### Reglas de Firestore (Firestore → Reglas)
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /productos/{doc} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### Reglas de Storage (Storage → Reglas)
```
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /productos/{allPaths=**} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

## 2. Crear cuenta de Mercado Pago Developers

1. https://www.mercadopago.com.ar/developers/panel
2. Creá una aplicación → "Credenciales de producción"
3. Copiá el **Access Token** (va en el servidor, nunca en el frontend) y la **Public Key**.

## 3. Variables de entorno

Copiá `.env.local.example` como `.env.local` y completá todos los valores
(Firebase + Mercado Pago + la URL de tu sitio).

En Vercel, estas mismas variables se cargan en:
**Project Settings → Environment Variables**.

## 4. Correr en local

```bash
npm install
npm run dev
```

Abrí http://localhost:3000

## 5. Subir a GitHub y desplegar en Vercel

```bash
git init
git add .
git commit -m "Tienda VULPES"
git branch -M main
git remote add origin <URL-de-tu-repositorio>
git push -u origin main
```

Después, en https://vercel.com:
1. "Add New Project" → importá el repositorio
2. Cargá las variables de entorno (paso 3)
3. Deploy

Vercel te da una URL pública (ej. `vulpes.vercel.app`). Podés agregar tu propio
dominio después desde **Project Settings → Domains**.

## 6. Cargar productos

Entrá a `tu-sitio.vercel.app/admin`, iniciá sesión con el usuario que creaste
en Firebase Authentication, y cargá título, descripción, precio, categoría y foto.
Se guardan directo en Firestore/Storage — cualquiera que entre a la tienda ya los ve.

## Estructura del proyecto

```
app/
  page.js                 → catálogo (home)
  producto/[id]/page.js   → ficha de producto
  carrito/page.js         → carrito + checkout
  admin/page.js           → login admin
  admin/AdminDashboard.js → alta/edición/baja de productos
  api/mercadopago/        → crea la preferencia de pago
  checkout/               → páginas de resultado (éxito/error/pendiente)
components/                → Header, tarjetas de producto, escalera de cuotas, logo
context/CartContext.js     → carrito (persistido en localStorage del navegador)
lib/firebase.js            → conexión a Firebase
lib/cuotas.js              → cálculo de cuotas sin interés
```
