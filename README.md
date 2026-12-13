# Controlar gastos para recuperar una compra grande

Este proyecto ordena mis gastos mensuales en Power BI.
Power BI es un programa para crear gráficos con datos.
El panel muestra cuánto falta recuperar de una compra grande.

> Este Power BI no considera ingresos.
> Solo considera gastos.
> No es una deuda bancaria.
> Es dinero devuelto poco a poco a mis ahorros.

## Problema

- No sabía cuánto gastaba cada mes.
- Compré una MacBook Air en octubre de 2026.
- Quería recuperar ese dinero bajando gastos.

## Cómo funciona

1. Registro mis gastos cada mes.
2. Calculo mi gasto promedio mensual.
3. Separo la compra grande del gasto normal.
4. Comparo cada mes contra el promedio.
5. El panel muestra cuánto falta recuperar.

Gastar menos que el promedio suma recuperación.
Gastar más que el promedio resta recuperación.

## Reglas simples

- Compra grande: un solo objeto desde $300.
- No es la suma de varias compras.
- Gasto normal: cada gasto menor de $300.
- Gasto promedio mensual: valor para comparar cada mes.
- Ese promedio salió de febrero a septiembre.

## Ejemplo real

La tabla compara mi promedio, la compra grande y lo que falta recuperar.

| Número | Valor |
|---|---:|
| Gasto promedio mensual (feb - sep) | $358.45 |
| Gastro promedio total | $454 |
| Compra grande por recuperar | $1,179.29 |
| Falta por recuperar | $1,048.55 |

![Panel principal](./capturas/panel-principal.png)

## Hallazgo principal
Educación concentra casi un tercio de mi gasto anual por la compra grande

## Resultado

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

La meta registrada usa 6 meses.
Para lograrla debo ahorrar $175 mensuales.
Eso significa gastar cerca de $184 al mes.

## Qué aprendí

- Sin meses anteriores no existe un valor confiable.
- Una selección activa puede cambiar un resultado.
- El cálculo a mano sirve como prueba final.

## Detalle técnico completo

> **Las fórmulas completas están en [este documento](./docs/amortizacion-compra-grande.md).**
> **El modelado completo también está ahí.**

- Herramienta principal: Power BI.
- Modelo de datos: tablas conectadas alrededor de Finanzas.
- DAX: lenguaje de fórmulas de Power BI.

## Privacidad

- Los datos reales no están publicados.
- El archivo de Power BI no está publicado.

## Autor

Erick Moreno, Ingeniero Industrial.

- GitHub: [eriecua](https://github.com/eriecua)
- LinkedIn: [Erick Joel Moreno](https://www.linkedin.com/in/erickjoelmoreno)
