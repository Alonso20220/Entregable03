# SPRING 01

# TEMA, PROBLEMA Y SOLUCIÓN:

*Tema*
Analizar de las ventas de mi tienda llamada "Aurelion"

*Problema*
Tengo información dispersa y desordenada de mis ventas, productos y clientes. Y no puedo tomar decisiones basadas en esto

*Solución*
Centralizar y organizar toda la información en una base de datos lista para trabajar

---------------------------------------------------------------

# DATA REFERENCIA

## GLOSARIO DE TERMINOS

1. id_venta: Identificador único de cada venta.
2. id_cliente: Identificador único de cada cliente.
3. id_producto: Identificador único de cada producto.
4. importe: Valor total de la venta de un producto (cantidad × precio unitario).
5. fecha_alta: Fecha en que el cliente fue registrado.
6. medio_pago: Forma en que se realizó el pago (ej: efectivo, tarjeta).

## 1. BD VENTAS:

Base que representa cuándo y cómo pagaron los clientes, adicionalmente hay información de sus email

- *Nombre de hoja:* ventas.csv
- *Cantidad de registros:* 120
- *Tabla:*
| Campo             | Tipo | Escala   |
|-------------------|------|----------|
| `id_venta`        | int  | Nominal  | #Relacipon con tabla "detalle"
| `Fecha`           | date | intervalo|
| `id_cliente`      | int  | Nominal  |
| `nombre_cliente`  | str  | Nominal  |
| `email`           | str  | Nominal  |
| `medio_pago`      | str  | Nominal  |

- *Ejemplo de Registro:*
  
| id_venta  | Fecha      | id_cliente | nombre_cliente | email         | medio_pago |
|-----------|------------|------------|----------------|---------------|------------|
| 1         | 2025-01-10 | 10         | Ana Torres     | ana@mail.com  | Tarjeta    |
| 2         | 2025-01-11 | 12         | Luis Pérez     | luis@mail.com | Efectivo   |
---

## 2. BD PRODUCTOS:

Base que representa qué productos hay en mi tienda, a qué categoría pertenecen y el precio unitario

- *Nombre de hoja:* productos.csv
- *Cantidad de registros:* 100
- *Tabla:*
| Campo             | Tipo | Escala   |
|-------------------|------|----------|
| `id_producto`     | int  | Nominal  |
| `nombre_producto` | str  | Nominal  |
| `categoria`       | str  | Nominal  |
| `precio_unitario` | int  | Razón    |

- *Ejemplo de Registro:*

| id_producto | nombre_producto | categoria  | precio_unitario |
|-------------|-----------------|------------|-----------------|
| 101         | Sprite 1.5L     | Alimentos  | 4964            |
| 102         | Trapo de Piso   | Limpieza   | 4854            |
---

## 3. BD DETALLE:

Base que representa qué productos se vendieron en cada venta (Cantidad, precio unitario y valor total)

- *Nombre de hoja:* detalle_ventas.csv
- *Cantidad de registros:* 343
- *Tabla:*
| Campo             | Tipo | Escala   |
|-------------------|------|----------|
| `id_venta`        | int  | Nominal  | #Relación con tabla "ventas"
| `id_producto`     | int  | Nominal  | #Relación con tabla "productos"
| `nombre_producto` | str  | Nominal  | #Relación con tabla "productos"
| `cantidad`        | int  | Razón    |   
| `precio_unitario` | int  | Razón    | #Relación con tabla "productos"
| `importe`         | int  | Razón    |

- *Ejemplo de Registro:*

| id_venta | id_producto | nombre_producto | cantidad | precio_unitario | importe |
|----------|-------------|-----------------|----------|-----------------|---------|
| 1        | 101         | Pepsi 1.5L      | 2        | 4973            | 9946    |
| 2        | 102         | Chicle Menta    | 4        | 3612            | 14448   |
---

## 4. BD CLIENTES: 

Base que representa cuándo fueron registrados los clientes, la ciudad donde viven, sus nombres (01 nombre + 01 apellido), sus emails

