# IoT Solution Architecture

## Overview
A comprehensive IoT solution on Azure designed for large-scale device management, real-time data processing, and intelligent analytics for industrial and consumer IoT scenarios.

## Architecture Components

### Device Layer
- **IoT Devices**
  - Sensors and actuators
  - Edge computing devices
  - Gateway devices
  - Mobile applications

### Connectivity Layer
- **Azure IoT Hub**
  - Device-to-cloud messaging
  - Cloud-to-device commands
  - Device twins and direct methods
  - Device provisioning service

- **Azure IoT Edge**
  - Edge computing capabilities
  - Offline operation support
  - Custom modules deployment
  - AI inference at edge

### Data Processing Layer
- **Azure Stream Analytics**
  - Real-time stream processing
  - Complex event processing
  - Pattern detection
  - Anomaly detection

- **Azure Functions**
  - Event-driven processing
  - Device command handling
  - Data transformation
  - Business logic execution

### Data Storage Layer
- **Azure Cosmos DB**
  - Device metadata and state
  - Time-series data storage
  - Global distribution
  - Change feed capabilities

- **Azure Data Lake Storage**
  - Cold path data storage
  - Historical data archival
  - Big data analytics
  - Data lake architecture

### Analytics and ML Layer
- **Azure Time Series Insights**
  - Time-series data exploration
  - Anomaly detection
  - Pattern analysis
  - Interactive visualization

- **Azure Machine Learning**
  - Predictive maintenance models
  - Anomaly detection algorithms
  - Custom AI models
  - Edge AI deployment

### Visualization Layer
- **Power BI**
  - Real-time dashboards
  - Historical reports
  - Mobile access
  - Embedded analytics

- **Azure Digital Twins**
  - Digital representation of physical environment
  - Real-time insights
  - Spatial intelligence
  - 3D visualization

## Architecture Diagram
```mermaid
graph TB
    subgraph "Device Layer"
        Sensors[IoT Sensors]
        Gateways[IoT Gateways]
        Edge[IoT Edge Devices]
        Mobile[Mobile Apps]
    end
    
    subgraph "Connectivity"
        IoTHub[Azure IoT Hub]
        DPS[Device Provisioning Service]
        EventHub[Event Hubs]
    end
    
    subgraph "Hot Path Processing"
        StreamAnalytics[Stream Analytics]
        Functions[Azure Functions]
        SignalR[SignalR Service]
    end
    
    subgraph "Cold Path Processing"
        DataFactory[Data Factory]
        Databricks[Azure Databricks]
        Synapse[Azure Synapse]
    end
    
    subgraph "Storage"
        CosmosDB[Cosmos DB]
        DataLake[Data Lake Gen2]
        TSI[Time Series Insights]
        BlobStorage[Blob Storage]
    end
    
    subgraph "ML & AI"
        MachineLearning[Azure ML]
        CognitiveServices[Cognitive Services]
        DigitalTwins[Digital Twins]
        CustomVision[Custom Vision]
    end
    
    subgraph "Visualization"
        PowerBI[Power BI]
        WebApp[Web Application]
        Dashboard[Real-time Dashboard]
    end
    
    subgraph "Management"
        Monitor[Azure Monitor]
        LogAnalytics[Log Analytics]
        KeyVault[Key Vault]
        Security[Security Center]
    end
    
    Sensors --> IoTHub
    Gateways --> IoTHub
    Edge --> IoTHub
    Mobile --> IoTHub
    
    DPS --> IoTHub
    IoTHub --> EventHub
    IoTHub --> StreamAnalytics
    IoTHub --> Functions
    
    StreamAnalytics --> CosmosDB
    StreamAnalytics --> PowerBI
    StreamAnalytics --> SignalR
    Functions --> CosmosDB
    
    IoTHub --> DataLake
    EventHub --> DataFactory
    DataFactory --> Databricks
    Databricks --> DataLake
    
    DataLake --> TSI
    CosmosDB --> MachineLearning
    DataLake --> MachineLearning
    
    MachineLearning --> Edge
    DigitalTwins --> PowerBI
    CosmosDB --> DigitalTwins
    
    PowerBI --> WebApp
    SignalR --> Dashboard
    TSI --> Dashboard
```

## Device Management and Connectivity

### IoT Hub Configuration
```json
{
  "iotHubConfiguration": {
    "name": "industrial-iot-hub",
    "sku": "S2",
    "capacity": 10,
    "location": "East US 2",
    "properties": {
      "messageRetentionInDays": 7,
      "maxDeliveryCount": 10,
      "enableFileUpload": true,
      "cloudToDeviceProperties": {
        "maxDeliveryCount": 10,
        "defaultTtlAsIso8601": "PT1H"
      },
      "storageEndpoints": {
        "$default": {
          "sasTtlAsIso8601": "PT1H",
          "connectionString": "DefaultEndpointsProtocol=https;AccountName=industrialiotstorage;AccountKey=...",
          "containerName": "devicefiles"
        }
      },
      "messagingEndpoints": {
        "fileNotifications": {
          "lockDurationAsIso8601": "PT5M",
          "ttlAsIso8601": "PT1H",
          "maxDeliveryCount": 10
        }
      },
      "routing": {
        "endpoints": {
          "eventHubs": [
            {
              "name": "telemetry-hub",
              "connectionString": "Endpoint=sb://industrial-eventhubs.servicebus.windows.net/;SharedAccessKeyName=RootManageSharedAccessKey;SharedAccessKey=...",
              "entityPath": "telemetry"
            }
          ],
          "storageContainers": [
            {
              "name": "cold-storage",
              "connectionString": "DefaultEndpointsProtocol=https;AccountName=industrialiotstorage;AccountKey=...",
              "containerName": "coldpath"
            }
          ]
        },
        "routes": [
          {
            "name": "TelemetryToEventHub",
            "source": "DeviceMessages",
            "condition": "messageType = 'telemetry'",
            "endpointNames": ["telemetry-hub"],
            "isEnabled": true
          },
          {
            "name": "AlertsToStorage",
            "source": "DeviceMessages", 
            "condition": "alertLevel = 'critical'",
            "endpointNames": ["cold-storage"],
            "isEnabled": true
          }
        ]
      }
    }
  }
}
```

