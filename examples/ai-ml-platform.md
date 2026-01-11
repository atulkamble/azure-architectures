# AI/ML Platform Architecture

## Overview
A comprehensive AI/ML platform on Azure designed for end-to-end machine learning workflows, model deployment, and intelligent application development with enterprise-grade security and scalability.

## Architecture Components

### ML Development Platform
- **Azure Machine Learning**
  - Workspace with compute instances
  - AutoML capabilities
  - MLOps pipelines
  - Model registry and versioning

- **Azure Databricks**
  - Collaborative ML workspace
  - MLflow integration
  - Feature engineering pipelines
  - Advanced analytics

### AI Services
- **Azure OpenAI Service**
  - GPT-4 and ChatGPT models
  - Embeddings generation
  - DALL-E image generation
  - Content filtering

- **Azure Cognitive Services**
  - Computer Vision
  - Speech Services
  - Language Understanding (LUIS)
  - Custom Vision models

### Data Platform
- **Azure Cosmos DB**
  - Vector search capabilities
  - Multi-model database
  - Global distribution
  - Change feed integration

- **Azure Cognitive Search**
  - AI-powered search
  - Semantic search
  - Custom skills
  - Knowledge mining

### Compute Infrastructure
- **Azure Container Instances**
  - Serverless ML inference
  - Burst compute for training
  - GPU support
  - Quick deployment

- **Azure Kubernetes Service**
  - Scalable ML workloads
  - Model serving
  - Batch inference jobs
  - MLflow model serving

### Developer Tools
- **Azure DevOps**
  - ML pipeline orchestration
  - Code repositories
  - Artifact management
  - Release management

- **GitHub Actions**
  - CI/CD for ML models
  - Automated testing
  - Model validation
  - Deployment automation

## Architecture Diagram
```mermaid
graph TB
    subgraph "Data Sources"
        Datasets[Training Datasets]
        RealTime[Real-time Data]
        Documents[Document Store]
        Images[Image Repository]
    end
    
    subgraph "Data Processing"
        DataFactory[Azure Data Factory]
        EventHub[Event Hubs]
        StreamAnalytics[Stream Analytics]
    end
    
    subgraph "ML Development"
        AzureML[Azure Machine Learning]
        Databricks[Azure Databricks]
        Notebooks[Jupyter Notebooks]
        MLflow[MLflow Tracking]
    end
    
    subgraph "AI Services"
        OpenAI[Azure OpenAI]
        CognitiveServices[Cognitive Services]
        CustomVision[Custom Vision]
        Speech[Speech Services]
    end
    
    subgraph "Data Storage"
        CosmosDB[Azure Cosmos DB]
        DataLake[Data Lake Storage]
        BlobStorage[Blob Storage]
        CogSearch[Cognitive Search]
    end
    
    subgraph "Model Serving"
        AKS[Azure Kubernetes Service]
        ACI[Container Instances]
        Functions[Azure Functions]
        APIM[API Management]
    end
    
    subgraph "Applications"
        WebApp[Intelligent Web App]
        ChatBot[AI Chatbot]
        MobileApp[Mobile App]
        Dashboard[Analytics Dashboard]
    end
    
    subgraph "MLOps"
        DevOps[Azure DevOps]
        GitHub[GitHub Actions]
        Registry[Container Registry]
        Monitor[Azure Monitor]
    end
    
    Datasets --> DataFactory
    RealTime --> EventHub
    Documents --> CogSearch
    Images --> BlobStorage
    
    DataFactory --> DataLake
    EventHub --> StreamAnalytics
    StreamAnalytics --> CosmosDB
    
    DataLake --> AzureML
    DataLake --> Databricks
    CosmosDB --> AzureML
    
    AzureML --> MLflow
    Databricks --> MLflow
    
    MLflow --> Registry
    AzureML --> AKS
    AzureML --> ACI
    
    OpenAI --> Functions
    CognitiveServices --> Functions
    
    AKS --> APIM
    Functions --> APIM
    APIM --> WebApp
    APIM --> ChatBot
    
    DevOps --> Registry
    GitHub --> Registry
```

## ML Development Workflow

