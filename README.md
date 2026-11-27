# Relación de gastos y comisiones

Tablero financiero de Distribuidora Venejugos 2015, C.A. y NMS: relación de gastos, extractos bancarios, comisiones, diferencial cambiario, flota, auditoría y reporte en Word.

## Archivos

- `index.html`: el tablero completo, en un solo archivo. Trae cifrados la relación de gastos de diciembre 2025 a noviembre 2026 y los extractos del 25/11/2026.
- `README.md`: esta guía.

## Subirlo a GitHub

1. En GitHub pulsa **New repository**, ponle nombre (por ejemplo `relacion-de-gastos`) y créalo.
2. Pulsa **Add file → Upload files**, arrastra `index.html` y `README.md` (vienen sueltos en el zip) y pulsa **Commit changes**.
3. Para tenerlo en una dirección web: **Settings → Pages → Deploy from a branch → main → / (root) → Save**. En uno o dos minutos aparece el enlace.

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

## Búsqueda

Pulsa `/` y escribe texto libre o busca por título de columna: `beneficiario:nestle`, `concepto:"comision b"`, `banco:mercantil`, `dolares:>1000`, `fecha:2026-11-24`, `mes:2026-11`.
