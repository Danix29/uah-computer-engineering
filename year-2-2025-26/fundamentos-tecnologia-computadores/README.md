<img src="https://capsule-render.vercel.app/api?type=waving&color=444441&height=160&section=header&text=fundamentos-tecnologia-computadores&fontSize=24&fontColor=FFFFFF&fontAlignY=40&desc=Fundamentos%20de%20Tecnologia%20de%20Computadores%20%7C%20UAH%202025-26&descAlignY=60&descColor=9FE1CB" width="100%"/>

<div align="center">

![Digital Logic](https://img.shields.io/badge/Digital%20Logic-444441?style=for-the-badge)
![Electronics](https://img.shields.io/badge/Electronics-e24b4a?style=for-the-badge)
![UAH](https://img.shields.io/badge/UAH-GII-085041?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-1D9E75?style=for-the-badge)

</div>

---

## About

**Asignatura:** Fundamentos de Tecnologia de Computadores · UAH GII · Curso 2025-26

Study of sequential and combinational digital systems at circuit level. Design and physical implementation of logic circuits, counters and frequency dividers using standard integrated circuits (74LS series).

---

## Topics covered

| Topic | Content |
|-------|---------|
| Sequential systems | Bistables, latches, flip-flops (D, JK, T) |
| 555 Timer | Astable and monostable configurations, frequency calculation |
| Frequency dividers | JK flip-flop chains, timing diagrams |
| Counters | Asynchronous and synchronous BCD counters (0-9) |
| Decoders | BCD to 7-segment (74LS47), display interfacing |
| Circuit design | Component calculation, breadboard assembly |

---

## Practices

| # | Name | Description | Components |
|---|------|-------------|------------|
| P4 | Sequential systems | 555 astable (2Hz) + JK frequency divider (1Hz, 0.5Hz) + BCD counter 0-9 with 7-segment display | 555, 74LS76, 74LS47, 7750 display |

---

## Component calculation reference

```
555 Astable frequency:
f = 1.44 / ((R1 + 2*R2) * C)

Duty cycle > 50%:
D = (R1 + R2) / (R1 + 2*R2)

For f ≈ 2Hz with C = 100nF:
R1 + 2*R2 ≈ 7.2 MΩ  →  use variable resistor for fine tuning
```

---

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=444441&height=100&section=footer" width="100%"/>

*Fundamentos de Tecnologia de Computadores · UAH GII · 2025-26*
</div>