### Experiment Tracking Configuration
```python
import mlflow
import mlflow.azureml
from azureml.core import Workspace, Experiment, Run
from azureml.core.authentication import ServicePrincipalAuthentication

# Azure ML Workspace setup
auth = ServicePrincipalAuthentication(
    tenant_id="your-tenant-id",
    service_principal_id="your-client-id", 
    service_principal_password="your-client-secret"
)

workspace = Workspace.get(
    name="ml-workspace",
    subscription_id="your-subscription-id",
    resource_group="rg-ai-platform",
    auth=auth
)

# MLflow tracking setup
mlflow.set_tracking_uri(workspace.get_mlflow_tracking_uri())
mlflow.set_experiment("sales-forecasting")

# Training script with MLflow logging
def train_model(data_path, model_params):
    with mlflow.start_run():
        # Log parameters
        mlflow.log_params(model_params)
        
        # Load and prepare data
        X_train, X_test, y_train, y_test = prepare_data(data_path)
        
        # Train model
        model = XGBRegressor(**model_params)
        model.fit(X_train, y_train)
        
        # Evaluate model
        predictions = model.predict(X_test)
        mse = mean_squared_error(y_test, predictions)
        r2 = r2_score(y_test, predictions)
        
        # Log metrics
        mlflow.log_metric("mse", mse)
        mlflow.log_metric("r2", r2)
        
        # Log model
        mlflow.sklearn.log_model(
            model, 
            "model",
            registered_model_name="sales-forecast-model"
        )
        
        return model, mse, r2
```

### AutoML Configuration
```python
from azureml.train.automl import AutoMLConfig
from azureml.core.dataset import Dataset

# Load training dataset
dataset = Dataset.get_by_name(workspace, name='sales-training-data')

# AutoML configuration
automl_config = AutoMLConfig(
    task='regression',
    primary_metric='normalized_root_mean_squared_error',
    training_data=dataset,
    label_column_name='sales_amount',
    compute_target='ml-compute-cluster',
    experiment_timeout_minutes=60,
    iterations=50,
    max_concurrent_iterations=5,
    max_cores_per_iteration=-1,
    enable_early_stopping=True,
    featurization='auto',
    debug_log='automl_errors.log',
    enable_ensembling=True,
    enable_stack_ensembling=True,
    model_explainability=True,
    enable_code_generation=True
)

# Submit AutoML experiment
automl_run = experiment.submit(automl_config)
automl_run.wait_for_completion(show_output=True)

# Get best model
best_run, fitted_model = automl_run.get_output()
```

## AI Services Integration

### Azure OpenAI Implementation
```python
from openai import AzureOpenAI
import os
from azure.identity import DefaultAzureCredential
from azure.keyvault.secrets import SecretClient

# Initialize Key Vault client
credential = DefaultAzureCredential()
vault_client = SecretClient(
    vault_url="https://ai-platform-kv.vault.azure.net/",
    credential=credential
)

# Get OpenAI configuration from Key Vault
api_key = vault_client.get_secret("openai-api-key").value
endpoint = vault_client.get_secret("openai-endpoint").value

# Initialize Azure OpenAI client
client = AzureOpenAI(
    api_key=api_key,
    api_version="2024-02-01",
    azure_endpoint=endpoint
)

# Chat completion with GPT-4
def generate_response(user_message, context=""):
    system_message = f"""
    You are an AI assistant for a sales platform. 
    Use the following context to answer questions: {context}
    Be helpful, accurate, and concise.
    """
    
    response = client.chat.completions.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": system_message},
            {"role": "user", "content": user_message}
        ],
        temperature=0.7,
        max_tokens=500,
        top_p=0.95
    )
    
    return response.choices[0].message.content

# Embeddings for semantic search
def generate_embeddings(text_list):
    embeddings = []
    for text in text_list:
        response = client.embeddings.create(
            model="text-embedding-ada-002",
            input=text
        )
        embeddings.append(response.data[0].embedding)
    
    return embeddings
```