- *Nombre de hoja:* clientes.csv
- *Cantidad de registros:* 100
- *Tabla:*
| Campo             | Tipo | Escala   |
|-------------------|------|----------|
| `id_cliente`      | int  | Nominal  |
| `nombre_cliente`  | str  | Nominal  |
| `email`           | str  | Nominal  |
| `ciudad`          | str  | Nominal  |
| `fecha_alta`      | date | intervalo|

- *Ejemplo de Registro:*

| id_cliente | nombre_cliente | email         | ciudad   | fecha_alta  |
|------------|----------------|---------------|----------|-------------|
| 10         | Ana Torres     | ana@mail.com  | Lima     | 2024-12-01  |
| 12         | Luis Pérez     | luis@mail.com | Arequipa | 2025-01-05  |


---

# OBSERVACIONES:

1. La Normalización 
   
Consiste en organizar los datos en tablas separadas y relacionadas mediante identificadores únicos, lo que evita la duplicidad y mejora la integridad de la información.
   
2. Por ejemplo, en este modelo:
   
El nombre y correo del cliente solo se almacenan una vez en la tabla `clientes`, y no se repiten en cada venta o detalle.

Los productos también se definen una sola vez en la tabla `productos`, y se referencian desde las ventas mediante el `id_producto`.

3. Ventajas concretas:
   
Si un cliente cambia su correo electrónico, solo es necesario actualizarlo en la tabla `clientes`, y el cambio se refleja en todas las ventas asociadas.

Se reduce el riesgo de inconsistencias, como tener diferentes correos para el mismo cliente en distintas ventas.

El modelo facilita la ampliación y el mantenimiento de la base de datos, ya que cada entidad (cliente, producto, venta) está claramente definida y relacionada.

Se optimiza el espacio de almacenamiento y se agilizan las consultas y reportes.

-----------------------------------------------------------------------------

# INFORMACIÓN, PASOS, PSEUDOCÓDIGO y DIAGRAMA DEL FLUJO (Spring 1)

## 1. Información:

El programa funciona como un menú interactivo de la documentación.

El usuario va a poder acceder a la información desde un menú en la terminal.

Dentro de este menú encontrará contenido accesible como:

1. Tema, problema y solución.
2. Data de referencia (Glosario, definición, fuente, cantidad de registros, tabla, Observaciones).
3. Estructura por tabla (campo, tipo y escala de medición).

Salir.

## 2. Pasos:

1. Cargar en memoria los textos/documentación.

2. Mostrar un menú numérico con las secciones.

3. Según la opción elegida, imprimir el texto correspondiente.

4. Permitir regresar al menú hasta seleccionar “Salir”.

## 3. Pseudocódigo:

