# 🍪 HackAd — Chokis 2027

Plataforma web para el canje de códigos y puntos de la campaña de recompensas **Chokis 2027**. Los usuarios ganan puntos generando contenido en redes sociales y los canjean por cupones, mercancía y productos.

> ⚠️ Proyecto de prototipo / hackathon. Sin backend real: todo el flujo funciona con **mock data** para validar UX y lógica de canje.

---

## 🎯 Objetivo

Diseñar y construir el esqueleto funcional de una web de recompensas para la campaña Chokis 2027, que permita:

- Autenticar usuarios de forma rápida (Google/Meta vía Clerk).
- Simular el registro de puntos obtenidos por contenido en redes (#Chokis2027).
- Canjear códigos/puntos por recompensas escalonadas.
- Visualizar el historial de recompensas canjeadas.
- Servir como base demostrable para pitch/hackathon, lista para conectarse a un backend real en una fase posterior.

---

## 🛠️ Stack tecnológico

| Capa | Tecnología |
|---|---|
| Framework | Next.js |
| Estilos | Tailwind CSS |
| Auth | Clerk (plan free — login Google/Meta) |
| Datos | Mock data local (JSON / arrays en memoria) |
| Backend | No aplica en esta fase |

---

## 🎨 Paleta de colores

| Uso | Color | Hex |
|---|---|---|
| Fondo principal | Azul | `#0A2A66` |
| Acento primario | Rojo | `#E30613` |
| Acento secundario | Amarillo | `#FFD100` |
| Texto | Blanco | `#FFFFFF` |

---

## 🧩 Estructura del sitio

1. **Home** — Hero con imagen/branding de Chokis, llamado a la acción principal.
2. **Formulario de canje** — Input para ingresar código de campaña, validación mock, feedback visual de éxito/error.
3. **Recompensas canjeadas** — Vista tipo historial/dashboard con las recompensas ya obtenidas por el usuario (mock data).
4. **Footer** — Datos de la campaña (vigencia, bases legales resumidas, redes oficiales, contacto).

---

## 🔐 Autenticación

- Proveedor: **Clerk**, modo free tier.
- Login social: **Google** y **Meta (Facebook)**.
- Sin manejo de sesiones propio; se usa el estado de sesión que expone Clerk directamente en el cliente.

---

## ⭐ Cómo se ganan puntos

| Acción | Descripción |
|---|---|
| 🎥 Video con `#Chokis2027` | Subir un video usando el hashtag oficial de campaña |
| 📸 Post con foto del producto | Publicar una foto mostrando el producto Chokis |

*(En esta fase, la acumulación de puntos se simula con mock data; no hay verificación real de redes sociales todavía).*

---

## 🎁 Tabla de canje

| Puntos requeridos | Recompensa |
|---|---|
| 100 pts | Cupón de descuento |
| 500 pts | Mercancía (merch) Chokis |
| 1000 pts | Caja de galletas de por vida |

---

## 📅 Fases del proyecto — Semestres 2027

### Semestre 1 (enero – junio 2027)

| Fase | Periodo | Entregable |
|---|---|---|
| Fase 1 — Diseño y prototipo | Ene – Feb | Wireframes, paleta, arquitectura de componentes |
| Fase 2 — Desarrollo MVP (mock data) | Mar – Abr | Home, formulario de canje, vista de recompensas funcionando con datos simulados |
| Fase 3 — Pruebas internas y ajustes UI | May – Jun | Corrección de bugs, pulido visual, pruebas de usabilidad |

### Semestre 2 (julio – diciembre 2027)

| Fase | Periodo | Entregable |
|---|---|---|
| Fase 4 — Integración de backend real | Jul – Ago | API de códigos, base de datos de usuarios/puntos, verificación de redes sociales |
| Fase 5 — Lanzamiento beta de campaña | Sep | Beta cerrada con usuarios reales, monitoreo de canjes |
| Fase 6 — Campaña completa y soporte | Oct – Dic | Lanzamiento público, soporte a usuarios, reportes de resultados |

---

## 💰 Presupuesto estimado (MXN)

> Cifras estimadas para efectos de planeación; ajustar según cotizaciones reales.

| Rubro | Costo estimado |
|---|---|
| Desarrollo (Sem. 1 — MVP) | $80,000 |
| Desarrollo backend + integraciones (Sem. 2) | $120,000 |
| Diseño gráfico / branding | $25,000 |
| Clerk (plan free → escalar a plan pago si crece la base de usuarios) | $0 – $30,000 |
| Recompensas físicas (merch, cupones, galletas) | $200,000 |
| Marketing y difusión (#Chokis2027) | $150,000 |
| Hosting e infraestructura (Vercel/similar) | $10,000 |
| **Total estimado** | **≈ $585,000 MXN** |

---

## 📂 Notas de implementación

- No hay backend: todos los datos (usuarios de ejemplo, códigos válidos, historial de canjes) viven en archivos mock (`/mock` o `/data`) dentro del proyecto.
- El formulario de canje valida contra una lista de códigos simulada; no hay persistencia real entre sesiones a menos que se use `localStorage`/estado en memoria.
- La vista de recompensas canjeadas se alimenta del mismo mock data, pensada para poder sustituirse por llamadas reales a API en Fase 4.

---

## 🚀 Próximos pasos sugeridos

- [ ] Conectar Clerk con las claves del proyecto (modo free).
- [ ] Definir estructura final de `mock-data.json` (usuarios, códigos, puntos, recompensas).
- [ ] Maquetar componentes con la paleta oficial.
- [ ] Preparar demo para presentación.