### Cognitive Services Integration
```python
from azure.cognitiveservices.vision.computervision import ComputerVisionClient
from azure.cognitiveservices.language.textanalytics import TextAnalyticsClient
from azure.cognitiveservices.speech import SpeechConfig, AudioConfig, SpeechRecognizer
from msrest.authentication import CognitiveServicesCredentials

# Computer Vision setup
cv_key = vault_client.get_secret("computer-vision-key").value
cv_endpoint = vault_client.get_secret("computer-vision-endpoint").value

cv_client = ComputerVisionClient(
    cv_endpoint,
    CognitiveServicesCredentials(cv_key)
)

# Analyze image
def analyze_product_image(image_url):
    analysis = cv_client.analyze_image(
        image_url,
        visual_features=['Categories', 'Description', 'Objects', 'Tags', 'Brands']
    )
    
    return {
        'description': analysis.description.captions[0].text,
        'tags': [tag.name for tag in analysis.tags],
        'objects': [obj.object_property for obj in analysis.objects],
        'brands': [brand.name for brand in analysis.brands]
    }

# Text Analytics
ta_key = vault_client.get_secret("text-analytics-key").value
ta_endpoint = vault_client.get_secret("text-analytics-endpoint").value

ta_client = TextAnalyticsClient(
    ta_endpoint,
    CognitiveServicesCredentials(ta_key)
)

# Sentiment analysis
def analyze_customer_feedback(feedback_texts):
    response = ta_client.analyze_sentiment(
        documents=[{"id": str(i), "text": text} 
                  for i, text in enumerate(feedback_texts)]
    )
    
    results = []
    for doc in response:
        results.append({
            'sentiment': doc.sentiment,
            'confidence_scores': {
                'positive': doc.confidence_scores.positive,
                'neutral': doc.confidence_scores.neutral,
                'negative': doc.confidence_scores.negative
            }
        })
    
    return results
```

## Vector Search with Cosmos DB

### Cosmos DB Vector Configuration
```python
from azure.cosmos import CosmosClient, PartitionKey
import numpy as np

# Initialize Cosmos DB client
cosmos_key = vault_client.get_secret("cosmos-key").value
cosmos_endpoint = vault_client.get_secret("cosmos-endpoint").value

cosmos_client = CosmosClient(cosmos_endpoint, cosmos_key)
database = cosmos_client.get_database_client("ai-platform")

# Create container with vector indexing
container_properties = {
    "id": "product-embeddings",
    "partitionKey": PartitionKey(path="/category"),
    "vectorEmbeddingPolicy": {
        "vectorEmbeddings": [
            {
                "path": "/embedding",
                "dataType": "float32",
                "distanceFunction": "cosine",
                "dimensions": 1536
            }
        ]
    },
    "indexingPolicy": {
        "vectorIndexes": [
            {
                "path": "/embedding",
                "type": "quantizedFlat"
            }
        ]
    }
}

container = database.create_container_if_not_exists(
    body=container_properties,
    offer_throughput=1000
)

# Store embeddings
def store_product_embedding(product_id, description, category, embedding):
    item = {
        "id": product_id,
        "description": description,
        "category": category,
        "embedding": embedding,
        "created_at": datetime.utcnow().isoformat()
    }
    
    container.create_item(body=item)

# Vector similarity search
def search_similar_products(query_embedding, top_k=5):
    query = """
    SELECT TOP @top_k c.id, c.description, c.category, 
           VectorDistance(c.embedding, @query_embedding) AS similarity
    FROM c
    ORDER BY VectorDistance(c.embedding, @query_embedding)
    """
    
    results = list(container.query_items(
        query=query,
        parameters=[
            {"name": "@top_k", "value": top_k},
            {"name": "@query_embedding", "value": query_embedding}
        ]
    ))
    
    return results
```

## Model Deployment and Serving

### Azure Kubernetes Service Deployment
```yaml
# ML model deployment on AKS
apiVersion: apps/v1
kind: Deployment
metadata:
  name: sales-forecast-api
  namespace: ml-models
spec:
  replicas: 3
  selector:
    matchLabels:
      app: sales-forecast-api
  template:
    metadata:
      labels:
        app: sales-forecast-api
    spec:
      serviceAccountName: ml-model-sa
      containers:
      - name: model-server
        image: mlregistry.azurecr.io/sales-forecast:v1.2.0
        ports:
        - containerPort: 8080
        env:
        - name: MODEL_PATH
          value: "/models/sales-forecast"
        - name: AZURE_CLIENT_ID
          valueFrom:
            secretKeyRef:
              name: ml-secrets
              key: client-id
        resources:
          requests:
            memory: "1Gi"
            cpu: "500m"
          limits:
            memory: "2Gi"
            cpu: "1000m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /ready
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
        volumeMounts:
        - name: model-volume
          mountPath: /models
      volumes:
      - name: model-volume
        persistentVolumeClaim:
          claimName: model-storage-pvc
---
apiVersion: v1
kind: Service
metadata:
  name: sales-forecast-service
  namespace: ml-models
spec:
  selector:
    app: sales-forecast-api
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: ClusterIP
```

