# automatizaci-n-de-planillas
Script en Python que limpia planillas de ventas (CSV), separa registros incompletos y genera un reporte ejecutivo en Excel con KPIs y gráficos.
# Automatización de limpieza de datos y reporte ejecutivo Excel (Python)

**Proyecto demostrativo.** Herramienta en Python que toma una planilla de ventas en CSV con errores comunes (duplicados, formatos inconsistentes, espacios extra y datos faltantes), limpia los registros y genera un reporte ejecutivo en Excel listo para presentar.

## Qué resuelve en el ejemplo incluido

A partir del archivo `ventas_sucias.csv`, el script procesa los registros y produce `reporte_ventas.xlsx` con tres hojas:

- **Resumen:** dashboard con indicadores clave (**72** ventas válidas, **$ 4,198,950** de facturación total y **8** registros gestionados: 6 duplicados eliminados y 2 separados para revisión), desempeño por categoría, los cinco productos más vendidos, detalle mensual y gráficos.
- **Datos limpios:** tabla normalizada con filtros activos y etiqueta `Sin dato` en campos vacíos no críticos.
- **Para revisar:** registros incompletos (por ejemplo, `Falta cantidad`) separados automáticamente con su motivo para evitar borrarlos sin aviso.

## Capturas del resultado generado

### 1. Dashboard Resumen
![Dashboard Resumen](01_resumen.png)

### 2. Datos limpios (normalizados y con filtros)
![Datos limpios](02_datos_limpios.png)

### 3. Registros separados para revisión
![Registros para revisar](03_para_revisar.png)

## Archivos del repositorio

- `generar_datos_sucios.py`: genera el CSV ficticio con errores comunes para probar el flujo.
- `limpiar_y_reportar.py`: limpia los datos y construye el Excel final con formato, tablas y gráficos.
- `ventas_sucias.csv`: datos de entrada de ejemplo.
- `reporte_ventas.xlsx`: salida generada automáticamente por el script.

## Cómo ejecutarlo en local

1. Instalar dependencias:
   ```bash
   pip install pandas openpyxl
