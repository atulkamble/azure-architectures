# Data Analytics Platform Architecture

## Overview
A comprehensive data analytics platform built on Azure that handles batch and real-time data processing, machine learning, and business intelligence workloads.

## Architecture Components

### Data Ingestion Layer
- **Azure Event Hubs**
  - Real-time data streaming
  - Kafka ecosystem integration
  - Auto-inflate feature
  - Capture to Data Lake

- **Azure Data Factory**
  - ETL/ELT pipelines
  - Hybrid data integration
  - Mapping data flows
  - Pipeline monitoring

### Data Storage Layer
- **Azure Data Lake Storage Gen2**
  - Hierarchical namespace
  - Multi-protocol access
  - Lifecycle management
  - Access control lists (ACLs)

- **Azure Synapse Analytics**
  - Dedicated SQL pools
  - Serverless SQL pools
  - Apache Spark pools
  - Data integration

### Data Processing Layer
- **Azure Databricks**
  - Apache Spark runtime
  - Delta Lake integration
  - MLflow integration
  - Collaborative notebooks

- **Azure Stream Analytics**
  - Real-time stream processing
  - Complex event processing
  - Integration with Power BI
  - IoT data processing

### Analytics and ML Layer
- **Azure Machine Learning**
  - AutoML capabilities
  - MLOps pipelines
  - Model management
  - Compute instances/clusters

- **Azure Cognitive Services**
  - Pre-built AI models
  - Custom vision models
  - Text analytics
  - Speech services

### Visualization Layer
- **Power BI Premium**
  - Interactive dashboards
  - Real-time streaming
  - Embedded analytics
  - Mobile optimization

### Security and Governance
- **Azure Purview**
  - Data catalog
  - Data lineage
  - Classification and labeling
  - Compliance reporting

## Architecture Diagram
```mermaid
graph TB
    subgraph "Data Sources"
        OnPrem[On-Premises Databases]
        SaaS[SaaS Applications]
        IoT[IoT Devices]
        Files[File Systems]
        APIs[REST APIs]
    end
    
    subgraph "Ingestion Layer"
        EventHub[Azure Event Hubs]
        ADF[Azure Data Factory]
        LogicApps[Logic Apps]
    end
    
    subgraph "Storage Layer"
        DataLake[Azure Data Lake Gen2]
        Synapse[Azure Synapse Analytics]
        CosmosDB[Azure Cosmos DB]
    end
    
    subgraph "Processing Layer"
        Databricks[Azure Databricks]
        StreamAnalytics[Stream Analytics]
        Functions[Azure Functions]
    end
    
    subgraph "ML/AI Layer"
        MachineLearning[Azure ML]
        CognitiveServices[Cognitive Services]
        MLOps[MLOps Platform]
    end
    
    subgraph "Analytics Layer"
        PowerBI[Power BI Premium]
        SynapseStudio[Synapse Studio]
        Notebooks[Jupyter Notebooks]
    end
    
    subgraph "Governance"
        Purview[Azure Purview]
        KeyVault[Key Vault]
        Monitor[Azure Monitor]
    end
    
    OnPrem --> ADF
    SaaS --> LogicApps
    IoT --> EventHub
    Files --> ADF
    APIs --> Functions
    
    ADF --> DataLake
    EventHub --> StreamAnalytics
    LogicApps --> DataLake
    
    DataLake --> Synapse
    DataLake --> Databricks
    StreamAnalytics --> DataLake
    StreamAnalytics --> PowerBI
    
    Databricks --> MachineLearning
    Synapse --> PowerBI
    MachineLearning --> MLOps
    
    DataLake --> Purview
    Synapse --> Purview
```

## Data Architecture Patterns

### Lambda Architecture Implementation
```yaml
Batch Layer:
  - Storage: Data Lake Gen2 (Bronze, Silver, Gold layers)
  - Processing: Databricks/Synapse Spark
  - Schedule: Nightly batch jobs
  
Speed Layer:
  - Ingestion: Event Hubs
  - Processing: Stream Analytics
  - Storage: Cosmos DB (hot path)
  
Serving Layer:
  - Analytics: Synapse SQL
  - Visualization: Power BI
  - APIs: Azure Functions
```

