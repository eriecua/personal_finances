# Personal Finances — Power BI Dashboard (Data Analyst Portfolio)

[![Power BI](https://img.shields.io/badge/Power%20BI-Data%20Visualization-brightgreen)](https://powerbi.microsoft.com/) [![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-blue)](#) [![Data Model](https://img.shields.io/badge/Model-Estrella-orange)](#) [![Report Exports](https://img.shields.io/badge/Exports-PDF-lightgrey)](#)


## Introducción (impacto)
Soy Data Analyst; este repositorio contiene un tablero de Power BI construido para analizar finanzas personales mediante un modelado en estrella y medidas DAX. El objetivo principal es transformar datos financieros en insights accionables: identificar tendencias de gasto, medir ahorro, y priorizar decisiones financieras. Estas visualizaciones están pensadas para compartir en LinkedIn como ejemplo de trabajo profesional en BI y análisis de datos.

> Insight clave: un buen tablero combina modelado consistente (modelo estrella), medidas DAX robustas y storytelling visual para que las decisiones se tomen en minutos, no horas.


## Métricas rápidas del proyecto
- Capturas incluidas: 2 (tablero + modelo de datos)
- Informes exportados (PDF): 2 (Global.pdf, september.pdf)
- Enfoque: modelado dimensional, medidas DAX, time-intelligence y visualizaciones orientadas al usuario


## Capturas (usa estas imágenes en LinkedIn)

Vista principal del tablero

![Vista del tablero](./Analisis%20Financiero.png)

Modelo de datos (estrella)

![Modelo de datos (estrella)](./Modelo%20estrella.png)

> Nota: las imágenes están incluidas en este repositorio para que puedas descargarlas y anexarlas a tu post en LinkedIn. Utiliza la primera como imagen principal y la del modelo como imagen secundaria para mostrar tu enfoque técnico.


## Qué muestra el tablero — Resumen para reclutadores
- Seguimiento de ingresos y gastos por categoría y periodo
- Medidas principales (ejemplos implementados): Total Ingresos, Total Gastos, Ahorro Neto, Tasa de Ahorro (%), Variación mensual, Acumulado YTD
- Time intelligence: comparaciones mes a mes y año contra año
- Filtros interactivos: fecha, categorías, subcategorías y vistas por periodo
- Visualizaciones pensadas para storytelling: KPI cards, series temporales, barras apiladas y tablas resumen


## Caso de uso: amortización de una compra grande
¿En cuánto tiempo recupero una compra de $1,179 sin ingresos, solo reduciendo mi gasto mensual? Las medidas DAX:
- separan compras grandes (≥ $300) de gastos normales
- calculan el gasto base antes de la compra ($358.45/mes)
- acumulan el ahorro mes a mes y muestran cuánto falta por recuperar
- calculan el tope de gasto de cada mes (punto de equilibrio)

Incluye cálculos a mano, resultados y errores corregidos durante el desarrollo.

![Dashboard de amortización](./capturas/dashboard-amortizacion.png)

Tarjetas del mes en curso: **gasto máximo**, **gastado** y **lo que queda**, que se actualizan solas con `TODAY()`.

👉 [Ver documentación completa](./docs/amortizacion-compra-grande.md)


## Estructura técnica
- Modelo: Estrella (tablas de hechos y dimensiones)
- Medidas: DAX centradas en agregaciones, porcentajes y cálculos acumulados (YTD)
- Exportes: PDF del informe para compartir o archivar (Global.pdf, september.pdf)


## Badges y skills
- Power BI — modelado & report design
- DAX — medidas y time-intelligence
- Data Modeling — modelo estrella
- Data Viz — storytelling y diseño orientado a insights


## Texto listo para LinkedIn (español)
"Comparto un tablero de Power BI diseñado para analizar mis finanzas personales utilizando un modelo en estrella y medidas DAX. El dashboard permite visualizar ingresos, gastos y ahorro, detectar tendencias y priorizar acciones financieras. Técnicas aplicadas: modelado dimensional, DAX (KPIs y time intelligence) y diseño de visualizaciones para storytelling. Si quieres ver el informe o hablar sobre creación de dashboards, contáctame. #PowerBI #DAX #DataViz #DataAnalysis"

Texto listo para LinkedIn (inglés)
"Sharing a personal Power BI dashboard built with a star schema and DAX measures to analyze personal finances. The dashboard enables visualization of income, expenses, and savings, highlights trends and helps prioritize financial actions. Techniques used: dimensional modeling, DAX (KPIs & time intelligence), and storytelling-focused visual design. DM me to see the report or collaborate. #PowerBI #DAX #DataViz #DataAnalysis"


## Recomendaciones para publicar las imágenes en LinkedIn
- Tamaño recomendado para banner/preview: 1200×627 px para máxima visibilidad.
- Publicación sugerida: una línea de impacto + 1–2 bullets con resultados + 1 captura como imagen principal + 1 imagen del modelo como imagen secundaria.
- Añade hashtags relevantes: #PowerBI #DataAnalysis #BusinessIntelligence #DAX #DataViz
- Incluye CTA: "Contáctame para replicar este tablero para tu negocio"


## Archivos en el repositorio
- Analisis Financiero.png — captura del tablero
- Modelo estrella.png — diagrama del modelo de datos
- Global.pdf — export del informe
- september.pdf — export del informe
- docs/amortizacion-compra-grande.md — caso de uso de amortización con medidas DAX explicadas
- capturas/ — imágenes del dashboard, la tabla y el gráfico de amortización

> El archivo PBIX y los datos fuente no se incluyen en este repositorio público por privacidad. La documentación y las capturas muestran el modelo, las medidas DAX y los resultados del caso.


## Siguientes pasos (opcional)
Puedo ayudarte a:
- Crear una versión en inglés más orientada a hiring managers
- Generar un banner optimizado para LinkedIn (1200×627 px)
- Resumir las medidas DAX en un documento técnico para incluir en tu portafolio


## Contacto
- GitHub: https://github.com/eriecua
- LinkedIn: www.linkedin.com/in/erickjoelmoreno


## Licencia
Uso de ejemplo y demostración — libre para visualización y comentarios.
