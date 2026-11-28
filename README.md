# Portafolio de Gestión y Visualización de Datos

**Valeria Hernández Rodríguez** · Economista agrícola · Licenciatura en Bioeconomía

🌐 **Portafolio web:** https://vhernandezrodriguez16-wq.github.io/Portafolio_TF/

Este repositorio reúne los proyectos que desarrollé en el curso **AE-0163 Gestión y Visualización de Datos** (Universidad de Costa Rica, II Ciclo 2026). Cada proyecto documenta el flujo completo: definición del problema, obtención de datos, limpieza y transformación (ETL), modelado, visualización y documentación.

## Proyectos

| # | Proyecto | Herramientas | Archivos |
|---|---|---|---|
| 1 | **¿Vender más es ganar más?** Rentabilidad por categoría y subcategoría, 2021–2024 | Power BI, Power Query, lenguaje M | `files/Caso_1.pbix`, `files/Caso_1_informe.pdf`, `files/Dataset1.xlsx`, `files/Dataset2.xlsx` |
| 2 | **Más unidades, menos ingresos.** Ventas e inventario de Contoso con un modelo de constelación de hechos, 2007–2009 | SQL Server, Power BI, DAX | `files/Caso_2.pbix`, `files/Caso_2_informe.pdf` |
| 3 | **¿Qué explica la ganancia?** Correlación, pruebas de hipótesis y pronóstico de ventas, 2019–2020 | Power BI, DAX, Python (pandas, seaborn, scikit-learn, scipy, statsmodels) | `files/Caso_3_informe.pdf`, `files/Caso_3.pbix` |

## Nota sobre el Proyecto 3 (visuales de Python)

El archivo de Power BI del Proyecto 3 incluye cuatro visuales de Python que se ejecutan en la computadora de quien lo abre. Para verlos:

1. Instalar Python.
2. Instalar las librerías:
   ```
   pip install pandas numpy matplotlib seaborn scikit-learn scipy statsmodels
   ```
3. En Power BI Desktop: **Archivo → Opciones y configuración → Opciones → Creación de scripts de Python** y seleccionar la carpeta donde está instalado Python.

Sin esta configuración, los visuales nativos de Power BI se ven con normalidad, pero los de Python aparecen en blanco. Las imágenes de esos visuales están en la carpeta `images/` y en el informe (`files/Caso_3_informe.pdf`).

## Estructura del repositorio

```
├── index.html      Portafolio web (página principal)
├── images/         Capturas de los dashboards, modelos y visualizaciones
└── files/          Archivos de Power BI, informes en PDF y datos originales
```

## Herramientas

SQL Server · Power Query · Lenguaje M · DAX · Power BI · Python · Modelado dimensional · Estadística aplicada · Storytelling con datos

## Contacto

- Correo: valeria.hernandezrodriguez@ucr.ac.cr