### Azure Functions for Serverless Inference
```python
import azure.functions as func
import logging
import json
import pickle
import numpy as np
from azure.storage.blob import BlobServiceClient
import os

# Initialize blob client for model storage
blob_client = BlobServiceClient(
    account_url="https://mlmodels.blob.core.windows.net",
    credential=os.environ["AZURE_STORAGE_KEY"]
)

# Load model from blob storage
def load_model():
    blob_client = blob_client.get_blob_client(
        container="models",
        blob="sales-forecast/model.pkl"
    )
    
    model_data = blob_client.download_blob().readall()
    model = pickle.loads(model_data)
    return model

# Azure Function for inference
def main(req: func.HttpRequest) -> func.HttpResponse:
    try:
        # Parse request
        req_body = req.get_json()
        features = np.array(req_body['features']).reshape(1, -1)
        
        # Load and use model
        model = load_model()
        prediction = model.predict(features)
        confidence = model.predict_proba(features).max()
        
        # Return prediction
        response = {
            'prediction': float(prediction[0]),
            'confidence': float(confidence),
            'model_version': '1.2.0',
            'timestamp': func.datetime.utcnow().isoformat()
        }
        
        return func.HttpResponse(
            json.dumps(response),
            status_code=200,
            headers={'Content-Type': 'application/json'}
        )
        
    except Exception as e:
        logging.error(f"Error in prediction: {str(e)}")
        return func.HttpResponse(
            json.dumps({'error': str(e)}),
            status_code=500,
            headers={'Content-Type': 'application/json'}
        )
```

## MLOps Pipeline Implementation

### CI/CD Pipeline Configuration
```yaml
# Azure DevOps Pipeline for MLOps
name: MLOps Pipeline

trigger:
  branches:
    include:
    - main
  paths:
    include:
    - ml-models/*
    - pipelines/*

variables:
  azureServiceConnection: 'azure-ml-connection'
  resourceGroup: 'rg-ai-platform'
  workspaceName: 'ml-workspace'

stages:
- stage: ModelValidation
  displayName: 'Model Validation'
  jobs:
  - job: ValidateModel
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: UsePythonVersion@0
      inputs:
        versionSpec: '3.9'
    
    - script: |
        pip install azureml-sdk pandas scikit-learn
      displayName: 'Install dependencies'
    
    - task: AzureMLCLI@0
      inputs:
        azureSubscription: $(azureServiceConnection)
        workspaceName: $(workspaceName)
        resourceGroup: $(resourceGroup)
        script: |
          python scripts/validate_model.py \
            --model_name sales-forecast-model \
            --test_data_path data/test_data.csv \
            --performance_threshold 0.85

- stage: ModelDeployment
  displayName: 'Model Deployment'
  dependsOn: ModelValidation
  condition: succeeded()
  jobs:
  - deployment: DeployToStaging
    environment: 'ml-staging'
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureMLCLI@0
            inputs:
              azureSubscription: $(azureServiceConnection)
              workspaceName: $(workspaceName)
              resourceGroup: $(resourceGroup)
              script: |
                python scripts/deploy_model.py \
                  --model_name sales-forecast-model \
                  --deployment_target staging \
                  --compute_type aci
                  
          - task: AzureFunctionApp@1
            inputs:
              azureSubscription: $(azureServiceConnection)
              appType: 'functionApp'
              appName: 'ml-inference-functions'
              package: '$(System.DefaultWorkingDirectory)/function-app'

  - deployment: DeployToProduction
    environment: 'ml-production'
    dependsOn: DeployToStaging
    condition: succeeded()
    pool:
      vmImage: 'ubuntu-latest'
    strategy:
      runOnce:
        deploy:
          steps:
          - task: AzureMLCLI@0
            inputs:
              azureSubscription: $(azureServiceConnection)
              workspaceName: $(workspaceName)
              resourceGroup: $(resourceGroup)
              script: |
                python scripts/deploy_model.py \
                  --model_name sales-forecast-model \
                  --deployment_target production \
                  --compute_type aks \
                  --cluster_name ml-inference-cluster
```

