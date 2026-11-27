# Caso Cumbre: análisis de ventas 2024–2025 en Power BI y Tableau

Cumbre es una empresa de equipamiento outdoor con cinco sucursales en el sur de Chile, entre ellas Pucón, Puerto Varas y Coyhaique. A partir de su sábana de datos de ventas construí el mismo análisis en **Power BI** y en **Tableau**: dashboards de ventas, costo, utilidad y margen, y un set de hallazgos con recomendaciones para la gerencia.

### Power BI: resumen
![Dashboard Power BI: resumen](capturas/powerbi_resumen.png)

### Power BI: análisis y hallazgos
![Dashboard Power BI: análisis](capturas/powerbi_analisis.png)

### Tableau
![Dashboard Tableau](capturas/tableau_dashboard.png)

## Contenido

| Archivo | Herramienta | Qué incluye |
|---|---|---|
| `powerbi/Caso_Cumbre_Yanez.pbix` | Power BI Desktop | Página **Resumen**: KPIs (ventas, N° de ventas, unidades, ticket promedio, margen %), filtros por año, sucursal y categoría, ventas mensuales 2024 vs 2025 y tabla de productos. Página **Análisis**: matriz de variación % por sucursal y mes, dispersión ventas vs margen y hallazgos. |
| `tableau/casocumbre_yanez.twbx` | Tableau | **Dashboard Ventas**: KPIs de ventas, costo, utilidad y margen, evolución mensual y vistas por categoría, producto y sucursal (color = margen bruto). **Hallazgos**: cinco conclusiones y una recomendación. |

**Medidas calculadas:** Ventas = Σ(cantidad × precio unitario) · Costo de ventas = Σ(cantidad × costo unitario) · Utilidad bruta = Ventas − Costo · Margen bruto = Utilidad / Ventas · Variación % 2025 vs 2024 · Participación %.

## Hallazgos principales

1. **Las ventas crecieron 24,7%** en 2025: de $133,4 M a $166,4 M. La utilidad bruta subió de $48,0 M a $60,3 M y el margen se mantuvo cerca del 36%. Las ventas son estacionales: de diciembre a febrero se vende el doble que de abril a junio.
2. **Calzado lidera:** creció 90% (de $30,0 M a $57,0 M), explica el 82% del crecimiento total y tiene un margen de 44,3%.
3. **La Chaqueta impermeable es un problema de precio:** es el producto que más vende ($49,2 M; 16,4% de las ventas), pero su margen es de solo 7,4%. Con el 10% de descuento se vende a $134.990, bajo su costo de $137.720.
4. **Pucón tuvo una caída puntual:** entre abril y junio de 2025 vendió 36,2% menos que en el mismo período de 2024, mientras las otras sucursales crecían. Los márgenes de todas las sucursales están entre 35,6% y 36,7%.

## Recomendación

Sacar la Chaqueta impermeable de las promociones del 10%. Para llevar su margen al 20%, subir su precio a unos $172.000 o negociar el costo a unos $120.000: con el volumen de 2025, su utilidad pasaría de $2,1 M a cerca de $6,5 M. El presupuesto de descuentos conviene moverlo a Calzado y Escalada, que tienen márgenes sobre el 41%.

**Herramientas:** Power BI Desktop (DAX) · Tableau

---
Tomás Yáñez · Magíster en Economía Aplicada, Universidad del Desarrollo