### Device Twin Management
```csharp
// Device Twin management service
public class DeviceTwinManager
{
    private readonly ServiceClient _serviceClient;
    private readonly RegistryManager _registryManager;
    private readonly ILogger<DeviceTwinManager> _logger;

    public DeviceTwinManager(
        ServiceClient serviceClient,
        RegistryManager registryManager,
        ILogger<DeviceTwinManager> logger)
    {
        _serviceClient = serviceClient;
        _registryManager = registryManager;
        _logger = logger;
    }

    public async Task<Twin> GetDeviceTwinAsync(string deviceId)
    {
        try
        {
            return await _registryManager.GetTwinAsync(deviceId);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to get device twin for {deviceId}");
            throw;
        }
    }

    public async Task UpdateDesiredPropertiesAsync(string deviceId, dynamic properties)
    {
        var twin = await GetDeviceTwinAsync(deviceId);
        
        var patch = new
        {
            properties = new
            {
                desired = properties
            }
        };

        await _registryManager.UpdateTwinAsync(deviceId, JsonConvert.SerializeObject(patch), twin.ETag);
        _logger.LogInformation($"Updated desired properties for device {deviceId}");
    }

    public async Task SendDirectMethodAsync(string deviceId, string methodName, object payload)
    {
        var method = new CloudToDeviceMethod(methodName);
        method.SetPayloadJson(JsonConvert.SerializeObject(payload));
        method.ResponseTimeout = TimeSpan.FromSeconds(30);

        var result = await _serviceClient.InvokeDeviceMethodAsync(deviceId, method);
        
        if (result.Status == 200)
        {
            _logger.LogInformation($"Direct method {methodName} successful on device {deviceId}");
        }
        else
        {
            _logger.LogWarning($"Direct method {methodName} failed on device {deviceId} with status {result.Status}");
        }
    }

    public async Task<CloudToDeviceMessageResult> SendCloudToDeviceMessageAsync(string deviceId, string message, Dictionary<string, string> properties = null)
    {
        var serviceMessage = new Message(Encoding.ASCII.GetBytes(message));
        
        if (properties != null)
        {
            foreach (var property in properties)
            {
                serviceMessage.Properties.Add(property.Key, property.Value);
            }
        }

        serviceMessage.Ack = DeliveryAcknowledgement.Full;
        serviceMessage.MessageId = Guid.NewGuid().ToString();

        await _serviceClient.SendAsync(deviceId, serviceMessage);
        
        return new CloudToDeviceMessageResult
        {
            MessageId = serviceMessage.MessageId,
            DeviceId = deviceId,
            Status = "Sent"
        };
    }
}
```

### IoT Edge Module Development
```csharp
// Custom IoT Edge module for anomaly detection
public class Program
{
    static void Main(string[] args)
    {
        Init().Wait();

        Console.WriteLine("Press Ctrl+C to exit.");
        var cts = new CancellationTokenSource();
        AssemblyLoadContext.Default.Unloading += (ctx) => cts.Cancel();
        Console.CancelKeyPress += (sender, cpe) => cts.Cancel();
        WhenCancelled(cts.Token).Wait();
    }

    public static async Task Init()
    {
        AmqpTransportSettings amqpSetting = new AmqpTransportSettings(TransportType.Amqp_Tcp_Only);
        ITransportSettings[] settings = { amqpSetting };

        ModuleClient ioTHubModuleClient = await ModuleClient.CreateFromEnvironmentAsync(settings);
        await ioTHubModuleClient.OpenAsync();
        Console.WriteLine("IoT Hub module client initialized.");

        // Register callback for messages from other modules
        await ioTHubModuleClient.SetInputMessageHandlerAsync("input1", PipeMessage, ioTHubModuleClient);
        
        // Register callback for direct method calls
        await ioTHubModuleClient.SetMethodHandlerAsync("GetAnomalyThreshold", GetAnomalyThresholdHandler, null);
        await ioTHubModuleClient.SetMethodHandlerAsync("SetAnomalyThreshold", SetAnomalyThresholdHandler, null);

        // Register callback for desired properties updates
        await ioTHubModuleClient.SetDesiredPropertyUpdateCallbackAsync(OnDesiredPropertiesUpdate, null);

        Console.WriteLine("Anomaly Detection module ready.");
    }

    static async Task<MessageResponse> PipeMessage(Message message, object userContext)
    {
        var moduleClient = userContext as ModuleClient;
        if (moduleClient == null)
        {
            throw new InvalidOperationException("UserContext doesn't contain expected values");
        }

        byte[] messageBytes = message.GetBytes();
        string messageString = Encoding.UTF8.GetString(messageBytes);

        if (!string.IsNullOrEmpty(messageString))
        {
            // Parse telemetry data
            var telemetryData = JsonConvert.DeserializeObject<TelemetryData>(messageString);
            
            // Perform anomaly detection
            var anomalyResult = DetectAnomaly(telemetryData);
            
            if (anomalyResult.IsAnomaly)
            {
                // Create alert message
                var alertMessage = new AlertMessage
                {
                    DeviceId = telemetryData.DeviceId,
                    Timestamp = DateTime.UtcNow,
                    AlertType = "Anomaly",
                    Severity = anomalyResult.Severity,
                    Description = anomalyResult.Description,
                    Value = telemetryData.Value,
                    Threshold = anomalyResult.Threshold
                };

                // Send alert to IoT Hub
                var alertBytes = Encoding.UTF8.GetBytes(JsonConvert.SerializeObject(alertMessage));
                var alertIoTMessage = new Microsoft.Azure.Devices.Client.Message(alertBytes);
                alertIoTMessage.Properties.Add("messageType", "alert");
                alertIoTMessage.Properties.Add("severity", anomalyResult.Severity);

                await moduleClient.SendEventAsync("alertOutput", alertIoTMessage);
                Console.WriteLine($"Alert sent for device {telemetryData.DeviceId}: {anomalyResult.Description}");
            }

            // Forward original message
            using (var filteredMessage = new Microsoft.Azure.Devices.Client.Message(messageBytes))
            {
                foreach (var prop in message.Properties)
                {
                    filteredMessage.Properties.Add(prop.Key, prop.Value);
                }
                
                filteredMessage.Properties.Add("anomaly", anomalyResult.IsAnomaly.ToString());
                await moduleClient.SendEventAsync("output1", filteredMessage);
            }
        }

        return MessageResponse.Completed;
    }

    static AnomalyResult DetectAnomaly(TelemetryData data)
    {
        // Simple threshold-based anomaly detection
        // In production, use ML models for more sophisticated detection
        
        var threshold = GetThresholdForSensorType(data.SensorType);
        var isAnomaly = Math.Abs(data.Value) > threshold;
        
        return new AnomalyResult
        {
            IsAnomaly = isAnomaly,
            Threshold = threshold,
            Severity = isAnomaly ? (Math.Abs(data.Value) > threshold * 1.5 ? "Critical" : "Warning") : "Normal",
            Description = isAnomaly ? $"Value {data.Value} exceeds threshold {threshold}" : "Normal operation"
        };
    }
}

public class TelemetryData
{
    public string DeviceId { get; set; }
    public string SensorType { get; set; }
    public double Value { get; set; }
    public DateTime Timestamp { get; set; }
    public string Unit { get; set; }
}

public class AlertMessage
{
    public string DeviceId { get; set; }
    public DateTime Timestamp { get; set; }
    public string AlertType { get; set; }
    public string Severity { get; set; }
    public string Description { get; set; }
    public double Value { get; set; }
    public double Threshold { get; set; }
}

public class AnomalyResult
{
    public bool IsAnomaly { get; set; }
    public double Threshold { get; set; }
    public string Severity { get; set; }
    public string Description { get; set; }
}
```

