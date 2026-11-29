# 📘 Bll Pilot

**Bll Pilot** es un proyecto de hardware libre y software de código abierto para crear un lector de tinta electrónica de bajo consumo, enfocado en la lectura y el estudio bíblico, la simplicidad, la portabilidad y la larga duración de batería. Está pensado especialmente para zonas de baja conectividad y para uso personal o devocional.

> ✝️ *“Bll” representa muchas cosas: por un lado, “Biblia de Lectura Libre”, como un enfoque hacia el acceso abierto a la Palabra. Pero también son las iniciales de tres personas que inspiran profundamente este proyecto: Brillyd (esposa), Lemuel (hijo) y Luis (autor). "Pilot" señala que esta es la primera etapa o base para versiones futuras.*

---

## 🚀 Estado del proyecto

🔧 **En desarrollo activo – fase de diseño de hardware.** Todavía no hay un prototipo funcional validado.

- El diseño actual usa el módulo **Luckfox Core3506B** (Rockchip RK3506B).
- La plataforma de cómputo **sigue en evaluación**: se están considerando opciones más potentes, y el Core3506B podría quedar como una **variante básica**.
- La aplicación de estudio bíblico del proyecto es **Bible Study Hub**.

La primera versión se centrará en:
- Lectura offline de textos bíblicos y libros
- Bajo consumo con pantalla de tinta electrónica
- Interfaz minimalista para navegación fluida

### Diseños de hardware en el repositorio

Archivos en [`hardware/sch-pcb files`](hardware/sch-pcb%20files) (Autodesk EAGLE):

| Archivo | Plataforma | Estado |
|---|---|---|
| `BLL-EBOOK-3506.sch/.brd` | Luckfox Core3506B (RK3506B) | Diseño principal actual, en revisión |
| `BLL-EBOOK-RpiZero.sch/.brd` | Placas con formato Raspberry Pi Zero (p. ej. Luckfox Lyra Zero W, RK3506B) | Iniciado, conexiones incompletas |
| `BLL-EBOOK.sch/.brd` | Luckfox Core RV1106 | Diseño anterior, descontinuado |

> ℹ️ Autodesk terminó el soporte de EAGLE en 2026. Se recomienda migrar los diseños a **KiCad**, que puede importar los archivos `.sch` y `.brd` de EAGLE.

---

## 🔩 Características técnicas (diseño Core3506B)

### 🧠 Módulo principal

| Campo | Valor |
|---|---|
| Módulo | Luckfox Core3506B |
| SoC | Rockchip RK3506B (22 nm) |
| CPU | 3× Cortex-A7 + 1× Cortex-M0 (microcontrolador auxiliar) |
| Gráficos | Motor 2D por hardware (sin GPU 3D) |
| RAM | 512 MB DDR3L externa |
| Almacenamiento | eMMC 8 GB (según variante del módulo); soporta SPI Flash / eMMC / SDMMC |
| Pines | 120 *stamp holes* (30 por lado) |
| RM_IO | 32 pines Rockchip Matrix IO |
| Display del SoC | MIPI DSI 2 líneas, hasta 1280×1280 @ 60 fps |
| USB | 2× USB 2.0 OTG |
| Wi-Fi | No integrado en el módulo (en el diseño: dongle USB) |
| Dimensiones | 32 mm × 32 mm |

### 🖥️ Pantalla

| Campo | Valor |
|---|---|
| Panel | E-Ink **ED060XC5**, 6", 758 × 1024 px (reciclado de Kindle) |
| Conector | FPC 34 pines, paso 0.5 mm |
| Interfaz del panel | Paralela de 8 bits (D0–D7 + señales de fuente y compuerta) |
| Controlador (EPDC) | **ITE IT8951E**, conectado al Core3506B por **SPI** |
| PMIC del panel | **TI TPS65185** (genera VPOS/VNEG, VGH/VGL y VCOM) |

El Core3506B no maneja el panel directamente: envía la imagen al IT8951E por SPI, y el IT8951E genera las señales del panel.

### 🔌 Conectividad e interfaces

- USB tipo C (USB0) para datos y alimentación, con protección ESD (USBLC6-2P6)
- Puerto USB (USB1) para dongle Wi-Fi
- MicroSD (módulo conectado por SPI)
- Salida HDMI experimental mediante puente MIPI DSI → HDMI (LT8912B)
- UART0 de depuración

**Pendiente en el diseño:** botones (encendido y paso de página), pantalla táctil, iluminación frontal y medición del nivel de batería.

### 🔋 Energía

- Batería de polímero de litio con módulo de carga externo
- Selección USB/batería con MOSFET de canal P
- Reguladores LDO RT9080 (3.3 V y 1.8 V)
- Fusibles reajustables (PPTC) en las salidas de alimentación

---

## 📱 Software

El sistema estará basado en:
- 🐧 **Linux embebido** con Buildroot
- 🧱 Interfaz ligera para tinta electrónica (en evaluación)
- 📖 **Bible Study Hub**, la aplicación de estudio bíblico del proyecto
- ⛺ Soporte para documentos EPUB, TXT y otros formatos ligeros

---

## 🔓 Licencia

### 🔧 Hardware
Este proyecto está licenciado bajo la **CERN Open Hardware License v2 – Strongly Reciprocal (CERN-OHL-S v2)**. Consulta [`hardware/LICENSE.MD`](hardware/LICENSE.MD).

> Esto significa que cualquier derivado del hardware deberá mantenerse igualmente abierto y compartido con la comunidad.

### 💾 Software
El software se publica bajo la **GNU General Public License v3.0 (GPLv3)**. Consulta [`LICENSE`](LICENSE).

> Esta licencia protege las libertades de uso, estudio, modificación y distribución del código, asegurando que permanezca siempre libre para todos los usuarios.

---

## 🧭 Visión futura

**Bll Pilot** nace como una plataforma que va más allá de ser un lector de eBooks:

- 📖 Herramienta de estudio bíblico portátil
- ⛺ Recurso para comunidades en zonas rurales o de difícil acceso
- 🛠️ Plataforma educativa para makers que deseen aprender sobre hardware embebido
- 📚 Dispositivo de lectura privada o devocional
- 📝 Posible evolución hacia una tablet Linux de tinta electrónica (notas, lápiz, táctil)

Más adelante podrían desarrollarse versiones ampliadas, con audio, conectividad Wi-Fi permanente, y sincronización de notas o planes de lectura.

---

## 🙏 Créditos y agradecimientos

Proyecto impulsado por Luis E. Martínez S., con pasión por la electrónica, la Biblia, y el aprendizaje autodidacta.

Inspirado en la necesidad de crear herramientas útiles, abiertas y accesibles para todos.

> *Soli Deo Gloria.*
