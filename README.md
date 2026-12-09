# Finanzas personales en Power BI

Soy Erick Moreno.
Soy Ingeniero Industrial.
Trabajo en procesos.
También trabajo en análisis de datos.
Este es un proyecto completo de finanzas personales.
La primera parte controla ingresos cada mes.
También controla gastos cada mes.
También controla el ahorro cada mes.
La segunda parte recupera una compra grande.
Esa recuperación usa solo reducción de gastos.
No usa ingresos nuevos.
No es una deuda bancaria.
Es dinero devuelto poco a poco a mis ahorros.
Power BI es un programa para crear gráficos con datos.

![Panel principal](./capturas/panel-principal.png)

## Qué problema resuelve

El problema tenía dos partes.
Primero necesitaba controlar mi dinero cada mes.
No sabía cuánto gastaba cada mes.
Tampoco sabía cuánto ahorraba cada mes.
Después apareció una compra grande.
Compré una MacBook Air por $1,179.29 en octubre de 2026.
No tenía ingresos fijos en ese momento.
Necesitaba recuperar ese dinero con mis ahorros.
La pregunta fue simple.
¿Cuánto debo bajar mi gasto mensual?
¿En qué mes termino de recuperar la compra?

## Cómo lo resuelve

Primero construí el control mensual.
El panel ordena ingresos por mes.
También ordena gastos por mes.
También ordena gastos por categoría.
El modelo estrella ordena los datos para analizarlos.
Ese modelo tiene una tabla central de movimientos.
Esa tabla se conecta con tablas de detalle.
Las tablas de detalle guardan fecha.
También guardan categoría.
También guardan cuenta.
También guardan etiqueta.
DAX es el lenguaje de fórmulas de Power BI.
Una medida es un cálculo que cambia con los filtros.
Después agregué la amortización de la compra.
Amortizar significa recuperar un monto poco a poco.
Aquí recupero el monto bajando gastos.
Las fórmulas separan compras grandes de gastos normales.
Una compra grande cuesta $300 o más.
Las fórmulas calculan mi gasto normal anterior.
Ese gasto normal fue $358.45 al mes.
Las fórmulas comparan cada mes contra ese valor.
Gastar menos suma ahorro.
Gastar más resta ahorro.

![Modelo de datos](./capturas/modelo-estrella.png)

## Qué resultado da

El control mensual creó la base del cálculo.
Esa base fue $358.45 de gasto normal mensual.
La amortización usa esa base cada mes.
El panel muestra cuánto falta por recuperar.
También muestra cuánto puedo gastar este mes.
También muestra cuánto ya gasté.
También muestra cuánto dinero me queda.
En octubre gasté $744.89 en gastos normales.
Ese mes restó $386.44 al ahorro acumulado.
En noviembre gasté $176.42 en gastos normales.
Ese mes sumó $182.03 al ahorro acumulado.
Al 9 de diciembre llevaba $23.30 gastados.
Mi tope de diciembre era $154.04.
Me quedaban $130.74 para diciembre.
Todavía faltaban $1,048.55 por recuperar.
Para terminar en 6 meses debo ahorrar $175 mensuales.
Eso significa gastar cerca de $184 al mes.

![Panel de amortización](./capturas/dashboard-amortizacion.png)

La explicación completa está en [este documento](./docs/amortizacion-compra-grande.md).

## Qué aprendí

Aprendí que el control mensual sostiene todo el proyecto.
Sin meses anteriores no existe una base confiable.
Sin esa base no puedo medir el ahorro.
También aprendí que una fórmula correcta puede mostrar un número falso.
El error puede estar en el filtro aplicado.
También puede estar en el tipo de campo usado.
También puede estar en una fecha mal comparada.
Revisé cada resultado con cálculos hechos a mano.
Esa revisión encontró errores antes de publicar.

## Archivos

Esta sección lista el contenido público del repositorio.

- `capturas/panel-principal.png`: panel principal.
- `capturas/modelo-estrella.png`: estructura de los datos.
- `reportes/informe-global.pdf`: informe exportado.
- `reportes/informe-septiembre.pdf`: informe exportado.
- `docs/amortizacion-compra-grande.md`: explicación completa del caso.
- `capturas/`: imágenes del caso de amortización.

## Privacidad

Los datos reales no están en este repositorio público.
El archivo de Power BI tampoco está publicado.
Las imágenes muestran solo los resultados necesarios.

## Contacto

- GitHub: [eriecua](https://github.com/eriecua)
- LinkedIn: [Erick Joel Moreno](https://www.linkedin.com/in/erickjoelmoreno)
