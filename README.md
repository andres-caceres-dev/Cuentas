# MiBilletón 💰

Tu app de cuentas personal: gastos fijos con botón de **"pagado con…"**, recordatorios por **Telegram** y **correo**,
metas de ahorro ("para junio necesito $2.000.000") y proyección a 12 meses. Todo gratis y open source:

| Pieza | Qué usa | Costo |
|---|---|---|
| Base de datos, login, tiempo real, cron | Supabase (open source, se puede auto‑alojar) | Plan gratis |
| Lógica del servidor | Supabase Edge Functions (Deno) | Plan gratis |
| Notificaciones con botones | Bot de Telegram | Gratis |
| Correo | SMTP de Gmail (contraseña de aplicación) | Gratis |
| Página | `index.html` en GitHub Pages / Netlify / Cloudflare Pages | Gratis |

```
mi-billeton/
├─ index.html                         ← la app (une tus dos HTML)
└─ supabase/
   ├─ sql/001_esquema.sql             ← tablas, seguridad y función de pago
   ├─ sql/002_dueno_y_recordatorios.sql
   └─ functions/
      ├─ _shared/comun.ts
      ├─ notificar/   ← recordatorio diario (Telegram + correo)
      ├─ telegram/    ← recibe los botones y comandos del bot
      ├─ pagar/       ← confirma pagos desde el enlace del correo
      └─ widget/      ← botones/checklist en la pantalla de inicio (Android)
```

## Fecha límite y recordatorios
Cada gasto fijo tiene **Fecha límite** ("hasta el 5 de cada mes") y, si quieres, sus propios
**días de aviso** (vacío = el general de Ajustes). Ejemplo: Maestría hasta el 5 con aviso de 4 días →
te escribe el 1, 2, 3, 4 y 5; si no pagas, sigue avisando "⚠️ venció el 5" hasta que lo marques.
Apenas lo marcas (app, Telegram, correo o widget) deja de avisar. En meses de 30 días, "hasta el 31" se toma como el 30.

## Cómo funciona el "un solo botón"

1. Cada mañana a las 8 a. m. `pg_cron` llama a la función `notificar`.
2. Por cada gasto fijo sin pagar que vence en N días (lo eliges en Ajustes) te llega a Telegram:
   > 🔔 **Arriendo** · $800.000 — Vence en 3 días
   > [🟣 Nequi] [🟡 Bancolombia] [🔴 Davivienda] [💜 Nu] [💵 Efectivo]
3. Tocas el banco con el que pagaste → queda registrado en la base de datos y la app abierta se actualiza sola.
   El mensaje cambia a "✅ pagado con Nequi" con un botón **↩️ Deshacer** por si te equivocaste.
4. El correo trae los mismos botones. Abren la app con una pantalla de "¿Confirmas?" (un toque más,
   para que los antivirus que abren enlaces automáticamente no marquen pagos por ti).

---

## Instalación paso a paso

### 1. Base de datos
1. Supabase → **SQL Editor** → pega y ejecuta `supabase/sql/001_esquema.sql`.
   (Si ya lo habías corrido, córrelo otra vez cuando haya cambios: es seguro repetirlo.)
   Respeta tus tablas y datos actuales; solo agrega columnas (día de pago, medio, cuotas…) y tablas nuevas (`metas`, `ajustes`).
2. **Authentication → Users → Add user**: crea tu usuario con correo y contraseña (marca *Auto confirm*).
3. **Authentication → Sign In / Providers**: desactiva *Allow new users to sign up*.
4. En SQL Editor ejecuta **solo el paso 1** de `002_dueno_y_recordatorios.sql` (cambia `<<TU_CORREO>>`).

> ⚠️ Desde el paso 1 tus tablas tienen RLS: solo tú, con sesión iniciada, puedes leerlas. Antes cualquiera con
> la URL y la anon key podía leer y borrar todo.

### 2. Bot de Telegram
1. En Telegram habla con **@BotFather** → `/newbot` → guarda el **token**.
2. Genera cuatro secretos al azar (ejecútalo cuatro veces en PowerShell; serán secreto1…secreto4):
```powershell
[guid]::NewGuid().ToString('N')
```

### 3. Correo (Gmail)
Activa la verificación en dos pasos y crea una **contraseña de aplicación** en
<https://myaccount.google.com/apppasswords>. Esa es tu `SMTP_PASS` (no tu contraseña normal).

### 4. Publicar la página
Sube `index.html` a un repositorio y activa **GitHub Pages** (o arrástralo a Netlify Drop).
La URL resultante es tu `APP_URL` (ej. `https://tuusuario.github.io/mi-billeton/`).
También puedes abrir el archivo directo en el navegador, pero los enlaces del correo necesitan la URL pública.