## Real-time Data Processing

### Azure Stream Analytics Query
```sql
-- Real-time analytics queries for IoT data

-- 1. Calculate moving average for temperature sensors
WITH TemperatureAverage AS (
    SELECT 
        DeviceId,
        AVG(CAST(Payload.temperature AS FLOAT)) as AvgTemperature,
        COUNT(*) as SampleCount,
        System.Timestamp() as WindowEnd
    FROM IoTInput TIMESTAMP BY Payload.timestamp
    WHERE Payload.sensorType = 'temperature'
    GROUP BY DeviceId, SlidingWindow(minute, 5)
    HAVING COUNT(*) >= 10
)
SELECT * 
INTO TemperatureAverageOutput
FROM TemperatureAverage;

-- 2. Detect temperature anomalies
WITH TemperatureAnomalies AS (
    SELECT 
        DeviceId,
        Payload.temperature as CurrentTemp,
        AVG(CAST(Payload.temperature AS FLOAT)) OVER (
            PARTITION BY DeviceId 
            ORDER BY DATEDIFF(minute, '1970-01-01', System.Timestamp())
            RANGE BETWEEN 60 PRECEDING AND CURRENT ROW
        ) as HistoricalAvg,
        System.Timestamp() as EventTime
    FROM IoTInput TIMESTAMP BY Payload.timestamp
    WHERE Payload.sensorType = 'temperature'
)
SELECT 
    DeviceId,
    CurrentTemp,
    HistoricalAvg,
    ABS(CurrentTemp - HistoricalAvg) as Deviation,
    EventTime
INTO AnomalyOutput
FROM TemperatureAnomalies
WHERE ABS(CurrentTemp - HistoricalAvg) > 5.0;

-- 3. Aggregate vibration data for predictive maintenance
SELECT 
    DeviceId,
    Payload.equipmentId,
    AVG(CAST(Payload.vibration AS FLOAT)) as AvgVibration,
    MAX(CAST(Payload.vibration AS FLOAT)) as MaxVibration,
    MIN(CAST(Payload.vibration AS FLOAT)) as MinVibration,
    STDEV(CAST(Payload.vibration AS FLOAT)) as VibrationStdDev,
    COUNT(*) as SampleCount,
    System.Timestamp() as WindowEnd
INTO VibrationAnalytics
FROM IoTInput TIMESTAMP BY Payload.timestamp
WHERE Payload.sensorType = 'vibration'
GROUP BY DeviceId, Payload.equipmentId, TumblingWindow(minute, 10);

-- 4. Real-time dashboard data for Power BI
SELECT 
    DeviceId,
    Payload.location,
    Payload.sensorType,
    CASE 
        WHEN Payload.sensorType = 'temperature' THEN CAST(Payload.temperature AS FLOAT)
        WHEN Payload.sensorType = 'humidity' THEN CAST(Payload.humidity AS FLOAT)
        WHEN Payload.sensorType = 'pressure' THEN CAST(Payload.pressure AS FLOAT)
        ELSE 0
    END as SensorValue,
    System.Timestamp() as ProcessedTime
INTO PowerBIOutput
FROM IoTInput TIMESTAMP BY Payload.timestamp
WHERE Payload.sensorType IN ('temperature', 'humidity', 'pressure');

-- 5. Complex event processing for manufacturing line
WITH ManufacturingEvents AS (
    SELECT 
        DeviceId,
        Payload.stationId,
        Payload.productId,
        Payload.eventType,
        Payload.timestamp,
        LAG(Payload.eventType, 1) OVER (
            PARTITION BY Payload.productId 
            ORDER BY DATEDIFF(millisecond, '1970-01-01', System.Timestamp())
        ) as PreviousEvent,
        DATEDIFF(second, 
            LAG(System.Timestamp(), 1) OVER (
                PARTITION BY Payload.productId 
                ORDER BY DATEDIFF(millisecond, '1970-01-01', System.Timestamp())
            ),
            System.Timestamp()
        ) as TimeBetweenEvents
    FROM IoTInput TIMESTAMP BY Payload.timestamp
    WHERE Payload.eventType IN ('start', 'complete', 'error')
)
SELECT 
    DeviceId,
    stationId,
    productId,
    eventType,
    PreviousEvent,
    TimeBetweenEvents,
    CASE 
        WHEN TimeBetweenEvents > 300 THEN 'Slow Processing'
        WHEN eventType = 'error' THEN 'Process Error'
        ELSE 'Normal'
    END as ProcessingStatus
INTO ManufacturingAnalytics
FROM ManufacturingEvents
WHERE TimeBetweenEvents IS NOT NULL;
```

