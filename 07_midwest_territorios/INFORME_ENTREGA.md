# Informe individual — Radiografía de condados y servicios

**Autor/a:** Ala Sushko
**Fecha:** 07/12/2026
**Versión de los datos:** `datos/datos.csv`, la copia incluida en el repositorio. No se usa el archivo descargado de Rdatasets, porque puede tener una columna extra con el número de fila.

## 1. Problema de negocio

¿Qué rangos de población, densidad y porcentaje de pobreza aparecen entre los condados del Medio Oeste, y cómo evitar un resumen territorial engañoso? El informe está pensado para una entidad de planificación territorial que quiere decidir dónde ampliar la recopilación de información.

## 2. Unidad de observación y alcance

Cada fila es un condado (437 condados, 437 `PID` distintos) del censo de 2000. Los resultados describen condados, no personas: la media entre condados describe al «condado medio», no al habitante medio. Tampoco permiten hablar de la situación actual.

## 3. Calidad de datos

- No hay valores ausentes ni filas duplicadas.
- No hay valores imposibles: `percbelowpoverty` está entre 0 y 100, y no hay negativos en población ni en densidad.
- Según Rdatasets, las descripciones de las variables se basan en suposiciones. Las unidades de `area` son desconocidas, por eso `popdensity` solo sirve para comparar condados entre sí. `category` no está documentada y no se usa.
- Decisión: los valores extremos no se eliminan, porque son condados reales (por ejemplo, COOK y MENOMINEE).

## 4. Clasificación NOIR

| Variable | Escala NOIR | Justificación | Resumen apropiado |
|---|---|---|---|
| `state` | Nominal | Categorías sin orden | Conteos por categoría |
| `PID` | Nominal | Número que solo identifica el condado; su media no tiene sentido | Solo comprobar que es único |
| `poptotal` | Razón | Recuento de personas con cero real | Mediana, mínimo y máximo |
| `popdensity` | Razón | Tiene cero real y permite decir «el doble» | Mediana e IQR (hay muchos atípicos) |
| `percbelowpoverty` | Razón | 0 % significa ausencia de pobreza | Mediana, media e IQR |

## 5. EDA univariante

### Cualitativas

Hay 437 condados de 5 estados: Illinois tiene más (102) y Wisconsin menos (72). Un tercio de los condados es metropolitano (150; 34,3 %) y dos tercios no (287; 65,7 %). Son conteos de condados, no de habitantes.

### Cuantitativas

- **Pobreza (%):** mediana 11,82 % y media 12,51 %. Va de 2,18 % a 48,69 %; IQR de 5,93 puntos; 15 condados superan el límite superior de 24,03 %.
- **Densidad (unidad desconocida):** mediana 1156,2, mínimo 85 y máximo 88018,4 (COOK, IL); IQR de 1707,6; 56 condados superan el límite superior de 4891,4.
- **Población (habitantes):** mínimo 1.701, mediana 35.324 y máximo 5.105.067 (COOK, IL).

## 6. Gráficos

Los gráficos están en la etapa 07 del notebook:
- **Barras por estado:** Illinois tiene más condados y Wisconsin menos; las diferencias son moderadas. Las barras cuentan condados, no población.
- **Histograma de pobreza (20 intervalos):** la mayoría de los condados está aproximadamente entre un 5 % y un 18 %, con una cola hacia la derecha y un caso aislado cerca del 48 % (MENOMINEE).
- **Boxplot de densidad:** la caja queda aplastada cerca de cero y hay muchos atípicos hasta COOK; la desigualdad en densidad es mucho mayor que en pobreza.

## 7. Hallazgos principales

**Hallazgo 1:** los condados son bastante parecidos en pobreza (la mitad tiene un 11,82 % o menos), pero hay 15 atípicos, con MENOMINEE (WI) en 48,69 %.

**Hallazgo 2:** la densidad es muy desigual: la mediana es 1156,2, pero COOK (IL) llega a 88018,4 y hay 56 condados atípicos.

## 8. Recomendación y límites

**Recomendación prudente:**
- **Dónde ampliar la información:** en los 15 condados con pobreza atípica, empezando por MENOMINEE (WI). Al ser un condado pequeño (3.890 habitantes), conviene comprobar con otras fuentes si su situación es estable.
- **Cómo evitar un resumen engañoso:** usar la mediana y no solo la media, porque los extremos la desplazan; no presentar la media entre condados como el porcentaje de pobres de la población; y no usar la densidad en unidades reales hasta confirmar la unidad de `area`.

**Limitaciones y datos que faltan:**
- Los datos son de 2000 y no describen la situación actual.
- Las unidades de `area` (y por tanto de `popdensity`) son desconocidas; `category` no está documentada.
- Los resultados son por condado: falta calcular el porcentaje de pobreza ponderado por población para hablar de habitantes.

## 9. Control de versiones

He registrado el trabajo en varios commits: uno por cada etapa del notebook, uno con las decisiones de los gráficos, otros dos con la población (el rango en la etapa 06 y su clasificación NOIR en la etapa 03), añadidos después al revisar la pregunta directora, y uno final con este informe. En la siguiente iteración calcularía la pobreza ponderada por población.