INICIO
    Mostrar "Bienvenido al menú interactivo de documentación"

    Repetir
        Mostrar ""
        Mostrar "Seleccione una opción:"
        Mostrar "1. Tema, problema y solución"
        Mostrar "2. Data de referencia"
        Mostrar "3. Información, pasos, pseudocódigo y diagrama de flujo"
        Mostrar "4. Estadística Descriptiva Básica"
        Mostrar "5. Tipo de Distribución de Variables"
        Mostrar "6. Análisis correlacional entre Variables"
        Mostrar "7. Detección de Outliers"
        Mostrar "8. Gráficos Representativos"
        Mostrar "9. Interpretación de Resultados"
        Mostrar "10. Salir"
        Mostrar ""

        Leer opcion

        Segun opcion Hacer
            Caso 1:
                Mostrar "Tema: [descripción del tema]"
                Mostrar "Problema: [descripción del problema]"
                Mostrar "Solución: [descripción de la solución]"
            Caso 2:
                Mostrar "Glosario de Términos: [...]"
                Mostrar "BD Ventas: [...]"
                Mostrar "BD Productos: [...]"
                Mostrar "BD Detalle: [...]"
                Mostrar "BD Clientes: [...]"
                Mostrar "Observaciones: [...]"
            Caso 3:
                Mostrar "Información: [...]"
                Mostrar "Pasos: [...]"
                Mostrar "Pseudocódigo: [...]"
                Mostrar "Diagrama de flujo: [...]"
            Caso 4:
                Mostrar "Resumen estadístico general: [...]"
                Mostrar "Top de productos más vendidos: [...]"
                Mostrar "Top ciudades más rentables: [...]"
            Caso 5:
                Mostrar "Análisis Variable 'Cantidad': [...]"
                Mostrar "Análisis Variable 'Precio Unitario': [...]"
                Mostrar "Análisis Variable 'Importe': [...]"
            Caso 6:
                Mostrar "Correlación Cantidad vs Precio: [...]"
                Mostrar "Correlación Cantidad vs Importe: [...]"
                Mostrar "Correlación Precio Unitario vs Importe: [...]"
                Mostrar "Conclusión: [...]"
            Caso 7:
                Mostrar "Interpretación del Boxplot: [...]"
                Mostrar "Observaciones sobre los Outliers: [...]"
                Mostrar "Conclusión: [...]"
            Caso 8:
                Mostrar "Análisis Gráfico 01: [...]"
                Mostrar "Análisis Gráfico 02: [...]"
                Mostrar "Análisis Gráfico 03: [...]"
                Mostrar "Análisis Gráfico 04: [...]"
            Caso 9:
                Mostrar "Análisis de la situación Actual: [...]"
                Mostrar "Conclusiones Clave: [...]"
                Mostrar "Recomendaciones Estratégicas: [...]"
            Caso 10:
                Mostrar "Saliendo del programa..."
            De Otro Modo:
                Mostrar "Opción inválida. Intente nuevamente."
        Fin Segun
    Hasta Que opcion = 10
FIN

## 3. Diagrama del Flujo:

flowchart TD
    A[Inicio] --> B[Mostrar "Bienvenido al menú interactivo de documentación"]
    B --> C[Repetir]
    C --> D[Mostrar "Seleccione una opción:"]
    D --> E[Mostrar "1. Tema, problema y solución"]
    E --> F[Mostrar "2. Data de referencia"]
    F --> G[Mostrar "3. Información, pasos, pseudocódigo y diagrama de flujo"]
    G --> H[Mostrar "4. Estadística Descriptiva Básica"]
    H --> I[Mostrar "5. Tipo de Distribución de Variables"]
    I --> J[Mostrar "6. Análisis correlacional entre Variables"]
    J --> K[Mostrar "7. Detección de Outliers"]
    K --> L[Mostrar "8. Gráficos Representativos"]
    L --> M[Mostrar "9. Interpretación de Resultados"]
    M --> N[Mostrar "10. Salir"]
    N --> O[Leer opción]

    O --> P{¿Opción = 1?}
    P -- Sí --> Q[Mostrar "Tema, problema y solución"]
    Q --> Z[Fin de acción]
    P -- No --> R{¿Opción = 2?}
    R -- Sí --> S[Mostrar "Data de referencia: Glosario, BD Ventas, Productos, Detalle, Clientes, Observaciones"]
    S --> Z
    R -- No --> T{¿Opción = 3?}
    T -- Sí --> U[Mostrar "Información, pasos, pseudocódigo y diagrama de flujo"]
    U --> Z
    T -- No --> V{¿Opción = 4?}
    V -- Sí --> W[Mostrar "Estadística Descriptiva Básica"]
    W --> Z
    V -- No --> X{¿Opción = 5?}
    X -- Sí --> Y[Mostrar "Tipo de Distribución de Variables"]
    Y --> Z
    X -- No --> AA{¿Opción = 6?}
    AA -- Sí --> AB[Mostrar "Análisis correlacional entre Variables"]
    AB --> Z
    AA -- No --> AC{¿Opción = 7?}
    AC -- Sí --> AD[Mostrar "Detección de Outliers"]
    AD --> Z
    AC -- No --> AE{¿Opción = 8?}
    AE -- Sí --> AF[Mostrar "Gráficos Representativos"]
    AF --> Z
    AE -- No --> AG{¿Opción = 9?}
    AG -- Sí --> AH[Mostrar "Interpretación de Resultados"]
    AH --> Z
    AG -- No --> AI{¿Opción = 10?}
    AI -- Sí --> AJ[Mostrar "Saliendo del programa..."]
    AJ --> RFIN[Fin]
    AI -- No --> AK[Mostrar "Opción inválida. Intente nuevamente."]
    AK --> Z
    Z --> C

