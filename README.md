# Simulador Sísmico Uniaxial 1-GDL — Gemelo Digital v2

Simulación 3D interactiva en un único `index.html` (Three.js por CDN). Funciona en **PC y móvil**: en escritorio usa paneles laterales sobre el visor 3D; en móvil el visor 3D queda fijo arriba (42 % de la pantalla) y los paneles se desplazan debajo con scroll táctil.

**Demo:** https://mrtanuk.github.io/Simulai-n-Richard/ (activar GitHub Pages en `main` / raíz del repo).

## Qué modela

- **Mecanismo:** biela-manivela con cinemática exacta, biela L = 12 cm, manivela fija r = 2.0 cm (carrera 4.0 cm, un solo agujero a 20 mm).
- **Masa móvil:** plataforma ≈3 kg + maqueta 5–20 kg (total 8–23 kg; por defecto 23 kg).
- **Guías:** 2 guías telescópicas de cajón para 45 kg (~52 cm, montadas de canto, paralelas y con topes); fricción estimada F_coul = 6 N, c = 2 N·s/m (ajustar si la guía real difiere).
- **Actuador:** 1 motor de limpiaparabrisas 12 V (camioneta/SUV) de ≈60 RPM en su eje con reductor integrado; se asumen ≥8 N·m nominales y ≤8 A de trabajo (medir RPM y par reales). Poleas 2.5:1 (Ø40 → Ø16 mm) llevan la manivela a 0–150 RPM. No es un motor DC pelado ni un JGB37-520 chico.
- **Par y corriente:** cota conservadora de par exigido al motor τ = F_pico·r·R/η con R = 2.5 y η = 0.7 (el pico real ≈50 % de esa cota); límite 8 N·m en el eje del limpiaparabrisas. Corriente I = |F·v|/(η·V) con V = 12 V; fusible DC de 15 A (el atasco del limpiaparabrisas puede pedir 15–30 A).
- **Electrónica:** 2× ESP32 (ESP-NOW: receptor + mando), MPU-6050, BTS7960 + capacitor 1000 µF/25 V, LM2596, protoboard y cables; fuente económica 12 V ≥15 A o ATX usada con riel de 12 V ≥15 A, breaker AC + cable con enchufe y tierra, fusible DC 15 A con portafusible. **Sin seta de emergencia** (excluida del build).
- **BOM económico modelado (todo inspeccionable en 3D):** 2 guías telescópicas 45 kg, 1 limpiaparabrisas 12 V con reductor, poleas + correa 2.5:1, manivela fija r = 2 cm, biela L = 12 cm, 2× rodamiento 608ZZ, 2× perno/casquillo de hombro M8, 2× Nyloc M8, 2× arandelas M8, 2× ESP32, 2× cable USB de datos, MPU-6050, BTS7960, capacitor 1000 µF/25 V, LM2596, protoboard + Dupont, fuente 12 V ≥15 A o ATX usada, breaker AC, cable AC con enchufe y tierra, fusible 15 A + portafusible, umbilical AWG14 + cable I²C de 4 hilos, MDF 18 mm (chasis, plataforma y tablero), tornillería de madera y patas de goma. La laptop del mando es externa (no BOM); el mando ESP32 #2 va por USB, sin joystick.

## Salidas

- Gráficas x(t), v(t), a(t) (ventana de 3 s) y curva teórica a_pico vs frecuencia con punto de operación.
- Semáforo de límites: par motor (8 N·m), corriente nominal (8 A) y fusible (15 A).
- Telemetría instantánea: aceleración, aceleración pico, RPM de manivela, frecuencia, posición, velocidad, fuerza axial en la biela, corriente y deflexión de la maqueta.
- Vistas de cámara: Isométrica, Planta, Mecanismo, Tablero y Rayos X; inspector de componentes con chips para todo el BOM y tooltips (tocar una pieza en móvil o PC).

## Controles

- **Velocidad manivela:** slider 0–150 RPM (equivale a 0–60 RPM en el motor con las poleas 2.5:1) o botones «Objetivo 0.2 g», «Objetivo 0.4 g», «Máximo 150 RPM», «Barrido 0→150».
- **Masa de la maqueta:** slider (la plataforma de 3 kg se suma fija).
- **Cámara:** ratón (arrastrar / rueda) o táctil (1 dedo rota, 2 dedos zoom).

## Nota de cálculos (m = 23 kg, η = 0.7, V = 12 V, R = 2.5)

Con r = 2.0 cm fijo (carrera 4.0 cm):

| Magnitud | Valor |
|----------|-------|
| 0.4 g se alcanza a | **124 RPM** de manivela (≈50 RPM motor) |
| Aceleración pico a 150 RPM de manivela | **0.59 g** (motor ≈60 RPM) |
| Par conservador en la manivela a 124 RPM | **2.74 N·m** |
| Par conservador exigido al motor a 124 RPM | **6.86 N·m** |
| Par conservador exigido al motor a 150 RPM | **9.85 N·m** (supera la cota de 8 N·m; el pico real ≈50 % queda en ~4.9 N·m) |

La autocomprobación de la física (`runSelfCheck`) se ejecuta al cargar la página y reporta `self-check OK` en consola.