### Model Monitoring and Drift Detection
```python
from azureml.datadrift import DataDriftDetector
from azureml.core import Dataset
import pandas as pd

# Set up data drift monitoring
baseline_dataset = Dataset.get_by_name(workspace, 'sales-training-baseline')
target_dataset = Dataset.get_by_name(workspace, 'sales-production-data')

# Create drift detector
drift_detector = DataDriftDetector.create_from_datasets(
    workspace=workspace,
    name='sales-model-drift-detector',
    baseline_data_set=baseline_dataset,
    target_data_set=target_dataset,
    compute_target='ml-compute-cluster',
    frequency='Week',
    feature_list=['product_category', 'price_range', 'season', 'promotion'],
    drift_threshold=0.3
)

# Monitor model performance
from azureml.monitoring import ModelDataCollector

# Collect prediction data
collector = ModelDataCollector(
    model_name='sales-forecast-model',
    designation='inputs',
    feature_names=['product_id', 'category', 'price', 'quantity']
)

def predict_with_monitoring(features):
    # Collect input data
    collector.collect(features)
    
    # Make prediction
    prediction = model.predict(features)
    
    # Collect prediction data
    prediction_collector = ModelDataCollector(
        model_name='sales-forecast-model',
        designation='predictions',
        feature_names=['predicted_sales']
    )
    prediction_collector.collect([prediction])
    
    return prediction
```

## Intelligent Application Examples

### AI-Powered Chatbot
```python
from azure.ai.language.conversations import ConversationAnalysisClient
from azure.core.credentials import AzureKeyCredential
import streamlit as st

# Initialize Conversational AI client
clu_key = vault_client.get_secret("clu-key").value
clu_endpoint = vault_client.get_secret("clu-endpoint").value

clu_client = ConversationAnalysisClient(
    clu_endpoint,
    AzureKeyCredential(clu_key)
)

# Chatbot implementation
class IntelligentChatbot:
    def __init__(self):
        self.conversation_history = []
    
    def process_message(self, user_message):
        # Intent recognition
        result = clu_client.analyze_conversation(
            task={
                "kind": "Conversation",
                "analysisInput": {
                    "conversationItem": {
                        "participantId": "user",
                        "id": "1",
                        "modality": "text",
                        "language": "en",
                        "text": user_message
                    }
                },
                "parameters": {
                    "projectName": "sales-assistant",
                    "deploymentName": "production",
                    "verbose": True
                }
            }
        )
        
        intent = result["result"]["prediction"]["topIntent"]
        entities = result["result"]["prediction"]["entities"]
        
        # Generate context-aware response
        context = self._get_context(intent, entities)
        response = generate_response(user_message, context)
        
        # Update conversation history
        self.conversation_history.append({
            "user": user_message,
            "assistant": response,
            "intent": intent,
            "entities": entities
        })
        
        return response
    
    def _get_context(self, intent, entities):
        if intent == "product_inquiry":
            product_id = next((e["text"] for e in entities 
                              if e["category"] == "product"), None)
            if product_id:
                return self._get_product_info(product_id)
        
        return ""
    
    def _get_product_info(self, product_id):
        # Retrieve product information from database
        query = "SELECT * FROM products WHERE id = @product_id"
        items = list(container.query_items(
            query=query,
            parameters=[{"name": "@product_id", "value": product_id}]
        ))
        
        if items:
            return f"Product: {items[0]['name']}, Price: ${items[0]['price']}"
        return "Product not found"

# Streamlit interface
st.title("AI Sales Assistant")

if "chatbot" not in st.session_state:
    st.session_state.chatbot = IntelligentChatbot()

# Chat interface
user_input = st.text_input("Ask me about products, orders, or sales:")

if user_input:
    response = st.session_state.chatbot.process_message(user_input)
    st.write(f"Assistant: {response}")
```