### Azure Functions for IoT Processing
```csharp
// Azure Function for processing IoT events
[FunctionName("ProcessIoTEvents")]
public static async Task Run(
    [EventHubTrigger("telemetry", Connection = "EventHubConnectionString")] EventData[] events,
    [CosmosDB("IoTDatabase", "DeviceReadings", Connection = "CosmosDBConnection")] IAsyncCollector<dynamic> documentsOut,
    [SignalR(HubName = "IoTHub")] IAsyncCollector<SignalRMessage> signalRMessages,
    ILogger log)
{
    foreach (EventData eventData in events)
    {
        try
        {
            string messageBody = Encoding.UTF8.GetString(eventData.Body.Array, eventData.Body.Offset, eventData.Body.Count);
            var telemetryData = JsonSerializer.Deserialize<TelemetryMessage>(messageBody);

            // Enrich with metadata
            var enrichedData = new
            {
                id = Guid.NewGuid().ToString(),
                deviceId = telemetryData.DeviceId,
                timestamp = telemetryData.Timestamp,
                sensorType = telemetryData.SensorType,
                value = telemetryData.Value,
                unit = telemetryData.Unit,
                location = telemetryData.Location,
                partitionKey = telemetryData.DeviceId,
                processedTime = DateTime.UtcNow,
                batchId = Context.InvocationId.ToString()
            };

            // Store in Cosmos DB
            await documentsOut.AddAsync(enrichedData);

            // Check for alerts
            if (IsAlertCondition(telemetryData))
            {
                var alertMessage = CreateAlert(telemetryData);
                
                // Send real-time notification
                await signalRMessages.AddAsync(new SignalRMessage
                {
                    Target = "alertReceived",
                    Arguments = new object[] { alertMessage }
                });

                log.LogWarning($"Alert generated for device {telemetryData.DeviceId}: {alertMessage.Description}");
            }

            // Send to real-time dashboard
            await signalRMessages.AddAsync(new SignalRMessage
            {
                Target = "telemetryReceived",
                Arguments = new object[] { enrichedData }
            });
        }
        catch (Exception ex)
        {
            log.LogError(ex, $"Error processing IoT event: {ex.Message}");
        }
    }

    log.LogInformation($"Processed {events.Length} IoT events");
}

private static bool IsAlertCondition(TelemetryMessage telemetry)
{
    return telemetry.SensorType switch
    {
        "temperature" => telemetry.Value > 80 || telemetry.Value < 0,
        "humidity" => telemetry.Value > 90 || telemetry.Value < 10,
        "pressure" => telemetry.Value > 1500 || telemetry.Value < 500,
        "vibration" => telemetry.Value > 100,
        _ => false
    };
}

private static AlertMessage CreateAlert(TelemetryMessage telemetry)
{
    return new AlertMessage
    {
        Id = Guid.NewGuid().ToString(),
        DeviceId = telemetry.DeviceId,
        Timestamp = DateTime.UtcNow,
        AlertType = "Threshold Exceeded",
        Severity = GetSeverity(telemetry),
        Description = $"{telemetry.SensorType} sensor value {telemetry.Value} {telemetry.Unit} exceeds threshold",
        Value = telemetry.Value,
        SensorType = telemetry.SensorType,
        Location = telemetry.Location
    };
}

public class TelemetryMessage
{
    public string DeviceId { get; set; }
    public DateTime Timestamp { get; set; }
    public string SensorType { get; set; }
    public double Value { get; set; }
    public string Unit { get; set; }
    public string Location { get; set; }
}
```

## Machine Learning for Predictive Analytics

### Predictive Maintenance Model
```python
# Predictive maintenance model using Azure ML
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.model_selection import train_test_split
from sklearn.metrics import classification_report, confusion_matrix
import mlflow
import mlflow.sklearn
from azureml.core import Workspace, Dataset, Run
from azureml.core.model import Model

# Connect to Azure ML workspace
ws = Workspace.from_config()
run = Run.get_context()

# Load IoT sensor data
dataset = Dataset.get_by_name(ws, name='iot-sensor-data')
df = dataset.to_pandas_dataframe()

# Feature engineering for predictive maintenance
def create_features(df):
    """Create features for predictive maintenance model"""
    
    # Sort by device and timestamp
    df = df.sort_values(['device_id', 'timestamp'])
    
    # Create rolling window features
    features = []
    
    for device in df['device_id'].unique():
        device_data = df[df['device_id'] == device].copy()
        
        # Rolling statistics for vibration
        device_data['vibration_mean_24h'] = device_data['vibration'].rolling(window=24*60).mean()
        device_data['vibration_std_24h'] = device_data['vibration'].rolling(window=24*60).std()
        device_data['vibration_max_24h'] = device_data['vibration'].rolling(window=24*60).max()
        
        # Rolling statistics for temperature
        device_data['temperature_mean_24h'] = device_data['temperature'].rolling(window=24*60).mean()
        device_data['temperature_std_24h'] = device_data['temperature'].rolling(window=24*60).std()
        
        # Trend features
        device_data['vibration_trend'] = device_data['vibration'].rolling(window=60).apply(
            lambda x: np.polyfit(range(len(x)), x, 1)[0] if len(x) > 1 else 0
        )
        
        # Anomaly features (z-score)
        device_data['vibration_zscore'] = (
            device_data['vibration'] - device_data['vibration_mean_24h']
        ) / device_data['vibration_std_24h']
        
        # Operating hours since last maintenance
        maintenance_events = device_data[device_data['event_type'] == 'maintenance'].index
        device_data['hours_since_maintenance'] = 0
        
        for i, event_time in enumerate(maintenance_events):
            if i == 0:
                device_data.loc[:event_time, 'hours_since_maintenance'] = range(len(device_data.loc[:event_time]))
            else:
                prev_event = maintenance_events[i-1]
                device_data.loc[prev_event:event_time, 'hours_since_maintenance'] = range(len(device_data.loc[prev_event:event_time]))
        
        features.append(device_data)
    
    return pd.concat(features)

# Create features and target variable
df_features = create_features(df)

# Define target: failure within next 7 days
df_features['failure_7d'] = df_features.groupby('device_id')['failure'].shift(-7*24).fillna(0)

# Select features for training
feature_columns = [
    'vibration', 'temperature', 'pressure', 'humidity',
    'vibration_mean_24h', 'vibration_std_24h', 'vibration_max_24h',
    'temperature_mean_24h', 'temperature_std_24h',
    'vibration_trend', 'vibration_zscore',
    'hours_since_maintenance', 'device_age_days'
]

# Prepare training data
X = df_features[feature_columns].dropna()
y = df_features.loc[X.index, 'failure_7d']

# Split data
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42, stratify=y)

# Scale features
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train model
mlflow.start_run()

# Log parameters
mlflow.log_param("model_type", "RandomForest")
mlflow.log_param("n_estimators", 100)
mlflow.log_param("test_size", 0.2)

# Train Random Forest model
rf_model = RandomForestClassifier(
    n_estimators=100,
    random_state=42,
    class_weight='balanced'
)

rf_model.fit(X_train_scaled, y_train)

# Make predictions
y_pred = rf_model.predict(X_test_scaled)
y_pred_proba = rf_model.predict_proba(X_test_scaled)[:, 1]

# Evaluate model
from sklearn.metrics import accuracy_score, precision_score, recall_score, f1_score, roc_auc_score

accuracy = accuracy_score(y_test, y_pred)
precision = precision_score(y_test, y_pred)
recall = recall_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred)
auc = roc_auc_score(y_test, y_pred_proba)

# Log metrics
mlflow.log_metric("accuracy", accuracy)
mlflow.log_metric("precision", precision)
mlflow.log_metric("recall", recall)
mlflow.log_metric("f1_score", f1)
mlflow.log_metric("auc", auc)

print(f"Model Performance:")
print(f"Accuracy: {accuracy:.3f}")
print(f"Precision: {precision:.3f}")
print(f"Recall: {recall:.3f}")
print(f"F1-Score: {f1:.3f}")
print(f"AUC: {auc:.3f}")

# Feature importance
feature_importance = pd.DataFrame({
    'feature': feature_columns,
    'importance': rf_model.feature_importances_
}).sort_values('importance', ascending=False)

print("\nFeature Importance:")
print(feature_importance.head(10))

# Register model
mlflow.sklearn.log_model(rf_model, "predictive_maintenance_model")
mlflow.sklearn.log_model(scaler, "feature_scaler")

# Deploy model for real-time scoring
model_name = "predictive-maintenance-model"
registered_model = mlflow.register_model(
    f"runs:/{mlflow.active_run().info.run_id}/predictive_maintenance_model",
    model_name
)

mlflow.end_run()

print(f"Model registered with name: {model_name}")
```

