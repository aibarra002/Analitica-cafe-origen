#  Café Origen Analítica 

Motor de procesamiento y analítica de datos transaccionales desarrollado en **Node.js**, diseñado para analizar historiales de ventas, responder preguntas clave de negocio (ingresos, fidelización y tendencias temporales) y optimizar el rendimiento algorítmico mediante estructuras de datos nativas y técnicas de optimización.

---

##  Características Principales

* **Gestión de Datos y Catálogo:** Carga, limpieza y estructuración de transacciones y catálogo de productos.
* **Analítica de Negocio:** Cálculo de ingresos totales, productos más vendidos, métricas de retención/fidelización de clientes y detección de picos de ventas por ventanas de tiempo.
* **Reportes Ejecutivos vía CLI:** Visualización clara y estructurada de indicadores directamente en la consola.
* **Optimización Algorítmica:** Uso estratégico de `Map`, `Set` y algoritmos de **ventana deslizante (*sliding window*)** y **dos punteros (*two-pointers*)** para reducir la complejidad temporal (Notación Big O) entre la versión inicial (`v0.1`) y la versión optimizada (`v1.0`).

---

##  Estructura del Proyecto
``text
cafe-origen-analitica/
├── src/
│   ├── analitica.js          # Lógica principal de análisis y algoritmos optimizados (Map, Set, Sliding Window)
│   ├── catalogo.js           # Gestión y consulta del catálogo de productos
│   ├── datos.js              # Carga, limpieza y normalización de transacciones
│   ├── generador.js          # Generación de datos de prueba para benchmarking
│   ├── medir.js              # Pruebas de rendimiento y medición de tiempos de ejecución
│   └── reporte.js            # Punto de entrada y generación de reportes ejecutivos vía CLI
├── bitacora.md               # Registro de decisiones técnicas, pruebas y evolución
├── README.md                 # Documentación general del proyecto
└── ventas_limpias.json       # Dataset de transacciones procesadas y limpias

Requisitos previos
Node.jsPasos para ejecutar
Clonar el repositorio:

Bash
git clone [https://github.com/aibarra002/Analitica-cafe-origen.git](https://github.com/aibarra002/Analitica-cafe-origen.git)
cd Analitica-cafe-origen
Ejecutar el reporte principal en consola:

Bash
node src/reporte.js
