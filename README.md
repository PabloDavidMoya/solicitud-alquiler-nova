# Solicitud de Alquiler — Century 21 Nova

Formulario web de **Solicitud de Alquiler** de Century 21 Nova (Paraguay). Reemplaza al formulario de papel: se completa desde el celular o la PC, se firma en pantalla y se imprime o exporta a PDF.

**Uso:** abrir la página (GitHub Pages), completar los campos, marcar la declaración jurada y la autorización, firmar en los recuadros y presionar **Imprimir / Guardar PDF** (en el diálogo de impresión elegir *Guardar como PDF*).

## Características

- 100% estático: un solo `index.html`, sin servidor ni dependencias.
- Sección inmueble, locatario (persona física o jurídica), referencias, co-deudor, condiciones del alquiler con **total calculado automáticamente** (la comisión del 55% se sugiere sola sobre el precio mensual) y checklist de documentación.
- Declaración jurada y autorización (Art. 917 del Código Civil Paraguayo, Ley 1682/01).
- Firma en pantalla para solicitante y co-deudor (dedo o mouse).
- **Autoguardado** en `localStorage`: los datos quedan solo en el dispositivo del usuario, nada se envía a internet.
- Estilos de impresión (`@media print`, papel carta) que ocultan la interfaz y dejan el documento limpio para PDF o papel.

## Publicación

La página se sirve desde GitHub Pages: `https://pablodavidmoya.github.io/solicitud-alquiler-nova/`

Para publicar cambios: commitear en `main` — Pages publica automáticamente.

## Datos de contacto del modelo

Los textos legales y la estructura corresponden al modelo Word "SOLICITUD DE ALQ. NOVA" de Century 21 Nova.
