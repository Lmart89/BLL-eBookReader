# 📦 Información técnica del módulo Luckfox Core3506B

El **Luckfox Core3506B** es un módulo de cómputo compacto basado en el chip **Rockchip RK3506B**. En el diseño actual de *Bll Pilot* es el módulo principal, aunque la plataforma sigue en evaluación y podría quedar como una variante básica.

Fuentes: [wiki de Luckfox](https://wiki.luckfox.com/Core3506) y el datasheet oficial del RK3506B en [`hardware/datasheets`](../datasheets).

---

## 🔍 Especificaciones generales

| Campo | Descripción |
|---|---|
| **SoC** | Rockchip RK3506B (22 nm) |
| **CPU** | 3× ARM Cortex-A7 + 1× Cortex-M0 |
| **Gráficos** | Motor 2D por hardware (máx. 1280×1280). No tiene GPU 3D |
| **RAM** | 512 MB DDR3L externa |
| **Almacenamiento** | eMMC 8 GB en la variante con eMMC; la otra variante no trae almacenamiento por defecto |
| **Almacenamiento soportado** | SPI Flash, eMMC, SDMMC |
| **Pines RM_IO** | 32 líneas Rockchip Matrix IO |
| **Pines totales** | 120 *stamp holes*, 30 por lado |
| **Display** | MIPI DSI 2 líneas, hasta 1280×1280 @ 60 fps |
| **USB** | 2× USB 2.0 OTG |
| **Ethernet** | 2× 10/100M RMII |
| **Interfaces** | SPI, I2C, UART, PWM, SDIO, GPIO, audio (SAI, PDM, ADC de micrófono) |
| **Wi-Fi** | No integrado |
| **Dimensiones** | 32 mm × 32 mm |
| **Temperatura de operación** | −20 a 60 °C |

---

## 🧠 Sobre la CPU

Luckfox anuncia el módulo como "4 núcleos", pero son **3 núcleos de aplicación Cortex-A7** (donde corre Linux) y **1 Cortex-M0**, un microcontrolador auxiliar. El Cortex-M0 sirve para tareas de bajo consumo (por ejemplo, leer botones o despertar el sistema), no para acelerar aplicaciones.

---

## 📎 Notas para el diseño de la placa base

- El módulo necesita una placa base (carrier board) que lo alimente y exponga sus periféricos.
- Los rangos de voltaje de entrada no aparecen en la wiki; hay que confirmarlos en los documentos de hardware de Luckfox antes de alimentarlo directamente desde la batería.
- Para Wi-Fi hay dos caminos: un dongle USB (como en el diseño actual) o la placa **Luckfox Lyra Zero W** (RK3506B, 512 MB DDR3, 256 MB SPI NAND, Wi-Fi 6 2.4 GHz y Bluetooth 5.2 con el módulo AIC8800DC), que usa el formato Raspberry Pi Zero.