### Computer Vision Product Classifier
```python
from azure.ai.vision.imageanalysis import ImageAnalysisClient
from azure.ai.vision.imageanalysis.models import VisualFeatures
from azure.core.credentials import AzureKeyCredential
import cv2
import numpy as np

# Custom Vision model for product classification
class ProductClassifier:
    def __init__(self):
        self.vision_client = ComputerVisionClient(
            cv_endpoint,
            CognitiveServicesCredentials(cv_key)
        )
        
        # Custom model endpoint
        self.custom_endpoint = "https://customvision-endpoint.cognitiveservices.azure.com/"
        self.prediction_key = vault_client.get_secret("custom-vision-key").value
        self.project_id = "product-classification-project"
        
    def classify_product(self, image_path):
        # General image analysis
        with open(image_path, "rb") as image_data:
            analysis = self.vision_client.analyze_image_in_stream(
                image_data,
                visual_features=['Categories', 'Description', 'Objects', 'Tags']
            )
        
        # Custom model prediction
        with open(image_path, "rb") as image_data:
            headers = {
                'Prediction-Key': self.prediction_key,
                'Content-Type': 'application/octet-stream'
            }
            
            response = requests.post(
                f"{self.custom_endpoint}/customvision/v3.0/Prediction/{self.project_id}/classify/iterations/latest/image",
                headers=headers,
                data=image_data
            )
        
        custom_predictions = response.json()
        
        return {
            'general_tags': [tag.name for tag in analysis.tags[:5]],
            'description': analysis.description.captions[0].text,
            'custom_classification': {
                'category': custom_predictions['predictions'][0]['tagName'],
                'confidence': custom_predictions['predictions'][0]['probability']
            }
        }
```

## Security and Compliance

### Azure Key Vault Configuration
```yaml
# Key Vault configuration for AI platform
KeyVault:
  Name: "ai-platform-kv"
  Location: "East US 2"
  Sku: "Premium"
  AccessPolicies:
    - ObjectId: "ml-workspace-msi"
      Permissions:
        Secrets: ["get", "list"]
        Keys: ["get", "decrypt", "encrypt"]
        Certificates: ["get"]
    - ObjectId: "databricks-msi"
      Permissions:
        Secrets: ["get", "list"]

Secrets:
  - Name: "openai-api-key"
    Value: "encrypted-openai-key"
  - Name: "cosmos-connection-string"
    Value: "encrypted-cosmos-connection"
  - Name: "storage-account-key"
    Value: "encrypted-storage-key"

Certificates:
  - Name: "ml-inference-cert"
    Subject: "CN=ml-inference.company.com"
    ValidityInMonths: 12
```

### Network Security Configuration
```yaml
# Virtual Network for AI platform
VirtualNetwork:
  Name: "vnet-ai-platform"
  AddressSpace: "10.1.0.0/16"
  
Subnets:
  - Name: "ml-compute-subnet"
    AddressPrefix: "10.1.1.0/24"
    ServiceEndpoints: ["Microsoft.Storage", "Microsoft.KeyVault"]
  - Name: "databricks-public-subnet"
    AddressPrefix: "10.1.2.0/24"
  - Name: "databricks-private-subnet"
    AddressPrefix: "10.1.3.0/24"
  - Name: "aks-subnet"
    AddressPrefix: "10.1.4.0/24"

PrivateEndpoints:
  - Service: "Azure ML Workspace"
    Subnet: "ml-compute-subnet"
  - Service: "Key Vault"
    Subnet: "ml-compute-subnet"
  - Service: "Storage Account"
    Subnet: "ml-compute-subnet"

NetworkSecurityGroups:
  - Name: "ml-compute-nsg"
    Rules:
      - Name: "AllowHTTPS"
        Priority: 100
        Access: "Allow"
        Protocol: "Tcp"
        SourcePortRange: "*"
        DestinationPortRange: "443"
```

## Monitoring and Performance

### Application Insights Configuration
```python
from opencensus.ext.azure.log_exporter import AzureLogHandler
from opencensus.ext.azure import metrics_exporter
import logging
import time

# Configure Application Insights
instrumentation_key = vault_client.get_secret("app-insights-key").value

# Logging setup
logger = logging.getLogger(__name__)
logger.addHandler(AzureLogHandler(
    connection_string=f'InstrumentationKey={instrumentation_key}'
))

# Metrics exporter
metrics_exporter_instance = metrics_exporter.new_metrics_exporter(
    connection_string=f'InstrumentationKey={instrumentation_key}'
)

# Custom telemetry
def track_ml_inference(model_name, prediction_time, accuracy):
    # Log custom event
    logger.info(f"ML inference completed", extra={
        'custom_dimensions': {
            'model_name': model_name,
            'prediction_time_ms': prediction_time,
            'accuracy': accuracy,
            'environment': 'production'
        }
    })
    
    # Send custom metrics
    metrics_exporter_instance.emit([{
        'name': 'ml_prediction_time',
        'value': prediction_time,
        'tags': {'model': model_name}
    }])
```

