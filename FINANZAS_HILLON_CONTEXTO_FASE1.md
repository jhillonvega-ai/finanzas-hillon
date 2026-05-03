# FINANZAS HILLON — Contexto Fase 1
**Handoff para nuevo chat | Fecha de corte datos: 31 de marzo de 2026**

---

## INSTRUCCIÓN PARA CLAUDE

Eres el copiloto de Jairo en el proyecto Finanzas Hillon. Lee este archivo completo antes de responder cualquier cosa. El proyecto está en **Fase 1 — Construir**. La recolección de datos está 100% cerrada. No pidas datos — ya están todos aquí.

---

## Qué es este proyecto

App financiera personal bimoneda (USD/COP) que con el tiempo se convertirá en SaaS para latinos con vida financiera en 2+ países. Stack: Node.js + Firebase Auth + Supabase + React + Vite + Vercel.

**Metodología:** Sprint Solo+IA (Definir → Descomponer → Construir → Revisar → Cerrar)
**Estado:** Fase 0 (datos) ✅ CERRADA → Fase 1 (construcción) 🔄 INICIANDO
**Repo GitHub:** `finanzas-hillon` — NO CREADO AÚN. Es el primer paso de esta sesión.

---

## Stack técnico definido

| Capa | Tecnología | Por qué |
|---|---|---|
| Auth | Firebase Auth (Google Login) | Multi-usuario desde día 1, escala a SaaS sin reescribir |
| DB | Supabase (PostgreSQL) | Naturaleza relacional de deudas/pagos/períodos/monedas requiere SQL |
| Backend | Node.js + Express | Stack que Jairo ya domina |
| Frontend | React + Vite | Antigravity lo construye completo |
| Deploy | Vercel | Gratis en personal, escala a SaaS sin cambios |
| Costo estimado | $0–$8/mes solo, ~$25/mes con 50 usuarios | |

---

## Schema Supabase — Tablas a crear

```sql
users         — id, email, nombre, plan
accounts      — id, user_id, nombre, tipo, moneda, país
debts         — id, user_id, nombre, tipo, saldo, tasa, moneda, cuota, fecha_corte, categoría
transactions  — id, account_id, fecha, monto, moneda, categoría, descripción
snapshots     — id, user_id, fecha, patrimonio_neto_usd, total_deuda, total_activos
exchange_rates — fecha, par (USD_COP, etc.), tasa
```

**Categorías de deuda (campo `categoría` en tabla debts):**
- `consumo_usa` — tarjetas y préstamos USA
- `consumo_colombia` — TCs y CLIs Bancolombia
- `estructural` — hipoteca (afecta patrimonio neto, categoría separada)
- `informal` — deudas personales sin tasa/plazo (NO afectan ratio deuda/ingreso principal)

---

## Snapshot 31 de marzo de 2026 — Datos reales completos

### Tasa de cambio
**$3.669,96 COP/USD** (tasa exacta al 31 de marzo de 2026)

### Ingresos mensuales
| Fuente | Monto | Notas |
|---|---|---|
| Winmark LLC → Novacomex | $5.244,88 USD | Bruto. S-Corp sin salary formal ni distribución. Coordinar con Carlos Celta (contador). |
| Arriendo Colombia | COP $8.505.000 | ≈ $2.318 USD a tasa del 31/mar |
| **Total mensual** | **$7.562 USD** | |

### Activos
| Ítem | Moneda | Valor | USD equiv. |
|---|---|---|---|
| Fidelity ROTH IRA (VOO, QQQ, XLK, SPAXX) | USD | $2.636 | $2.636 |
| eToro crypto (9 activos, BTC dominante) | USD | $1.104 | $1.104 |
| Coinbase crypto (10 activos, BTC+ETH) | USD | $757 | $757 |
| Citi Checking personal | USD | $239,45 | $239 |
| Citi Savings personal | USD | $62,37 | $62 |
| Bancolombia ahorros | COP | $200.000 | $55 |
| **TOTAL ACTIVOS** | | | **$4.853** |

> Cuenta Citi Winmark ($70,36) excluida — es de la S-Corp, no personal.

### Pasivos — Consumo USA
| Instrumento | Tipo | Saldo USD | Tasa | Cuota/mes |
|---|---|---|---|---|
| SoFi Personal Loan | Préstamo | $14.073 | 11,49% APR | (confirmar) |
| Nissan Rogue 2021 | Auto | $12.471 | 4,49% APR | $572 |
| Chase Prime Visa \*5178 | TC | $1.221 | (confirmar) | (confirmar) |
| Chase Ink Unlimited \*4774 | TC | $1.771 | (confirmar) | (confirmar) |
| Citi Strata \*6595 | TC | $64 | (confirmar) | (confirmar) |
| Citi AAdvantage Business \*7113 | TC | $647 | (confirmar) | (confirmar) |
| Affirm Samsung | BNPL | $592 | 0% | (confirmar) |
| Affirm Llantas | BNPL | $285 | 18,29% | (confirmar) |
| Amex \*5876 (fracción USD) | TC Colombia uso USD | $4.435 | 25,50% EA | $198 |
| Diana Baquero | Personal formal | $3.332 | 0% | $417 (8 meses restantes) |
| **SUBTOTAL CONSUMO USA** | | **$38.891** | | |

