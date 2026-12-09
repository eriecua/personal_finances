# Recuperar una compra grande sin ingresos

Este documento explica la segunda parte del proyecto.

| Parte | Qué hace | Qué entrega |
|---|---|---|
| Control mensual | Ordena solo gastos | Gasto promedio mensual |
| Amortización | Recupera una compra bajando gastos | Dinero pendiente por mes |

> La recuperación usa solo reducción de gastos.
> Este Power BI no considera ingresos.
> No es una deuda bancaria.
> Es dinero devuelto poco a poco a mis ahorros.

## Qué problema resuelve

El control mensual ya mostraba mis gastos anteriores.
Ese historial permitió calcular una base mensual.
Después apareció el problema de recuperar $1,179.29.

- Compré una MacBook Air en octubre de 2026.
- El precio final fue $1,179.29.
- Ese precio incluyó el flete.
- No tenía ingresos fijos en ese momento.
- Vivía de mis ahorros en ese momento.

Quedaban dos dudas claras.

- ¿Cuánto puedo gastar cada mes?
- ¿Cuándo termino de recuperar la compra?

La idea central es simple.
Cada dólar no gastado devuelve dinero a mis ahorros.
Mi gasto promedio mensual marca el punto de comparación.

## Cómo lo resuelve

El control mensual aporta el gasto promedio mensual.
La amortización compara cada mes contra ese valor.

| Concepto | Regla | Valor |
|---|---|---:|
| Compra grande | Un solo objeto desde $300 | $1,179.29 |
| Gasto normal | Cada gasto menor de $300 | Variable |
| Gasto promedio mensual | Promedio usado para amortizar | $358.45 |
| Ahorro del mes | Promedio mensual menos gasto normal | Variable |
| Ahorro acumulado | Suma desde octubre | Variable |
| Dinero pendiente | Compra menos ahorro acumulado | Variable |

- Una compra grande es un solo objeto.
- Ese objeto cuesta $300 o más.
- No es la suma de varias compras.
- El gasto promedio mensual salió de febrero a septiembre.
- La amortización usa ese promedio como base.
- Gastar menos de $358.45 suma ahorro.
- Gastar más de $358.45 resta ahorro.
- Lo pendiente nunca baja de cero.

### Datos usados

Los datos están ordenados para responder preguntas por mes.
El modelo estrella ordena los datos para analizarlos.
Ese modelo tiene una tabla central llamada Finanzas.

| Tabla | Qué guarda |
|---|---|
| Finanzas | Cada movimiento de dinero |
| Calendario | Fechas |
| Categoría | Tipo de gasto |
| Cuenta | Cuenta usada |
| Etiqueta | Marcas adicionales |

### Fórmulas usadas

DAX es el lenguaje de fórmulas de Power BI.
Una medida es un cálculo que cambia con los filtros.
Una columna calculada guarda un valor en cada fila.
Power BI es un programa para crear gráficos con datos.

#### Tipo de compra

Esta fórmula marca cada gasto como grande o normal.

```DAX
Tipo de compra =
IF(Finanzas[Gastos] >= 300, "Compra Grande", "Compra Normal")
```

#### Primer día del mes

Esta fórmula convierte cada fecha al primer día.
Ese cambio permite comparar meses completos.

```DAX
MesFecha =
DATE(YEAR(Calendario[Fecha]), MONTH(Calendario[Fecha]), 1)
```

#### Gasto normal

Esta fórmula suma solo los gastos normales.
La compra grande queda fuera del cálculo.

```DAX
Gasto Normal =
CALCULATE(
    [Gastos total],
    Finanzas[Tipo de compra] = "Compra Normal"
)
```

#### Gasto promedio mensual

Esta fórmula calcula el gasto promedio mensual anterior.
Ese promedio se usa para amortizar la compra.
El resultado fue $358.45 al mes.

```DAX
Promedio Base =
VAR FechaCompra =
    CALCULATE(
        MIN(Finanzas[Fecha]),
        Finanzas[Tipo de compra] = "Compra Grande",
        REMOVEFILTERS()
    )
VAR MesCompra =
    DATE(YEAR(FechaCompra), MONTH(FechaCompra), 1)
RETURN
CALCULATE(
    AVERAGEX(
        FILTER(
            ALL(Calendario[MesFecha]),
            Calendario[MesFecha] < MesCompra
        ),
        [Gasto Normal]
    ),
    REMOVEFILTERS()
)
```

El cálculo a mano confirma ese resultado.
La suma de febrero a septiembre fue $2,867.62.
Esa suma se divide entre 8 meses.
El resultado es $358.45 al mes.

#### Ahorro del mes

Esta fórmula compara el mes contra $358.45.
Un resultado positivo significa ahorro.
Un resultado negativo significa gasto extra.

```DAX
Ahorro =
IF(
    ISBLANK([Gasto Normal]),
    BLANK(),
    [Promedio Base] - [Gasto Normal]
)
```

#### Ahorro acumulado

Esta fórmula suma el ahorro desde octubre.
Cada mes nuevo actualiza el total.

