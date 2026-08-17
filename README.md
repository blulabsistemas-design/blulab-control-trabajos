Proyecto: Control de Trabajos

Estado:
MVP funcional con trazabilidad (v0.2.0).

## Propósito

Herramienta web ligera para generar comunicados de trabajo listos para compartir en un grupo de WhatsApp. Permite registrar tres tipos de eventos: inicio de trabajos, avance semanal y terminación, relacionados entre sí mediante un identificador único por trabajo. La conversación de WhatsApp funciona así como un log operativo, legible tanto por personas como por un proceso automático que en el futuro pueda extraer estos registros.

## Estructura

```text
control_trabajos/
├── index.html                          (aplicación completa: HTML + CSS + JS)
├── README.md                           (este archivo)
├── VERSION.md                          (versión y capacidades)
└── docs/
    └── PUBLICACION_GITHUB_PAGES.md     (guía de publicación)
```

## Funcionamiento

1. Abrir `index.html` en un navegador (funciona sin servidor, con `file://`, o publicado en GitHub Pages).
2. Seleccionar el tipo de notificación: 🟢 Inicio, 🔵 Avance semanal o 🔴 Terminación.
3. En **Inicio**, el campo ID del trabajo se genera automáticamente. En **Avance** y **Terminación**, escribir o seleccionar el ID del trabajo original.
4. Llenar los campos: Proyecto/Cliente, Ubicación, Responsable, Semana, Trabajo a realizar, Fecha de inicio, Terminación estimada, Observaciones (opcional).
5. La vista previa del comunicado se actualiza en tiempo real.
6. Compartir el mensaje mediante los botones WhatsApp, Compartir (usa `navigator.share()` si está disponible) o Copiar.

## Identificador de trabajo (ID)

Cada trabajo tiene un identificador único con el formato:

```text
CT-AAAAMMDD-XXX
```

Ejemplo: `CT-20260817-001` (`CT` = Control de Trabajos, `AAAAMMDD` = fecha de creación del registro, `XXX` = consecutivo local de tres dígitos para ese día).

- **Generación:** al seleccionar 🟢 Inicio, el ID se genera automáticamente usando la fecha del día y un consecutivo guardado en `localStorage`. El botón "Nuevo ID" permite generar otro si se trata de un trabajo distinto. El botón "Copiar ID" copia solo el identificador.
- **Reutilización:** para 🔵 Avance y 🔴 Terminación, el ID **no se genera de nuevo**: se escribe manualmente o se elige de la lista de trabajos recientes (`<datalist>`). Al seleccionar un ID conocido, Proyecto/Ubicación/Responsable se autocompletan con los datos guardados de ese trabajo. Si esos campos ya tienen información distinta escrita a mano, la herramienta pide confirmación antes de reemplazarla.
- **Por qué se mantiene igual:** el ID debe aparecer exactamente igual en los tres tipos de comunicado para que un proceso futuro pueda reconstruir la secuencia `Inicio → Avance → Avance → Terminación` de un mismo trabajo a partir de la conversación de WhatsApp.
- **Nombres de campo estables:** el comunicado siempre usa `ID:`, `Proyecto / Cliente:`, `Ubicación:` y `Responsable:` sin variaciones, para facilitar un parser sencillo sobre exportaciones de WhatsApp.

## Memoria local

- Los campos Proyecto/Cliente, Ubicación y Responsable guardan sus últimos valores en `localStorage` (hasta 6 valores recientes por campo) y se muestran como sugerencias rápidas.
- Los trabajos recientes (ID, Proyecto, Ubicación, Responsable, descripción breve y fecha de creación) se guardan en `localStorage` (hasta 20 registros) para poblar el selector de IDs y el autocompletado. Esta memoria es solo una ayuda de captura en el dispositivo; no es la fuente de verdad del historial, que vive en la propia conversación de WhatsApp.
- El consecutivo diario del ID también se guarda en `localStorage` y continúa correctamente aunque se recargue el navegador.

## Privacidad

- No se envía información a ningún servidor ni servicio externo.
- No hay trackers, analítica ni llamadas a APIs externas.
- Toda la memoria (recientes, trabajos e IDs) se guarda **únicamente en este dispositivo**, en el navegador local; nada de esto se sube a GitHub ni a ningún backend.
- La única información que sale del dispositivo es el texto del comunicado, y solo cuando el usuario elige explícitamente Compartir, WhatsApp o Copiar.

## Ejecución local

No requiere instalación ni dependencias. Basta con abrir el archivo directamente:

```bash
open herramientas_operativas/control_trabajos/index.html
```

o servirlo con cualquier servidor estático simple, por ejemplo:

```bash
cd herramientas_operativas/control_trabajos
python3 -m http.server 8000
# luego abrir http://localhost:8000
```

## Publicación

Publicada mediante GitHub Pages en: https://blulabsistemas-design.github.io/blulab-control-trabajos/

Distribuida desde el repositorio independiente `blulabsistemas-design/blulab-control-trabajos` (copia sincronizada de esta fuente maestra). Ver [docs/PUBLICACION_GITHUB_PAGES.md](docs/PUBLICACION_GITHUB_PAGES.md) para el detalle de la configuración.

## Limitaciones actuales

- No hay selección automática del grupo de WhatsApp de destino; el usuario lo elige dentro de WhatsApp tras abrir el enlace `wa.me`.
- `navigator.share()` no está disponible en todos los navegadores de escritorio; en ese caso el botón "Compartir" recurre al enlace de WhatsApp.
- El selector de semana (`<input type="week">`) no es soportado de forma nativa en Safari/iOS; el campo sigue siendo utilizable como texto pero sin el selector visual nativo.
- No hay backend, base de datos ni sincronización entre dispositivos: cada dispositivo mantiene su propia memoria local, incluyendo su propio consecutivo de IDs y su propia lista de trabajos recientes. Un ID generado en un dispositivo no aparece como sugerencia en otro.
- No hay historial de comunicados generados dentro de la herramienta; el registro histórico real vive en la conversación de WhatsApp, identificado por el campo `ID:`.
- La extracción automática de estos registros desde una conversación de WhatsApp (parser) aún no está construida; esta versión solo deja el formato preparado para ello.
