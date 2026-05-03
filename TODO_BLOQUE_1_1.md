# TODO.md — Finanzas Hillon · Bloque 1.1
**Setup del proyecto | Para ejecutar en Antigravity — Planning Mode**

---

## Instrucción para Antigravity

Lee este archivo completo y ejecuta las tareas en orden. No avances al siguiente paso hasta confirmar que el anterior está completo. Pide aprobación antes de cualquier `git push` o instalación de dependencias globales.

---

## Contexto

- **Proyecto:** Finanzas Hillon — app financiera bimoneda USD/COP
- **Repo GitHub:** `finanzas-hillon` en cuenta `jhillonvega-ai` — NO EXISTE AÚN, crearlo
- **Stack:** Node.js + Express + Supabase + Firebase Auth + Vercel
- **Objetivo de este bloque:** Dejar la estructura base del proyecto funcionando con deploy vacío en Vercel

---

## Tareas

### TAREA 1 — Crear repo GitHub
```
Crear repo público "finanzas-hillon" en la cuenta jhillonvega-ai
- Incluir README.md con descripción: "App financiera personal bimoneda USD/COP"
- .gitignore para Node.js
- Clonar localmente en ~/projects/finanzas-hillon
```

### TAREA 2 — Estructura de carpetas
```
Crear la siguiente estructura dentro del repo clonado:

finanzas-hillon/
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   └── config/
│   ├── package.json
│   └── index.js
├── frontend/
│   └── (vacío por ahora — Antigravity lo construye en Bloque 1.3)
├── agent_rules/
│   └── rules.md
├── .env.example
└── README.md
```

### TAREA 3 — Crear agent_rules/rules.md
Crear el archivo con este contenido exacto:

```markdown
# Rules — Finanzas Hillon

## Stack (no cambiar sin aprobación explícita)
- Backend: Node.js + Express
- DB: Supabase (PostgreSQL) — NO usar Firestore para datos financieros
- Auth: Firebase Auth (Google Login)
- Frontend: React + Vite
- Deploy: Vercel

## Constraints
- Costo máximo: $50/mes en producción
- No instalar AWS, no sugerir soluciones enterprise
- No usar localStorage para datos sensibles
- Todos los montos se almacenan en USD con 2 decimales
- COP se convierte en frontend usando tasa de tabla exchange_rates

## Convenciones
- Idioma del código: inglés
- Comentarios y commits: español
- Variables de moneda: siempre incluir sufijo _usd o _cop
- Fechas: ISO 8601 (YYYY-MM-DD)
```

### TAREA 4 — Setup backend Node.js
```bash
cd backend
npm init -y
npm install express cors dotenv @supabase/supabase-js firebase-admin
npm install --save-dev nodemon
```

Crear `backend/index.js`:
```javascript
const express = require('express');
const cors = require('cors');
require('dotenv').config();

const app = express();
app.use(cors());
app.use(express.json());

app.get('/health', (req, res) => {
  res.json({ status: 'ok', project: 'finanzas-hillon', version: '0.1.0' });
});

const PORT = process.env.PORT || 3001;
app.listen(PORT, () => {
  console.log(`Finanzas Hillon backend corriendo en puerto ${PORT}`);
});
```

Crear `backend/package.json` scripts:
```json
"scripts": {
  "start": "node index.js",
  "dev": "nodemon index.js"
}
```

### TAREA 5 — Crear .env.example
```
# Supabase
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# Firebase Admin
FIREBASE_PROJECT_ID=
FIREBASE_PRIVATE_KEY=
FIREBASE_CLIENT_EMAIL=

# App
PORT=3001
NODE_ENV=development
```

### TAREA 6 — Verificar que el backend corre localmente
```bash
cd backend
cp ../.env.example .env
node index.js
# Verificar: GET http://localhost:3001/health devuelve {"status":"ok"}
```

### TAREA 7 — Primer commit y push
**⚠️ PEDIR APROBACIÓN ANTES DE EJECUTAR**
```bash
git add .
git commit -m "setup inicial: estructura base del proyecto"
git push origin main
```

---

## Lo que NO hace este bloque
- NO conectar Supabase todavía (requiere credenciales de Jairo)
- NO configurar Firebase todavía (requiere credenciales de Jairo)
- NO construir el frontend (es el Bloque 1.3)
- NO hacer deploy en Vercel todavía (es el paso siguiente al conectar DB)

---

## Entregables esperados al terminar
1. ✅ Repo `finanzas-hillon` visible en GitHub
2. ✅ Estructura de carpetas creada
3. ✅ `agent_rules/rules.md` con constraints del proyecto
4. ✅ Backend Node.js corriendo en localhost:3001
5. ✅ GET /health respondiendo correctamente
6. ✅ Primer commit pusheado a GitHub

---

## Siguiente paso después de este bloque
**Bloque 1.2 — Schema Supabase:** Jairo crea el proyecto en Supabase, obtiene las credenciales, las pega en `.env`, y entonces se definen las tablas SQL. Claude Code (no Antigravity) maneja esta parte.

---
*TODO.md v1.0 | Finanzas Hillon Bloque 1.1 | Mayo 2026*
