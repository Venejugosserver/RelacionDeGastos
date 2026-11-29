# Relación de gastos y comisiones

Tablero financiero de Distribuidora Venejugos 2015, C.A. y NMS: relación de gastos, extractos bancarios, comisiones, diferencial cambiario, flota, auditoría y reporte en Word.

## Archivos

- `index.html`: el tablero completo. Trae cifrados la relación de gastos de diciembre 2025 a noviembre 2026 y los extractos del 25/11/2026, para que funcione aunque no exista `data.json`.
- `data.json`: los mismos datos, cifrados. Es el archivo que el tablero actualiza al publicar desde el panel «Publicar».
- `README.md`: esta guía.

## Subirlo a GitHub

1. En GitHub pulsa **New repository**, ponle nombre (por ejemplo `relacion-de-gastos`) y créalo.
2. Pulsa **Add file → Upload files**, arrastra `index.html`, `data.json` y `README.md` (vienen sueltos en el zip) y pulsa **Commit changes**.
3. Para tenerlo en una dirección web: **Settings → Pages → Deploy from a branch → main → / (root) → Save**. En uno o dos minutos aparece el enlace.

## Publicar cambios desde el tablero (token)

1. Crea un token: GitHub › tu foto › **Settings › Developer settings › Personal access tokens › Fine-grained tokens › Generate new token**. En **Repository access** elige solo el repositorio del tablero; en **Permissions › Contents** elige **Read and write**. Copia el token (`github_pat_…`).
2. En el tablero: panel **Publicar** › «Desbloquear edición» › llena usuario, repositorio, rama (`main`), archivo (`data.json`) y pega el token › «Guardar configuración» › «Probar conexión».
3. Cada vez que quieras que los demás vean tus cambios: **Publicar › Publicar ahora**. GitHub Pages tarda uno o dos minutos.
4. La configuración se puede guardar o importar como `github-config.json` (botones «Descargar JSON» e «Importar JSON»). El token solo va en el archivo si lo eliges.

El token se guarda cifrado en tu navegador y nunca se sube al repositorio. Al entrar, el tablero abre la versión más reciente entre `data.json` publicado y lo guardado en tu navegador.

## Clave

- Al abrir, la página pide la clave **NMS2026**. Con ella se descifran los datos en tu navegador.
- Los paneles manuales (espejo de cada banco, espejo general de la relación y tasas BCV) vuelven a pedir la clave para editar. La edición se bloquea sola tras 15 minutos sin cambios.

## Seguridad

- Los datos van cifrados con AES-256 (clave derivada con PBKDF2, 210.000 iteraciones). Sin la clave el archivo no muestra ningún registro, aunque el repositorio sea público.
- El código está ofuscado. Ofuscar dificulta leerlo pero no lo hace imposible; la protección real es el cifrado de los datos.
- La clave es corta. Si el repositorio es público, alguien con tiempo podría adivinarla. Lo más seguro es un repositorio privado, o pedir una versión con una clave más larga.
- Lo que cargues o edites se guarda cifrado solo en el navegador donde trabajas. Para pasarlo a otra computadora usa **Carga → Descargar respaldo** y luego **Restaurar respaldo**.

## Cómo se leen los archivos

- **Relación de gastos**: pestañas con nombre de mes, desde la fila amarilla de títulos (Fecha, Nº Guía / Nº Transferencia…).
- **Banesco, Mercantil, BFC, Provincial**: negativos de la columna Monto / Importe.
- **Venezuela Venejugos, Venezuela NMS, Venezuela Ricardo**: negativos de la columna Monto. Se distinguen por el RIF.
- **Bancamiga, BNC, Banplus, Bancrecer**: columna Débito / Debe, asumida negativa.
- Los movimientos repetidos entre extractos que se solapan se cargan una sola vez.
- El logo de cada banco se toma del archivo cuando lo trae (BNC lo trae dentro, Bancamiga como enlace). Si no, se muestran sus iniciales.

## Modo oscuro

El botón de luna o sol, arriba a la derecha, cambia entre modo claro y oscuro. La elección se recuerda en ese navegador.

## Búsqueda

Pulsa `/` y escribe texto libre o busca por título de columna: `beneficiario:nestle`, `concepto:"comision b"`, `banco:mercantil`, `dolares:>1000`, `fecha:2026-11-24`, `mes:2026-11`.
