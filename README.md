<img src="./assets/quito.svg" alt="Jonathan Naranjo · @Elvwwhu · Desarrollo web e ingeniería de datos desde Quito, Ecuador" width="100%">

Soy **Jonathan Naranjo**. En Quito desarrollo aplicaciones web y trabajo con bases de datos. Me gusta seguir el recorrido de un dato, desde que alguien elige un producto en una tienda hasta que una consulta explica cómo cambiaron las ventas.

## Proyectos destacados

<table>
<tr>
<td width="24%"><a href="https://github.com/Elvwwhu/kronchos"><img src="./assets/kronchos.svg" alt="Kronchos" width="190"></a></td>
<td><h3><a href="https://github.com/Elvwwhu/kronchos">Kronchos</a></h3>
Tienda ecuatoriana de chochos deshidratados. El cliente combina cuatro sabores, elige cómo pagar y envía el pedido por WhatsApp.<br><br>
<code>Next.js</code> <code>TypeScript</code> <code>CSS</code> · <a href="https://github.com/Elvwwhu/kronchos/blob/main/docs/arquitectura.md">Ver arquitectura ↗</a></td>
</tr>
<tr>
<td width="24%"><a href="https://github.com/Elvwwhu/dw-edusmart-uti/tree/main/actividad%206"><img src="./assets/olap.svg" alt="Cubo de ventas" width="190"></a></td>
<td><h3><a href="https://github.com/Elvwwhu/dw-edusmart-uti/tree/main/actividad%206">ElectroIndoamérica</a></h3>
Cubo de ventas para comparar ciudades, categorías de producto y trimestres. El ejemplo de abajo parte de este modelo.<br><br>
<code>PostgreSQL</code> <code>Mondrian</code> <code>MDX</code> · <a href="https://github.com/Elvwwhu/dw-edusmart-uti/blob/main/actividad%206/documentacion/diagramas/modelo_estrella.svg">Ver diagrama ↗</a></td>
</tr>
<tr>
<td width="24%"><a href="https://github.com/Elvwwhu/dw-proyecto-grupo2"><img src="./assets/edusmart.svg" alt="EduSmart" width="190"></a></td>
<td><h3><a href="https://github.com/Elvwwhu/dw-proyecto-grupo2">EduSmart</a></h3>
Proyecto en equipo para la Universidad Indoamérica. Usamos un esquema en estrella para analizar matrículas, recaudación por facultad y descuentos por becas.<br><br>
<code>SQL</code> <code>PostgreSQL</code> · <a href="https://github.com/Elvwwhu/dw-proyecto-grupo2/blob/main/sql/01_esquema_estrella_edusmart.sql">Explorar consultas ↗</a></td>
</tr>
</table>

## ¿Dónde crecieron más las ventas?

En los [datos de prueba de ElectroIndoamérica](https://github.com/Elvwwhu/dw-edusmart-uti/blob/main/actividad%206/sql/02_carga_matriz.sql), las ventas de **Guayaquil crecieron un 20 %** del primer trimestre al segundo. En **Quito crecieron un 16 %**.

<img src="./assets/ventas.svg" width="100%" alt="Guayaquil pasó de 90 000 a 108 000 y Quito de 75 000 a 87 000. Datos simulados.">

<details>
<summary><strong>Ver la consulta SQL que genera la comparación</strong></summary>

```sql
WITH totales AS (
    SELECT ciudad,
           SUM(ventas) FILTER (WHERE trimestre = 'Q1') AS t1,
           SUM(ventas) FILTER (WHERE trimestre = 'Q2') AS t2
    FROM electro_olap.fact_resumen
    GROUP BY ciudad
)
SELECT ciudad, t1, t2,
       ROUND(100.0 * (t2 - t1) / NULLIF(t1, 0), 1) AS crecimiento_pct
FROM totales
ORDER BY crecimiento_pct DESC NULLS LAST;
```

[Modelo dimensional](https://github.com/Elvwwhu/dw-edusmart-uti/blob/main/actividad%206/sql/01_modelo_dimensional.sql) · [Otras consultas OLAP](https://github.com/Elvwwhu/dw-edusmart-uti/blob/main/actividad%206/sql/03_consultas_olap.sql)
</details>

## Herramientas que uso

- **Web** · HTML, CSS, JavaScript, TypeScript y Next.js para construir interfaces y rutas del servidor.
- **Integración de datos** · [Pentaho Data Integration](https://github.com/Elvwwhu/dw-edusmart-uti/tree/main/actividad%205/transformaciones) para cargar transacciones y [SQL](https://github.com/Elvwwhu/dw-edusmart-uti/blob/main/actividad%205/sql/02_validar.sql) para detectar duplicados y valores nulos.
- **Análisis** · PostgreSQL, Mondrian y [MDX](https://github.com/Elvwwhu/dw-edusmart-uti/blob/main/actividad%206/consultas/consultas.mdx) para explorar datos por ciudad, producto y período.

[Todos mis repositorios públicos →](https://github.com/Elvwwhu?tab=repositories&type=public)