### Data Lake Organization
```
/datalake
├── /raw (Bronze Layer)
│   ├── /sales
│   │   └── /year=2024/month=01/day=15/
│   ├── /customer
│   └── /product
├── /processed (Silver Layer)
│   ├── /sales_cleaned
│   ├── /customer_enriched
│   └── /product_standardized
└── /curated (Gold Layer)
    ├── /sales_mart
    ├── /customer_360
    └── /product_analytics
```

## Real-time Processing Configuration

### Event Hubs Setup
```json
{
  "namespaceName": "analytics-eventhubs",
  "eventHubName": "sales-events",
  "partitionCount": 32,
  "retentionDays": 7,
  "throughputUnits": 20,
  "captureSettings": {
    "enabled": true,
    "destination": "datalake",
    "intervalSeconds": 300,
    "sizeLimitMB": 314
  }
}
```

### Stream Analytics Query
```sql
-- Real-time sales aggregation
WITH SalesWindow AS (
    SELECT 
        ProductId,
        SUM(Amount) as TotalSales,
        COUNT(*) as TransactionCount,
        System.Timestamp() as WindowEnd
    FROM SalesInputStream TIMESTAMP BY EventTime
    GROUP BY ProductId, TumblingWindow(minute, 5)
)

SELECT 
    ProductId,
    TotalSales,
    TransactionCount,
    WindowEnd
INTO PowerBIOutput
FROM SalesWindow

-- Anomaly detection
SELECT 
    *,
    AnomalyDetection_SpikeAndDip(Amount, 95, 120) 
        OVER (LIMIT DURATION(hour, 2)) as AnomalyScore
INTO AlertOutput  
FROM SalesInputStream TIMESTAMP BY EventTime
WHERE AnomalyDetection_SpikeAndDip(Amount, 95, 120) 
    OVER (LIMIT DURATION(hour, 2)) > 0.3
```

## Batch Processing Pipeline

### Azure Data Factory Pipeline
```json
{
  "name": "DailyETLPipeline",
  "properties": {
    "activities": [
      {
        "name": "IngestSalesData",
        "type": "Copy",
        "typeProperties": {
          "source": {
            "type": "SqlSource",
            "sqlReaderQuery": "SELECT * FROM Sales WHERE ModifiedDate >= @{formatDateTime(adddays(utcnow(), -1), 'yyyy-MM-dd')}"
          },
          "sink": {
            "type": "DelimitedTextSink",
            "storeSettings": {
              "type": "AzureBlobFSWriteSettings",
              "copyBehavior": "FlattenHierarchy"
            }
          }
        },
        "inputs": [
          {
            "referenceName": "SqlServerSource",
            "type": "DatasetReference"
          }
        ],
        "outputs": [
          {
            "referenceName": "DataLakeRawSink",
            "type": "DatasetReference"
          }
        ]
      },
      {
        "name": "TransformData",
        "type": "DatabricksNotebook",
        "dependsOn": [
          {
            "activity": "IngestSalesData",
            "dependencyConditions": ["Succeeded"]
          }
        ],
        "typeProperties": {
          "notebookPath": "/notebooks/transform_sales_data",
          "baseParameters": {
            "input_path": "/raw/sales/@{formatDateTime(utcnow(), 'yyyy/MM/dd')}",
            "output_path": "/processed/sales/@{formatDateTime(utcnow(), 'yyyy/MM/dd')}"
          }
        }
      }
    ],
    "triggers": [
      {
        "name": "DailyTrigger",
        "type": "ScheduleTrigger",
        "typeProperties": {
          "recurrence": {
            "frequency": "Day",
            "interval": 1,
            "startTime": "2024-01-01T02:00:00Z"
          }
        }
      }
    ]
  }
}
```