### 5. Desplegar las funciones (necesitas Node instalado)
Desde la carpeta `mi-billeton`:
```powershell
npx supabase login
```
```powershell
npx supabase link --project-ref pknkexsoidbvseftndos
```
```powershell
npx supabase secrets set TELEGRAM_BOT_TOKEN=xxx TELEGRAM_WEBHOOK_SECRET=secreto1 CRON_SECRET=secreto2 PAY_LINK_SECRET=secreto3 WIDGET_SECRET=secreto4 APP_URL=https://tuusuario.github.io/mi-billeton/ SMTP_HOST=smtp.gmail.com SMTP_PORT=465 SMTP_USER=tucorreo@gmail.com SMTP_PASS=contraseña_de_aplicacion EMAIL_TO=tucorreo@gmail.com
```
```powershell
npx supabase functions deploy notificar --no-verify-jwt; npx supabase functions deploy telegram --no-verify-jwt; npx supabase functions deploy pagar --no-verify-jwt; npx supabase functions deploy widget --no-verify-jwt
```
(`--no-verify-jwt` es porque Telegram, el cron, el correo y el widget no tienen sesión; cada función se protege con su propio secreto.)

### 6. Conectar el bot
```powershell
Invoke-RestMethod "https://api.telegram.org/botTU_TOKEN/setWebhook" -Method Post -Body @{ url = "https://pknkexsoidbvseftndos.supabase.co/functions/v1/telegram"; secret_token = "secreto1" }
```
Escríbele `/start` a tu bot: te responde tu **chat id**. Guárdalo:
```powershell
npx supabase secrets set TELEGRAM_CHAT_ID=123456789
```
Desde ahí el bot solo obedece a tu chat.

### 7. Programar el recordatorio diario
Ejecuta el paso 2 de `002_dueno_y_recordatorios.sql` poniendo el mismo `CRON_SECRET`.
Al final del archivo hay una consulta para disparar el recordatorio ya mismo y probar.

### 8. Widget en la pantalla de inicio (Android)
Usa **HTTP Shortcuts** (gratis y open source, Play Store o F‑Droid). Datos que vas a necesitar:

- URL: `https://pknkexsoidbvseftndos.supabase.co/functions/v1/widget`
- Encabezado: `x-widget-key` = tu `secreto4`

Prueba primero desde el PC que responda:
```powershell
Invoke-RestMethod "https://pknkexsoidbvseftndos.supabase.co/functions/v1/widget" -Headers @{ "x-widget-key" = "secreto4" }
```

**a) Atajo "📋 Pagos del mes" (el checklist)**
1. En la app toca **+** → atajo HTTP normal. Nombre e ícono a tu gusto.
2. Método **GET**, la URL de arriba.
3. En *Encabezados* agrega `x-widget-key` con tu secreto4.
4. En *Manejo de la respuesta* elige mostrarla en un **diálogo/ventana**.

Al tocarlo ves algo así:
```
dic 2026 · 1 de 3 pagados
✅ Arriendo
⬜ Maestría · $900.000
     hasta el 5 dic · faltan 3 días
⬜ Internet · $120.000
     hasta el 28 dic · faltan 26 días
```

**b) Un botón por gasto: "✅ Maestría"**
1. **+** → atajo HTTP normal, método **POST**, misma URL y mismo encabezado.
2. *Cuerpo de la petición*: texto personalizado, tipo `application/json`:
   ```json
   {"fijo":"Maestría"}
   ```
   Así usa el medio habitual del gasto (el que pusiste en la app) → **un solo toque**.
3. Si quieres que te pregunte por dónde pagaste: en *Variables* crea una variable `medio` de tipo
   **selección** con las opciones `nequi`, `bancolombia`, `davivienda`, `nu`, `efectivo`, e insértala
   en el cuerpo con el botón de variables: `{"fijo":"Maestría","medio":"{{medio}}"}`.
4. *Manejo de la respuesta*: **toast** (sale "✅ Maestría pagado con Davivienda · $900.000").

**c) Ponerlos en el inicio**: mantén presionado cada atajo dentro de la app → *Colocar en la pantalla de inicio*
(o agrega el widget de HTTP Shortcuts desde el menú de widgets del launcher).

El nombre del gasto no distingue mayúsculas ni tildes (`maestria` sirve). Cada pago desde el widget
también te llega como constancia a Telegram y en la app aparece con el ícono 📱 de "widget".
Si pierdes el celular, cambia `WIDGET_SECRET` con `npx supabase secrets set` y el widget viejo deja de funcionar.

---

## Uso diario
- **Pagos del mes**: cada fijo muestra los 5 íconos. Toca uno = pagado por ese medio. Si fue un abono parcial,
  escribe el monto antes de tocar el ícono. El lápiz ✏️ edita fecha límite, días de aviso, medio habitual, cuotas y si quieres recordatorio.
  **Edita tus fijos actuales para ponerles la fecha límite**, sin eso no hay recordatorio.
- **Créditos en cuotas** (la maestría): al crear el fijo pon nº de cuotas y mes de la primera; solo cuenta en esos meses
  y en Proyección ves cuántas llevas y cuándo es la última.
- **Metas y ahorro**: creas "Papeles de la moto · $X · abril 2027" y te dice cuánto apartar al mes. Abonas tocando
  el ícono de dónde guardaste la plata (ej. cajita de Nu).
- **Movimientos**: ingresos y gastos variables con su medio. También desde Telegram: `/gasto 25k nequi almuerzo`.
- **Ajustes**: sueldo esperado, extras, % de colchón y días de anticipación del aviso.

## Íconos de los bancos
Son insignias con los colores de cada entidad (no los logos oficiales). Si quieres los logos reales, pon los PNG en
una carpeta `img/` y en `index.html` cambia el campo `g` de cada medio en `MEDIOS` por
`<image href="img/nequi.png" width="24" height="24"/>`.
