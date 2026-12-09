# Finanzas personales en Power BI

Soy Erick Moreno.
Soy Ingeniero Industrial.
Trabajo en procesos.
Mi otro frente es el análisis de datos.

Este es un proyecto completo de finanzas personales.
Power BI es un programa para crear gráficos con datos.

| Parte | Qué hace | Qué entrega |
|---|---|---|
| Control mensual | Ordena solo gastos | Gasto promedio mensual |
| Amortización | Recupera una compra bajando gastos | Dinero pendiente por mes |

> La recuperación usa solo reducción de gastos.
> Este Power BI no considera ingresos.
> No es una deuda bancaria.
> Es dinero devuelto poco a poco a mis ahorros.

![Panel principal](./capturas/panel-principal.png)

## Qué problema resuelve

El problema tenía dos partes.

### Primera parte: control mensual

- No sabía cuánto gastaba cada mes.
- No sabía cuánto podía bajar cada mes.
- Necesitaba una base mensual confiable.

### Segunda parte: compra grande

- Compré una MacBook Air por $1,179.29.
- La compra fue en octubre de 2026.
- No tenía ingresos fijos en ese momento.
- Necesitaba recuperar ese dinero con mis ahorros.

La pregunta fue simple.
¿Cuánto debo bajar mi gasto mensual?
¿En qué mes termino de recuperar la compra?

## Cómo lo resuelve

La solución sigue cuatro pasos.

1. Registro gastos cada mes.
2. Ordeno gastos por categoría.
3. Calculo el gasto promedio mensual.
4. Comparo cada mes contra ese valor.

### Control mensual

- Este Power BI no considera ingresos.
- Los gastos se ordenan por mes.
- La categoría da otra vista de los gastos.
- El ahorro significa gastar menos que el promedio mensual.

### Datos ordenados

El modelo estrella ordena los datos para analizarlos.
Ese modelo tiene una tabla central de movimientos.
Esa tabla se conecta con tablas de detalle.

| Tabla | Qué guarda |
|---|---|
| Movimientos | Cada gasto registrado |
| Fecha | Día, mes, año |
| Categoría | Tipo de gasto |
| Cuenta | Cuenta usada |
| Etiqueta | Marca adicional |

![Modelo de datos](./capturas/modelo-estrella.png)

### Amortización

Amortizar significa recuperar un monto poco a poco.
Aquí recupero el monto bajando gastos.
DAX es el lenguaje de fórmulas de Power BI.
Una medida es un cálculo que cambia con los filtros.

- Una compra grande es un solo objeto.
- Ese objeto cuesta $300 o más.
- No es la suma de varias compras.
- Un gasto normal cuesta menos de $300.
- El gasto promedio mensual es otro valor.
- Ese promedio salió de febrero a septiembre.
- El promedio fue $358.45 al mes.
- La amortización usa ese promedio como base.
- Gastar menos que el promedio suma ahorro.
- Gastar más que el promedio resta ahorro.

## Qué resultado da

El control mensual creó la base del cálculo.
Esa base fue el gasto promedio mensual de $358.45.
La amortización usa ese promedio cada mes.

El panel responde cuatro preguntas.

- ¿Cuánto falta por recuperar?
- ¿Cuánto puedo gastar este mes?
- ¿Cuánto ya gasté?
- ¿Cuánto dinero me queda?

| Mes | Lectura | Gasto normal | Efecto en el ahorro |
|---|---|---:|---:|
| Octubre | Mes difícil | $744.89 | -$386.44 |
| Noviembre | Mes de corrección | $176.42 | +$182.03 |
| Diciembre* | Inicio con calma | $23.30 | +$335.15 |

\*Corte al 9 de diciembre de 2026.

### Situación al 9 de diciembre

- Mi tope del mes era $154.04.
- Llevaba $23.30 gastados.
- Me quedaban $130.74 disponibles.
- Todavía faltaban $1,048.55 por recuperar.

### Meta de recuperación

- La meta es terminar en 6 meses.
- Para lograrlo debo ahorrar $175 mensuales.
- Eso significa gastar cerca de $184 al mes.

![Panel de amortización](./capturas/dashboard-amortizacion.png)

La explicación completa está en [este documento](./docs/amortizacion-compra-grande.md).

## Qué aprendí

La lección principal fue cuidar la base mensual.

- Sin meses anteriores no existe una base confiable.
- Sin ese promedio no puedo medir el ahorro.
- El filtro activo puede cambiar un resultado.
- El tipo de campo puede causar un error.
- Una fecha mal comparada puede causar un error.
- El cálculo a mano sirve como prueba final.

## Archivos

Esta sección lista el contenido público del repositorio.

| Ruta | Contenido |
|---|---|
| `capturas/panel-principal.png` | Panel principal |
| `capturas/modelo-estrella.png` | Estructura de los datos |
| `capturas/dashboard-amortizacion.png` | Panel de amortización |
| `capturas/tabla-amortizacion.png` | Tabla de resultados |
| `capturas/grafico-pendiente.png` | Dinero pendiente por mes |
| `docs/amortizacion-compra-grande.md` | Explicación completa del caso |
| `reportes/informe-global.pdf` | Informe exportado |
| `reportes/informe-septiembre.pdf` | Informe exportado |

## Privacidad

La privacidad manda en este repositorio público.

- Los datos reales no están publicados.
- El archivo de Power BI no está publicado.
- Las imágenes muestran solo resultados necesarios.

## Contacto

- GitHub: [eriecua](https://github.com/eriecua)
- LinkedIn: [Erick Joel Moreno](https://www.linkedin.com/in/erickjoelmoreno)
