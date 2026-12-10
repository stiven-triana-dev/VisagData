# VisagData — Análisis de ventas de VisagShop

[![Datos](https://github.com/stiven-triana-dev/VisagData/actions/workflows/datos.yml/badge.svg)](https://github.com/stiven-triana-dev/VisagData/actions)
![Python](https://img.shields.io/badge/Python-3.12-3776AB)
![dbt](https://img.shields.io/badge/dbt-1.12-FF694B)
![DuckDB](https://img.shields.io/badge/DuckDB-SQL-FFF000)
![Power BI](https://img.shields.io/badge/Power%20BI-tablero-F2C811)

Proyecto de **análisis de datos** sobre las ventas de [VisagShop](https://github.com/stiven-triana-dev/VisagShop),
una tienda virtual de ropa urbana: de datos crudos y "sucios" a un tablero en Power BI, con cada paso
automatizado y probado.

> **Datos de ejemplo.** Se usa el **catálogo real** de la tienda (108 productos, categorías, precios y
> tallas), pero los clientes y los pedidos son **ficticios**, generados con una semilla fija: los clientes
> solo tienen un código y una ciudad, sin nombres, teléfonos ni direcciones.

## El tablero (Power BI)

![Tablero de ventas de VisagShop en Power BI](powerbi/tablero.png)

Archivo: [`powerbi/VisagData_tablero.pbix`](powerbi/VisagData_tablero.pbix) (se abre con Power BI Desktop, gratis).

- **Modelo estrella:** `fct_ventas` en el centro, relacionada con `dim_productos` y `dim_clientes` (varios a uno).
- **Medidas en DAX:** `Ventas`, `Pedidos`, `Unidades` (sin pedidos cancelados), `Ticket promedio` y `% Cancelación`.
- **Gráficos:** tarjetas de indicadores, ventas por mes, por categoría, top 10 de productos (filtro *N superior*) y por ciudad.
- **Interactivo:** el filtro de categoría de abajo actualiza todo el tablero.
- Las cifras del tablero cuadran con las calculadas por dbt ($438,6 millones en 1.982 pedidos, 10,1 % de cancelación).

```
Ventas          = CALCULATE(SUM(fct_ventas[ingreso]), fct_ventas[estado] <> "cancelado")
Ticket promedio = DIVIDE([Ventas], [Pedidos])
```

## Cómo fluyen los datos

```mermaid
flowchart LR
    G["Python<br/>generar_datos.py"] --> C[("CSV crudos<br/>datos sucios a propósito")]
    C --> S["dbt · staging<br/>limpiar y unificar"]
    S --> M["dbt · marts<br/>modelo estrella"]
    M --> R["dbt · reportes<br/>métricas listas"]
    M --> E["exportar.py"]
    R --> E
    E --> P["Power BI<br/>tablero"]
```

| Capa | Modelos | Qué hace |
| --- | --- | --- |
| **staging** | `stg_productos`, `stg_clientes`, `stg_pedidos`, `stg_items_pedido` | Limpia los datos: unifica ciudades escritas de muchas formas ("bogota", " BOGOTÁ", "B/manga") con un diccionario (`seeds/ciudades.csv`) y métodos de pago ("NEQUI", "Contra entrega") |
| **marts** | `fct_ventas`, `dim_productos`, `dim_clientes` | Modelo estrella: una fila por producto vendido, más dimensiones de producto y cliente (con segmento: Nuevo, Recurrente, Frecuente) |
| **reportes** | `ventas_mensuales`, `ventas_categoria_mes`, `productos_top`, `ventas_por_ciudad`, `ventas_por_talla`, `pedidos_por_estado` | Métricas listas: ingresos, ticket promedio, crecimiento mensual, participación por ciudad, cancelación por método de pago |

## Calidad de los datos

`dbt build` corre **40 pruebas de datos** y **1 prueba unitaria** cada vez:

- **Claves:** sin duplicados ni vacíos; cada pedido apunta a un cliente que existe y cada producto vendido existe en el catálogo.
- **Valores permitidos:** estados, métodos de pago, tipos de venta y segmentos.
- **Limpieza:** si aparece una forma nueva de escribir una ciudad, la prueba falla y avisa qué agregar al diccionario.
- **Cuadre:** el total de ventas del modelo es igual al calculado directamente desde los pedidos (los cruces no pierden ni duplican filas).
- **Prueba unitaria:** el crecimiento mensual y el ticket promedio se calculan bien y los pedidos cancelados no cuentan.

Además, **9 pruebas con pytest** revisan el generador (mismos datos siempre, precios del catálogo real,
nadie compra antes de registrarse, sin datos personales) y el exportador.

La integración continua (GitHub Actions) corre todo y comprueba que los CSV publicados para Power BI
coinciden exactamente con los que produce el pipeline.

## Lo que muestran los datos (de ejemplo)

- **Temporadas:** diciembre es fuerte, enero cae a menos de la mitad, junio sube por la prima y noviembre es el mejor mes.
- **Ciudades:** Lebrija (donde está la tienda) y Bucaramanga concentran más de la mitad de las ventas.
- **Productos:** las gorras lideran en unidades y en ingresos; los pantalones son segundos en ingresos con muchas menos unidades, porque cada uno vale más.
- **Pagos:** la tasa de cancelación es parecida en contraentrega, Nequi y tarjeta (alrededor del 10 %).

## Cómo ejecutarlo

```bash
python -m venv .venv
.venv\Scripts\activate                      # Linux/Mac: source .venv/bin/activate
pip install -r requirements-dev.txt -c constraints.txt

python datos/generar_datos.py               # 1. datos de ejemplo  -> datos/crudos/
dbt build --project-dir transformacion --profiles-dir transformacion   # 2. transformar y probar
python exportar.py                          # 3. CSV para Power BI -> powerbi/datos/
pytest                                      # pruebas en Python
```

> En Windows con *Control de aplicaciones inteligente*, si el comando `dbt` queda bloqueado, se puede
> usar `python -c "from dbt.cli.main import cli; cli(['build', '--project-dir', 'transformacion', '--profiles-dir', 'transformacion'])"`.

La base es un archivo **DuckDB** (`visag_ventas.duckdb`): SQL analítico sin instalar un servidor.

## Tecnologías y por qué

| Tecnología | Para qué | Por qué la elegí |
| --- | --- | --- |
| **Python 3.12** | Generar los datos de ejemplo y exportar los CSV | Con una semilla fija los datos salen iguales cada vez, sin usar datos reales de clientes. |
| **dbt Core 1.12** | Limpiar y modelar con SQL por capas | Cada modelo es un archivo SQL versionado, con sus pruebas de datos al lado. |
| **DuckDB** | La base de datos | SQL analítico sobre un archivo, sin instalar ni pagar un servidor. |
| **Power BI** | El tablero | Es de lo que más piden las ofertas de analista de datos, y Power BI Desktop es gratis. |
| **pytest + ruff** | Probar el generador y el exportador, y mantener el estilo | Revisan que los datos salgan siempre iguales y sin datos personales. |
| **GitHub Actions** | Correr todo en cada cambio | Comprueba que los CSV publicados para Power BI son exactamente los que produce el proceso. |

## Lo que aprendí

1. **No usar datos reales de clientes.** El catálogo es el real, pero los clientes y los pedidos los genero con Python y una semilla fija: no expongo datos personales y los resultados salen iguales cada vez.
2. **Los datos nunca llegan limpios.** Los ensucio a propósito (la misma ciudad como «bogota», « BOGOTÁ» o «B/manga») y los limpio por capas con dbt: en staging unifico, en marts armo el modelo estrella y en reportes dejo las métricas listas.
3. **Que un error de datos falle en voz alta.** Si aparece una forma nueva de escribir una ciudad, dbt falla y dice qué agregar al diccionario, en vez de dejarlo pasar.
4. **Cuadrar los totales.** Al unir tablas es fácil duplicar o perder filas. Por eso comparo el total de ventas del modelo con el calculado directamente desde los pedidos.
5. **Modelo estrella y DAX en Power BI.** Aprendí a relacionar las tablas de varios a uno, a escribir medidas (ventas, pedidos, ticket promedio, % de cancelación) y a revisar que el tablero cuadre con dbt.
6. **Que el resultado se pueda repetir.** Los CSV que lee Power BI se exportan siempre en el mismo orden y en UTF-8, para que las tildes se vean bien, y GitHub Actions comprueba que los publicados son los que produce el proceso.
7. **Fijar las versiones exactas.** `requirements.txt` dice qué necesito; `constraints.txt` dice con qué versión exacta lo probé. Así GitHub Actions no instala un dbt o un DuckDB nuevo un día cualquiera y el proceso falla sin que yo haya cambiado nada.

## Problemas que tuve y cómo los resolví

| Problema | Por qué pasaba | Cómo lo resolví |
| --- | --- | --- |
| El comando `dbt` no arrancaba en mi computador. | El Control de aplicaciones inteligente de Windows bloquea su ejecutable. | Lo corro desde Python con `dbt.cli.main` (el comando está en «Cómo ejecutarlo»). |
| Una ciudad escrita de varias formas partía sus ventas en varias filas. | Los datos de ejemplo vienen sucios a propósito, como en la vida real. | Un diccionario (`seeds/ciudades.csv`) las unifica y una prueba avisa si aparece una forma nueva. |
| Un cruce de tablas podía duplicar o perder ventas sin que se notara. | Al unir pedidos, productos y clientes, una relación mal hecha multiplica filas. | Una prueba de cuadre compara el total del modelo con el total de los pedidos. |
| `duckdb>=1.1` dejaba abierta la versión de DuckDB. | Cada ejecución de GitHub Actions podía instalar una versión grande nueva, con cambios que rompen. | `constraints.txt` fija las 66 librerías con las versiones que pasan las pruebas; GitHub Actions instala con `-c constraints.txt`. |

## Mantenimiento

| Qué | Versión | Hasta cuándo tiene soporte | Qué hacer entonces |
| --- | --- | --- | --- |
| Python | 3.12 | Octubre de 2028 | Subir la versión en GitHub Actions, regenerar `constraints.txt` y correr el proceso completo. |
| dbt y DuckDB | Fijos en `constraints.txt` | — | Para actualizarlos: instalar en un entorno limpio, `pip freeze > constraints.txt` y comprobar que los CSV publicados no cambien. |

## Autor

**Stiven** — Estudiante de Ingeniería de Sistemas · San Gil, Colombia
[GitHub](https://github.com/stiven-triana-dev) · [Portafolio](https://stiven-triana-dev.github.io)