### Databricks Transformation Notebook
```python
# Bronze to Silver transformation
from pyspark.sql import SparkSession
from pyspark.sql.functions import *
from pyspark.sql.types import *
from delta.tables import *

spark = SparkSession.builder.appName("SalesTransformation").getOrCreate()

# Read from Bronze layer
bronze_df = spark.read.format("delta").load("/mnt/datalake/raw/sales/")

# Data cleansing and enrichment
silver_df = (bronze_df
    .filter(col("Amount") > 0)  # Remove invalid amounts
    .withColumn("ProcessedDate", current_timestamp())
    .withColumn("Year", year(col("OrderDate")))
    .withColumn("Month", month(col("OrderDate")))
    .withColumn("Quarter", quarter(col("OrderDate")))
    .join(
        spark.read.format("delta").load("/mnt/datalake/master/products/"),
        "ProductId",
        "left"
    )
)

# Write to Silver layer
(silver_df.write
    .format("delta")
    .mode("overwrite")
    .option("mergeSchema", "true")
    .partitionBy("Year", "Month")
    .save("/mnt/datalake/processed/sales/")
)

# Create aggregated Gold layer
gold_df = (silver_df
    .groupBy("ProductId", "ProductName", "CategoryId", "Year", "Month")
    .agg(
        sum("Amount").alias("TotalSales"),
        count("*").alias("TransactionCount"),
        avg("Amount").alias("AvgOrderValue"),
        countDistinct("CustomerId").alias("UniqueCustomers")
    )
)

# Write to Gold layer
(gold_df.write
    .format("delta")
    .mode("overwrite")
    .partitionBy("Year", "Month")
    .save("/mnt/datalake/curated/sales_mart/")
)
```

## Machine Learning Pipeline

### Azure ML Pipeline Configuration
```python
from azure.ai.ml import MLClient, Input, Output
from azure.ai.ml.dsl import pipeline
from azure.ai.ml.entities import Environment

# Define ML pipeline
@pipeline()
def sales_forecasting_pipeline():
    # Data preparation step
    prep_step = data_prep_component(
        input_data=Input(type="uri_folder", path="/mnt/datalake/curated/sales_mart/")
    )
    
    # Model training step
    train_step = train_component(
        training_data=prep_step.outputs.processed_data,
        algorithm="xgboost",
        hyperparameters={
            "max_depth": 6,
            "learning_rate": 0.1,
            "n_estimators": 100
        }
    )
    
    # Model evaluation step
    eval_step = evaluate_component(
        model=train_step.outputs.model,
        test_data=prep_step.outputs.test_data
    )
    
    # Model registration step
    register_step = register_component(
        model=train_step.outputs.model,
        evaluation_results=eval_step.outputs.metrics
    )
    
    return {
        "model": register_step.outputs.registered_model,
        "metrics": eval_step.outputs.metrics
    }

# Create and submit pipeline
ml_client = MLClient.from_config()
pipeline_job = ml_client.jobs.create_or_update(
    sales_forecasting_pipeline(),
    experiment_name="sales_forecasting"
)
```

### MLOps Deployment Pipeline
```yaml
# Azure DevOps Pipeline for ML Model Deployment
trigger:
  branches:
    include:
    - main
  paths:
    include:
    - ml-models/sales-forecast/*

variables:
  azureServiceConnection: 'azure-ml-connection'
  workspaceName: 'analytics-ml-workspace'
  
stages:
- stage: ModelValidation
  jobs:
  - job: ValidateModel
    steps:
    - task: AzureMLModelDeploy@1
      inputs:
        azureSubscription: $(azureServiceConnection)
        modelName: 'sales-forecast-model'
        deploymentType: 'staging'
        
- stage: ProductionDeploy
  dependsOn: ModelValidation
  condition: succeeded()
  jobs:
  - deployment: DeployModel
    environment: production
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureMLModelDeploy@1
            inputs:
              azureSubscription: $(azureServiceConnection)
              modelName: 'sales-forecast-model'
              deploymentType: 'production'
              enableAppInsights: true
```

## Data Governance with Purview

### Data Classification
```json
{
  "classificationRules": [
    {
      "name": "PII_Classification",
      "description": "Identify personally identifiable information",
      "ruleType": "Regex",
      "pattern": "^[0-9]{3}-[0-9]{2}-[0-9]{4}$",
      "dataPattern": "SSN",
      "minimumMatchPercentage": 60
    },
    {
      "name": "CreditCard_Classification",
      "description": "Identify credit card numbers",
      "ruleType": "Regex",
      "pattern": "^[0-9]{4}-[0-9]{4}-[0-9]{4}-[0-9]{4}$",
      "dataPattern": "CreditCard",
      "minimumMatchPercentage": 80
    }
  ]
}
```