### Real-time ML Inference at Edge
```python
# IoT Edge module for real-time ML inference
import json
import asyncio
import logging
import joblib
import numpy as np
import pandas as pd
from datetime import datetime, timedelta
from azure.iot.device.aio import ModuleClient
from azure.iot.device import Message

# Configure logging
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

class PredictiveMaintenanceModule:
    def __init__(self):
        self.model = None
        self.scaler = None
        self.feature_buffer = {}
        self.prediction_threshold = 0.7
        
    async def init(self):
        """Initialize the module"""
        try:
            # Create module client
            self.module_client = ModuleClient.create_from_edge_environment()
            await self.module_client.connect()
            
            # Load ML model and scaler
            self.model = joblib.load('/app/models/predictive_maintenance_model.pkl')
            self.scaler = joblib.load('/app/models/feature_scaler.pkl')
            
            # Set up message handlers
            await self.module_client.set_input_message_handler("input1", self.message_handler)
            
            logger.info("Predictive Maintenance module initialized successfully")
            
        except Exception as e:
            logger.error(f"Failed to initialize module: {e}")
            raise
    
    async def message_handler(self, message):
        """Handle incoming telemetry messages"""
        try:
            # Parse message
            message_data = json.loads(message.data.decode('utf-8'))
            device_id = message_data.get('deviceId')
            
            if not device_id:
                logger.warning("Message missing deviceId")
                return
            
            # Update feature buffer
            self.update_feature_buffer(device_id, message_data)
            
            # Check if we have enough data for prediction
            if self.can_make_prediction(device_id):
                # Extract features
                features = self.extract_features(device_id)
                
                # Make prediction
                prediction_proba = await self.predict_failure(features)
                
                # Check if prediction exceeds threshold
                if prediction_proba > self.prediction_threshold:
                    await self.send_maintenance_alert(device_id, prediction_proba, features)
                
                # Send prediction data upstream
                await self.send_prediction_result(device_id, prediction_proba, features)
            
        except Exception as e:
            logger.error(f"Error processing message: {e}")
    
    def update_feature_buffer(self, device_id, message_data):
        """Update rolling feature buffer for device"""
        if device_id not in self.feature_buffer:
            self.feature_buffer[device_id] = []
        
        # Add current reading
        reading = {
            'timestamp': datetime.fromisoformat(message_data['timestamp'].replace('Z', '+00:00')),
            'vibration': message_data.get('vibration', 0),
            'temperature': message_data.get('temperature', 0),
            'pressure': message_data.get('pressure', 0),
            'humidity': message_data.get('humidity', 0)
        }
        
        self.feature_buffer[device_id].append(reading)
        
        # Keep only last 24 hours of data
        cutoff_time = datetime.now() - timedelta(hours=24)
        self.feature_buffer[device_id] = [
            r for r in self.feature_buffer[device_id] 
            if r['timestamp'] > cutoff_time
        ]
    
    def can_make_prediction(self, device_id):
        """Check if we have enough data for reliable prediction"""
        return (device_id in self.feature_buffer and 
                len(self.feature_buffer[device_id]) >= 60)  # At least 1 hour of data
    
    def extract_features(self, device_id):
        """Extract features from buffered data"""
        readings = self.feature_buffer[device_id]
        df = pd.DataFrame(readings)
        
        # Calculate rolling statistics
        features = {
            'vibration': df['vibration'].iloc[-1],
            'temperature': df['temperature'].iloc[-1],
            'pressure': df['pressure'].iloc[-1],
            'humidity': df['humidity'].iloc[-1],
            'vibration_mean_24h': df['vibration'].mean(),
            'vibration_std_24h': df['vibration'].std(),
            'vibration_max_24h': df['vibration'].max(),
            'temperature_mean_24h': df['temperature'].mean(),
            'temperature_std_24h': df['temperature'].std(),
            'vibration_trend': np.polyfit(range(len(df)), df['vibration'], 1)[0],
            'vibration_zscore': (df['vibration'].iloc[-1] - df['vibration'].mean()) / df['vibration'].std(),
            'hours_since_maintenance': 48,  # Placeholder - would come from device twin
            'device_age_days': 365  # Placeholder - would come from device metadata
        }
        
        return np.array([[features[col] for col in [
            'vibration', 'temperature', 'pressure', 'humidity',
            'vibration_mean_24h', 'vibration_std_24h', 'vibration_max_24h',
            'temperature_mean_24h', 'temperature_std_24h',
            'vibration_trend', 'vibration_zscore',
            'hours_since_maintenance', 'device_age_days'
        ]]])
    
    async def predict_failure(self, features):
        """Make failure prediction"""
        try:
            # Scale features
            features_scaled = self.scaler.transform(features)
            
            # Get prediction probability
            prediction_proba = self.model.predict_proba(features_scaled)[0][1]
            
            return float(prediction_proba)
            
        except Exception as e:
            logger.error(f"Error making prediction: {e}")
            return 0.0
    
    async def send_maintenance_alert(self, device_id, probability, features):
        """Send maintenance alert"""
        alert_data = {
            'deviceId': device_id,
            'alertType': 'predictive_maintenance',
            'probability': probability,
            'timestamp': datetime.utcnow().isoformat(),
            'severity': 'high' if probability > 0.9 else 'medium',
            'features': features.tolist()[0]
        }
        
        message = Message(json.dumps(alert_data))
        message.custom_properties["alertType"] = "predictive_maintenance"
        message.custom_properties["severity"] = alert_data['severity']
        
        await self.module_client.send_message_to_output(message, "alertOutput")
        logger.info(f"Maintenance alert sent for device {device_id} with probability {probability:.3f}")
    
    async def send_prediction_result(self, device_id, probability, features):
        """Send prediction result upstream"""
        result_data = {
            'deviceId': device_id,
            'predictionType': 'maintenance',
            'probability': probability,
            'timestamp': datetime.utcnow().isoformat(),
            'modelVersion': '1.0'
        }
        
        message = Message(json.dumps(result_data))
        message.custom_properties["messageType"] = "prediction"
        
        await self.module_client.send_message_to_output(message, "predictionOutput")

async def main():
    """Main function"""
    module = PredictiveMaintenanceModule()
    await module.init()
    
    # Keep the module running
    try:
        while True:
            await asyncio.sleep(60)  # Check every minute
    except KeyboardInterrupt:
        logger.info("Module stopped")

if __name__ == "__main__":
    asyncio.run(main())
```

