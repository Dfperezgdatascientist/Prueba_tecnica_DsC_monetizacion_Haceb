<img src="./imagenes/haceb.png" width="150" height="100" />

<div style="text-align: justify">

# Reto técnico científico de Datos Monetización — Haceb

### **Candidato:** Daniel Felipe Pérez Grajales

## Planificación operativa, inventario y cartera

Solución al reto técnico de pronóstico y planeación para cuatro líneas de electrodomésticos. El análisis utiliza dos años de datos semanales para estimar la demanda, proyectar el recaudo de cartera y convertir los pronósticos en decisiones de inventario, producción y abastecimiento.

## Objetivos

- Pronosticar las ventas semanales por producto.
- Estimar el recaudo de cartera y su incertidumbre.
- Proponer niveles de inventario y un plan de producción para apoyar la planeación operativa.
- Identificar riesgos de capacidad, abastecimiento, cartera y flujo de caja.

## Datos

El archivo [`historico_operaciones_multiproducto.csv`](Data/historico_operaciones_multiproducto.csv) contiene 416 observaciones: 104 semanas para cada producto, entre el 1 de enero de 2024 y el 22 de diciembre de 2025.

| Campo | Descripción |
|---|---|
| `producto` | Línea de electrodoméstico |
| `fecha` | Fecha semanal de corte |
| `ventas_unidades` | Unidades vendidas |
| `recaudo_cartera_cop` | Recaudo de cartera en pesos colombianos |
| `dias_promedio_mora` | Días promedio de mora |
| `inventario_final_unidades` | Inventario al cierre de la semana |
| `volumen_produccion_unidades` | Unidades producidas |
| `lead_time_proveedor_dias` | Tiempo de entrega del proveedor en días |

Productos: Nevera 448 litros, Estufa empotrar cristal, Campana 60 cm y Lavadora 14 kilos.

El análisis revisa la continuidad semanal, duplicados, faltantes y eventos atípicos, como paros de planta y cobros extraordinarios. Se conservan columnas de datos originales al limpiar las variables necesarias para el modelado.

## Enfoque analítico

El desarrollo completo está en el [notebook de la solución](Notebook/Prueba_tecnica_DsC_monetizacion_Haceb.ipynb).

1. **Exploración y calidad:** análisis descriptivo de ventas, recaudo, mora, inventario y tiempos de entrega; detección de eventos atípicos y tratamiento de valores faltantes.
2. **Demanda:** metodología Box-Jenkins por producto. Se evalúan transformaciones Box-Cox, diferenciación, órdenes ARIMA y términos de Fourier para representar la estacionalidad anual sin consumir demasiadas observaciones.
3. **Comparación de modelos:** backtesting de origen móvil con horizontes de ocho semanas y pliegues comunes. Se comparan modelos naive, ARIMA por producto, un modelo global multi-serie con Ridge (`skforecast`) y el ensamble ARIMA + global.
4. **Recaudo:** se evalúa la relación entre ventas y recaudo con dos semanas de desfase (`recaudo_t ≈ k × ventas_(t−2)`) y se compara con ARIMA univariante y un baseline naive.
5. **Pronóstico operativo:** se generan proyecciones de ventas y recaudo a 13 semanas. Los intervalos de pronóstico se calibran con errores relativos del backtesting.
6. **Inventario y producción:** se estiman stock de seguridad, puntos de reorden, capacidad semanal y un plan de producción. Para materias primas se usan unidades equivalentes de producto, pues el conjunto de datos no incluye inventario ni consumo de materias primas.
7. **Monitoreo:** se generan alertas para inventario por debajo del punto de reorden, restricciones de capacidad, variabilidad del lead time, recaudo y mora.

## Resultados principales

El ensamble ARIMA + global obtuvo el menor WAPE promedio en el backtesting de ventas. Las métricas resumen son promedios reportados por el notebook sobre productos y ventanas de evaluación.

| Modelo de demanda | WAPE promedio | MAE promedio (unidades) |
|---|---:|---:|
| Ensamble ARIMA + Global | **4,60 %** | **46,19** |
| Global `skforecast` (Ridge, diff=1) | 5,04 % | 51,91 |
| ARIMA Box-Jenkins | 6,62 % | 64,81 |
| Naive | 6,71 % | 67,13 |
| Naive estacional ajustado por crecimiento | 7,30 % | 74,19 |

Para el recaudo, la función de transferencia ventas con dos semanas de desfase obtuvo un WAPE promedio de **6,91 %**, frente a **6,98 %** para el ARIMA univariante y **9,70 %** para el naive.

### Implicaciones operativas identificadas

- **Inventario de producto terminado:** el inventario está por debajo del punto de reorden calculado para Estufa empotrar cristal (1.002 unidades frente a 1.357), Campana 60 cm (1.053 frente a 1.238) y Lavadora 14 kilos (1.047 frente a 1.115). Se recomienda revisar su prioridad de producción.
- **Capacidad:** la demanda pronosticada de estufas supera la capacidad demostrada en 11 de las 13 semanas proyectadas. Conviene validar capacidad, turnos y el plan antes de comprometer esas unidades.
- **Abastecimiento:** la variabilidad del lead time explica entre 97 % y 99 % del stock de seguridad de materias primas estimado. El análisis sugiere comprometer compras con tres semanas de anticipación.
- **Cartera y caja:** se recomienda vigilar el escenario conservador de recaudo (P10) y revisar las alertas de mora para Campana 60 cm y Lavadora 14 kilos.

Estos resultados son recomendaciones analíticas basadas en el historial disponible; deben contrastarse con restricciones comerciales, inventario real de materias primas y capacidad vigente antes de usarse como órdenes de producción o compra.

## Ejecución

Se requiere Python 3.11 y acceso a los archivos del repositorio. Desde la carpeta raíz, crea y activa el entorno e instala las dependencias:

```powershell
py -3.11 -m venv .venv311
.\.venv311\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install ipykernel numpy pandas matplotlib statsmodels scipy scikit-learn skforecast
```

Abre el notebook en VS Code, selecciona el kernel `.venv311` y ejecuta las celdas en orden. El notebook busca el CSV en la carpeta `Data` del proyecto o en sus directorios superiores, por lo que puede ejecutarse desde el repositorio o desde `Notebook`.

## Entregables

- [Notebook de análisis y solución](Notebook/Prueba_tecnica_DsC_monetizacion_Haceb.ipynb)
- [Datos históricos](Data/historico_operaciones_multiproducto.csv)
- [Informe ejecutivo](Doc/informe_ejecutivo_final.pdf)
- [Presentación final](Doc/Presentacion_final_prueba.pptx)
- [Documento del reto](Doc/reto_analitica_financiera.pdf)

Al ejecutar el notebook se crean las carpetas `Notebook/figs` y `Notebook/outputs` con visualizaciones y resultados exportados, incluidos pronósticos, métricas de backtesting, política de inventario y plan de producción.

</div>