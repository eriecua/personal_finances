# Caso de uso: ¿En cuánto tiempo recupero una compra grande sin ingresos?

## El problema
En octubre de 2026 compré una MacBook Air por **$1,179.29** (flete incluido). No tengo ingresos fijos: vivo de mis ahorros. La pregunta era:

> ¿Cuánto debo reducir mi gasto mensual para "devolverle" a mis ahorros el costo de la compra, y en qué mes termino?

La idea: la compra se recupera **gastando menos de lo normal**. Cada dólar que no gasto respecto a mi gasto habitual es un dólar que "pago" de la compra.

---

## Lógica del cálculo

| Concepto | Definición |
|---|---|
| Compra grande | Cualquier gasto **≥ $300** (no cabe en el presupuesto de un mes) |
| Promedio Base | Gasto normal mensual promedio **antes** de la compra |
| Ahorro del mes | Promedio Base − Gasto normal del mes |
| Ahorro Acumulado | Suma del ahorro desde el mes de la compra |
| Pendiente | Deuda − Ahorro Acumulado (nunca menor que 0) |

---

## Modelo
Modelo estrella: tabla de hechos **Finanzas** relacionada con las dimensiones **Calendario**, **Categoría**, **Cuenta** y **Etiqueta**.

Columnas calculadas nuevas:

```DAX
-- Finanzas: etiqueta cada gasto
Tipo de compra = IF(Finanzas[Gastos] >= 300, "Compra Grande", "Compra Normal")

-- Calendario: primer día del mes, para agrupar y comparar meses
MesFecha = DATE(YEAR(Calendario[Fecha]), MONTH(Calendario[Fecha]), 1)
```

---

## Medidas DAX

### Gasto Normal
```DAX
Gasto Normal =
CALCULATE([Gastos total], Finanzas[Tipo de compra] = "Compra Normal")
```
Suma solo los gastos normales y deja fuera la compra grande.

### Promedio Base
```DAX
Promedio Base =
VAR FechaCompra =
    CALCULATE(MIN(Finanzas[Fecha]),
      Finanzas[Tipo de compra] = "Compra Grande", REMOVEFILTERS())
VAR MesCompra = DATE(YEAR(FechaCompra), MONTH(FechaCompra), 1)
RETURN
CALCULATE(
    AVERAGEX(
        FILTER(ALL(Calendario[MesFecha]), Calendario[MesFecha] < MesCompra),
        [Gasto Normal]
    ),
    REMOVEFILTERS()
)
```
1. Encuentra la fecha de la compra grande (15/10 → mes 01/10).
2. Toma los meses anteriores (feb–sep).
3. Calcula el gasto normal de cada mes y los promedia.

Cálculo a mano: (158.18 + 261.89 + 560.63 + 454.68 + 423.59 + 443.41 + 226.00 + 339.24) ÷ 8 = **358.45**

### Ahorro
```DAX
Ahorro =
IF(ISBLANK([Gasto Normal]), BLANK(), [Promedio Base] - [Gasto Normal])
```

### Ahorro Acumulado
```DAX
Ahorro Acumulado =
VAR MesActual = MAX(Calendario[MesFecha])
VAR FechaCompra =
    CALCULATE(MIN(Finanzas[Fecha]),
      Finanzas[Tipo de compra] = "Compra Grande", REMOVEFILTERS())
VAR MesCompra = DATE(YEAR(FechaCompra), MONTH(FechaCompra), 1)
RETURN
IF(MesActual < MesCompra, BLANK(),
  CALCULATE(
    SUMX(
      FILTER(ALL(Calendario[MesFecha]),
        Calendario[MesFecha] >= MesCompra && Calendario[MesFecha] <= MesActual),
      [Ahorro]),
    REMOVEFILTERS()))
```

