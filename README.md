Proyecto: Control de Trabajos

Estado:
MVP funcional (v0.1.0).

## Propósito

Herramienta web ligera para generar comunicados de trabajo listos para compartir en un grupo de WhatsApp. Permite registrar tres tipos de eventos: inicio de trabajos, avance semanal y terminación.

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
3. Llenar los campos: Proyecto/Cliente, Ubicación, Responsable, Semana, Trabajo a realizar, Fecha de inicio, Terminación estimada, Observaciones (opcional).
4. La vista previa del comunicado se actualiza en tiempo real.
5. Compartir el mensaje mediante los botones WhatsApp, Compartir (usa `navigator.share()` si está disponible) o Copiar.

## Memoria local

Los campos Proyecto/Cliente, Ubicación y Responsable guardan sus últimos valores en `localStorage` del navegador (hasta 6 valores recientes por campo) y se muestran como sugerencias rápidas debajo de cada campo.

## Privacidad

- No se envía información a ningún servidor ni servicio externo.
- No hay trackers, analítica ni llamadas a APIs externas.
- Los datos recientes se guardan **únicamente en este dispositivo**, en el navegador local.
- El envío del comunicado ocurre solo cuando el usuario elige explícitamente Compartir, WhatsApp o Copiar.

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

Ver [docs/PUBLICACION_GITHUB_PAGES.md](docs/PUBLICACION_GITHUB_PAGES.md) para la ruta recomendada de publicación en GitHub Pages. **Aún no ha sido publicada.**

## Limitaciones actuales

- No hay selección automática del grupo de WhatsApp de destino; el usuario lo elige dentro de WhatsApp tras abrir el enlace `wa.me`.
- `navigator.share()` no está disponible en todos los navegadores de escritorio; en ese caso el botón "Compartir" recurre al enlace de WhatsApp.
- El selector de semana (`<input type="week">`) no es soportado de forma nativa en Safari/iOS; el campo sigue siendo utilizable como texto pero sin el selector visual nativo.
- No hay backend, base de datos ni sincronización entre dispositivos: cada dispositivo mantiene su propia memoria local.
- No hay historial de comunicados generados; cada mensaje se genera y comparte al momento, sin quedar registrado dentro de la herramienta.
