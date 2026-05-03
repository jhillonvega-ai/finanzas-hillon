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
