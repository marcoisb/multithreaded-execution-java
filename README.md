<div align="center">

# Concurrency in Java
**Implementación de patrones de programación concurrente, sincronización de hilos y resolución de problemas clásicos de sistemas operativos.**

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![License](https://img.shields.io/badge/License-GPLv3-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Academic_Portfolio-success?style=for-the-badge)

</div>

---

## Resumen y Objetivos Académicos

Este repositorio recopila las prácticas desarrolladas durante la formación universitaria en el ámbito de **Sistemas Concurrentes y Distribuidos**. El objetivo principal es demostrar el manejo seguro de recursos compartidos, la prevención de condiciones de carrera (*race conditions*) y el diseño de algoritmos libres de interbloqueos (*deadlocks*).

> [!NOTE]
> Todos los programas están implementados utilizando únicamente la API estándar de concurrencia de Java (`java.lang.Thread`, `java.util.concurrent`), sin dependencias externas, para evidenciar el dominio de las primitivas de bajo nivel.

---

## Índice de Programas y Problemas Resueltos

| Proyecto | Problema Clásico / Caso de Uso | Mecanismo de Sincronización | Ruta |
| :--- | :--- | :--- | :--- |
| **Productor-Consumidor** | Gestión de búfer acotado con múltiples escritores y lectores | Monitores (`wait()` / `notifyAll()`) | [`/producer-consumer`](./producer-consumer) |
| **Cena de los Filósofos** | Prevención de *deadlock* e inanición (*starvation*) en asignación de recursos | Semáforos (`Semaphore`) y jerarquía | [`/dining-philosophers`](./dining-philosophers) |
| **Lectores-Escritores** | Acceso concurrente priorizando lectura sin comprometer integridad | `ReentrantReadWriteLock` | [`/readers-writers`](./readers-writers) |
| **Pool de Trabajadores** | Procesamiento paralelo de tareas independientes | `ExecutorService` y `Future` | [`/thread-pool`](./thread-pool) |

---

## Arquitectura y Flujo de Ejecución

Ejemplo del modelo de sincronización implementado en el problema **Productor-Consumidor**:

```mermaid
sequenceDiagram
    participant P as Hilo Productor
    participant B as Búfer Compartido (Monitor)
    participant C as Hilo Consumidor

    P->>B: Adquiere cerrojo (synchronized)
    Note over B: Verifica si capacidad == MAX
    B-->>P: Inserta elemento y llama notifyAll()
    P->>B: Libera cerrojo
    C->>B: Adquiere cerrojo (synchronized)
    B-->>C: Extrae elemento y llama notifyAll()
    C->>B: Libera cerrojo
