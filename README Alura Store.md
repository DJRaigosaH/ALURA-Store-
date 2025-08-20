# 📊 Análisis de Ventas de Tiendas - Alura Store

![Análisis de Datos](https://img.shields.io/badge/Análisis-de_Ventas-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

## 📌 Tabla de Contenidos

1. [Análisis de Facturación Total por Tienda](#-análisis-de-facturación-total-por-tienda)
2. [Análisis de Ventas por Categoría](#-análisis-de-ventas-por-categoría)
3. [Análisis de Calificación Promedio por Tienda](#-análisis-de-calificación-promedio-por-tienda)
4. [Análisis de Productos Más y Menos Vendidos](#-análisis-de-productos-más-y-menos-vendidos)
5. [Análisis de Costo Promedio de Envío por Tienda](#-análisis-de-costo-promedio-de-envío-por-tienda)
6. [Análisis de Facturación con Manejo de Inconsistencias](#-análisis-de-facturación-con-manejo-de-inconsistencias)
7. [Análisis Detallado de Ventas por Categoría](#-análisis-detallado-de-ventas-por-categoría)

---

## 📊 Análisis de Facturación Total por Tienda

![Análisis de Datos](https://img.shields.io/badge/Análisis-Facturación_Total-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un análisis integral de las ventas de cuatro tiendas (Tienda 1, Tienda 2, Tienda 3 y Tienda 4) para ayudar al señor Juan a tomar una decisión estratégica sobre cuál tienda vender para invertir en un nuevo negocio.

El análisis se centra en tres métricas clave:
- **Facturación total** de cada tienda
- **Calificación promedio** de los clientes
- **Costo promedio de envío** desde cada tienda

### 🎯 Propósito

El objetivo principal es identificar la tienda con el menor desempeño en términos de facturación, lo que permitirá al señor Juan decidir cuál tienda debería vender para reinvertir en un nuevo negocio.

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install pandas matplotlib seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   ```

2. **Cargar los datos de las tiendas** (debes tener los DataFrames previamente cargados):
   ```python
   # Suponiendo que ya tienes los DataFrames cargados desde sus fuentes
   dataframes = [tienda, tienda2, tienda3, tienda4]
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Procesamiento de Datos
- Manejo inteligente de los nombres inconsistentes de columnas
- Conversión de columnas a tipos numéricos
- Limpieza de datos nulos
- Cálculo de métricas clave:
  - Facturación total (Precio × Cantidad de cuotas)
  - Calificación promedio
  - Costo promedio de envío

#### 3. Análisis y Visualización
- Creación de un DataFrame con los resultados
- Ordenamiento por facturación descendente
- Generación de gráficos para visualizar los resultados

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás:

1. **Un resumen tabular** que muestra:
   - Facturación total de cada tienda (en COP)
   - Calificación promedio de los clientes (escala de 1-5)
   - Costo promedio de envío (en COP)

2. **Un gráfico de barras** que visualiza la facturación total por tienda, permitiendo una comparación rápida y clara.

3. **La recomendación final** indicando cuál tienda tiene la menor facturación y por lo tanto debería ser vendida.

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Nombres de columnas inconsistentes**: Maneja la variación entre "Cantidad de cuotas" y "Cantidad"
- **Tipos de datos**: Convierte columnas a numérico de forma segura usando `pd.to_numeric(..., errors='coerce')`
- **Valores nulos**: Elimina filas con valores nulos en columnas críticas después de la conversión
- **Manejo de errores**: Captura y muestra errores específicos para cada tienda sin detener el análisis completo

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV o tener los DataFrames ya creados
- El código maneja automáticamente las inconsistencias en los nombres de columnas, pero verifica que los DataFrames tengan las columnas necesarias
- Si encuentras errores, revisa que los nombres de las columnas en tus DataFrames coincidan con los esperados por el código

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "Los datos son el nuevo petróleo" - Clive Humby  
> Este análisis proporciona la información necesaria para tomar decisiones estratégicas basadas en datos reales.

---

## 📊 Análisis de Ventas por Categoría

![Análisis de Datos](https://img.shields.io/badge/Análisis-Ventas_por_Categoría-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un **análisis detallado de ventas por categoría** para las cuatro tiendas de Alura Store (Tienda 1, Tienda 2, Tienda 3 y Tienda 4). El análisis ayuda al señor Juan a comprender qué categorías de productos tienen mayor y menor demanda en cada establecimiento, lo cual es fundamental para optimizar el inventario y tomar decisiones estratégicas.

### 🎯 Propósito

El objetivo principal es:
- Identificar las categorías más y menos vendidas en cada tienda
- Visualizar la distribución de ventas por categoría
- Proporcionar insights para optimizar el inventario y enfocar esfuerzos en categorías con mayor demanda

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn
  - numpy
- DataFrames ya cargados con los datos de las tiendas

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   import numpy as np
   ```

2. **Cargar los datos de las tiendas** (debes tener los DataFrames previamente cargados):
   ```python
   # Suponiendo que ya tienes los DataFrames cargados desde sus fuentes
   dataframes = [tienda, tienda2, tienda3, tienda4]
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Procesamiento de Datos
- Manejo inteligente de los nombres de columnas
- Conversión de columnas a tipos numéricos
- Limpieza de datos nulos
- Cálculo del monto de venta (Precio × Cantidad de cuotas)
- Agrupación por categoría para calcular las ventas totales

#### 3. Análisis y Visualización
- Identificación de categorías más y menos vendidas
- Generación de gráficos de barras para visualizar las ventas por categoría
- Presentación de las TOP 5 categorías con sus porcentajes
- Manejo robusto de casos sin datos

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás para cada tienda:

1. **Resumen estadístico** que muestra:
   - Número total de categorías
   - Categoría más vendida con su monto en COP
   - Categoría menos vendida con su monto en COP

2. **Gráfico de barras** que visualiza:
   - Ventas por categoría
   - Etiquetas de valor claras (en formato legible: "$2.5M" para montos altos)
   - Rotación adecuada de etiquetas para mejor lectura

3. **Tabla TOP 5** que detalla:
   - Las 5 categorías más vendidas
   - Monto de ventas en COP para cada categoría
   - Porcentaje del total de ventas representado por cada categoría

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Nombres de columnas específicos**: Maneja la columna "Cantidad de cuotas" como la cantidad de productos vendidos
- **Tipos de datos**: Convierte columnas a numérico de forma segura usando `pd.to_numeric(..., errors='coerce')`
- **Valores nulos**: Elimina filas con valores nulos en columnas críticas después de la conversión
- **Manejo de errores**: Captura y muestra errores específicos para cada tienda sin detener el análisis completo
- **Formato inteligente de etiquetas**: Muestra montos en formato legible (ej: "$2.5M" para montos altos)
- **Protección contra datos vacíos**: Maneja adecuadamente los casos donde no hay datos disponibles para mostrar

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV o tener los DataFrames ya creados
- Verifica que los DataFrames tengan las columnas necesarias: 'Precio', 'Cantidad de cuotas', 'Categoría del Producto'
- El código maneja automáticamente la conversión de tipos, pero asegúrate de que los datos originales no tengan formatos inusuales
- Si encuentras errores, revisa que los DataFrames estén correctamente cargados y que contengan datos válidos

### 📊 Ejemplo de Salida

```
=== ANÁLISIS DE VENTAS POR CATEGORÍA ===

Tienda 1
- Total de categorías: 12
- Categoría más vendida: Electrónicos ($24,567,890.00 COP)
- Categoría menos vendida: Instrumentos musicales ($125,000.00 COP)

=== TOP 5 CATEGORÍAS - Tienda 1 ===
- Electrónicos             $24,567,890.00 COP (45.2%)
- Electrodomésticos       $18,345,670.00 COP (33.8%)
- Muebles                 $7,890,120.00 COP (14.5%)
- Libros                  $2,345,670.00 COP (4.3%)
- Deportes y diversión    $1,234,560.00 COP (2.3%)
```

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "Entender qué productos se venden mejor es la clave para optimizar el inventario y maximizar los ingresos"  
> Este análisis proporciona la información necesaria para tomar decisiones estratégicas basadas en datos reales sobre el desempeño de las categorías en cada tienda.

---

## 📊 Análisis de Calificación Promedio por Tienda

![Análisis de Datos](https://img.shields.io/badge/Análisis-Calificación_Promedio-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un análisis **exclusivamente de la calificación promedio** de cada tienda para ayudar al señor Juan a entender la satisfacción de los clientes en cada establecimiento.

### 🎯 Propósito

El objetivo principal es:
- Calcular la calificación promedio (escala de 1 a 5) para cada tienda
- Analizar la distribución completa de calificaciones (cuántas reseñas de 1, 2, 3, 4 y 5 estrellas)
- Identificar tiendas que podrían necesitar mejoras en su servicio al cliente

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn
  - numpy
- DataFrames ya cargados con los datos de las tiendas

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   import numpy as np
   ```

2. **Cargar los datos de las tiendas** (debes tener los DataFrames previamente cargados):
   ```python
   # Suponiendo que ya tienes los DataFrames cargados desde sus fuentes
   dataframes = [tienda, tienda2, tienda3, tienda4]
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Procesamiento de Datos
- Manejo inteligente de los nombres de columnas
- Conversión de calificaciones a numérico
- Limpieza de datos nulos
- Cálculo de calificación promedio
- Análisis de distribución de calificaciones

#### 3. Análisis y Visualización
- Cálculo de calificación promedio para cada tienda
- Generación de gráficos de barras para visualizar calificaciones
- Presentación de la distribución completa de calificaciones (1-5 estrellas)
- Identificación de la tienda con mejor y peor calificación

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás para cada tienda:

1. **Resumen estadístico** que muestra:
   - Total de reseñas
   - Calificación promedio (escala de 1-5)
   - Distribución de calificaciones (porcentaje de 1, 2, 3, 4 y 5 estrellas)

2. **Gráfico principal** que visualiza:
   - Calificación promedio comparativa entre todas las tiendas
   - Etiquetas claras con valores exactos
   - Escala de 1-5 claramente definida

3. **Gráficos detallados** que muestran:
   - Distribución completa de calificaciones para cada tienda
   - Número de reseñas por nivel de calificación

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Nombres de columnas específicos**: Maneja la columna "Calificación" de manera consistente
- **Tipos de datos**: Convierte calificaciones a numérico de forma segura
- **Valores nulos**: Elimina filas con valores nulos en la columna de calificación
- **Manejo de errores**: Captura y muestra errores específicos para cada tienda
- **Visualización inteligente**: Ajusta la escala del gráfico para mostrar claramente la escala de 1-5

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV o tener los DataFrames ya creados
- Verifica que los DataFrames tengan la columna necesaria: 'Calificación'
- El código maneja automáticamente la conversión de tipos, pero asegúrate de que los datos originales no tengan formatos inusuales
- Si encuentras errores, revisa que los DataFrames estén correctamente cargados y que contengan datos válidos

### 📊 Ejemplo de Salida

```
=== ANÁLISIS DE CALIFICACIÓN PROMEDIO POR TIENDA ===

TIENDA 1
- Total de reseñas: 150
- Calificación promedio: 4.25 de 5
  Distribución de calificaciones:
  - 1 estrellas: 10 reseñas (6.7%)
  - 2 estrellas: 15 reseñas (10.0%)
  - 3 estrellas: 25 reseñas (16.7%)
  - 4 estrellas: 40 reseñas (26.7%)
  - 5 estrellas: 60 reseñas (40.0%)
```

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "La satisfacción del cliente es el corazón del éxito empresarial"  
> Este análisis proporciona la información necesaria para identificar qué tienda podría necesitar mejoras en su servicio al cliente.

---

## 📊 Análisis de Productos Más y Menos Vendidos

![Análisis de Datos](https://img.shields.io/badge/Análisis-Productos_Más_y_Menos_Vendidos-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un análisis **exclusivamente de los productos más y menos vendidos** de cada tienda para ayudar al señor Juan a entender qué productos tienen mayor y menor demanda en cada establecimiento.

### 🎯 Propósito

El objetivo principal es:
- Identificar los productos más y menos vendidos en cada tienda
- Visualizar la distribución de ventas por producto
- Proporcionar insights para optimizar el inventario y enfocar esfuerzos en productos con mayor demanda

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn
  - numpy
- DataFrames ya cargados con los datos de las tiendas

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   import numpy as np
   ```

2. **Cargar los datos de las tiendas** (debes tener los DataFrames previamente cargados):
   ```python
   # Suponiendo que ya tienes los DataFrames cargados desde sus fuentes
   dataframes = [tienda, tienda2, tienda3, tienda4]
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Procesamiento de Datos
- Manejo inteligente de los nombres de columnas
- Conversión de cantidad a numérico
- Limpieza de datos nulos
- Cálculo de unidades vendidas por producto
- Identificación de productos más y menos vendidos

#### 3. Análisis y Visualización
- Cálculo de TOP 5 y BOTTOM 5 productos para cada tienda
- Generación de gráficos de barras para visualizar productos más vendidos
- Presentación de tablas detalladas con productos y unidades vendidas
- Comparación entre tiendas de los productos más y menos vendidos

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás para cada tienda:

1. **Resumen estadístico** que muestra:
   - Total de productos distintos
   - Producto más vendido con unidades vendidas
   - Producto menos vendido con unidades vendidas

2. **Gráficos TOP 5** que visualizan:
   - Los 5 productos más vendidos
   - Unidades vendidas para cada producto
   - Etiquetas claras con valores exactos

3. **Gráficos BOTTOM 5** que visualizan:
   - Los 5 productos menos vendidos
   - Unidades vendidas para cada producto
   - Etiquetas claras con valores exactos

4. **Tablas detalladas** que muestran:
   - Los TOP 5 productos más vendidos
   - Los TOP 5 productos menos vendidos

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Nombres de columnas específicos**: Maneja la columna "Cantidad de cuotas" como la cantidad de productos vendidos
- **Tipos de datos**: Convierte cantidades a numérico de forma segura
- **Valores nulos**: Elimina filas con valores nulos en columnas críticas
- **Manejo de errores**: Captura y muestra errores específicos para cada tienda
- **Visualización inteligente**: Ajusta la escala y formato de etiquetas para mejor legibilidad

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV o tener los DataFrames ya creados
- Verifica que los DataFrames tengan las columnas necesarias: 'Producto', 'Cantidad de cuotas'
- El código maneja automáticamente la conversión de tipos, pero asegúrate de que los datos originales no tengan formatos inusuales
- Si encuentras errores, revisa que los DataFrames estén correctamente cargados y que contengan datos válidos

### 📊 Ejemplo de Salida

```
TIENDA 1
- Total de productos distintos: 25
- Producto MÁS vendido: Ciencia de datos con Python (150 unidades)
- Producto MENOS vendido: Guitarra acústica (5 unidades)

=== TOP 5 PRODUCTOS MÁS VENDIDOS - TIENDA 1 ===
- Ciencia de datos con Python    150 unidades
- TV LED UHD 4K                  120 unidades
- Microondas                     95 unidades
- Modelado predictivo            87 unidades
- Cama king                      76 unidades

=== TOP 5 PRODUCTOS MENOS VENDIDOS - TIENDA 1 ===
- Guitarra acústica              5 unidades
- Pandereta                      8 unidades
- Cubo mágico 8x8                12 unidades
- Olla de presión                15 unidades
- Vaso térmico                   18 unidades
```

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "Entender qué productos se venden mejor es la clave para optimizar el inventario y maximizar los ingresos"  
> Este análisis proporciona la información necesaria para tomar decisiones estratégicas basadas en datos reales sobre el desempeño de los productos en cada tienda.

---

## 📊 Análisis de Costo Promedio de Envío por Tienda

![Análisis de Datos](https://img.shields.io/badge/Análisis-Costo_Promedio_de_Envío-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un análisis **exclusivamente del costo promedio de envío** de cada tienda para ayudar al señor Juan a entender los costos logísticos asociados con cada establecimiento.

### 🎯 Propósito

El objetivo principal es:
- Calcular el costo promedio de envío para cada tienda
- Analizar la distribución completa de costos de envío
- Identificar tiendas con costos logísticos ineficientes que podrían estar afectando su rentabilidad

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn
  - numpy
- DataFrames ya cargados con los datos de las tiendas

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   import numpy as np
   ```

2. **Cargar los datos de las tiendas** (debes tener los DataFrames previamente cargados):
   ```python
   # Suponiendo que ya tienes los DataFrames cargados desde sus fuentes
   dataframes = [tienda, tienda2, tienda3, tienda4]
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Procesamiento de Datos
- Manejo inteligente de los nombres de columnas
- Conversión de costo de envío a numérico
- Limpieza de datos nulos
- Cálculo de costo promedio de envío
- Análisis estadístico (mínimo, mediana, máximo)
- Categorización en rangos para mejor comprensión

#### 3. Análisis y Visualización
- Cálculo de costo promedio para cada tienda
- Generación de gráficos de barras para visualizar costos promedio
- Presentación de distribución de costos en rangos
- Comparación entre tiendas de los costos de envío

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás para cada tienda:

1. **Resumen estadístico** que muestra:
   - Total de envíos analizados
   - Costo promedio de envío
   - Rango de costos (mínimo - máximo)
   - Mediana de costos
   - Distribución de costos en rangos

2. **Gráfico principal** que visualiza:
   - Costo promedio de envío comparativo entre todas las tiendas
   - Etiquetas claras con valores exactos
   - Escala adecuada para mostrar diferencias

3. **Gráficos detallados** que muestran:
   - Distribución completa de costos de envío para cada tienda
   - Número de envíos en cada rango de costo

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Nombres de columnas específicos**: Maneja la columna "Costo de envío" de manera consistente
- **Tipos de datos**: Convierte costos a numérico de forma segura
- **Valores nulos**: Elimina filas con valores nulos en la columna de costo de envío
- **Manejo de errores**: Captura y muestra errores específicos para cada tienda
- **Categorización inteligente**: Divide los costos en rangos lógicos para mejor interpretación

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV o tener los DataFrames ya creados
- Verifica que los DataFrames tengan la columna necesaria: 'Costo de envío'
- El código maneja automáticamente la conversión de tipos, pero asegúrate de que los datos originales no tengan formatos inusuales
- Si encuentras errores, revisa que los DataFrames estén correctamente cargados y que contengan datos válidos

### 📊 Ejemplo de Salida

```
TIENDA 1
- Total de envíos analizados: 150
- Costo promedio de envío: $15,250.00 COP
- Rango de costos: $2,500.00 - $45,000.00 COP
- Mediana de costos: $14,800.00 COP
  Distribución de costos de envío:
  - < $5k: 20 envíos (13.3%)
  - $5k-$10k: 45 envíos (30.0%)
  - $10k-$15k: 35 envíos (23.3%)
  - $15k-$20k: 30 envíos (20.0%)
  - $20k-$25k: 15 envíos (10.0%)
  - > $25k: 5 envíos (3.3%)
```

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "Los costos logísticos pueden hacer o romper la rentabilidad de un negocio"  
> Este análisis ayuda a identificar qué tienda tiene mayores costos logísticos que podrían estar afectando su rentabilidad.

---

## 📊 Análisis de Facturación con Manejo de Inconsistencias

![Análisis de Datos](https://img.shields.io/badge/Análisis-Facturación_con_Inconsistencias-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un análisis integral de las ventas de cuatro tiendas (Tienda 1, Tienda 2, Tienda 3 y Tienda 4) para ayudar al señor Juan a tomar una decisión estratégica sobre cuál tienda vender para invertir en un nuevo negocio.

El análisis se centra en la facturación total de cada tienda, con un **manejo especializado de las inconsistencias en los datos**, especialmente la variación en el nombre de la columna de cantidad ("Cantidad" vs "Cantidad de cuotas").

### 🎯 Propósito

El objetivo principal es identificar la tienda con el menor desempeño en términos de facturación, lo que permitirá al señor Juan decidir cuál tienda debería vender para reinvertir en un nuevo negocio.

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn
  - numpy
  - os

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   import numpy as np
   import os
   ```

2. **Cargar los datos de las tiendas** (debes tener los archivos CSV en tu directorio):
   ```python
   archivos = ['tienda_1 .csv', 'tienda_2.csv', 'tienda_3.csv', 'tienda_4.csv']
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Manejo Inteligente de Inconsistencias
- Detección automática de encabezados
- Manejo del espacio en el nombre del archivo "tienda_1 .csv"
- Renombrado consistente de columnas ("Cantidad de cuotas" → "Cantidad")
- Identificación de variantes de nombres de columnas

#### 3. Procesamiento de Datos
- Conversión de columnas a tipos numéricos
- Limpieza de datos nulos
- Cálculo de métricas clave:
  - Facturación total (Precio × Cantidad)
  - Ventas por categoría
  - Productos más y menos vendidos

#### 4. Análisis y Visualización
- Creación de un DataFrame con los resultados
- Ordenamiento por facturación descendente
- Generación de gráficos para visualizar los resultados

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás:

1. **Un resumen tabular** que muestra:
   - Facturación total de cada tienda (en COP)
   - Categoría más vendida por tienda
   - Producto más y menos vendido por tienda

2. **Un gráfico de barras** que visualiza la facturación total por tienda, permitiendo una comparación rápida y clara.

3. **La recomendación final** indicando cuál tienda tiene la menor facturación y por lo tanto debería ser vendida.

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Detección inteligente de encabezados**: Lee la primera fila para determinar si el archivo tiene encabezados
- **Manejo del espacio en nombres de archivos**: Maneja "tienda_1 .csv" y "tienda_1.csv" de manera consistente
- **Renombrado de columnas**: Convierte "Cantidad de cuotas" a "Cantidad" para consistencia
- **Identificación de variantes**: Busca columnas relacionadas con "cantidad" si no encuentra las variantes estándar
- **Tipos de datos**: Convierte columnas a numérico de forma segura usando `pd.to_numeric(..., errors='coerce')`
- **Valores nulos**: Elimina filas con valores nulos en columnas críticas después de la conversión

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV en tu entorno
- El código maneja automáticamente las inconsistencias en los nombres de columnas y archivos
- Si encuentras errores, verifica que los archivos estén correctamente cargados en tu directorio
- El código es robusto frente a variaciones en los formatos de los archivos

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "La consistencia en los datos es tan importante como los datos mismos"  
> Este análisis proporciona una solución robusta para manejar inconsistencias en los datos, asegurando resultados precisos y confiables.

---

## 📊 Análisis Detallado de Ventas por Categoría

![Análisis de Datos](https://img.shields.io/badge/Análisis-Ventas_por_Categoría_Detallado-blue)
![Python](https://img.shields.io/badge/Python-3.7%2B-green)
![Pandas](https://img.shields.io/badge/Librerías-Pandas%2C_Matplotlib%2C_Seaborn-orange)

### 📌 Descripción

Este proyecto realiza un **análisis detallado de ventas por categoría** para las cuatro tiendas de Alura Store (Tienda 1, Tienda 2, Tienda 3 y Tienda 4). El análisis ayuda al señor Juan a comprender qué categorías de productos tienen mayor y menor demanda en cada establecimiento, lo cual es fundamental para optimizar el inventario y tomar decisiones estratégicas.

### 🎯 Propósito

El objetivo principal es:
- Identificar las categorías más y menos vendidas en cada tienda
- Visualizar la distribución de ventas por categoría
- Proporcionar insights para optimizar el inventario y enfocar esfuerzos en categorías con mayor demanda

### 📦 Requisitos Previos

Antes de ejecutar el código, asegúrate de tener:

- Python 3.7 o superior
- Librerías necesarias:
  - pandas
  - matplotlib
  - seaborn
  - numpy
- DataFrames ya cargados con los datos de las tiendas

### ⚙️ Instalación

Para instalar las dependencias necesarias, ejecuta:

```python
!pip install seaborn
```

### 🚀 Uso

1. **Importar las librerías necesarias**:
   ```python
   import pandas as pd
   import matplotlib.pyplot as plt
   import seaborn as sns
   import numpy as np
   ```

2. **Cargar los datos de las tiendas** (debes tener los DataFrames previamente cargados):
   ```python
   # Suponiendo que ya tienes los DataFrames cargados desde sus fuentes
   dataframes = [tienda, tienda2, tienda3, tienda4]
   nombres_tiendas = ["Tienda 1", "Tienda 2", "Tienda 3", "Tienda 4"]
   ```

3. **Ejecutar el análisis**:
   ```python
   # El código procesará los datos y generará los resultados
   ```

### 📂 Estructura del Código

El código está estructurado en las siguientes partes:

#### 1. Configuración Inicial
- Instalación de librerías necesarias
- Importación de las librerías
- Configuración del estilo de visualización con Seaborn

#### 2. Procesamiento de Datos
- Manejo inteligente de los nombres de columnas
- Conversión de columnas a tipos numéricos
- Limpieza de datos nulos
- Cálculo del monto de venta (Precio × Cantidad de cuotas)
- Agrupación por categoría para calcular las ventas totales

#### 3. Análisis y Visualización
- Identificación de categorías más y menos vendidas
- Generación de gráficos de barras para visualizar las ventas por categoría
- Presentación de las TOP 5 categorías con sus porcentajes
- Manejo robusto de casos sin datos

### 📈 Resultados Esperados

Al ejecutar el código, obtendrás para cada tienda:

1. **Resumen estadístico** que muestra:
   - Número total de categorías
   - Categoría más vendida con su monto en COP
   - Categoría menos vendida con su monto en COP

2. **Gráfico de barras** que visualiza:
   - Ventas por categoría
   - Etiquetas de valor claras (en formato legible: "$2.5M" para montos altos)
   - Rotación adecuada de etiquetas para mejor lectura

3. **Tabla TOP 5** que detalla:
   - Las 5 categorías más vendidas
   - Monto de ventas en COP para cada categoría
   - Porcentaje del total de ventas representado por cada categoría

### 🧩 Manejo de Inconsistencias en los Datos

El código incluye un manejo robusto de las inconsistencias en los datos:

- **Nombres de columnas específicos**: Maneja la columna "Cantidad de cuotas" como la cantidad de productos vendidos
- **Tipos de datos**: Convierte columnas a numérico de forma segura usando `pd.to_numeric(..., errors='coerce')`
- **Valores nulos**: Elimina filas con valores nulos en columnas críticas después de la conversión
- **Manejo de errores**: Captura y muestra errores específicos para cada tienda sin detener el análisis completo
- **Formato inteligente de etiquetas**: Muestra montos en formato legible (ej: "$2.5M" para montos altos)
- **Protección contra datos vacíos**: Maneja adecuadamente los casos donde no hay datos disponibles para mostrar

### 💡 Consejos para la Ejecución

- Si estás usando Google Colab, asegúrate de haber cargado los archivos CSV o tener los DataFrames ya creados
- Verifica que los DataFrames tengan las columnas necesarias: 'Precio', 'Cantidad de cuotas', 'Categoría del Producto'
- El código maneja automáticamente la conversión de tipos, pero asegúrate de que los datos originales no tengan formatos inusuales
- Si encuentras errores, revisa que los DataFrames estén correctamente cargados y que contengan datos válidos

### 📊 Ejemplo de Salida

```
=== ANÁLISIS DE VENTAS POR CATEGORÍA ===

Tienda 1
- Total de categorías: 12
- Categoría más vendida: Electrónicos ($24,567,890.00 COP)
- Categoría menos vendida: Instrumentos musicales ($125,000.00 COP)

=== TOP 5 CATEGORÍAS - Tienda 1 ===
- Electrónicos             $24,567,890.00 COP (45.2%)
- Electrodomésticos       $18,345,670.00 COP (33.8%)
- Muebles                 $7,890,120.00 COP (14.5%)
- Libros                  $2,345,670.00 COP (4.3%)
- Deportes y diversión    $1,234,560.00 COP (2.3%)
```

### 🤝 Contribución

Si deseas contribuir a este proyecto:

1. Haz un fork del repositorio
2. Crea una nueva rama (`git checkout -b feature/AmazingFeature`)
3. Realiza tus cambios y haz commit (`git commit -m 'Add some AmazingFeature'`)
4. Haz push a la rama (`git push origin feature/AmazingFeature`)
5. Abre un Pull Request

### 📜 Licencia

Este proyecto está bajo la Licencia MIT - consulta el archivo [LICENSE](LICENSE) para más detalles.

---

> "Entender qué productos se venden mejor es la clave para optimizar el inventario y maximizar los ingresos"  
> Este análisis proporciona la información necesaria para tomar decisiones estratégicas basadas en datos reales sobre el desempeño de las categorías en cada tienda.