### Deuda y Pendiente
```DAX
Deuda =
CALCULATE([Gastos total], Finanzas[Tipo de compra] = "Compra Grande", REMOVEFILTERS())

Pendiente =
IF(ISBLANK([Ahorro Acumulado]), BLANK(), MAX(0, [Deuda] - [Ahorro Acumulado]))
```

### Tope de gasto del mes (punto de equilibrio)
```DAX
Gasto Maximo Mes =
VAR MesActual = DATE(YEAR(TODAY()), MONTH(TODAY()), 1)
VAR MesAnterior = EDATE(MesActual, -1)
VAR AcumAnterior =
    CALCULATE([Ahorro Acumulado], REMOVEFILTERS(), Calendario[MesFecha] = MesAnterior)
RETURN
[Promedio Base] + AcumAnterior
```
Fórmula: **Gasto máximo = Base + Acumulado anterior**. Es lo que puedo gastar en el mes para quedar exactamente en 0.

A mano (diciembre): 358.45 + (−204.41) = **154.04**

### Gastado este mes y lo que queda
```DAX
Gastado Este Mes =
VAR MesActual = DATE(YEAR(TODAY()), MONTH(TODAY()), 1)
RETURN
CALCULATE([Gasto Normal], REMOVEFILTERS(), Calendario[MesFecha] = MesActual)

Me Queda = [Gasto Maximo Mes] - [Gastado Este Mes]
```
A mano: 154.04 − 23.30 = **130.74**

Las tres medidas van en tarjetas. Con `TODAY()` cambian solas cada mes.

### Rutina mensual (5 minutos)
1. Registrar los gastos en el Excel.
2. Power BI → **Inicio → Actualizar**.
3. Revisar la tarjeta **Me Queda**.

---

## Resultados (al 9 de diciembre de 2026)

| Mes | Gasto normal | Ahorro | Ahorro acumulado | Pendiente |
|---|---|---|---|---|
| Octubre | 744.89 | −386.44 | −386.44 | 1,565.73 |
| Noviembre | 176.42 | 182.03 | −204.41 | 1,383.70 |
| Diciembre* | 23.30 | 335.15 | 130.74 | 1,048.55 |

\*Mes en curso.

![Dashboard de amortización](../capturas/dashboard-amortizacion.png)

![Tabla de amortización](../capturas/tabla-amortizacion.png)

![Pendiente por mes](../capturas/grafico-pendiente.png)

**Insights**
- El gasto normal promedio antes de la compra era **$358.45/mes**.
- Octubre tuvo **$386 de gasto extra** además de la compra, y eso subió la deuda a $1,565.
- Para terminar en 6 meses: ahorrar **~$175/mes**, es decir, gastar máximo **~$184/mes**.
- Punto de equilibrio de diciembre: gastar máximo **$154.04** para cerrar el acumulado en 0.

---

## Errores encontrados y lecciones

| Problema | Causa | Solución |
|---|---|---|
| Error "PLACEHOLDER" al filtrar | `Tipo de compra` era una **medida** | Crearla como **columna calculada**: se filtra por columnas, no por medidas |
| `Promedio Base` igual al gasto de cada mes | El visual usaba el mes en texto, y ese filtro no se quitaba | `REMOVEFILTERS()` dentro de `CALCULATE` |
| Promedio incluía meses después de la compra | `Finanzas[Mes]` era un número (1–12) comparado con una fecha | Columna `MesFecha` en **Calendario** con fecha real |
| El mes de la compra se colaba en el promedio | Comparar contra el día (15/10) en lugar del mes (01/10) | Convertir la fecha de compra a primer día del mes |
| Gráfico engañoso | Dos ejes Y con escalas distintas y eje sin empezar en 0 | Una sola línea (Pendiente), eje desde 0 y línea de meta en 0 |

**Conceptos clave aplicados:** columnas vs. medidas, `CALCULATE` (filtrar antes de calcular), iteradores (`AVERAGEX`, `SUMX`), variables (`VAR`/`RETURN`), propagación de filtros en modelo estrella y `REMOVEFILTERS`.
