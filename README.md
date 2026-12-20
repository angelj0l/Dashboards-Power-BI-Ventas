# Dashboards de ventas en Power BI

Dos dashboards de ventas construidos en Power BI, con KPIs, medidas DAX y una narrativa orientada a decisiones de negocio.

**Herramientas:** Power BI, DAX, modelado de datos, storytelling con datos (modelo SCQA).

| Proyecto | Pregunta de negocio | Carpeta |
|---|---|---|
| Andes Retail Group | ¿Cómo evolucionaron los ingresos de 2024 a 2025 y dónde se origina la caída? | [`andes-retail/`](andes-retail) |
| Andes Capital Real Estate | ¿Qué propiedades, canales y clientes generan el ingreso y cómo se comportan los clientes con el tiempo? | [`andes-real-estate/`](andes-real-estate) |

---

## 1. Andes Retail Group

Dashboard de dos vistas, un resumen ejecutivo y un detalle, con ventas de 2024 y 2025 en Perú, Chile y Colombia.

**Resultados**
- Ingresos de 5,53 M, costos de 3,59 M y **margen de ganancia del 35 %**.
- Perú (2,2 M) y Chile (2,0 M) concentran la mayor parte de las ventas; Colombia aporta 1,3 M.
- Los ingresos de 2025 **cayeron un 7 %** (-195 mil) frente a 2024.
- La caída está concentrada en la **temporada de verano** (de 1,2 M a 1,0 M) y en el **segmento Premium** (de 1,4 M a 1,2 M), lo que redujo las ventas de ticket alto (de 2,1 M a 1,9 M).

**Recomendación:** priorizar una campaña de retención y reactivación del segmento Premium antes de la próxima temporada de verano.

**Diseño:** KPIs de ingresos, costos, margen y variación anual; evolución mensual, comparación por país y categoría; en el detalle, comparación por estación, nivel de venta y segmento de cliente, con una tabla por país y año.

![Andes Retail, resumen](andes-retail/resumen.png)
![Andes Retail, detalle](andes-retail/detalle.png)

---

## 2. Andes Capital Real Estate

Dashboard de tres páginas sobre **8.500 ventas de propiedades** en Ciudad de México y Bogotá (2023 y 2024).

**Resultados**
- Ingreso total de 6,01 mil M, ticket promedio de 707 mil y comisión total de 200,6 M.
- **Crecimiento del 11,14 % en 2024** frente a 2023 (medida DAX de crecimiento interanual).
- Las **casas** generan el mayor ingreso (37 %), pero los **departamentos** concentran el 60 % de las ventas con un ticket cinco veces menor al de las propiedades comerciales.
- El canal **Corredor** aporta más del doble de ingreso que el canal Directo.
- Los compradores de **primera vez** son el segmento que más ingreso aporta.
- Una **matriz de cohortes** muestra las compras de cada grupo de clientes según su mes de primera compra.

**Diseño:** overview ejecutivo (KPIs, evolución mensual, ciudad y crecimiento interanual), análisis comercial (tipo de propiedad, canal y segmento, con formato condicional) y análisis de cohortes. Incluye tabla de fechas y medidas DAX de ingresos, ticket, comisión, participación y crecimiento.

![Inmobiliario, overview](andes-real-estate/overview.png)
![Inmobiliario, análisis comercial](andes-real-estate/analisis_comercial.png)
![Inmobiliario, cohortes](andes-real-estate/cohortes.png)

---

## Estructura del repositorio

```
dashboards-power-bi-ventas/
├── README.md
├── andes-retail/
│   ├── resumen.png
│   └── detalle.png
└── andes-real-estate/
    ├── overview.png
    ├── analisis_comercial.png
    └── cohortes.png
```

📁 **Archivos .pbix:** ENLACE_DRIVE_PENDIENTE

Los datos provienen del programa Data Analyst de TripleTen.

---

**Autor:** Ángel José Oyola Linares · [LinkedIn](https://www.linkedin.com/in/angel-oyola) · angeljol2011@gmail.com