## Digital Twins Integration

### Digital Twin Model Definition
```json
{
  "@context": "dtmi:dtdl:context;2",
  "@id": "dtmi:com:example:TemperatureSensor;1",
  "@type": "Interface",
  "displayName": "Temperature Sensor",
  "description": "A temperature sensor interface",
  "contents": [
    {
      "@type": "Telemetry",
      "name": "temperature",
      "displayName": "Temperature",
      "description": "Temperature reading in Celsius",
      "schema": "double",
      "unit": "degreeCelsius"
    },
    {
      "@type": "Telemetry",
      "name": "humidity",
      "displayName": "Humidity",
      "description": "Humidity reading as percentage",
      "schema": "double",
      "unit": "percent"
    },
    {
      "@type": "Property",
      "name": "location",
      "displayName": "Location",
      "description": "Physical location of the sensor",
      "schema": {
        "@type": "Object",
        "fields": [
          {
            "name": "latitude",
            "schema": "double"
          },
          {
            "name": "longitude", 
            "schema": "double"
          },
          {
            "name": "altitude",
            "schema": "double"
          }
        ]
      }
    },
    {
      "@type": "Property",
      "name": "calibrationDate",
      "displayName": "Calibration Date",
      "description": "Last calibration date",
      "schema": "dateTime"
    },
    {
      "@type": "Command",
      "name": "calibrate",
      "displayName": "Calibrate Sensor",
      "description": "Calibrate the temperature sensor",
      "request": {
        "name": "calibrationData",
        "displayName": "Calibration Data",
        "schema": {
          "@type": "Object",
          "fields": [
            {
              "name": "referenceTemperature",
              "schema": "double"
            },
            {
              "name": "offset",
              "schema": "double"
            }
          ]
        }
      },
      "response": {
        "name": "calibrationResult",
        "displayName": "Calibration Result",
        "schema": {
          "@type": "Object",
          "fields": [
            {
              "name": "success",
              "schema": "boolean"
            },
            {
              "name": "message",
              "schema": "string"
            }
          ]
        }
      }
    }
  ]
}
```

### Digital Twin Management Service
```csharp
// Digital Twin management service
public class DigitalTwinService
{
    private readonly DigitalTwinsClient _digitalTwinsClient;
    private readonly ILogger<DigitalTwinService> _logger;
    private readonly string _temperatureSensorModelId = "dtmi:com:example:TemperatureSensor;1";

    public DigitalTwinService(DigitalTwinsClient digitalTwinsClient, ILogger<DigitalTwinService> logger)
    {
        _digitalTwinsClient = digitalTwinsClient;
        _logger = logger;
    }

    public async Task CreateOrUpdateTwinAsync(string twinId, object twinData)
    {
        try
        {
            var twinJson = JsonSerializer.Serialize(twinData);
            await _digitalTwinsClient.CreateOrReplaceDigitalTwinAsync(twinId, twinJson);
            _logger.LogInformation($"Digital twin {twinId} created/updated successfully");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to create/update digital twin {twinId}");
            throw;
        }
    }

    public async Task UpdateTwinPropertyAsync(string twinId, string propertyPath, object value)
    {
        try
        {
            var updateDoc = new JsonPatchDocument();
            updateDoc.AppendReplace(propertyPath, value);

            await _digitalTwinsClient.UpdateDigitalTwinAsync(twinId, updateDoc.ToString());
            _logger.LogInformation($"Updated property {propertyPath} for twin {twinId}");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to update property {propertyPath} for twin {twinId}");
            throw;
        }
    }

    public async Task PublishTelemetryAsync(string twinId, object telemetryData)
    {
        try
        {
            var telemetryJson = JsonSerializer.Serialize(telemetryData);
            await _digitalTwinsClient.PublishTelemetryAsync(twinId, Guid.NewGuid().ToString(), telemetryJson);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to publish telemetry for twin {twinId}");
            throw;
        }
    }

    public async Task<BasicDigitalTwin> GetTwinAsync(string twinId)
    {
        try
        {
            var response = await _digitalTwinsClient.GetDigitalTwinAsync<BasicDigitalTwin>(twinId);
            return response.Value;
        }
        catch (RequestFailedException ex) when (ex.Status == 404)
        {
            _logger.LogWarning($"Digital twin {twinId} not found");
            return null;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to get digital twin {twinId}");
            throw;
        }
    }

    public async Task<List<BasicDigitalTwin>> QueryTwinsAsync(string query)
    {
        try
        {
            var twins = new List<BasicDigitalTwin>();
            
            await foreach (var twin in _digitalTwinsClient.QueryAsync<BasicDigitalTwin>(query))
            {
                twins.Add(twin);
            }
            
            return twins;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to execute query: {query}");
            throw;
        }
    }

    // Create building structure with relationships
    public async Task CreateBuildingStructureAsync()
    {
        // Create building twin
        var building = new BasicDigitalTwin
        {
            Id = "building-001",
            Metadata = { ModelId = "dtmi:com:example:Building;1" },
            Contents =
            {
                { "name", "Manufacturing Plant A" },
                { "address", "123 Industrial Blvd" },
                { "totalArea", 50000.0 }
            }
        };

        await CreateOrUpdateTwinAsync(building.Id, building);

        // Create floor twins
        for (int floor = 1; floor <= 3; floor++)
        {
            var floorTwin = new BasicDigitalTwin
            {
                Id = $"floor-{floor:D3}",
                Metadata = { ModelId = "dtmi:com:example:Floor;1" },
                Contents =
                {
                    { "floorNumber", floor },
                    { "area", 16000.0 }
                }
            };

            await CreateOrUpdateTwinAsync(floorTwin.Id, floorTwin);

            // Create relationship between building and floor
            var relationship = new BasicRelationship
            {
                Id = $"building-floor-{floor}",
                SourceId = building.Id,
                TargetId = floorTwin.Id,
                Name = "contains"
            };

            await _digitalTwinsClient.CreateOrReplaceRelationshipAsync(
                building.Id, 
                relationship.Id, 
                relationship);

            // Create room twins for each floor
            for (int room = 1; room <= 10; room++)
            {
                var roomTwin = new BasicDigitalTwin
                {
                    Id = $"room-{floor:D2}-{room:D2}",
                    Metadata = { ModelId = "dtmi:com:example:Room;1" },
                    Contents =
                    {
                        { "roomNumber", $"{floor}{room:D2}" },
                        { "area", 400.0 },
                        { "temperature", 22.0 },
                        { "occupancy", 0 }
                    }
                };

                await CreateOrUpdateTwinAsync(roomTwin.Id, roomTwin);

                // Create relationship between floor and room
                var roomRelationship = new BasicRelationship
                {
                    Id = $"floor-room-{floor}-{room}",
                    SourceId = floorTwin.Id,
                    TargetId = roomTwin.Id,
                    Name = "contains"
                };

                await _digitalTwinsClient.CreateOrReplaceRelationshipAsync(
                    floorTwin.Id,
                    roomRelationship.Id,
                    roomRelationship);
            }
        }

        _logger.LogInformation("Building structure created successfully");
    }
}
```

