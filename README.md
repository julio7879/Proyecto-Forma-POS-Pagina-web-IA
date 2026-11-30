# 🛍️ Forma POS + Tienda Web Multisede

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React_18_+_Vite_+_TypeScript-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React + Vite + TS" />
  <img src="https://img.shields.io/badge/Backend-Express_+_Prisma_+_PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white" alt="Express + Prisma + PostgreSQL" />
  <img src="https://img.shields.io/badge/Deploy-Vercel_+_Render-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel + Render" />
  <img src="https://img.shields.io/badge/Node.js-22.x-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node 22" />
</p>

---

## 📌 Descripción General

**Forma POS + Tienda Web** es una plataforma fullstack multisede diseñada para negocios de productos personalizados y moda, integrando en una sola arquitectura:

1. **🛍️ Storefront (Tienda Web):** Catálogo con variantes (talla/color/SKU), búsqueda, ofertas, bolsa de compras aislada por sesión, checkout DANE en 3 pasos y seguimiento de pedidos (`Mi Cuenta`).
2. **🖥️ Terminal POS (Punto de Venta):** Venta en mostrador con cobro rápido, apertura y arqueo ciego de caja, tickets térmicos 80mm, devoluciones/cambios, recepción de traslados y despacho de pedidos web.
3. **📊 Panel Administrativo:** Dashboard ejecutivo, gestión multisede (Bodega Central y Puntos de Venta), compras a proveedor, traslados, inventario Kardex inmutable, promociones/cupones, alertas operativas y reportes en Excel (`.xlsx`).

---

## 🌐 Despliegue en Producción

- **Frontend (Vercel):** https://proyecto-forma-pos-pagina-web-ia.vercel.app
- **Backend API (Render):** https://forma-spos-backend.onrender.com (Healthcheck: `/health`)
- **Base de Datos:** PostgreSQL gestionado con **Prisma ORM** (35 modelos, 16 enums, transacciones ACID con bloqueo pesimista `SELECT ... FOR UPDATE`).

---

## 🏗️ Arquitectura del Repositorio

```text
Proyecto-Forma-POS-Pagina-web-IA/
├── frontend/                   # SPA en React + Vite + TypeScript + Tailwind CSS
│   ├── src/
│   │   ├── api/                # Cliente HTTP y comunicación con el backend
│   │   ├── features/           # Portales: storefront, pos, admin y auth
│   │   ├── layouts/            # StorefrontLayout, PosLayout, AdminLayout
│   │   └── shared/             # Estado, utilidades y helpers compartidos
│   ├── .env.example            # Plantilla de variables públicas del frontend
│   └── package.json
├── backend/                    # API REST en Express + TypeScript + Prisma
│   ├── prisma/                 # schema.prisma, migraciones y seeds
│   ├── src/
│   │   ├── modules/            # 14 módulos de dominio (identidad, sedes, catálogo, Kardex, compras, traslados, caja, POS, descuentos, devoluciones, pedidos web, reportes, alertas, Telegram)
│   │   └── shared/             # MoneyCOP, ColombiaTime, middlewares JWT/RBAC, email y Telegram
│   ├── .env.example            # Plantilla de variables de entorno (sin secretos reales)
│   └── package.json
├── docs/                       # Arquitectura, diseño visual, auditorías QA y Vault SSOT
├── scripts/                    # Utilidades de verificación de reglas y sincronización
├── .github/workflows/          # Integración Continua (CI) y alertas
├── vercel.json                 # Configuración de despliegue Frontend (Vercel)
├── render.yaml                 # Configuración de despliegue Backend (Render)
└── railway.json                # Configuración alternativa Backend (Railway)
```

---

## ⚙️ Requisitos y Configuración Local

> **Importante:** Usa **Node.js 22.x** para pruebas y compilación (versiones mayores pueden incompatibilizar `vitest` del frontend).

### 1. Configurar variables de entorno

Copia las plantillas `.env.example` y completa tus credenciales locales (**nunca commitees archivos `.env`**):

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Variables principales en `backend/.env`:
- `DATABASE_URL` y `DIRECT_URL`: cadenas de conexión PostgreSQL.
- `JWT_SECRET`: clave privada para firma de tokens JWT.
- `CORS_ORIGINS`: orígenes permitidos (separados por coma).
- `GOOGLE_CLIENT_ID`, `TELEGRAM_BOT_TOKEN`, `SMTP_HOST`/`SMTP_USER`/`SMTP_PASS` (opcionales en desarrollo; los adaptadores de correo y Telegram operan en modo simulado si no se configuran).

Variables principales en `frontend/.env`:
- `VITE_API_URL`: URL base del backend (ej. `http://localhost:3001` o la URL de Render).
- `VITE_GOOGLE_CLIENT_ID` y `VITE_TELEGRAM_BOT_USERNAME`.

### 2. Ejecutar el Backend

```bash
cd backend
npm install
npx prisma generate
npm run dev
```

### 3. Ejecutar el Frontend

```bash
cd frontend
npm install
npm run dev
```

---

## ✅ Verificación, Compilación y Pruebas

### Backend
```bash
cd backend
npx prisma generate
npm run typecheck    # Verificación estricta de tipos TypeScript
npm run build        # Compilación a dist/
npm test             # Suite unitaria Vitest (sin requerir BD activa)
# Para incluir pruebas de integración contra PostgreSQL real:
# RUN_DB_TESTS=1 npm test
```

### Frontend
```bash
cd frontend
npx tsc --noEmit     # Verificación de tipos TypeScript
npm test             # Suite Vitest (28 archivos, 165 pruebas)
npm run build        # Bundle de producción con Vite
```

---

## 👨‍💻 Autor

Desarrollado por **Julio Ernesto Castaño Palacios** ([@julio7879](https://github.com/julio7879)) como parte de la formación en **Campusland**.