### Data Lineage Tracking
```python
from pyapacheatlas.auth import ServicePrincipalAuthentication
from pyapacheatlas.core import PurviewClient, AtlasEntity

# Create Purview client
auth = ServicePrincipalAuthentication(
    tenant_id="your-tenant-id",
    client_id="your-client-id",
    client_secret="your-client-secret"
)

purview_client = PurviewClient(
    account_name="your-purview-account",
    authentication=auth
)

# Register data lineage
source_entity = AtlasEntity(
    name="sales_raw_table",
    typeName="DataSet",
    qualified_name="mssql://server/database/sales_raw"
)

target_entity = AtlasEntity(
    name="sales_processed_table", 
    typeName="DataSet",
    qualified_name="adls://datalake/processed/sales"
)

# Create lineage relationship
lineage = {
    "entity": target_entity,
    "inputs": [source_entity],
    "process": {
        "name": "sales_etl_process",
        "typeName": "Process"
    }
}

purview_client.upload_entities([lineage])
```

## Monitoring and Alerting

### Azure Monitor Configuration
```json
{
  "alertRules": [
    {
      "name": "DataFactoryPipelineFailure",
      "description": "Alert when ADF pipeline fails",
      "criteria": {
        "metricName": "PipelineFailedRuns",
        "operator": "GreaterThan",
        "threshold": 0,
        "timeAggregation": "Total"
      },
      "actions": [
        {
          "actionGroupId": "/subscriptions/{id}/resourceGroups/{rg}/providers/Microsoft.Insights/actionGroups/alerts",
          "actionType": "EmailNotification"
        }
      ]
    },
    {
      "name": "DatabricksClusterUtilization",
      "description": "Alert on high cluster utilization",
      "criteria": {
        "metricName": "CPUUtilization",
        "operator": "GreaterThan", 
        "threshold": 85,
        "timeAggregation": "Average"
      }
    }
  ]
}
```

### Custom Metrics Collection
```python
# Custom metrics for data quality
from azure.monitor.opentelemetry.exporter import AzureMonitorMetricExporter
from opentelemetry import metrics
from opentelemetry.sdk.metrics import MeterProvider

# Initialize metrics
metrics.set_meter_provider(MeterProvider())
meter = metrics.get_meter(__name__)

# Create custom metrics
data_quality_gauge = meter.create_gauge(
    name="data_quality_score",
    description="Data quality score percentage"
)

processing_duration = meter.create_histogram(
    name="pipeline_processing_duration",
    description="Time taken for pipeline processing"
)

# Export to Azure Monitor
exporter = AzureMonitorMetricExporter(
    connection_string="InstrumentationKey=your-key"
)

# Record metrics
data_quality_gauge.set(95.5, {"dataset": "sales", "layer": "silver"})
processing_duration.record(1800, {"pipeline": "daily_etl"})
```

## Security Configuration

### Network Security
```yaml
# Virtual Network Configuration
VirtualNetwork:
  AddressSpace: "10.0.0.0/16"
  Subnets:
    - Name: "databricks-private"
      AddressPrefix: "10.0.1.0/24"
      ServiceEndpoints: ["Microsoft.Storage", "Microsoft.Sql"]
    - Name: "synapse-private"
      AddressPrefix: "10.0.2.0/24"
      ServiceEndpoints: ["Microsoft.Storage"]
    - Name: "ml-private"
      AddressPrefix: "10.0.3.0/24"

# Private Endpoints
PrivateEndpoints:
  - Service: "Data Lake Storage"
    Subnet: "databricks-private"
    PrivateDNSZone: "privatelink.dfs.core.windows.net"
  - Service: "Key Vault"
    Subnet: "databricks-private"
    PrivateDNSZone: "privatelink.vaultcore.azure.net"
```

### Identity and Access Management
```yaml
# Azure AD Groups and Roles
Groups:
  - Name: "DataEngineers"
    Roles:
      - "Data Factory Contributor"
      - "Storage Blob Data Contributor"
      - "Databricks Contributor"
  
  - Name: "DataScientists"
    Roles:
      - "Machine Learning Workspace Contributor"
      - "Storage Blob Data Reader"
      - "Databricks Contributor"
  
  - Name: "Analysts"
    Roles:
      - "Synapse SQL User"
      - "Power BI Workspace Viewer"
      - "Storage Blob Data Reader"

# Service Principals
ServicePrincipals:
  - Name: "ADF-Pipeline-SP"
    Secrets:
      - KeyVault: "analytics-keyvault"
        SecretName: "adf-connection-string"
  
  - Name: "ML-Training-SP"
    Certificates:
      - KeyVault: "analytics-keyvault"
        CertificateName: "ml-training-cert"
```