## Security and Device Management

### IoT Device Security Configuration
```yaml
# IoT security configuration
DeviceAuthentication:
  Method: "X.509 Certificate"
  CertificateAuthority: "Company Root CA"
  CertificateRotation: "90 days"
  
DeviceProvisioning:
  Service: "Azure IoT Hub Device Provisioning Service"
  GroupEnrollment: true
  AttestationMechanism: "X.509 Certificate"
  AutoProvisioning: true

NetworkSecurity:
  TLS: "1.2 minimum"
  CipherSuites: "ECDHE-RSA-AES256-GCM-SHA384"
  CertificatePinning: true
  
EdgeSecurity:
  ModuleSigning: "Required"
  SecureStorage: "Hardware Security Module"
  EdgeCA: "Self-signed with rotation"
  
DeviceManagement:
  FirmwareUpdate: "Automatic with rollback"
  ConfigurationUpdate: "Device Twin desired properties"
  RemoteMonitoring: "Azure IoT Central"
  DeviceHealth: "Built-in diagnostics"
```

### Device Security Implementation
```csharp
// Secure IoT device implementation
public class SecureIoTDevice
{
    private DeviceClient _deviceClient;
    private X509Certificate2 _deviceCertificate;
    private readonly string _deviceId;
    private readonly ILogger<SecureIoTDevice> _logger;

    public SecureIoTDevice(string deviceId, ILogger<SecureIoTDevice> logger)
    {
        _deviceId = deviceId;
        _logger = logger;
    }

    public async Task InitializeAsync()
    {
        try
        {
            // Load device certificate from secure storage
            _deviceCertificate = LoadDeviceCertificate();
            
            // Create authentication object
            var auth = new DeviceAuthenticationWithX509Certificate(_deviceId, _deviceCertificate);
            
            // Create device client with TLS 1.2
            _deviceClient = DeviceClient.Create(
                "industrial-iot-hub.azure-devices.net",
                auth,
                TransportType.Mqtt_Tcp_Only);

            // Set connection status callback
            _deviceClient.SetConnectionStatusChangesHandler(OnConnectionStatusChange);

            // Set up desired property callback
            await _deviceClient.SetDesiredPropertyUpdateCallbackAsync(OnDesiredPropertyChanged, null);

            // Set up direct method handlers
            await _deviceClient.SetMethodHandlerAsync("Reboot", HandleRebootCommand, null);
            await _deviceClient.SetMethodHandlerAsync("UpdateFirmware", HandleFirmwareUpdate, null);
            await _deviceClient.SetMethodHandlerAsync("GetDiagnostics", HandleGetDiagnostics, null);

            _logger.LogInformation($"Device {_deviceId} initialized securely");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to initialize device {_deviceId}");
            throw;
        }
    }

    private X509Certificate2 LoadDeviceCertificate()
    {
        // In production, load from Hardware Security Module (HSM)
        // or secure certificate store
        var certificateStore = new X509Store(StoreName.My, StoreLocation.CurrentUser);
        certificateStore.Open(OpenFlags.ReadOnly);
        
        try
        {
            var certificates = certificateStore.Certificates.Find(
                X509FindType.FindBySubjectName, 
                _deviceId, 
                false);

            if (certificates.Count == 0)
            {
                throw new InvalidOperationException($"Certificate not found for device {_deviceId}");
            }

            var certificate = certificates[0];
            
            // Verify certificate validity
            if (certificate.NotAfter < DateTime.Now)
            {
                throw new InvalidOperationException($"Certificate expired for device {_deviceId}");
            }

            return certificate;
        }
        finally
        {
            certificateStore.Close();
        }
    }

    public async Task SendTelemetryAsync(object telemetryData)
    {
        try
        {
            // Add security metadata
            var securePayload = new
            {
                deviceId = _deviceId,
                timestamp = DateTime.UtcNow,
                data = telemetryData,
                security = new
                {
                    certificateThumbprint = _deviceCertificate.Thumbprint,
                    signatureAlgorithm = "SHA256withRSA"
                }
            };

            // Sign the payload
            var signature = SignPayload(JsonSerializer.Serialize(securePayload));
            
            var message = new Message(Encoding.UTF8.GetBytes(JsonSerializer.Serialize(securePayload)));
            message.Properties.Add("signature", signature);
            message.Properties.Add("certificateThumbprint", _deviceCertificate.Thumbprint);

            await _deviceClient.SendEventAsync(message);
            _logger.LogInformation($"Secure telemetry sent from device {_deviceId}");
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to send telemetry from device {_deviceId}");
            throw;
        }
    }

    private string SignPayload(string payload)
    {
        using (var rsa = _deviceCertificate.GetRSAPrivateKey())
        {
            var data = Encoding.UTF8.GetBytes(payload);
            var signature = rsa.SignData(data, HashAlgorithmName.SHA256, RSASignaturePadding.Pkcs1);
            return Convert.ToBase64String(signature);
        }
    }

    private Task<MethodResponse> HandleRebootCommand(MethodRequest methodRequest, object userContext)
    {
        _logger.LogInformation($"Reboot command received for device {_deviceId}");
        
        try
        {
            // Implement secure reboot procedure
            var response = new
            {
                status = "accepted",
                message = "Device reboot initiated",
                timestamp = DateTime.UtcNow
            };

            return Task.FromResult(new MethodResponse(
                Encoding.UTF8.GetBytes(JsonSerializer.Serialize(response)), 200));
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, $"Failed to handle reboot command for device {_deviceId}");
            
            var errorResponse = new
            {
                status = "error",
                message = ex.Message,
                timestamp = DateTime.UtcNow
            };

            return Task.FromResult(new MethodResponse(
                Encoding.UTF8.GetBytes(JsonSerializer.Serialize(errorResponse)), 500));
        }
    }

    private void OnConnectionStatusChange(ConnectionStatus status, ConnectionStatusChangeReason reason)
    {
        _logger.LogInformation($"Device {_deviceId} connection status: {status}, Reason: {reason}");
        
        if (status == ConnectionStatus.Disconnected)
        {
            // Implement exponential backoff retry logic
            _ = Task.Run(async () =>
            {
                await Task.Delay(TimeSpan.FromSeconds(30));
                try
                {
                    await _deviceClient.OpenAsync();
                    _logger.LogInformation($"Device {_deviceId} reconnected successfully");
                }
                catch (Exception ex)
                {
                    _logger.LogError(ex, $"Failed to reconnect device {_deviceId}");
                }
            });
        }
    }
}
```