-----------------------------------------------------------------------------

# SPRING 02

# 📈 Análisis de Ventas y Estrategia de Crecimiento

## 🎯 Objetivo
Evaluar el desempeño de ventas y proponer acciones para alcanzar un crecimiento del **12.5%**

---

## 📌 Resumen Ejecutivo
- Crecimiento actual: **5.4%** (meta: 12.5%).
- Alta concentración en las ciudades de **Rio Cuarto (30%)** y **Córdoba (18.3%)**.
- Dependencia de clientes fuertes (Agustina Flores >120,000 pesos).
- Mix de productos dominado por **Alimentos y Bebidas (45.2%)** y **Despensa Básica (29.7%)**.

---

## 🛠 Metodología
Se utilizó **Python** con librerías:
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```
Pasos:
1. Limpieza de datos (duplicados, nulos, outliers).
2. Integración de tablas (ventas, clientes, productos).
3. Análisis descriptivo y visualización.
4. Proyección de tendencia y cálculo de crecimiento.

---

## 📊 Resultados Clave

### Tendencia de Ventas

![alt text](https://github.com/Alonso20220/Entregable02/blob/main/Tendencia%20y%20objetivo.png?raw=true)

- Crecimiento proyectado: **5.4%** en 6 meses.
- Objetivo: **12.5%** → requiere acciones agresivas.

### Ciudades con Mejores Resultados
![alt text](https://github.com/Alonso20220/Entregable02/blob/main/Ciudades%20con%20mejores%20resultados.png?raw=true)

### Top 5 Clientes
![alt text](https://github.com/Alonso20220/Entregable02/blob/main/Top%20clientes.png?raw=true)

### Distribución por Categoría
![alt text](https://github.com/Alonso20220/Entregable02/blob/main/Distribuci%C3%B3n%20por%20categor%C3%ADa.png?raw=true)

---

## 🔍 Insights
- **Rio Cuarto y Córdoba** concentran el 48% de ingresos.
- **Agustina Flores** representa el mayor ticket (riesgo de dependencia).
- Categorías pequeñas (Congelados y Carnes) son oportunidad para crecer.

---

## ✅ Conclusiones y Recomendaciones
### 1. Geografía
- Expandir en **Villa María** y **Mendiolaza** con campañas locales.
- Fidelización en **Alta Gracia** y **Carlos Paz**.

### 2. Clientes
- Programa de **fidelización y referidos**.
- Upselling a clientes medianos.

### 3. Mix de Productos
- Impulsar **Congelados y Carnes** (packs, suscripciones).
- Cross-selling entre **Alimentos y Limpieza**.

### 4. Marketing
- Campañas digitales segmentadas.
- Promociones estacionales.
- Contenido educativo (recetas, tips).

### 5. KPI
- Crecimiento por ciudad y categoría.
- Reducir dependencia de top clientes (<10%).

-------------------------------------
# SPRING 03

## OBJETIVO: 

Dado que parte de este análisis fue enfocarnos en las ventas y el crecimiento porcentual de esta, el objetivo que escogeremos será **predecir el importe de las compras**

*Relevancia para el negocio*

El importe representa el valor monetario de cada transacción. Predecirlo permite estimar ingresos futuros, planificar inventarios y definir estrategias de marketing.
Es una variable continua que refleja el impacto económico directo, por lo que es más útil para decisiones estratégicas que una clasificación (por ejemplo, “compra sí/no”).

*Disponibilidad de datos*

Cuento con una dataset ya preparada y trabajada (ventas_final), el campo importe está presente y limpio, con correlación lógica con otras variables como cantidad, precio_unitario, ciudad, medio_pago y categoría.
Esto facilita construir un modelo supervisado con suficientes ejemplos.

*Aplicación práctica*

Predecir el importe ayuda a proyectar ventas mensuales, calcular presupuestos y evaluar campañas.
Es más granular que clasificar clientes, porque no solo indica si habrá compra, sino cuánto se espera vender.

## ALGORITMO ELEGIDO:

El algoritmo que escoegermos será **Linear Regression**

*Simplicidad y transparencia*

Es el modelo más básico para problemas de regresión, fácil de interpretar y explicar (coeficientes muestran el peso de cada variable).
Ideal para una primera aproximación antes de pasar a modelos más complejos.

*Recomendación académica*

En clases se indicó que para variables continuas se utiliza LinearRegression como ejemplo inicial (flujo: fit(), predict(), métricas como MAE, RMSE, R²).

*Benchmark inicial*

Aunque no sea el más preciso, sirve como referencia para comparar con modelos más avanzados (Random Forest, Gradient Boosting).
Permite validar si las relaciones entre variables son aproximadamente lineales.

*Escenario educativo*

Es parte del aprendizaje práctico: entender cómo funciona un modelo simple antes de aplicar técnicas más sofisticadas.

## ENTRADAS X / ENTRADAS Y

### Variable Objetivo (Y)

*Importe:* Es el valor monetario total de la compra. Es una variable continua, por lo que corresponde a un problema de regresión.

### Variables Predictoras (X)

Variables que influyen en el importe

*Variables numéricas:*

- Cantidad → número de unidades compradas.
- Precio_unitario → precio por unidad del producto.

*Variables categóricas (convertidas con OneHotEncoder):*

- Ciudad → ubicación del cliente (puede influir en el ticket promedio).
- Medio_pago → método de pago (efectivo, tarjeta, QR, transferencia).
- Categoria → categoría del producto (Alimentos, Limpieza, etc.).

### Justificación de estas variables:

- Cantidad y precio unitario son directamente proporcionales al importe.
- Ciudad y medio de pago pueden reflejar patrones de consumo y poder adquisitivo.
- Categoría puede influir en el rango de precios (ej. alimentos vs limpieza).
- 

## MÉTRICAS DE EVALUACIÓN

Las métricas de evaluación que calcularemos serán

1. **$R^2$ (Coeficiente de Determinación):** El $R^2$ mide el poder explicativo del modelo, es decir, qué porcentaje de la variación total de la variable objetivo (Y) es explicado por las variables predictoras (X).
2. **RMSE (Error Cuadrático Medio de la Raíz):** El RMSE mide la magnitud promedio del error del modelo en las unidades de la variable objetivo (pesos, en su caso).
3. **MAE (Error Absoluto Medio):** El MAE también mide la magnitud promedio del error en las unidades de la variable objetivo, pero lo hace de forma más directa y simple.

### MODELO ML IMPLEMENTADO

El modelo utilizado para este análisis fue **LinearRegression** de scikit-learn bajo el enfoque de **Aprendizaje Supervisado**

Importamos librerías necesarias para el entrenamiento del modelo y cálculos de nuestras métricas

    from sklearn.model_selection import train_test_split
    from sklearn.linear_model import LinearRegression
    from sklearn.preprocessing import OneHotEncoder
    from sklearn.compose import ColumnTransformer
    # Importamos todas las métricas de evaluación necesarias
    from sklearn.metrics import mean_squared_error, r2_score, mean_absolute_error 


### DIVISIÓN TRAIN /TEST Y ENTRENAMIENTO

Dividimos los datos en train and test (70%-30%)

    X_train, X_test, y_train, y_test = train_test_split(
        X_procesado, 
        y, 
        test_size=0.30, 
        random_state=42 # Semilla para reproducibilidad
    )

Entrenamos el modelo (`LinearRegression`)

    modelo_v4 = LinearRegression()
    modelo_v4.fit(X_train, y_train)

### PREDICCIONES Y MÉTRICAS CALCULADAS

Obtenermos las predicciones (`y_pred`) para el conjunto de prueba

    y_pred_final = modelo_v4.predict(X_test)

Evaluamos el Modelo

    r2_final = r2_score(y_test, y_pred_final)
    rmse_final = np.sqrt(mean_squared_error(y_test, y_pred_final))
    mae_final = mean_absolute_error(y_test, y_pred_final)

Las métricas obtenidas confirman que el modelo es altamente predictivo del importe total de la compra.


| **Métrica**                     | **Valor**      | **Interpretación**                                                                                                                                                                                                 |
|---------------------------------|---------------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| $R^2$ (Varianza Explicada)      | **0.9067**     | **Alta Capacidad Explicativa:** El modelo explica el 90.67% de la variación total en el importe de la compra. Las variables elegidas son los factores clave que impulsan el gasto total.                        |
| RMSE (Error Cuadrático Medio)   | **3,617.57**   | **Sensibilidad a Errores Grandes:** El error promedio es de **3,617.57** pesos. Sugiere que existen algunas transacciones con desviaciones muy altas que inflan esta métrica debido a la penalización por elevación al cuadrado. |
| MAE (Error Absoluto Medio)      | **2,740.81**   | **Error Típico Promedio:** El error absoluto promedio es de **2,740.81** pesos. En un caso típico, la predicción del modelo se desvía del importe real por esta cantidad.                                       |

### RESULTADOS EN GRÁFICOS

#### Gráfico de Rendimiento
Visualización del error: Muestra que tan cerca estuvieron las predicciones de los valores reales

**Gráfico de Dispersión: Predicción vs. Realidad**
Este es el gráfico más importante. Muestra las predicciones (y_pred_final) en el eje X frente a los valores reales (y_test) en el eje Y.
- Interpretación: Si todos los puntos se alinean perfectamente a lo largo de la línea diagonal (donde $y=x$), el $R^2$ sería 1.00. Su alta $R^2$ (0.9067) se reflejará en una nube de puntos muy estrecha y cercana a la diagonal.

![alt text](https://github.com/Alonso20220/Entregable02/blob/main/Grafico%20de%20dispersi%C3%B3n.png?raw=true)

#### Gráfico de Diagnóstico

Validación de supuestos: Muestra si el modelo de Regresión Lineal es apropiado para los datos 

Este gráfico muestra el error del modelo (el residuo, que es $Real - Predicción$) en el eje Y, frente a los valores predichos en el eje X.
- **Interpretación:** Para que la Regresión Lineal sea válida, los residuos deben estar **distribuidos de forma aleatoria** alrededor de la línea cero (sin patrones de embudo o curvas). Cualquier patrón (como forma de "U" o de "cono") sugiere que el modelo tiene sesgos o que un modelo no lineal sería mejor.

![alt text](https://github.com/Alonso20220/Entregable02/blob/main/Grafico%20de%20residuos.png?raw=true)

### CONCLUSIONES DEL MODELO APLICADO

El modelo es muy bueno para un análisis de negocio (explicando más del 90% de la varianza), pero no es perfecto para una contabilidad precisa.

- Comparación RMSE vs. MAE: El hecho de que el RMSE (3,617) sea significativamente mayor que el MAE (2,740) es crucial.     
  - **Diferencia:** 3,617 - 2,740 = 877
  - **Significado:** La regresión lineal ha encontrado un buen ajuste para la mayoría de las transacciones (reflejado en el MAE bajo), pero hay un **pequeño número de transacciones atípicas** (outliers) donde el modelo se equivoca por mucho, elevando desproporcionadamente el RMSE.
- I**mplicaciones de Negocio:**
  - Puedes usar el modelo con confianza para **proyectar ingresos** o para clasificar clientes (alto gasto vs. bajo gasto).
  - El error de **2,740** pesos representa tu **margen de incertidumbre promedio** en la predicción.
  
- **Potencial de Mejora:** El error restante (el 9.33 no explicado y los 2,740 pesos de error) se debe probablemente a:
  - **Falta de Variedad de Productos:** (p. ej., número de categorías distintas en la compra).
  - **Efectos no Lineales:** La Regresión Lineal asume relaciones aditivas. Modelos más complejos como Random Forest o Gradient Boosting podrían capturar mejor las interacciones no lineales entre *cantidad_total* y *precio_promedio* y reducir el RMSE/MAE.