### Performance Monitoring Dashboard
```json
{
  "dashboard": {
    "name": "AI Platform Monitoring",
    "widgets": [
      {
        "type": "metric_chart",
        "title": "Model Inference Latency",
        "metrics": [
          {
            "name": "ml_prediction_time",
            "aggregation": "avg",
            "groupBy": ["model"]
          }
        ]
      },
      {
        "type": "log_analytics",
        "title": "Error Analysis",
        "query": "exceptions | where timestamp > ago(24h) | summarize count() by problemId"
      },
      {
        "type": "availability_test",
        "title": "API Availability",
        "endpoints": [
          "https://ml-inference-api.azurewebsites.net/health",
          "https://ai-chatbot-api.azurewebsites.net/health"
        ]
      }
    ]
  }
}
```

## Cost Optimization

### Resource Scaling Configuration
```python
# Auto-scaling for ML workloads
from azure.mgmt.compute import ComputeManagementClient
from azure.mgmt.monitor import MonitorManagementClient

# AKS cluster auto-scaling
aks_autoscale_config = {
    "min_count": 1,
    "max_count": 10,
    "enable_auto_scaling": True,
    "node_pool_name": "ml-nodepool"
}

# Azure ML compute auto-scaling
ml_compute_config = {
    "min_nodes": 0,
    "max_nodes": 4,
    "idle_seconds_before_scaledown": 300,
    "vm_priority": "lowpriority"  # Use spot instances for cost savings
}

# Function app consumption plan
function_app_config = {
    "plan": "consumption",
    "timeout_minutes": 5,
    "max_concurrent_requests": 100
}
```

### Cost Monitoring and Budgets
```json
{
  "costManagement": {
    "budgets": [
      {
        "name": "AI-Platform-Monthly-Budget",
        "amount": 15000,
        "timeGrain": "Monthly",
        "alerts": [
          {
            "threshold": 80,
            "contactEmails": ["ml-team@company.com"],
            "contactRoles": ["Owner"]
          },
          {
            "threshold": 100,
            "contactEmails": ["finance@company.com"],
            "actions": ["disable-resources"]
          }
        ]
      }
    ],
    "recommendations": {
      "rightSizing": true,
      "reservedInstances": true,
      "unutilizedResources": true
    }
  }
}
```

## Estimated Monthly Cost (East US 2)

| Service | Configuration | Monthly Cost |
|---------|--------------|-------------|
| Azure Machine Learning | Standard workspace + compute | $2,500 |
| Azure Databricks | Premium, 200 DBUs/month | $3,000 |
| Azure OpenAI Service | GPT-4, 1M tokens/month | $2,000 |
| Cognitive Services | Multi-service, standard tier | $500 |
| Azure Cosmos DB | 2000 RU/s with vector search | $700 |
| Azure Kubernetes Service | 4-node cluster (Standard_D4s_v3) | $450 |
| Azure Container Registry | Premium with geo-replication | $167 |
| Azure Functions | Consumption plan, 1M executions | $20 |
| Application Insights | 20 GB data retention | $460 |
| Key Vault | Premium tier | $3 |
| Storage Accounts | 5 TB premium + transactions | $600 |
| **Total** | | **~$10,400** |

*Costs are estimates for a medium-scale ML platform and can vary significantly based on usage patterns and model complexity*

## Implementation Roadmap

### Phase 1: Foundation Setup (Weeks 1-3)
- Azure ML workspace and security setup
- Basic MLOps pipelines
- Data storage and processing setup
- Initial model development environment

### Phase 2: AI Services Integration (Weeks 4-6)
- Azure OpenAI service setup
- Cognitive Services integration
- Vector search implementation
- Basic inference APIs

### Phase 3: Model Development (Weeks 7-10)
- Custom model training pipelines
- AutoML experiment setup
- Model registry and versioning
- Performance monitoring

### Phase 4: Production Deployment (Weeks 11-14)
- AKS cluster setup for model serving
- CI/CD pipeline implementation
- Monitoring and alerting setup
- Security hardening

### Phase 5: Intelligent Applications (Weeks 15-18)
- Chatbot development and deployment
- Computer vision applications
- Real-time inference endpoints
- User interface development

### Phase 6: Optimization and Scaling (Weeks 19-20)
- Performance optimization
- Cost optimization
- Advanced monitoring setup
- Documentation and training