## Monitoring and Operations

### Comprehensive Monitoring Setup
```json
{
  "monitoring": {
    "azureMonitor": {
      "logAnalyticsWorkspace": "iot-platform-logs",
      "applicationInsights": "iot-platform-ai",
      "alerts": [
        {
          "name": "High Device Message Volume",
          "condition": "avg(messageCount) > 10000",
          "window": "5m",
          "severity": "Warning",
          "actions": ["email", "webhook"]
        },
        {
          "name": "Device Connection Failures",
          "condition": "sum(connectionErrors) > 50",
          "window": "1m",
          "severity": "Critical",
          "actions": ["email", "sms", "webhook"]
        },
        {
          "name": "Stream Analytics Processing Lag",
          "condition": "avg(processingLag) > 300",
          "window": "5m",
          "severity": "Warning",
          "actions": ["email"]
        }
      ]
    },
    "customMetrics": [
      {
        "name": "device_health_score",
        "description": "Overall health score of IoT devices",
        "dimensions": ["deviceType", "location", "model"]
      },
      {
        "name": "prediction_accuracy",
        "description": "ML model prediction accuracy",
        "dimensions": ["modelName", "modelVersion"]
      },
      {
        "name": "maintenance_alerts",
        "description": "Number of predictive maintenance alerts",
        "dimensions": ["severity", "deviceType"]
      }
    ],
    "dashboards": [
      {
        "name": "IoT Platform Overview",
        "widgets": [
          "Device Count by Status",
          "Message Volume Over Time",
          "Error Rate Trends",
          "Geographic Distribution",
          "Predictive Maintenance Alerts"
        ]
      },
      {
        "name": "Operational Metrics",
        "widgets": [
          "Processing Latency",
          "Storage Utilization",
          "Cost Analysis",
          "Performance Trends"
        ]
      }
    ]
  }
}
```

## Estimated Monthly Cost (IoT Platform)

| Service | Configuration | Monthly Cost |
|---------|--------------|-------------|
| IoT Hub | S2 (10 units) | $500 |
| Event Hubs | Standard (20 TUs) | $500 |
| Stream Analytics | 10 SUs | $900 |
| Cosmos DB | 2000 RU/s multi-region | $700 |
| Data Lake Storage Gen2 | 50 TB with analytics | $1,150 |
| Azure Functions | 10M executions | $200 |
| Time Series Insights | S2 environment | $3,000 |
| Machine Learning | Standard compute | $800 |
| Digital Twins | 10K operations/month | $100 |
| Power BI Premium | P1 | $5,000 |
| SignalR Service | Standard tier | $50 |
| Azure Monitor | 50 GB logs | $1,150 |
| Application Insights | 10 GB data | $230 |
| Key Vault | Premium | $3 |
| **Total** | | **~$13,283** |

*Costs are estimates for a medium-scale IoT deployment with 10,000 devices sending data every minute*

## Implementation Roadmap

### Phase 1: Infrastructure Foundation (Weeks 1-4)
- Set up Azure IoT Hub and device provisioning
- Configure basic connectivity and security
- Implement device management capabilities
- Set up monitoring and logging

### Phase 2: Data Processing Pipeline (Weeks 5-8)
- Deploy Stream Analytics for real-time processing
- Set up data storage (Cosmos DB, Data Lake)
- Implement Azure Functions for event processing
- Create basic dashboards and alerts

### Phase 3: Edge Computing (Weeks 9-12)
- Deploy IoT Edge devices
- Implement edge modules for local processing
- Set up offline capabilities
- Test edge-to-cloud synchronization

### Phase 4: AI/ML Integration (Weeks 13-16)
- Develop predictive maintenance models
- Deploy ML models to edge devices
- Set up Time Series Insights
- Implement anomaly detection

### Phase 5: Digital Twins (Weeks 17-20)
- Create digital twin models
- Implement twin management services
- Build 3D visualizations
- Integrate with business applications

### Phase 6: Production Optimization (Weeks 21-24)
- Performance tuning and optimization
- Security hardening
- Cost optimization
- Documentation and training
- Go-live preparation