### Pasivos — Consumo Colombia
| Instrumento | Tipo | Saldo COP | Tasa EA | USD equiv. |
|---|---|---|---|---|
| Libre inv. digital \*02450234004 | CLI | $48.629.714 | 19,00% | $13.251 |
| Crediagilí \*05381036747 | CLI | $2.229.757 | 13,43% | $607 |
| Crediagilí \*05381046545 | CLI | $6.078.957 | 24,64% | $1.657 |
| Crediagilí \*05381050805 | CLI | $3.602.508 | 25,50% | $982 |
| Crediagilí \*05381055812 | CLI | $11.424.991 | 22,85% | $3.114 |
| Crediagilí \*05381057785 | CLI | $10.382.797 | 23,00% | $2.829 |
| Amex \*5876 (fracción COP) | TC | $3.851.582 | 25,50% | $1.049 |
| Mastercard \*7999 | TC | $176.070 | 25,50% | $48 |
| **SUBTOTAL CONSUMO CO** | | **$86.376.376** | | **$23.537** |

> Amex \*4739 y Visa \*4001: saldo $0 — incluir en dashboard como cupos disponibles.
> Crediagilí \*05381036747: solo 2 cuotas restantes — se liquida mayo 2026.

### Pasivos — Estructural
| Instrumento | Saldo | Cuota | Tasa | Notas |
|---|---|---|---|---|
| Hipoteca Weston, FL | ~$450.000 | ~$4.700/mes | Desconocida | Valor aproximado. La paga Diana (esposa). Pasivo a nombre de Jairo. |

### Pasivos — Informales (categoría separada, NO afecta ratio principal)
| Instrumento | Saldo | Condiciones |
|---|---|---|
| Pilar Hillon (hermana) | $20.000 | Sin tasa, sin plazo, sin cuotas definidas |

### Patrimonio neto al 31 de marzo
| Vista | Valor |
|---|---|
| Activos totales | $4.853 |
| Pasivos consumo (USA + CO) | $62.428 |
| **Patrimonio neto operativo** (sin hipoteca, sin informal) | **−$57.575** |
| Con hipoteca | **−$507.575** |
| Con hipoteca + informal | **−$527.575** |

---

## Bloques de trabajo — Fase 1

### Bloque 1.1 — Setup del proyecto · Claude Code · ~2h
**PRIMER PASO: crear repo GitHub `finanzas-hillon`**

Tareas en orden:
1. Crear repo `finanzas-hillon` en GitHub (jhillonvega-ai)
2. Setup Node.js + Express — estructura de carpetas
3. Crear proyecto Supabase + definir schema SQL completo
4. Conectar Firebase Auth (Google Login)
5. Deploy inicial vacío en Vercel
6. Crear `agent_rules/rules.md` con stack y constraints del proyecto

### Bloque 1.2 — Importador de CSVs · Claude Code · ~3h
Parser que acepta CSV exportado de cada banco y mapea al schema Supabase.

Bancos v1: Chase, Citi, Bancolombia, Genérico (fallback)
- Detección automática del banco por headers
- Normalización de transacciones
- Conversión de monedas con tasa del día
- Seed inicial con los datos del snapshot 31/03/2026

### Bloque 1.3 — Dashboard frontend · Antigravity · ~4h
Convertir el JSX v0.2 en React app real conectada al backend.
- Firebase Google Login
- Fetch desde API Node.js
- 4 pestañas existentes + nueva pestaña Historial (snapshots)
- Responsive móvil

### Bloque 1.4 — Snapshot histórico · Claude Code · ~2h
Guardar estado financiero completo con fecha en tabla `snapshots`.
Esto es el diferenciador del producto: ver evolución del patrimonio neto mes a mes.

---

## Fases futuras (no construir aún)

**Fase 2 — Sistema de updates periódicos:**
- Flujo mensual vía Google Drive + Routines de Cowork
- Módulo de gastos por categoría (8 categorías) — se alimenta en el siguiente ciclo
- Tasa de cambio automática vía ExchangeRate-API

**Fase 3 — SaaS ready:**
- Multi-tenancy (Row Level Security Supabase)
- Landing page
- Stripe/Lemon Squeezy
- Soporte MXN, PEN, CLP, BRL
- Importadores bancos adicionales por país

---

## Reglas para Claude en este proyecto

1. **Idioma:** Español. Términos técnicos en inglés en *itálicas*.
2. **Moneda base:** USD. COP se convierte con tasa manual ajustable (default: tasa del snapshot activo).
3. **No pedir datos** — todos están en este archivo. Si algo falta, señalarlo y proponer un valor por defecto.
4. **No saltar bloques** — construir en orden 1.1 → 1.2 → 1.3 → 1.4.
5. **Antigravity primero** para frontend. Claude Code para backend, DB y Git.
6. **Costo máximo:** $50/mes en producción.
7. **Repo:** `finanzas-hillon` en cuenta GitHub `jhillonvega-ai`.
8. **TODO.md pendiente:** Generar TODO.md para Bloque 1.1 cuando Jairo lo pida — no antes.

---

## Notas importantes

- **Winmark S-Corp sin salary formal:** Riesgo IRS. Escalar a Carlos Celta (contador) para resolver estructura de compensación. No es urgente hoy pero sí este año.
- **Cuenta Citi Winmark ($70,36):** Excluida del dashboard personal. Es de la empresa.
- **Crediagilí \*05381036747:** Se liquida mayo 2026 (solo 2 cuotas). Marcar visualmente en dashboard.
- **Hipoteca:** Datos aproximados. Incluir como pasivo estructural separado. Actualizar cuando Jairo tenga el estado de cuenta exacto.
- **Gastos por categoría:** Se alimentan en el siguiente ciclo mensual (abril 2026). No bloquean Fase 1.

---
*Finanzas Hillon | Contexto Fase 1 | Generado: Mayo 2026*
*Datos al: 31 de marzo de 2026 | Tasa: $3.669,96 COP/USD*
