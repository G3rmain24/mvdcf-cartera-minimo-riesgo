# Cartera de mínimo riesgo y frontera eficiente de Markowitz

Construcción de la cartera de mínimo riesgo con tres acciones del IBEX-35 de sectores distintos:
**Inditex** (ITX, textil), **Telefónica** (TEF, telecomunicaciones) y **Repsol** (REP, energía),
con precios de cierre diarios del 04/01/2021 al 31/12/2025.

> Actividad 2 de *Modelización y Valoración de Derivados y Carteras en Finanzas* (MVDCF),
> Maestría en Ciencias Computacionales y Matemáticas Aplicadas, UNIR. Autor: Germain Garcia Rios.

![Frontera eficiente de Markowitz](figuras/figura2_frontera.png)

## Resultados

| | ITX | TEF | REP | Cartera de mínimo riesgo |
|---|---:|---:|---:|---:|
| Peso $w^*$ | 31.6 % | 43.7 % | 24.7 % | 100 % |
| Rendimiento esperado anual $\mu$ | 15.4 % | 1.1 % | 13.3 % | **8.6 %** |
| Volatilidad anual $\sigma$ | 25.2 % | 22.5 % | 26.8 % | **17.0 %** |

- La cartera de mínimo riesgo reduce la volatilidad un **24.5 %** respecto del activo menos volátil, gracias a
  correlaciones bajas entre los tres valores (0.19–0.24).
- Todos los pesos son positivos: no hacen falta ventas en corto.
- Los resultados coinciden con el módulo `mvdc.portfolio` del
  [repositorio del curso](https://github.com/prof-rodolfo-medina/modelizacion-derivados-carteras).

## Método

1. Log-retornos diarios $R_t=\ln(P_t/P_{t-1})$.
2. Vector de medias $m$ y matriz de covarianzas $C$, anualizados con 252 sesiones.
3. Cartera de mínimo riesgo por multiplicadores de Lagrange:
   $w^* = \dfrac{\mathbf{1}C^{-1}}{\mathbf{1}C^{-1}\mathbf{1}^\top}$.
4. Frontera eficiente con rendimiento prefijado:
   $w^*(\mu)=b^\top(BC^{-1}B^\top)^{-1}BC^{-1}$, con $B=(m;\ \mathbf{1})$ y $b=(\mu,1)$.
5. Análisis: diversificación, cartera equiponderada, estabilidad de los pesos por periodo y limitaciones.

## Contenido

| Archivo | Qué es |
|---|---|
| `cartera_minimo_riesgo.ipynb` | Cuaderno completo, comentado en español y ya ejecutado |
| `*_Stock_Price_History.csv` | Precios diarios de cada acción (formato Investing.com) |
| `figuras/` | Figuras del análisis |
| `informe/informe_actividad2.pdf` | Informe con el formato de la asignatura |

## Cómo ejecutarlo

Requiere Python 3 con `numpy`, `pandas` y `matplotlib` (no usa la biblioteca del curso).

```bash
pip install numpy pandas matplotlib jupyter
jupyter notebook cartera_minimo_riesgo.ipynb
```

Los CSV deben estar en la misma carpeta que el cuaderno. Para usar otros activos, cambia los nombres de
archivo en el diccionario `ARCHIVOS`; el resto del análisis se recalcula solo.

## Limitaciones

Los precios no están ajustados por dividendos (subestiman el rendimiento de TEF y REP), y con cinco años de
datos las medias anuales tienen un error típico de unos 10–12 puntos porcentuales. Por eso la cartera de
mínimo riesgo, que solo depende de $C$, es más fiable que las carteras de la frontera, que dependen de $m$.

## Datos

Precios históricos obtenidos de [Investing.com](https://www.investing.com), incluidos solo con fines
académicos.

## Referencias

- Markowitz, H. (1952). Portfolio selection. *The Journal of Finance, 7*(1), 77–91.
- DeMiguel, V., Garlappi, L., y Uppal, R. (2009). Optimal versus naive diversification. *The Review of
  Financial Studies, 22*(5), 1915–1953.
- UNIR. *Modelización y Valoración de Derivados y Carteras en Finanzas*, Temas 8 y 9.
