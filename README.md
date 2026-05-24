# Monitor de Calidad del Aire
 
> Pipeline de datos en AWS con datos reales del SIATA, modelo ML de clasificación binaria, dashboard en QuickSight y alertas en tiempo real vía SNS.
 
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazon-aws&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-MLlib-E25A1C?logo=apachespark&logoColor=white)
![QuickSight](https://img.shields.io/badge/Amazon-QuickSight-232F3E?logo=amazon&logoColor=white)
 
**Universidad EAFIT** · Proyecto académico · 2026
 
---
 
## Descripción
 
Este proyecto implementa un pipeline end-to-end en AWS que consume datos en tiempo real de las estaciones de calidad del aire del SIATA (Sistema de Alerta Temprana del Valle de Aburrá), los procesa, los almacena en un data lake, calcula el AQI (Air Quality Index) según la fórmula EPA, entrena un modelo ML para predecir niveles peligrosos a 2 horas y notifica al equipo por correo cuando se detecta riesgo.
 
### Componentes principales
 
| Capa | Servicio AWS | Función |
|---|---|---|
| Ingesta | AWS Lambda + EventBridge | Consulta API SIATA cada 15 minutos |
| Streaming | Kinesis Data Streams + Firehose | Buffer y entrega a S3 en formato Parquet |
| Storage | Amazon S3 | Data lake particionado por fecha y estación |
| Transformación | AWS Glue (Spark) | Limpieza, cálculo de AQI, partitioning |
| Catálogo | Glue Data Catalog + Athena | SQL sobre S3 |
| ML | SparkML (Logistic Regression) | Clasificación binaria de AQI peligroso a 2h |
| Visualización | Amazon QuickSight | Dashboard con 4 paneles |
| Alertas | AWS Lambda + SNS | Notificación automática por email |
 
---
 
## Estructura del repositorio
 
```
.
├── README.md                       # Este archivo
├── .gitignore
├── lambda/
│   ├── ingestor/                   # Lambda de ingesta SIATA (Nico)
│   │   ├── lambda_function.py
│   │   └── README.md
│   └── alerts/                     # Lambda de alertas SNS (Mateo)
│       ├── lambda_function.py
│       └── README.md
├── glue/
│   ├── etl_job.py                  # Glue Job de limpieza + AQI (Juanes)
│   └── ml_training.py              # Entrenamiento SparkML (Juanes)
├── scripts/
│   └── backfill_historico.py       # Back-fill histórico 6 meses (Nico)
├── quicksight/
│   ├── dashboard_config.md         # Especificación de los 4 paneles
│   └── athena_queries.sql          # Queries de referencia
├── docs/
│   ├── architecture.md             # Arquitectura general + diagrama Mermaid
│   ├── schema.md                   # Esquema de datos (Juanes)
│   ├── tables.md                   # Tablas Athena (Juanes)
│   ├── ml_report.md                # Reporte del modelo ML (Juanes)
│   ├── costs.md                    # Estimación de costos AWS
│   ├── demo_script.md              # Guion de la demo en vivo
│   └── backup-screenshots/         # Plan B: capturas de respaldo
└── config/
    ├── arns.txt                    # ARNs de recursos AWS
    └── .env.example                # Variables de entorno
```
 
---
 
## Cómo reproducir el proyecto
 
### Prerrequisitos
 
- Cuenta AWS
- Token de la API SIATA: registro en [siata.gov.co/api](https://siata.gov.co/api)
- AWS CLI v2 instalado y configurado
- Python 3.11+
- Node.js (opcional, para draw.io desktop)

### Paso 1 — Infraestructura base (Nico)
 
1. Crear bucket S3 `air-quality-medellin` (o con sufijo si el nombre ya está tomado) con las subcarpetas: `raw/`, `raw/historico/`, `curated/clean/`, `curated/model/`, `curated/predictions/`, `athena-results/`.
2. Crear usuarios IAM `nico-infra`, `juanes-data`, `mateo-viz` con los permisos mínimos por módulo.
3. Crear el Kinesis Data Stream `air-quality-stream` con 2 shards.
4. Desplegar la Lambda `siata-air-quality-ingestor` (código en `lambda/ingestor/`).
5. Configurar Kinesis Firehose hacia `s3://<bucket>/raw/` con formato Parquet.
6. Configurar EventBridge Scheduler con expresión `rate(15 minutes)`.
Ver detalles en `lambda/ingestor/README.md`.
 
### Paso 2 — ETL y modelo ML (Juanes)
 
1. Crear Glue Job `air-quality-etl` con el script en `glue/etl_job.py`.
2. Ejecutar Glue Crawler sobre `curated/clean/` para crear la tabla `air_quality_db.clean`.
3. Configurar Athena con output en `s3://<bucket>/athena-results/`.
4. Ejecutar `glue/ml_training.py` para entrenar el modelo y exportar predicciones.

### Paso 3 — Visualización y alertas (Mateo)
 
1. Habilitar QuickSight (plan Author) y darle permisos a Athena + bucket S3.
2. Crear datasets desde las tablas `clean` y `ml_predictions` con importación SPICE.
3. Construir el dashboard con los 4 paneles descritos en `quicksight/dashboard_config.md`.
4. Crear tópico SNS `air-quality-alerts` y suscribir los emails del equipo.
5. Desplegar la Lambda `air-quality-alert-trigger` (código en `lambda/alerts/`).
6. Configurar el trigger S3 sobre el prefijo `curated/predictions/`.
---
 
## Resultados esperados
 
- Datos reales de **30+ estaciones SIATA** actualizados cada 15 minutos.
- Modelo ML con **AUC-ROC ≥ 0.75** prediciendo niveles peligrosos a 2 horas.
- Dashboard QuickSight con serie temporal, mapa, gauge y tabla de predicciones.
- Alertas por email recibidas en menos de 2 minutos tras detectar AQI peligroso.
---
 
## Costo estimado
 
Ver detalle en [`docs/costs.md`](docs/costs.md). Estimación: **< USD 25/mes** en uso académico continuo (Lambda + Kinesis + S3 + Glue + Athena + QuickSight Author + SNS).
 
---
 
## Documentación adicional
 
- [Arquitectura](docs/architecture.md) — diagrama y descripción de componentes.
- [Esquema de datos](docs/schema.md)
- [Tablas Athena](docs/tables.md)
- [Reporte ML](docs/ml_report.md)
- [Guion de demo](docs/demo_script.md)
---
 
## Equipo
 
| Integrante | Módulo | Responsabilidades |
|---|---|---|
| **Nicolás Saldarriaga** | Infraestructura | IAM, S3, Lambda ingesta, Kinesis, Firehose, EventBridge, back-fill histórico |
| **Juan Esteban Alzate** | Datos y ML | Glue ETL, AQI, Data Catalog, Athena, SparkML, predicciones |
| **Mateo Villada Higuita** | Visualización y entrega | QuickSight, SNS, Lambda alertas, diagrama, repo, presentación |
 
---
 
## Licencia
 
Proyecto académico — Universidad EAFIT, 2026.