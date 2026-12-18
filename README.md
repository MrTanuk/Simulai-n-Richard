# Simulador Sísmico Uniaxial 1-GDL — Gemelo Digital v2

Simulación 3D interactiva en un único `index.html` (Three.js por CDN). Funciona en **PC y móvil**: en escritorio usa paneles laterales sobre el visor 3D; en móvil el visor 3D queda fijo arriba (42 % de la pantalla) y los paneles se desplazan debajo con scroll táctil.

**Demo:** https://mrtanuk.github.io/Simulai-n-Richard/ (activar GitHub Pages en `main` / raíz del repo).

## Qué modela

- **Mecanismo:** biela-manivela con cinemática exacta, biela L = 12 cm, manivela regulable r = 1.0 / 1.5 / 2.0 / 2.5 cm (carrera 2–5 cm).
- **Masa móvil:** plataforma ≈3 kg + maqueta 5–20 kg (total 8–23 kg; por defecto 23 kg).
- **Guías lineales:** 2 rieles MGN12 (~52 cm) + 4 patines MGN12H; fricción F_coul = 6 N, c = 2 N·s/m.
- **Motorreductor 12 V:** 0–150 RPM, par límite 3 N·m, η = 0.7, ≤8 A nominales, fusible DC de 15 A.
- **Par conservador:** τ = F_pico·r / η (el par real pico por trabajo virtual es ≈50 % de esta cota).
- **Corriente:** I = |F·v| / (η·V) con V = 12 V.
- **Electrónica y seguridad en el 3D:** 2× ESP32 (ESP-NOW: receptor + mando), MPU-6050, BTS7960, LM2596, fuente 12 V 20 A, fusible 15 A, parada de emergencia y tablero auxiliar separado de 30×30 cm.

## Salidas

- Gráficas x(t), v(t), a(t) (ventana de 3 s) y curva teórica a_pico vs frecuencia con punto de operación.
- Semáforo de límites: par motor (3 N·m), corriente nominal (8 A) y fusible (15 A).
- Telemetría instantánea: aceleración, aceleración pico, RPM, frecuencia, posición, velocidad, fuerza axial en la biela, corriente y deflexión de la maqueta.
- Vistas de cámara: Isométrica, Planta, Mecanismo, Tablero y Rayos X; inspector de componentes con chips y tooltips (tocar una pieza en móvil).

## Controles

- **Velocidad motor:** slider 0–150 RPM o botones «Objetivo 0.2 g», «Objetivo 0.4 g», «Máximo 150 RPM», «Barrido 0→150».
- **Radio de manivela (r)** y **masa de la maqueta:** sliders.
- **Parada de emergencia:** detiene el motor, bloquea la consigna y exige pulsar de nuevo para liberar.
- **Cámara:** ratón (arrastrar / rueda) o táctil (1 dedo rota, 2 dedos zoom).

## Nota de cálculos (m = 23 kg, η = 0.7, 12 V)

| r (cm) | 72 RPM | 150 RPM | RPM para 0.4 g |
|--------|--------|---------|----------------|
| 1.5    | 0.10 g | 0.42 g  | 146            |
| 2.0    | 0.14 g | 0.59 g  | 124            |
| 2.5    | 0.18 g | 0.76 g  | 109            |

La autocomprobación de la física (`runSelfCheck`) se ejecuta al cargar la página.