## Performance Optimization

### Data Partitioning Strategy
```sql
-- Synapse SQL table partitioning
CREATE TABLE [dbo].[SalesData]
(
    [SalesId] BIGINT NOT NULL,
    [CustomerId] INT NOT NULL,
    [ProductId] INT NOT NULL,
    [OrderDate] DATE NOT NULL,
    [Amount] DECIMAL(10,2) NOT NULL
)
WITH 
(
    CLUSTERED COLUMNSTORE INDEX,
    DISTRIBUTION = HASH([CustomerId]),
    PARTITION 
    (
        [OrderDate] RANGE RIGHT FOR VALUES 
        ('2023-01-01', '2023-02-01', '2023-03-01', 
         '2023-04-01', '2023-05-01', '2023-06-01')
    )
);
```

### Databricks Optimization
```python
# Optimize Delta tables
from delta.tables import DeltaTable

# Z-order optimization for faster queries
delta_table = DeltaTable.forPath(spark, "/mnt/datalake/curated/sales_mart/")
delta_table.optimize().executeZOrderBy("CustomerId", "ProductId")

# Vacuum old files
delta_table.vacuum(retentionHours=168)  # Keep 7 days

# Enable auto-optimize
spark.conf.set("spark.databricks.delta.optimizeWrite.enabled", "true")
spark.conf.set("spark.databricks.delta.autoCompact.enabled", "true")
```

## Cost Optimization

### Resource Scheduling
```yaml
# Auto-pause configurations
DatabricksClusters:
  - Name: "etl-cluster"
    AutoTerminationMinutes: 30
    NodeType: "Standard_DS3_v2"
    MinWorkers: 1
    MaxWorkers: 8
    
SynapsePool:
  - Name: "analytics-pool"
    AutoPauseDelay: 60  # minutes
    MinCapacity: 0
    MaxCapacity: 5
```

### Cost Monitoring
```json
{
  "budgets": [
    {
      "name": "DataAnalyticsBudget",
      "amount": 50000,
      "timeGrain": "Monthly",
      "alerts": [
        {
          "threshold": 80,
          "contactEmails": ["admin@company.com"],
          "contactRoles": ["Owner", "Contributor"]
        },
        {
          "threshold": 100,
          "contactEmails": ["finance@company.com"],
          "contactRoles": ["Owner"]
        }
      ]
    }
  ]
}
```

## Estimated Monthly Cost (East US 2)

| Service | Configuration | Monthly Cost |
|---------|--------------|-------------|
| Azure Synapse Analytics | 5 DWU (paused 16h/day) | $1,200 |
| Azure Databricks | Standard tier, 100 DBUs | $1,500 |
| Data Lake Storage Gen2 | 10 TB with transactions | $460 |
| Event Hubs | Standard, 20 TUs | $500 |
| Azure Data Factory | 50 pipeline runs/day | $150 |
| Stream Analytics | 6 SUs | $540 |
| Power BI Premium | P1 | $5,000 |
| Azure ML | Standard compute | $800 |
| Azure Purview | Data Map + Catalog | $1,500 |
| Azure Monitor | 100 GB logs | $2,300 |
| **Total** | | **~$12,950** |

*Costs are estimates for a medium-scale implementation and may vary significantly based on data volumes and usage patterns*

## Implementation Roadmap

### Phase 1: Foundation (Weeks 1-4)
- Set up resource groups and networking
- Configure Data Lake Storage and basic security
- Implement basic ETL with Azure Data Factory
- Set up monitoring and alerting

### Phase 2: Analytics (Weeks 5-8)  
- Deploy Synapse Analytics workspace
- Configure batch processing pipelines
- Implement basic reporting in Power BI
- Set up data governance with Purview

### Phase 3: Real-time (Weeks 9-12)
- Implement Event Hubs and Stream Analytics
- Build real-time dashboards
- Configure alerting and anomaly detection
- Add advanced analytics capabilities

### Phase 4: ML/AI (Weeks 13-16)
- Set up Azure Machine Learning workspace
- Implement MLOps pipelines
- Deploy predictive models
- Integrate with Cognitive Services

### Phase 5: Optimization (Weeks 17-20)
- Performance tuning and optimization
- Cost optimization and governance
- Advanced security hardening
- Documentation and training