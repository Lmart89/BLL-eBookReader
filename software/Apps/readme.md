# 📖 Bll Pilot – Aplicaciones

Este documento describe las aplicaciones del lector *Bll Pilot* y cómo integrarlas al sistema.

---

## 📦 Aplicaciones

| App | Descripción | Estado |
|---|---|---|
| **Bible Study Hub** | Lectura y estudio bíblico | Desarrollada (proyecto aparte) |
| **Lector de libros** | EPUB, TXT y otros formatos ligeros | Por definir |
| **Notas** | Notas y apuntes | Por definir |
| **Ajustes** | Configuración del sistema | Por definir |

---

## 🛠 Entorno de desarrollo

- **Sistema:** Linux embebido generado con Buildroot.
- **Toolchain:** el compilador cruzado ARM (32 bits, Cortex-A7) que genera Buildroot para la plataforma elegida.
- **Interfaz gráfica:** en evaluación. La pantalla de tinta electrónica se controla a través del IT8951E, por lo que la interfaz debe minimizar los refrescos completos.

> La plataforma de hardware todavía está en evaluación (Core3506B u otra más potente). Las instrucciones de compilación se documentarán cuando se defina.

---

## ✅ Requisitos para nuevas apps

- Bajo uso de memoria y CPU.
- Diseño pensado para tinta electrónica: pocos refrescos, alto contraste y sin animaciones.
- Funcionamiento offline.

---

## 📄 Licencia

Las aplicaciones de este repositorio se publican bajo **GPLv3**, salvo que se indique otra cosa. Consulta el archivo [`LICENSE`](../../LICENSE) en la raíz del repositorio.
