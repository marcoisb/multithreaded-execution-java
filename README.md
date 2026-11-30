# 🎢 Smart Amusement Park Simulator (Java Concurrency)

Simulador multihilo en Java que modela la operación concurrente y automatizada de un parque de atracciones inteligente. El proyecto resuelve problemas clásicos y avanzados de sincronización, exclusión mutua, gestión de aforo y prevención de condiciones de carrera sin utilizar espera activa (*busy-waiting*).

## 🏗️ Arquitectura y Diseño

El sistema sigue un patrón de diseño orientado a objetos con **separación estricta entre activos y pasivos**, garantizando el encapsulamiento de la concurrencia:

* **Elementos Estructurales (Recursos Compartidos / *Thread-Safe*):** Encapsulan toda la lógica de sincronización (`ReentrantLock`, `Condition`, `Semaphore`, colecciones concurrentes). Exponen vistas limitadas mediante interfaces específicas según el rol del invocador.
* **Agentes Activos (`Runnable` / Hilos):** Representan entidades autónomas (`Cliente`, `Controlador`, `Supervisor`). **Ningún agente contiene primitivas de sincronización directa**; interactúan exclusivamente a través de las interfaces de uso, control o supervisión.

### 📦 Estructura de Paquetes
* `parque`: Punto de entrada (`SimuladorParque`) que instancia recursos, lanza hilos y coordina el ciclo de vida de la simulación.
* `parque.acceso`: Control de aforo máximo del recinto (`ControlDeAcceso`) mediante interfaces `UsoAcceso` y `SupervisiónAcceso`.
* `parque.pulseras`: Gestión transaccional de saldo de tiques por usuario (`GestorPulseras`, `Pulsera`).
* `parque.atracciones`: Implementación de recursos con distintas políticas de sincronización:
  * **Tipo Concurso (`TiroACanasta`):** Acceso concurrente limitado por número de puestos/canastas disponibles.
  * **Tipo Viaje (`SillasVoladoras`):** Sincronización por lotes (*batching*), barreras de acceso, temporizadores de salida y control de flujo entre pasajeros que suben y bajan.
* `parque.agentes`: Lógica de comportamiento de `Cliente`, `ControladorSillasVoladoras` y `Supervisor`.

## ⚙️ Retos de Concurrencia Resueltos

1. **Control de Aforo y Recursos Limitados:** Uso de semáforos y bloqueos condicionales para gestionar tanto la capacidad global del parque como los puestos individuales en atracciones de tipo concurso.
2. **Sincronización por Lotes y Barreras (Sillas Voladoras):** Coordinación entre el hilo controlador de la atracción y múltiples hilos cliente para asegurar que:
   * Nadie suba mientras la atracción está en movimiento o descargando pasajeros.
   * El viaje arranque cuando se llena el aforo **o** tras expirar un *timeout* desde el último embarque (evitando inanición de clientes cuando hay poca afluencia).
3. **Monitorización sin Bloqueo de Operaciones:** El hilo `Supervisor` consulta métricas en tiempo real (aforo, recaudación, premios otorgados, viajes completados) sin detener el flujo operativo de los clientes.
4. **Cierre Ordenado (*Graceful Shutdown*):** Finalización coordinada de los hilos controladores y supervisores una vez que todos los clientes han agotado sus tiques y abandonado el recinto.

## 🚀 Ejecución

El simulador recibe 5 parámetros de configuración por línea de comandos:

```bash
javac -encoding UTF-8 -d bin src/parque/**/*.java
java -cp bin parque.SimuladorParque <num_clientes> <max_tiques_pulsera> <aforo_parque> <num_canastas> <num_sillas>