```DAX
Ahorro Acumulado =
VAR MesActual = MAX(Calendario[MesFecha])
VAR FechaCompra =
    CALCULATE(
        MIN(Finanzas[Fecha]),
        Finanzas[Tipo de compra] = "Compra Grande",
        REMOVEFILTERS()
    )
VAR MesCompra =
    DATE(YEAR(FechaCompra), MONTH(FechaCompra), 1)
RETURN
IF(
    MesActual < MesCompra,
    BLANK(),
    CALCULATE(
        SUMX(
            FILTER(
                ALL(Calendario[MesFecha]),
                Calendario[MesFecha] >= MesCompra
                    && Calendario[MesFecha] <= MesActual
            ),
            [Ahorro]
        ),
        REMOVEFILTERS()
    )
)
```

#### Dinero pendiente

Esta fórmula muestra cuánto falta por recuperar.
El valor baja cuando el ahorro acumulado sube.

```DAX
Deuda =
CALCULATE(
    [Gastos total],
    Finanzas[Tipo de compra] = "Compra Grande",
    REMOVEFILTERS()
)

Pendiente =
IF(
    ISBLANK([Ahorro Acumulado]),
    BLANK(),
    MAX(0, [Deuda] - [Ahorro Acumulado])
)
```

#### Tope de gasto del mes

Esta fórmula muestra cuánto puedo gastar este mes.
El tope busca cerrar el mes en cero.

```DAX
Gasto Maximo Mes =
VAR MesActual =
    DATE(YEAR(TODAY()), MONTH(TODAY()), 1)
VAR MesAnterior = EDATE(MesActual, -1)
VAR AcumAnterior =
    CALCULATE(
        [Ahorro Acumulado],
        REMOVEFILTERS(),
        Calendario[MesFecha] = MesAnterior
    )
RETURN
[Promedio Base] + AcumAnterior
```

En diciembre el cálculo fue $358.45 menos $204.41.
El tope de diciembre quedó en $154.04.

#### Dinero disponible este mes

Esta fórmula resta lo gastado del tope mensual.
El resultado muestra cuánto dinero queda.

```DAX
Gastado Este Mes =
VAR MesActual =
    DATE(YEAR(TODAY()), MONTH(TODAY()), 1)
RETURN
CALCULATE(
    [Gasto Normal],
    REMOVEFILTERS(),
    Calendario[MesFecha] = MesActual
)

Me Queda =
[Gasto Maximo Mes] - [Gastado Este Mes]
```

Al 9 de diciembre llevaba $23.30 gastados.
El cálculo fue $154.04 menos $23.30.
Me quedaban $130.74 para diciembre.

### Rutina mensual

La rutina mensual toma cerca de 5 minutos.

1. Registro los gastos del mes.
2. Actualizo los datos en Power BI.
3. Reviso la tarjeta Me Queda.

## Qué resultado da

El resultado muestra una recuperación más lenta de lo esperado.

- Octubre tuvo demasiado gasto normal.
- Noviembre corrigió parte de ese exceso.
- Diciembre empezó con gasto bajo.

| Mes | Gasto normal | Ahorro | Ahorro acumulado | Pendiente |
|---|---:|---:|---:|---:|
| Octubre | $744.89 | -$386.44 | -$386.44 | $1,565.73 |
| Noviembre | $176.42 | $182.03 | -$204.41 | $1,383.70 |
| Diciembre* | $23.30 | $335.15 | $130.74 | $1,048.55 |

Diciembre todavía estaba en curso.
La fecha de corte fue el 9 de diciembre de 2026.

### Lectura de los meses

- Mi gasto promedio mensual era $358.45 al mes.
- Octubre gastó $386.44 sobre ese valor.
- Ese exceso subió lo pendiente a $1,565.73.
- Noviembre ahorró $182.03 contra el valor anterior.
- Al 9 de diciembre faltaban $1,048.55.

### Meta de recuperación

- La meta es terminar en 6 meses.
- Para lograrlo debo ahorrar $175 mensuales.
- Eso significa gastar cerca de $184 al mes.
- Mi tope de diciembre fue $154.04.
- Ese tope buscaba cerrar diciembre en cero.

![Panel de amortización](../capturas/dashboard-amortizacion.png)

![Tabla de amortización](../capturas/tabla-amortizacion.png)

![Dinero pendiente por mes](../capturas/grafico-pendiente.png)

## Qué aprendí

Aprendí que la amortización depende del control mensual.

- Sin historial no existe una base confiable.
- Sin ese promedio no puedo medir el ahorro.
- El filtro activo puede cambiar un resultado.
- Un filtro es una condición que limita los datos.
- Varios errores parecían errores de cálculo.
- En realidad eran errores de contexto.
- El contexto es el conjunto de filtros activo.

### Errores corregidos

Cada error dejó una regla clara para futuros cálculos.

| Problema | Causa | Corrección |
|---|---|---|
| Error al filtrar por tipo | El tipo era una medida | Crear una columna calculada |
| Promedio igual al gasto mensual | El mes en texto seguía filtrando | Quitar filtros con REMOVEFILTERS |
| Promedio con meses posteriores | El mes era un número | Usar una fecha real |
| Octubre dentro del promedio | La comparación usaba el día | Usar el primer día |
| Gráfico difícil de leer | Tenía dos ejes verticales | Usar un solo eje desde cero |

REMOVEFILTERS es una instrucción que quita filtros activos.
Esa instrucción evita que un gráfico cambie el cálculo.
El cálculo a mano quedó como prueba final.
El cálculo manual confirmó el gasto anterior de $358.45.
Esa prueba separó errores reales de resultados incómodos.
