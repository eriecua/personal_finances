# Controlar gastos para recuperar una compra grande

Este proyecto controla mis gastos mensuales en Power BI.
Power BI es un programa para crear gráficos con datos.
La segunda parte recupera una compra grande bajando gastos.

El orden del proyecto es este.

1. Primero ordeno mis gastos mensuales.
2. Después calculo mi gasto promedio mensual.
3. Luego comparo cada mes contra ese promedio.
4. Esa comparación muestra cuánto falta recuperar.

> Este Power BI no considera ingresos.
> Solo considera gastos.
> No es una deuda bancaria.
> Es dinero devuelto poco a poco a mis ahorros.

## Mapa del proyecto

El proyecto tiene dos partes conectadas.

| Parte | Qué hace | Qué entrega |
|---|---|---|
| Control mensual | Ordena solo gastos | Gasto promedio mensual |
| Recuperación | Compara cada mes contra el promedio | Cuánto falta recuperar |

Amortizar significa recuperar un monto poco a poco.
Aquí recupero el monto bajando gastos.

## Definiciones para evitar confusiones

Estos tres valores cumplen funciones distintas.

| Concepto | Regla | Valor del caso |
|---|---|---:|
| Compra grande | Un solo objeto desde $300 | $1,179.29 |
| Gasto normal | Cada gasto menor de $300 | Variable |
| Gasto promedio mensual | Valor usado para comparar meses | $358.45 |

- Una compra grande es un solo objeto.
- Ese objeto cuesta $300 o más.
- No es la suma de varias compras.
- El gasto promedio mensual es otro valor.
- Ese promedio salió de febrero a septiembre.
- La recuperación usa ese promedio para comparar.

### Números de este caso

Estos valores ya tienen explicación.

| Número | Qué significa | Valor |
|---|---|---:|
| Gasto promedio mensual | Valor para comparar cada mes | $358.45 |
| Compra grande | Monto total por recuperar | $1,179.29 |
| Falta por recuperar | Valor al 9 de diciembre | $1,048.55 |
| Gasto de la meta | Gasto mensual buscado | Cerca de $184 |

![Panel principal](./capturas/panel-principal.png)

Para leer el panel mira tres cosas.

- El gasto del mes muestra lo ya gastado.
- El promedio mensual marca la comparación.
- El valor pendiente muestra cuánto falta recuperar.

## Problema

El problema apareció en dos momentos.

### Primero faltaba control mensual

- No sabía cuánto gastaba cada mes.
- No sabía cuánto podía bajar cada mes.
- Necesitaba un valor mensual confiable.

### Después apareció una compra grande

- Compré una MacBook Air por $1,179.29.
- La compra fue en octubre de 2026.
- No tenía ingresos fijos en ese momento.
- Necesitaba recuperar ese dinero con mis ahorros.

La pregunta fue simple.
¿Cuánto debo bajar mi gasto mensual?
¿En qué mes termino de recuperar la compra?

## Cómo funciona

La solución sigue cuatro pasos.

1. Registro gastos cada mes.
2. Ordeno gastos por categoría.
3. Calculo el gasto promedio mensual.
4. Comparo cada mes contra ese promedio.

El ahorro significa gastar menos que el promedio mensual.
Gastar más que el promedio reduce lo ya recuperado.
Cada dólar no gastado devuelve dinero a mis ahorros.

## Resultados

Octubre atrasó la recuperación.
Noviembre corrigió parte del exceso.
Diciembre empezó con gasto bajo.

| Mes | Gasto normal | Diferencia contra $358.45 | Falta por recuperar |
|---|---:|---:|---:|
| Octubre | $744.89 | -$386.44 | $1,565.73 |
| Noviembre | $176.42 | +$182.03 | $1,383.70 |
| Diciembre* | $23.30 | +$335.15 | $1,048.55 |

\*Corte al 9 de diciembre de 2026.
Diciembre todavía no era un mes cerrado.
Su diferencia era parcial al momento del corte.

### Situación al 9 de diciembre

- Mi tope del mes era $154.04.
- Llevaba $23.30 gastados.
- Me quedaban $130.74 disponibles.
- Todavía faltaban $1,048.55 por recuperar.

### Meta de recuperación

- La meta registrada usa 6 meses.
- Para lograrla debo ahorrar $175 mensuales.
- Eso significa gastar cerca de $184 al mes.

![Panel de amortización](./capturas/dashboard-amortizacion.png)

## Uso mensual

La rutina mensual toma cerca de 5 minutos.

1. Registro los gastos del mes.
2. Actualizo los datos en Power BI.
3. Reviso cuánto dinero me queda.
4. Comparo el cierre contra $358.45.

## Qué aprendí

La lección principal fue cuidar el valor de comparación.

- Sin meses anteriores no existe un valor confiable.
- Sin ese promedio no puedo medir el ahorro.
- Una selección activa puede cambiar un resultado.
- El tipo de campo puede causar un error.
- Una fecha mal comparada puede causar un error.
- El cálculo a mano sirve como prueba final.

## Detalle técnico

El modelo estrella ordena los datos para analizarlos.
La tabla central se llama Finanzas.
Las demás tablas guardan detalles de cada gasto.
DAX es el lenguaje de fórmulas de Power BI.

| Tabla | Qué guarda |
|---|---|
| Finanzas | Cada gasto registrado |
| Calendario | Fechas |
| Categoría | Tipo de gasto |
| Cuenta | Cuenta usada |
| Etiqueta | Marca adicional |

![Modelo de datos](./capturas/modelo-estrella.png)

La explicación técnica completa está en [este documento](./docs/amortizacion-compra-grande.md).

## Archivos

Esta sección lista el contenido público del repositorio.

| Ruta | Contenido |
|---|---|
| `capturas/panel-principal.png` | Panel principal |
| `capturas/modelo-estrella.png` | Estructura de los datos |
| `capturas/dashboard-amortizacion.png` | Panel de amortización |
| `capturas/tabla-amortizacion.png` | Tabla de resultados |
| `capturas/grafico-pendiente.png` | Dinero pendiente por mes |
| `docs/amortizacion-compra-grande.md` | Detalle técnico del cálculo |
| `reportes/informe-global.pdf` | Informe exportado |
| `reportes/informe-septiembre.pdf` | Informe exportado |

## Privacidad

La privacidad manda en este repositorio público.

- Los datos reales no están publicados.
- El archivo de Power BI no está publicado.
- Las imágenes muestran solo resultados necesarios.

## Autor

Soy Erick Moreno.
Soy Ingeniero Industrial.
Trabajo en procesos.
Mi otro frente es el análisis de datos.

- GitHub: [eriecua](https://github.com/eriecua)
- LinkedIn: [Erick Joel Moreno](https://www.linkedin.com/in/erickjoelmoreno)
