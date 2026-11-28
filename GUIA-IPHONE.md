# MiBilletón en iPhone (app Atajos)

En iPhone no existe HTTP Shortcuts, pero la app **Atajos** de Apple (ya viene instalada) hace lo mismo.
La idea: **un solo atajo "MiBilletón"** que, al tocarlo, pregunta qué quieres hacer:

> 💸 Registrar gasto · ✅ Pagar un fijo · 📋 Pagos del mes · 💰 Registrar ingreso

Lo arma **una sola persona** (unos 15 minutos) y luego lo comparte con un enlace de iCloud;
los demás solo lo instalan y pegan su clave.

**Dirección del servidor (la misma en todos los pasos):**
```
https://pknkexsoidbvseftndos.supabase.co/functions/v1/widget
```

---

## A. Armar el atajo (una sola vez)

Abre **Atajos** → **+** (arriba a la derecha) → ponle de nombre **MiBilletón**.
Para cada paso: **Añadir acción** → escribe el nombre de la acción en el buscador.

### Paso 1 · La clave
1. Acción **Texto** → escribe `PEGA_AQUI_TU_CLAVE`.
2. Acción **Establecer variable** → nombre `clave` (toma el *Texto* del paso anterior).

### Paso 2 · El menú
Acción **Elegir del menú** → pregunta: `¿Qué quieres hacer?` → opciones:
`💸 Registrar gasto`, `✅ Pagar un fijo`, `📋 Pagos del mes`, `💰 Registrar ingreso`.

Se crean cuatro bloques. Dentro de cada uno van estas acciones:

### Bloque "💸 Registrar gasto"
1. **Solicitar entrada** → tipo **Número** → pregunta `¿Cuánto?` → **Establecer variable** `monto`
2. **Solicitar entrada** → tipo **Texto** → pregunta `¿En qué?` → **Establecer variable** `descripcion`
3. **Lista** con: `Alimentación`, `Transporte`, `Vivienda`, `Salud`, `Educación`, `Entretenimiento`, `Ropa`,
   `Tecnología`, `Servicios`, `Deudas`, `Otros` → **Elegir de la lista** (pregunta `¿Categoría?`)
   → **Establecer variable** `categoria`
4. **Lista** con: `Nequi`, `Bancolombia`, `Davivienda`, `Nu`, `Efectivo` → **Elegir de la lista**
   (pregunta `¿Por dónde?`) → **Establecer variable** `medio`
5. **Obtener contenido de URL** → pega la dirección del servidor → toca la flechita **›** para ver más:
   - **Método:** `POST`
   - **Encabezados:** añadir → clave `x-widget-key`, valor → variable `clave`
   - **Cuerpo de la solicitud:** `JSON` → añade estos campos (tipo Texto):
     | Clave | Valor |
     |---|---|
     | `tipo` | escribe `gasto` |
     | `monto` | variable `monto` |
     | `descripcion` | variable `descripcion` |
     | `categoria` | variable `categoria` |
     | `medio` | variable `medio` |
6. **Mostrar notificación** → contenido: *Contenido de la URL*.

### Bloque "✅ Pagar un fijo"
1. **Obtener contenido de URL** → dirección del servidor **+ `?nombres`** al final
   (`.../functions/v1/widget?nombres`) → Método `GET` → Encabezado `x-widget-key` = variable `clave`.
   *(El servidor responde tu lista de gastos pendientes, así siempre está al día.)*
2. **Dividir texto** → separador **Nuevas líneas**.
3. **Elegir de la lista** (pregunta `¿Qué pagaste?`) → **Establecer variable** `fijo`
4. **Lista** con los 5 medios → **Elegir de la lista** (`¿Por dónde?`) → **Establecer variable** `medio`
5. **Obtener contenido de URL** → dirección normal (sin `?nombres`) → `POST` → mismo encabezado →
   Cuerpo `JSON`: `fijo` = variable `fijo`, `medio` = variable `medio`.
6. **Mostrar notificación** → *Contenido de la URL*.

### Bloque "📋 Pagos del mes"
1. **Obtener contenido de URL** → dirección normal → `GET` → encabezado `x-widget-key` = variable `clave`.
2. **Mostrar resultado** → *Contenido de la URL*.

### Bloque "💰 Registrar ingreso"
Igual que *Registrar gasto*, pero **sin** el paso de categoría y con `tipo` = `ingreso`.

---

## B. Probarlo con tu clave
1. Entra a MiBilletón → **Ajustes** → **Atajos en iPhone** → **Copiar clave**.
2. En el atajo, cambia `PEGA_AQUI_TU_CLAVE` por tu clave.
3. Tócalo → *📋 Pagos del mes*. La primera vez el iPhone pregunta si permite conectarse a
   `supabase.co` → **Permitir siempre**.

## C. Ponerlo en la pantalla de inicio
- **Como ícono:** mantén presionado el atajo → **Compartir** → **Añadir a pantalla de inicio**.
- **Como widget:** mantén presionado el fondo de la pantalla de inicio → **Editar** → **Añadir widget**
  → **Atajos** → escoge MiBilletón.

## D. Compartirlo con amigos
1. ⚠️ **Antes de compartir, vuelve a poner `PEGA_AQUI_TU_CLAVE` en el paso 1.**
   Si compartes con tu clave puesta, lo que registre tu amigo quedaría en **tu** cuenta.
2. Mantén presionado el atajo → **Compartir** → **Copiar enlace de iCloud** y mándaselo.

**Tu amigo:**
1. Abre el enlace → **Añadir atajo**.
2. En MiBilletón (la página) → **Ajustes** → **Copiar clave**.
3. En Atajos: toca **⋯** sobre MiBilletón → reemplaza `PEGA_AQUI_TU_CLAVE` por su clave → **OK**.
4. Lo pone en la pantalla de inicio (paso C).

Además, en iPhone el **bot de Telegram** funciona igual que en Android: botones de "pagado con…",
`/gasto 30000 nequi almuerzo`, `/pendientes` y `/resumen`.
