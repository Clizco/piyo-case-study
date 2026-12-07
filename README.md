# Piyo — facturas y reembolsos con escáner de IA

**Piyo** es un sistema web para registrar gastos con factura y controlar los reembolsos por cliente o cuenta. Su función principal es el **escáner con inteligencia artificial**: subes la foto o el PDF de una factura y el formulario se llena solo en unos 2 segundos.

![Escáner de facturas con IA](media/escaner-ia.gif)

▶️ **[Ver el video completo de la demo (1 min)](media/piyo-demo.mp4)**

---

## De la foto al registro, sin teclear montos

![Foto de la factura y formulario completado por la IA](media/00-antes-despues.png)

El escáner lee de la factura:

| Dato | Ejemplo |
|---|---|
| Número de factura | `A-118934` |
| Fecha de emisión | 02/12/2026 |
| Proveedor | Identificado por **RUC**, razón social o nombre comercial |
| Subtotal, ITBMS y total | `38.00` · `2.66` · `40.66` |

- **Fotos del celular** (JPG, PNG, WEBP y HEIC de iPhone), aunque estén torcidas o algo borrosas.
- **Facturas electrónicas en PDF**.
- **Proveedor**: el sistema lo busca entre los registrados. Primero por RUC, luego por nombre, sin importar tildes ni sufijos como "S.A.". Si no existe, avisa con la razón social y el RUC leídos para darlo de alta.
- **Reglas de Panamá**: ITBMS 7 %, tickets exentos y la propina sugerida, que no se suma al total.
- **Revisión humana**: los datos quedan en el formulario para revisarlos antes de guardar.

## Recorrido

| | |
|---|---|
| ![Panel](media/02-panel.png) **Panel**: gasto del mes, comparación con el mes anterior y tendencia de 6 meses. | ![Gastos](media/03-gastos.png) **Gastos**: facturas del mes con subtotal, ITBMS y total. |
| ![Foto escaneada](media/05-foto-escaneada.png) **Foto escaneada**: datos y proveedor completados por la IA. | ![PDF escaneado](media/08-pdf-escaneado.png) **PDF de factura electrónica**: mismo resultado. |
| ![Factura guardada](media/07-factura-guardada.png) **Guardada** junto con el archivo original, que solo ve la organización dueña. | ![Reembolsos](media/09-reembolsos.png) **Reembolsos**: pendientes por cuenta, cierre de reembolso y exportación a Excel. |

## Más funciones

- **Multiempresa**: cada organización ve solo sus facturas, cuentas y usuarios; invitaciones por correo y roles.
- **Reembolsos**: se marcan facturas como reembolsadas, se cierra el reembolso de una cuenta con su comprobante y se exporta a Excel.
- **Importación desde Excel** para cargar facturas en lote.
- **Catálogos**: proveedores y cuentas, centros de costo y métodos de pago.
- **Archivos privados**: las facturas y comprobantes solo se descargan con sesión iniciada y desde la organización dueña.

## Tecnología

| Capa | Tecnología |
|---|---|
| Panel web | React 19 · TypeScript · Vite · Tailwind CSS |
| API | Node.js · Express |
| Base de datos | MySQL |
| IA | OpenAI GPT-4o (visión), con salida JSON estructurada |

---

<sub>Todos los datos de esta demo son ficticios: empresas, facturas y usuarios de prueba. El código fuente es privado.</sub>
