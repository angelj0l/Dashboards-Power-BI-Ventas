# Dashboards de ventas en Power BI

Dos dashboards de ventas construidos en Power BI, con KPIs, medidas DAX y una narrativa orientada a decisiones de negocio.

**Herramientas:** Power BI, DAX, modelado de datos (esquema estrella), storytelling con datos (modelo SCQA).

| Proyecto | Pregunta de negocio | Carpeta |
|---|---|---|
| Andes Retail Group | ¿Cómo evolucionaron los ingresos de 2024 a 2025 y dónde se origina la caída? | [`andes-retail/`](andes-retail) |
| Andes Capital Real Estate | ¿Qué propiedades, canales y clientes generan el ingreso y los clientes vuelven a comprar? | [`andes-real-estate/`](andes-real-estate) |

---

## 1. Andes Retail Group

Dashboard de dos vistas, un resumen ejecutivo y un detalle, con ventas de 2024 y 2025 en Perú, Chile y Colombia.

**Resultados**
- Ingresos de 5,53 M, costos de 3,59 M y **margen de ganancia del 35 %**.
- Perú (2,2 M) y Chile (2,0 M) concentran la mayor parte de las ventas; Colombia aporta 1,3 M.
- Los ingresos de 2025 **cayeron un 7 %** (-195 mil) frente a 2024.
- La caída no cambia la estacionalidad del negocio: se concentra en la **temporada de verano** (de 1,2 M a 1,0 M) y en el **segmento Premium** (de 1,4 M a 1,2 M), lo que redujo las ventas de ticket alto (de 2,1 M a 1,9 M). El resto de temporadas y segmentos se mantuvo estable.

**Recomendación:** enfocar la estrategia comercial en retener y reactivar a los clientes Premium y recuperar el volumen de ventas altas antes de la próxima temporada de verano.

![Andes Retail, resumen](andes-retail/resumen.png)
![Andes Retail, detalle](andes-retail/detalle.png)

*Nota: la tarjeta de ingresos redondea a millones. El total exacto es 5.531.994, como se ve en la tabla de la página de detalle.*

---

## 2. Andes Capital Real Estate

Dashboard de tres páginas sobre **8.500 ventas de propiedades** en Ciudad de México y Bogotá (2023 y 2024), con modelo en estrella, tabla de fechas y medidas DAX (ingresos, ticket promedio, comisión, participación, crecimiento YoY y acumulado YTD).

**Resultados**
- Ingreso total 2023-2024 de 6,01 mil M. En 2024: 3,16 mil M, 4,5 mil ventas, ticket promedio de 710 mil y comisión de 105,9 M.
- **Crecimiento del 11,14 % en 2024** frente a 2023.
- Las **casas** aportan el 37,3 % del ingreso, seguidas de las propiedades comerciales (32,0 %) y los departamentos (30,7 %).
- Los **departamentos** son el 60 % de las unidades vendidas (5.105) pero solo ~31 % del ingreso: su ticket es unas cinco veces menor al de las propiedades comerciales.
- El canal **Corredor** genera el 72,85 % del ingreso (frente al 27,15 % del canal Directo) y es donde se concentra la comisión, que equivale a ~3,34 % del ingreso.
- Los compradores de **primera vez** aportan el 62,9 % del ingreso, por encima de inversionistas (24,5 %) y alto patrimonio (12,6 %).
- **Cohortes:** todas recompran, pero en volúmenes pequeños frente a su primera compra. Las de marzo y abril de 2023 son las más grandes y las de mayor recurrencia.

**Recomendaciones**
- Priorizar Casa por su aporte al ingreso y Comercial por su ticket; buscar formas de elevar el ticket de Departamento.
- Fortalecer el canal Corredor y evaluar cómo escalar el Directo para depender menos de las comisiones.
- Implementar estrategias de retención y recompra, porque la base depende de compradores de primera vez.
- Concentrar la inversión comercial antes de los picos del primer semestre.

![Inmobiliario, overview (2024)](andes-real-estate/overview.png)
![Inmobiliario, análisis comercial](andes-real-estate/analisis_comercial.png)
![Inmobiliario, cohortes](andes-real-estate/cohortes.png)

*Nota: el overview se muestra con el filtro de año en 2024. Las demás páginas incluyen 2023 y 2024.*

---

## Estructura del repositorio

```
Dashboards-Power-BI-Ventas/
├── README.md
├── andes-retail/
│   ├── resumen.png
│   └── detalle.png
└── andes-real-estate/
    ├── overview.png
    ├── analisis_comercial.png
    └── cohortes.png
```

Los datos provienen del programa Data Analyst de TripleTen.

---

**Autor:** Ángel José Oyola Linares · [LinkedIn](https://www.linkedin.com/in/angel-oyola) · angeljol2011@gmail.com
