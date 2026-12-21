# Conectar el RSVP con Google Sheets (Invitados + Confirmaciones + Links Directos)

Con esta configuración administras tu **lista de invitados y sus pases máximos** directo en Google Sheets, y las confirmaciones caen automáticamente en otra pestaña — 100% gratis.

## Paso 1: Crear las 2 pestañas en tu Google Sheet

Crea una hoja nueva en [sheets.google.com](https://sheets.google.com) (ej. **Boda Gera y Ceci - RSVP**) y crea exactamente estas **2 pestañas**:

### Pestaña 1: `Invitados`
Encabezados en la fila 1 (columnas A a E):
- **A1:** `ID` *(slug único sin espacios, ej. `carlos-mendoza` o `familia-perez`)*
- **B1:** `Nombre` *(ej. `Carlos Mendoza`)*
- **C1:** `Lado` *(escribe exactamente `Gera` o `Ceci`)*
- **D1:** `MaxPases` *(número entero: `1`, `2`, `3`, `4`...)*
- **E1:** `LinkPersonalizado` *(opcional — fórmula para generar el link de WhatsApp)*

Fórmula útil para poner en **E2** y arrastrar hacia abajo:
```excel
="https://irongera.github.io/BodaGerayCeci/rsvp.html?invitado=" & A2
```

### Pestaña 2: `Confirmaciones`
Encabezados en la fila 1 (columnas A a I):
- **A1:** `Fecha`
- **B1:** `ID`
- **C1:** `Nombre`
- **D1:** `Lado`
- **E1:** `Asiste`
- **F1:** `MaxPases`
- **G1:** `PersonasConfirmadas`
- **H1:** `Acompañantes`
- **I1:** `Restricciones / Alergias`

---

## Paso 2: Pegar el script en Apps Script

1. En tu Google Sheet ve a **Extensiones → Apps Script**.
2. Borra el contenido actual y pega este código completo:

```javascript
function doGet() {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName("Invitados");
  var rows = sheet.getDataRange().getValues();
  var guests = [];

  for (var i = 1; i < rows.length; i++) {
    var id = String(rows[i][0] || "").trim();
    var nombre = String(rows[i][1] || "").trim();
    var lado = String(rows[i][2] || "").trim();
    var maxPases = parseInt(rows[i][3], 10) || 1;

    if (id && nombre) {
      guests.push({
        id: id,
        nombre: nombre,
        lado: lado,
        maxPases: maxPases
      });
    }
  }

  return ContentService
    .createTextOutput(JSON.stringify({ guests: guests }))
    .setMimeType(ContentService.MimeType.JSON);
}

function doPost(e) {
  var ss = SpreadsheetApp.getActiveSpreadsheet();
  var sheet = ss.getSheetByName("Confirmaciones");
  var data = JSON.parse(e.postData.contents);

  sheet.appendRow([
    new Date(),
    data.id || "",
    data.fullName || "",
    data.side || "",
    data.attending || "",
    data.maxPases || 1,
    data.guestCount || 0,
    data.companions || "",
    data.dietary || ""
  ]);

  return ContentService
    .createTextOutput(JSON.stringify({ status: "ok" }))
    .setMimeType(ContentService.MimeType.JSON);
}
```

3. Haz clic en **Implementar → Nueva implementación**:
   - Tipo: **Aplicación web**
   - Ejecutar como: **Yo**
   - Quién tiene acceso: **Cualquier persona**
4. Autoriza los permisos y copia la **URL de la aplicación web** (`https://script.google.com/macros/s/.../exec`).

---

## Paso 3: Conectar la URL en `rsvp.html`

Abre `rsvp.html` y pega tu URL en la constante:

```javascript
const GOOGLE_SCRIPT_URL = "https://script.google.com/macros/s/TU_ID_AQUI/exec";
```

¡Listo! Desde ese momento:
- El buscador por lado (`Gera` / `Ceci`) leerá tus invitados reales desde la pestaña `Invitados`.
- Cada invitado solo podrá confirmar hasta su `MaxPases`.
- Los links `?invitado=ID` abrirán directo con su nombre y sus pases reservados.
- Todas las respuestas se guardarán en tiempo real en la pestaña `Confirmaciones`.
