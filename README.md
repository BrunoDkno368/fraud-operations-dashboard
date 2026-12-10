# 🛡️ Fraud Operations: Alert Management & Case Investigation

**Un proyecto de Data Analytics end-to-end que simula el día a día de un equipo de prevención de fraude, desde la generación de reglas hasta la gestión operativa y visualización en Power BI.**

---

## 📌 1. El Problema de Negocio (¿Por qué este proyecto?)
Los equipos de Fraude y Riesgo no solo necesitan *detectar* fraude, sino también **administrar el trabajo de investigación**. Si las reglas de detección generan miles de alertas por día, el equipo colapsa. 

La pregunta central de este proyecto es: 
> *"¿Cómo puede un equipo de prevención de fraude priorizar transacciones sospechosas y administrar sus investigaciones sin saturar su capacidad operativa?"*

**El objetivo:** Construir un sistema que procese +590.000 transacciones reales, genere alertas basadas en reglas lógicas y simule la capacidad de 3 analistas para demostrar el impacto del volumen y el backlog.

---

## 🛠️ 2. Stack Tecnológico y Arquitectura
*   **Python (Pandas / NumPy):** Ingesta de datos, reglas de negocio, optimización de umbrales y simulación del flujo de trabajo diario (FIFO).
*   **Power BI (DAX / Modelado):** Construcción de un modelo relacional, medidas operativas y un dashboard interactivo de 3 páginas.
*   **Git / GitHub:** Control de versiones y publicación del portafolio.

### 📐 Lógica de la Simulación (Detrás de escena)
Para que los datos sean realistas, se aplicó la siguiente lógica en Python:
1.  **Definición de Reglas:** R1 (Importe ≥ 500) y R2 (Importe < 10).
2.  **Filtro Operativo:** Solo las transacciones que caen en R1 o R2 se convierten en "Alertas".
3.  **Capacidad:** 3 analistas × 20 casos/día = **60 casos diarios**.
4.  **SLA (Acuerdo de Nivel de Servicio):** P1 debe resolverse en ≤ 1 día; P2 en ≤ 3 días.
5.  **Algoritmo de Cola:** Se usa una cola *First-In-First-Out* (FIFO). Las alertas P1 se procesan antes que las P2. Si la cola supera los 60 casos diarios, la alerta pasa al "Backlog" (pendiente para el día siguiente).

---

## 📊 3. El Dashboard y sus Filtros Interactivos (Guía de uso)

El reporte está diseñado para que cualquier líder de operaciones pueda "jugar" con los datos y ver el impacto en tiempo real. Los **Slicers (filtros)** que vas a encontrar son:

### 🔘 Filtros Principales (Slicers)
*   **`Estado` (Pendiente / Resuelto):** 
    *   *Qué hace:* Permite ver la "foto actual" (solo pendientes) o el "histórico" (solo resueltos).
    *   *Impacto:* Si seleccionás "Pendiente", las tarjetas de Tiempo Medio y SLA se vacían (porque aún no se resolvieron), pero el gráfico de Backlog muestra la gravedad del cuello de botella.
*   **`Prioridad` (P1 / P2):** 
    *   *Qué hace:* Aísla las alertas de alto riesgo (P1 - importes altos) de las de bajo riesgo (P2).
    *   *Impacto:* Al filtrar solo P1, vas a ver que el volumen sigue siendo enorme, demostrando que el equipo no da abasto incluso con las alertas más críticas.
*   **`Analista` (Analista_1, 2, 3):** 
    *   *Qué hace:* Filtra las métricas para un solo empleado.
    *   *Impacto:* Demuestra que el round-robin repartió el trabajo equitativamente, pero el SLA sigue siendo igual de malo para los tres.
*   **`Rango de Importe` (Solo en Página 2):** 
    *   *Qué hace:* Filtra el gráfico de impacto económico.
    *   *Impacto:* Si elegís "0-10", verás una tasa de fraude altísima, pero una línea de dinero defraudado casi nula.

### 📑 Estructura del Reporte (3 Páginas)
1.  **Resumen Ejecutivo:** Foto general del equipo. KPIs principales, evolución del backlog y volumen por regla.
2.  **Análisis de Importes:** Cruce visual entre la frecuencia del fraude (columnas) y el impacto económico real (línea). 
3.  **Rendimiento del Equipo:** Análisis de carga por analista y demostración de que el SLA (1.10%) y la priorización están rotos.

---

## 💡 4. Principales Hallazgos (Insights para el Negocio)

### 🔴 1. El Backlog es Insostenible
Con las reglas actuales, se generan **31.119 alertas**, pero el equipo solo tiene capacidad para resolver **10.920**. Esto deja un backlog del **64%** (20.199 alertas sin tocar). El cuello de botella no son los analistas, sino la calibración de las reglas.

### 🟡 2. Desconexión entre Frecuencia e Impacto Económico
*   El rango de **0 a 10** tiene la tasa de fraude más alta (**8.33%**), pero apenas representa el **0.13%** del dinero defraudado.
*   Las transacciones superiores a **200** concentran el **65.7%** del impacto económico.
*   *Conclusión:* Es ineficiente investigar operaciones de bajo monto; el foco y los recursos deben estar en los montos altos.

### 🔴 3. La Priorización es un "Saludo a la Bandera"
El tiempo medio de resolución es de **54.9 días**. Tanto las alertas de prioridad alta (P1) como las de prioridad baja (P2) tardan exactamente lo mismo. El volumen de trabajo es tan abrumador que el sistema de prioridades colapsa. El **98.9%** de los casos se resuelve fuera del SLA acordado.

---

## 📁 5. Estructura del Repositorio

```text
fraud-operations-dashboard/
│
├── data/
│   ├── raw/                 # Datasets originales de Kaggle (No subidos por límite de peso)
│   └── processed/           # CSVs simulados (alertas_simuladas, backlog_diario, resumen_importes)
│
├── notebooks/
│   └── 01_fraud_operations.ipynb  # EDA, reglas y simulación en Python
│
├── power bi/
│   └── dashboard_fraud_ops.pbix   # Archivo del Dashboard (3 páginas)
│
├── .gitignore
└── README.md
