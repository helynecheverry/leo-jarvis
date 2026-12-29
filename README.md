# 🦁 LEO — mi JARVIS de verdad

> **«Hola LEO»** — y el PC despierta.

LEO es mi asistente personal estilo **JARVIS**: un ecosistema de agentes de IA que corre
**100 % en mi propio PC**, me escucha manos libres en español, me responde con voz neuronal
local y opera el día a día de mi negocio — pero **nunca ejecuta nada sensible sin mi
aprobación**.

No es un demo ni un chatbot: lleva semanas trabajando conmigo todos los días.
Y es desarrollo propio de punta a punta — soy desarrollador de software full-stack,
y aquí está todo el espectro: desde el shader WebGL que dibuja el núcleo hasta el
backend en Rust, pasando por los servidores de herramientas y la infraestructura.

![El HUD de LEO: el núcleo «León» — el emblema de JogTech como nube de ~10 000 partículas WebGL que reacciona a la voz](docs/hud.png)

*El centro de mando: núcleo «León» en partículas 3D (reacciona a la voz), telemetría del
sistema y del negocio en vivo, y la conversación por voz como subtítulos.*

---

## 🎯 Qué resuelve

| Problema | Cómo lo resuelve LEO |
|---|---|
| Operar un negocio consume horas de tareas repetitivas | LEO ejecuta flujos completos (altas de clientes, recordatorios de cobro, trabajos de punta a punta) y solo me pide la aprobación final |
| Los asistentes de voz comerciales mandan todo a la nube | El oído (STT) y la voz (TTS) son **modelos locales**: nada de lo que digo sale de mi hardware |
| Un agente con "manos" sobre el PC da miedo | **Gobernanza por diseño**: listas blancas, confirmación verbal y ventanas de cancelación para todo lo irreversible |
| La IA se siente ajena, genérica | LEO tiene identidad, memoria del negocio y un HUD propio estilo Iron Man |

---

## ✨ Qué hace hoy

- 🎙 **Voz manos libres.** Despierta con «hola LEO», entiende español con STT local (Vosk)
  y responde con TTS neuronal local (Kokoro, con Piper de respaldo). Prendo el PC,
  me pongo los audífonos y hablo: cero teclado.
- 🖥 **HUD estilo arc-reactor.** Panel web con un núcleo animado (el león de la marca
  dibujado en fibras de partículas 3D) que late con la voz, telemetría en vivo y la
  conversación como subtítulos. Varios diseños de núcleo seleccionables.
- 🖐 **Manos sobre el PC.** Abre programas (solo los de una lista blanca), consulta clima
  y web, gestiona recordatorios que me avisa por voz, y controla la energía del equipo:
  apagar o reiniciar con **20 segundos para arrepentirme** diciendo «LEO cancela».
- 🏢 **Operación del negocio.** Conectado al CRM y a flujos de automatización (n8n):
  ingreso de clientes, recordatorios de pago por WhatsApp, creación de servicios web de
  punta a punta — cada paso sensible pasa por una **cola de aprobación humana**.
- 🛡 **Gobernado.** LEO propone, yo decido. Las acciones irreversibles exigen orden
  directa y explícita, confirmación en voz alta y quedan auditadas.
- 🔐 **Solo obedece a su dueño.** Verificación local de hablante (x-vectors + distancia
  coseno, umbral autocalibrado al enrolar): una voz que no es la mía no lo despierta
  ni puede darle órdenes, ni siquiera en mitad de una conversación.

---

## 🧠 Filosofía

1. **Local primero.** Todo lo que pueda correr en mi hardware, corre en mi hardware.
2. **El dueño decide.** El agente jamás actúa "porque conviene": cada capacidad nueva
   se enciende por fases, cuando yo la pido.
3. **Poder con frenos.** Mientras más manos tiene LEO, más explícitos son sus límites:
   listas blancas, confirmaciones, ventanas de cancelación, aprobaciones humanas.

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    MIC["🎙 Micrófono"] --> VOZ["leo-voz (Python)<br/>Vosk STT · Kokoro/Piper TTS"]
    VOZ <--> AGENTE["🧠 Agente LEO<br/>Hermes + Claude (Docker)"]
    HUD["🖥 HUD arc-reactor<br/>(panel web)"] <--> VOZ
    HUD <--> AGENTE
    AGENTE <--> MCPA["MCP asistente (Node)<br/>programas · clima · web<br/>recordatorios · energía del PC"]
    AGENTE <--> MCPO["MCP operaciones<br/>CRM del negocio"]
    AGENTE <--> N8N["n8n<br/>flujos gobernados"]
    N8N <--> CRM[("CRM<br/>Rust + PostgreSQL")]
    N8N -. "con aprobación humana" .-> WA["📱 WhatsApp<br/>recordatorios de cobro"]
```

Las «manos» de LEO son servidores **MCP** (Model Context Protocol): cada capacidad es una
herramienta declarada, con su contrato y sus límites, no un script suelto.

---

## 🛠 Stack

| Capa | Tecnología |
|---|---|
| Agente | Hermes (agent framework) + Claude (Anthropic), en Docker |
| Herramientas | Servidores MCP propios en Node.js |
| Voz | Python · Vosk (STT) · Kokoro y Piper (TTS neuronal local) |
| HUD | Panel web propio (canvas, partículas 3D, telemetría en vivo) |
| Negocio | CRM propio en Rust (Axum) + PostgreSQL · n8n para workflows |
| Infra | 100 % self-hosted en GNU/Linux · Docker Compose · systemd |

Todo el stack es desarrollo propio: el shader de partículas del núcleo, el servidor del
panel en Node, los servidores MCP, el pipeline de voz en Python, el CRM en Rust y la
orquestación de la infraestructura.

---

## 🗺 Hacia dónde va

- Voz propia clonada para LEO.
- Hardware dedicado (siempre encendido, independiente del PC).
- Más autonomía operativa — siempre por fases y siempre gobernada.

---

## 📦 ¿Y el código?

El código vive en repositorios **privados**: LEO opera un negocio real, con datos reales.
Este repositorio es su ficha pública.

Si algo de aquí te sirve de inspiración para construir tu propio JARVIS, misión cumplida. 🦁

---

*Un proyecto personal de [@helynecheverry](https://github.com/helynecheverry) — JogTech, Cali, Colombia.*
