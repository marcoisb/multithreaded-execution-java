# 🎡 Smart Amusement Park Simulator (`multithreaded-execution-java`)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Concurrency](https://img.shields.io/badge/Concurrency-Multithreading-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Interface--Segregated-success?style=for-the-badge)

Simulador concurrente de un parque de atracciones automatizado desarrollado en Java. El sistema modela el comportamiento de múltiples agentes activos (clientes, controladores y supervisores) interactuando en tiempo real con recursos compartidos de capacidad limitada, garantizando la seguridad entre hilos (*thread-safety*), la ausencia de interbloqueos (*deadlocks*) y la integridad de los datos.

---

## 🎯 Problema de Ingeniería Resuelto

En sistemas distribuidos y de tiempo real, múltiples procesos compiten simultáneamente por recursos finitos (aforos, plazas, turnos). Este proyecto resuelve la sincronización compleja entre hilos mediante:

* **Segregación estricta de responsabilidades (ISP):** Los hilos activos (agentes) tienen prohibido gestionar la concurrencia directamente; toda la sincronización está encapsulada dentro de los elementos estructurales mediante interfaces específicas (`Uso`, `Control` y `Supervisión`).
* **Gestión de capacidad y barreras de estado:** Implementación de políticas de acceso con límite de espera (*bounded waiting* / abandono de cola si hay $\ge 3$ usuarios esperando en atracciones de habilidad) y sincronización por fases (subida, viaje con *timeout* o lleno completo, y bajada excluyente en atracciones de viaje).
* **Consistencia de datos sin condiciones de carrera:** Control atómico del saldo de tiques en pulseras inteligentes y telemetría en tiempo real para el agente supervisor.

---

## 🏗️ Arquitectura del Sistema

El proyecto está estructurado en 5 paquetes desacoplados bajo principios de Diseño Orientado a Objetos:

```text
parque/
├── SimuladorParque.java        # Punto de entrada: instanciación, ciclo de vida y join() de hilos
├── acceso/                     # Control de aforo máximo y tornos de entrada/salida
├── pulseras/                   # Gestión thread-safe de pulseras RFID y saldo de tiques
├── atracciones/                # Lógica de negocio y sincronización de atracciones (Viaje y Concurso)
└── agentes/                    # Hilos autónomos: Cliente, ControladorSillasVoladoras y Supervisor
```

### Flujo de Concurrencia e Interfaces

```mermaid
graph TD
    subgraph Agentes [Hilos Activos]
        C[Cliente Thread]
        CTRL[Controlador Thread]
        SUP[Supervisor Thread]
    end

    subgraph Estructuras [Recursos Compartidos Thread-Safe]
        ACC[ControlDeAcceso]
        PUL[GestorPulseras]
        SIL[SillasVoladoras]
        CAN[TiroACanasta]
    end

    C -->|UsoAcceso| ACC
    C -->|UsoPulseras| PUL
    C -->|UsoAtraccion| SIL
    C -->|UsoAtraccion| CAN

    CTRL -->|ControlViajes| SIL
    SIL -->|ControlPulseras| PUL
    CAN -->|ControlPulseras| PUL

    SUP -->|SupervisionAcceso| ACC
    SUP -->|SupervisionPulseras| PUL
    SUP -->|SupervisionViajes| SIL
    SUP -->|SupervisionConcurso| CAN
```

---

## 🛠️ Stack Técnico y Conceptos Aplicados

* **Lenguaje:** Java (JDK 8+)
* **Primitivas de Concurrencia:** `ReentrantLock`, `Condition`, `Semaphore`, monitores (`synchronized`, `wait()`, `notifyAll()`) y colecciones concurrentes.
* **Patrones de Diseño:** *Interface Segregation Principle (ISP)*, *Monitor Object*, *Producer-Consumer* y *Barrier Synchronization*.
* **Telemetría y Monitorización:** Hilo supervisor periódico que audita aforo, recaudación de tiques, premios otorgados y ciclos de operación sin bloquear la ejecución de los clientes.

---

## 🚀 Cómo Ejecutar la Simulación

### Requisitos previos
* Java Development Kit (JDK) 8 o superior instalado.

### Compilación y ejecución desde terminal

1. **Clonar el repositorio:**
   ```bash
   git clone https://github.com/tu-usuario/multithreaded-execution-java.git
   cd multithreaded-execution-java
   ```

2. **Compilar el código fuente (UTF-8):**
   ```bash
   mkdir -p bin
   javac -encoding UTF-8 -d bin src/parque/*.java src/parque/*/*.java
   ```

3. **Ejecutar el simulador con parámetros personalizados:**
   ```bash
   java -cp bin parque.SimuladorParque <num_clientes> <max_tiques> <aforo_max> <num_canastas> <num_sillas>
   ```

   **Ejemplo de ejecución (50 clientes, máx. 5 tiques/pulsera, aforo de 15, 3 canastas, 6 sillas):**
   ```bash
   java -cp bin parque.SimuladorParque 50 5 15 3 6
   ```

---

## 📊 Ejemplo de Salida (Telemetría del Supervisor)

```text
[SUPERVISOR] Estado del Parque:
  - Pulseras expedidas: 50 | Tiques totales vendidos: 164
  - Aforo actual: 15/15 | Clientes que han salido: 12
  - Tiro a Canasta -> Jugando: 3 | Recaudados: 28 | Regalados: 4
  - Sillas Voladoras -> Subidos: 6 | Viajes realizados: 5 | Recaudados: 30
```

---

## 📈 Posibles Mejoras Futuras (Roadmap)
* [ ] Migrar la creación manual de hilos `Cliente` a un `ExecutorService` (`ThreadPoolExecutor`) para optimizar la gestión de memoria ante miles de usuarios concurrentes.
* [ ] Exponer las métricas del `Supervisor` mediante una API REST ligera o formato JSON para su integración con Prometheus/Grafana.
* [ ] Añadir pruebas unitarias de estrés concurrente con JUnit 5 y `CountDownLatch`.
