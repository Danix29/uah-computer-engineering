![UAH Computer Engineering Coursework & Labs Hub](docs/hero-banner.png)

<div align="center">

[![University](https://img.shields.io/badge/University-UAH-FF2A2A?style=flat-square)](https://www.uah.es/)
[![Degree](https://img.shields.io/badge/Degree-Computer_Engineering_(240_ECTS)-161616?style=flat-square)](https://github.com/Danix29)
![Code Repos](https://img.shields.io/badge/Code_Repos-8-1D9E75?style=flat-square)
![Subject Guides](https://img.shields.io/badge/Subject_Guides-22-FF2A2A?style=flat-square)
![PQC Extensions](https://img.shields.io/badge/PQC_Lab_Extensions-4-0284C7?style=flat-square)
![Years](https://img.shields.io/badge/Years-2024%E2%80%932028-161616?style=flat-square)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)

</div>

---

## About

Centralized hub for the **B.S. in Computer Engineering** (*Grado en Ingeniería Informática*, 240 ECTS) at **Universidad de Alcalá (2024–2028)**.

- Subjects with **substantial code, executed benchmarks, visual captures, CI pipelines, or lab deliverables** keep their own dedicated public repository below.
- Theoretical subjects, syllabi, and 2026–27 coursework guides are **consolidated here by academic year** to keep the profile organized and easy to browse.

---

## Repositories with Code & Lab Deliverables

| Subject | Repository | Main Stack & CI | Highlights |
|---|---|---|---|
| **Advanced Programming** | [programacion-avanzada](https://github.com/Danix29/programacion-avanzada) | `Java 21` · `RMI` · `Swing` · `JDK 24 PQC` | Live *Batalla de Hawkins* Swing/RMI simulation (`CyclicBarrier`, `Semaphore`, `ReentrantReadWriteLock`, captures & log) + `pqc-jdk24-demo` (ML-KEM-768 / ML-DSA-65, 42 JUnit tests) |
| **Algorithms & Complexity** | [algoritmia](https://github.com/Danix29/algoritmia) | `Python` · `PQC NTT` [![CI](https://github.com/Danix29/algoritmia/actions/workflows/ci.yml/badge.svg)](https://github.com/Danix29/algoritmia/actions/workflows/ci.yml) | Dual-constraint 0/1 Knapsack (DP), TSP Branch & Bound (up to **−72.1%** nodes), Floyd-Warshall, campus route visuals & `pqc_ntt_lab` (**8.5×** NTT speedup, 31 tests) |
| **Databases** | [bases-datos](https://github.com/Danix29/bases-datos) | `PostgreSQL` · `PL/pgSQL` · `Python` | Formula 1 relational DB (**638,980 verified records** across 9 tables), two-phase ETL, JSONB audit triggers, 4 RBAC roles & transactional `psycopg2` client |
| **Advanced Databases** | [bases-datos-avanzadas](https://github.com/Danix29/bases-datos-avanzadas) | `PostgreSQL` · `Python` · `SQL` | Physical storage internals on 30M rows (`PL1Final.sql`, B-Tree vs Hash, `HASH(20)` / `LIST(86)` partitioning, `pg_statio`) & 40.3M-row normalized music CSV generator (`CSVMusicos.py`) |
| **Operating Systems** | [sistemas-operativos](https://github.com/Danix29/sistemas-operativos) | `C` · `POSIX` · `pthreads` [![CI](https://github.com/Danix29/sistemas-operativos/actions/workflows/ci.yml/badge.svg)](https://github.com/Danix29/sistemas-operativos/actions/workflows/ci.yml) | Custom UNIX minishell, mutex-synchronized race sim & `lab-pqc-constant-time` (`dudect` KyberSlash timing checks & ML-KEM-768 pthread scaling) |
| **Software Engineering** | [ingenieria-software](https://github.com/Danix29/ingenieria-software) | `Java 21` · `Maven` · `UML` · `JUnit 5` [![CI](https://github.com/Danix29/ingenieria-software/actions/workflows/ci.yml/badge.svg)](https://github.com/Danix29/ingenieria-software/actions/workflows/ci.yml) | 7 Draw.io UML models (IEEE 830 SRS, deployment & sequence flows) & `AgendaDigital` (**35/35** JUnit 5 tests passing in CI) |
| **Computer Networks II** | [arquitectura-redes-2](https://github.com/Danix29/arquitectura-redes-2) | `Cisco IOS` · `Packet Tracer` · `PQC` | 5-router Cisco 2620XM OSPF Area 0 lab (SPF, failover, ECMP, non-preemptive DR/BDR) & `docs/pqc-network-impact.md` (RFC 10024 / 9370 / 6928) |
| **Language Processors** | [procesadores-lenguaje](https://github.com/Danix29/procesadores-lenguaje) | `ANTLR 4` · `Python` · `Java` · `C` | Dual-track C− subset compiler (→ RISC-V) & battle-log DSL processor (group repos kept private during grading) |

---

## Consolidated Subject Guides

### Year 3 · 2026–2027 (Active)

| Subject | Guide | Focus |
|---------|-------|-------|
| Artificial Intelligence | [inteligencia-artificial](year-3-2026-27/inteligencia-artificial/) | Search, heuristics, ML fundamentals, neural networks |
| Advanced Software Engineering | [ingenieria-software-avanzada](year-3-2026-27/ingenieria-software-avanzada/) | Design patterns, SOLID, architecture, quality metrics |
| Advanced Operating Systems | [sistemas-operativos-avanzados](year-3-2026-27/sistemas-operativos-avanzados/) | Virtual memory, scheduling, I/O, journaling |
| Project Management | [gestion-proyectos](year-3-2026-27/gestion-proyectos/) | PMBOK, agile, PERT/CPM, EVM, risk management |
| Enterprise Information Systems | [sistemas-empresariales](year-3-2026-27/sistemas-empresariales/) | ERP, CRM, SCM, SOA, COBIT/ITIL |
| Knowledge & Automated Reasoning | [conocimiento-razonamiento-automatizado](year-3-2026-27/conocimiento-razonamiento-automatizado/) | Logic, resolution, Prolog, ontologies |
| Automated Planning | [planificacion-automatica](year-3-2026-27/planificacion-automatica/) | STRIPS/PDDL, heuristics, HTN planning |
| Advanced Programming Paradigms | [paradigmas-avanzados-programacion](year-3-2026-27/paradigmas-avanzados-programacion/) | Functional, logic & declarative programming |
| External Internship (12 ECTS) | [practicas-externas](year-3-2026-27/practicas-externas/) | Supervised industry placement & defence |

### Year 2 · 2025–2026

| Subject | Guide | Focus |
|---------|-------|-------|
| Computer Networks I | [arquitectura-redes-1](year-2-2025-26/arquitectura-redes-1/) | TCP/IP, subnetting, routing, switching, Cisco IOS |
| Data Structures | [estructuras-datos](year-2-2025-26/estructuras-datos/) | Linked lists, queues, stacks, trees, C memory management |
| Computer Technology Fundamentals | [fundamentos-tecnologia-computadores](year-2-2025-26/fundamentos-tecnologia-computadores/) | Sequential & combinational logic, counters, timers |
| Advanced Mathematics | [matematicas-avanzadas](year-2-2025-26/matematicas-avanzadas/) | Advanced calculus, linear algebra, numerical methods |

### Year 1 · 2024–2025

| Subject | Guide | Focus |
|---------|-------|-------|
| Programming | [programacion](year-1-2024-25/programacion/) | OOP, inheritance, polymorphism, collections, I/O |
| Programming Fundamentals | [fundamentos-programacion](year-1-2024-25/fundamentos-programacion/) | Control flow, functions, recursion, intro to programming |
| Computer Structure & Organisation | [estructura-organizacion-computadores](year-1-2024-25/estructura-organizacion-computadores/) | ISA, datapath, assembly, cache & memory hierarchy |
| Discrete Structures | [estructuras-discretas](year-1-2024-25/estructuras-discretas/) | Logic, sets, combinatorics, graph theory, automata |
| Mathematical Foundations | [fundamentos-matematicos](year-1-2024-25/fundamentos-matematicos/) | Calculus, linear algebra, matrices, eigenvalues |
| Statistics | [estadistica](year-1-2024-25/estadistica/) | Probability, distributions, hypothesis testing, regression |
| Physics | [fisica](year-1-2024-25/fisica/) | Classical mechanics, electromagnetism, waves & optics |
| Business Fundamentals | [fundamentos-empresa](year-1-2024-25/fundamentos-empresa/) | Management, accounting basics, business models |
| Research Methods | [biblioteca-ingenierias](year-1-2024-25/biblioteca-ingenierias/) | Scientific databases, citations, technical documentation |

---

## License

Licensed under the [MIT License](LICENSE).
