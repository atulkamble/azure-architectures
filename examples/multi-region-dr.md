# Multi-Region Disaster Recovery Architecture

## Overview
A comprehensive disaster recovery architecture spanning multiple Azure regions, designed to ensure business continuity with minimal downtime and data loss for mission-critical applications.

## Architecture Components

### Global Load Balancing
- **Azure Traffic Manager**
  - DNS-based traffic routing
  - Health monitoring
  - Automatic failover
  - Performance-based routing

- **Azure Front Door**
  - Global HTTP load balancer
  - Web Application Firewall
  - SSL acceleration
  - Intelligent routing

### Primary Region (East US 2)
- **Compute Services**
  - Azure App Service (Premium)
  - Azure Kubernetes Service
  - Azure Functions
  - Virtual Machines

- **Database Services**
  - Azure SQL Database (Business Critical)
  - Azure Cosmos DB (multi-region writes)
  - Azure Cache for Redis (Premium)

- **Storage Services**
  - Azure Storage (GRS/RA-GRS)
  - Azure Data Lake Storage Gen2
  - Azure Backup

### Secondary Region (West US 2)
- **Standby Resources**
  - App Service (scaled down)
  - AKS cluster (minimal nodes)
  - SQL Database (geo-replica)
  - Storage (read access)

### Tertiary Region (Central US)
- **Backup and Archive**
  - Long-term backup storage
  - Archive storage
  - Disaster recovery testing

## Architecture Diagram
```mermaid
graph TB
    subgraph "Global Services"
        DNS[Azure DNS]
        TM[Traffic Manager]
        FrontDoor[Azure Front Door]
        CDN[Azure CDN]
    end
    
    subgraph "Primary Region - East US 2"
        subgraph "Compute Primary"
            AppService1[App Service Premium]
            AKS1[AKS Cluster]
            Functions1[Azure Functions]
            VM1[Virtual Machines]
        end
        
        subgraph "Data Primary"
            SQL1[SQL Database Primary]
            Cosmos1[Cosmos DB Multi-Master]
            Redis1[Redis Premium]
            Storage1[Storage Account GRS]
        end
        
        subgraph "Monitoring Primary"
            Monitor1[Azure Monitor]
            AppInsights1[Application Insights]
            LogAnalytics1[Log Analytics]
        end
    end
    
    subgraph "Secondary Region - West US 2"
        subgraph "Compute Secondary"
            AppService2[App Service Standby]
            AKS2[AKS Standby]
            Functions2[Azure Functions]
            VM2[Virtual Machines]
        end
        
        subgraph "Data Secondary"
            SQL2[SQL Database Geo-Replica]
            Cosmos2[Cosmos DB Multi-Master]
            Redis2[Redis Geo-Replica]
            Storage2[Storage Account RA-GRS]
        end
        
        subgraph "Monitoring Secondary"
            Monitor2[Azure Monitor]
            AppInsights2[Application Insights]
        end
    end
    
    subgraph "Tertiary Region - Central US"
        Backup[Azure Backup Vault]
        Archive[Archive Storage]
        SiteRecovery[Azure Site Recovery]
    end
    
    Users[Users] --> DNS
    DNS --> TM
    TM --> FrontDoor
    FrontDoor --> AppService1
    FrontDoor --> AppService2
    
    SQL1 -.-> SQL2
    Storage1 -.-> Storage2
    Storage1 -.-> Archive
    VM1 -.-> SiteRecovery
    SiteRecovery -.-> VM2
    
    AppService1 --> SQL1
    AppService1 --> Cosmos1
    AppService1 --> Redis1
    AppService1 --> Storage1
    
    AppService2 --> SQL2
    AppService2 --> Cosmos2
    AppService2 --> Redis2
    AppService2 --> Storage2
```

## Disaster Recovery Strategy

### Recovery Objectives
- **Recovery Time Objective (RTO)**: 15 minutes (automated failover)
- **Recovery Point Objective (RPO)**: 5 minutes (continuous replication)
- **Service Level Agreement**: 99.95% availability

### Failover Scenarios
```yaml
Scenarios:
  - Name: "Regional Outage"
    Trigger: "Primary region unavailable"
    Action: "Automatic traffic routing to secondary region"
    RTO: "15 minutes"
    RPO: "5 minutes"
    
  - Name: "Database Failure"
    Trigger: "Primary database unavailable"
    Action: "Failover to geo-replica"
    RTO: "5 minutes"
    RPO: "1 minute"
    
  - Name: "Application Failure"
    Trigger: "App Service health check failure"
    Action: "Route traffic to healthy instances"
    RTO: "2 minutes"
    RPO: "0 minutes"
    
  - Name: "Complete Data Center Loss"
    Trigger: "Extended regional outage"
    Action: "Full DR site activation"
    RTO: "4 hours"
    RPO: "15 minutes"
```

## Traffic Management Configuration

### Azure Traffic Manager Setup
```json
{
  "trafficManagerProfile": {
    "name": "company-app-tm",
    "routingMethod": "Priority",
    "dnsConfig": {
      "relativeName": "company-app",
      "ttl": 60
    },
    "monitorConfig": {
      "protocol": "HTTPS",
      "port": 443,
      "path": "/health",
      "intervalInSeconds": 30,
      "timeoutInSeconds": 10,
      "toleratedNumberOfFailures": 3
    },
    "endpoints": [
      {
        "name": "primary-endpoint",
        "type": "azureEndpoints",
        "targetResourceId": "/subscriptions/{id}/resourceGroups/rg-primary/providers/Microsoft.Web/sites/app-primary",
        "priority": 1,
        "weight": 100,
        "endpointStatus": "Enabled"
      },
      {
        "name": "secondary-endpoint", 
        "type": "azureEndpoints",
        "targetResourceId": "/subscriptions/{id}/resourceGroups/rg-secondary/providers/Microsoft.Web/sites/app-secondary",
        "priority": 2,
        "weight": 100,
        "endpointStatus": "Enabled"
      }
    ]
  }
}
```

### Azure Front Door Configuration
```json
{
  "frontDoorProfile": {
    "name": "company-app-fd",
    "originGroups": [
      {
        "name": "primary-origin-group",
        "origins": [
          {
            "name": "primary-origin",
            "hostName": "app-primary.azurewebsites.net",
            "priority": 1,
            "weight": 100,
            "enabled": true
          }
        ],
        "healthProbeSettings": {
          "probePath": "/api/health",
          "probeProtocol": "Https",
          "probeIntervalInSeconds": 30
        },
        "loadBalancingSettings": {
          "sampleSize": 4,
          "successfulSamplesRequired": 2,
          "additionalLatencyMilliseconds": 50
        }
      },
      {
        "name": "secondary-origin-group",
        "origins": [
          {
            "name": "secondary-origin",
            "hostName": "app-secondary.azurewebsites.net",
            "priority": 2,
            "weight": 100,
            "enabled": true
          }
        ]
      }
    ],
    "routingRules": [
      {
        "name": "default-routing-rule",
        "frontendEndpoints": ["company-app.azurefd.net"],
        "acceptedProtocols": ["Http", "Https"],
        "patternsToMatch": ["/*"],
        "forwardingProtocol": "HttpsOnly",
        "backendPool": "primary-origin-group"
      }
    ]
  }
}
```

## Database Disaster Recovery

### SQL Database Geo-Replication
```sql
-- Create geo-replica in secondary region
ALTER DATABASE [ProductionDB]
ADD SECONDARY ON SERVER [sql-server-secondary]
WITH (ALLOW_CONNECTIONS = READ_ONLY);

-- Monitor replication lag
SELECT 
    ag.name as availability_group,
    r.replica_server_name,
    r.role_desc,
    rs.synchronization_state_desc,
    rs.synchronization_health_desc,
    rs.last_hardened_lsn,
    rs.last_redone_lsn,
    CASE 
        WHEN rs.last_hardened_lsn = rs.last_redone_lsn THEN 0
        ELSE DATEDIFF(ms, rs.last_redone_time, GETDATE())
    END as replication_lag_ms
FROM sys.availability_groups ag
JOIN sys.availability_replicas r ON ag.group_id = r.group_id
JOIN sys.dm_hadr_database_replica_states rs ON r.replica_id = rs.replica_id;

-- Failover to secondary (in case of disaster)
ALTER DATABASE [ProductionDB] FAILOVER;
```

### Cosmos DB Multi-Region Setup
```csharp
// Configure Cosmos DB client for multi-region
var cosmosClientBuilder = new CosmosClientBuilder(connectionString)
    .WithApplicationRegion(Regions.EastUS2)
    .WithApplicationPreferredRegions(new List<string> 
    { 
        Regions.EastUS2, 
        Regions.WestUS2, 
        Regions.CentralUS 
    })
    .WithConsistencyLevel(ConsistencyLevel.Session);

var cosmosClient = cosmosClientBuilder.Build();

// Configure automatic failover
var account = await cosmosClient.ReadAccountAsync();
var failoverPolicy = new List<AccountRegion>
{
    new AccountRegion { LocationName = "East US 2", FailoverPriority = 0 },
    new AccountRegion { LocationName = "West US 2", FailoverPriority = 1 },
    new AccountRegion { LocationName = "Central US", FailoverPriority = 2 }
};

// Monitor Cosmos DB availability
public async Task<bool> CheckCosmosAvailability()
{
    try
    {
        var response = await cosmosClient.ReadAccountAsync();
        return response.StatusCode == HttpStatusCode.OK;
    }
    catch (Exception ex)
    {
        logger.LogError($"Cosmos DB availability check failed: {ex.Message}");
        return false;
    }
}
```

## Application-Level Disaster Recovery

### Health Check Implementation
```csharp
// Comprehensive health check endpoint
[ApiController]
[Route("api/[controller]")]
public class HealthController : ControllerBase
{
    private readonly ILogger<HealthController> _logger;
    private readonly IConfiguration _configuration;
    private readonly IServiceProvider _serviceProvider;

    public HealthController(
        ILogger<HealthController> logger, 
        IConfiguration configuration,
        IServiceProvider serviceProvider)
    {
        _logger = logger;
        _configuration = configuration;
        _serviceProvider = serviceProvider;
    }

    [HttpGet]
    public async Task<IActionResult> Get()
    {
        var healthChecks = new List<HealthCheckResult>();
        
        // Database connectivity check
        healthChecks.Add(await CheckDatabaseHealth());
        
        // Redis cache check
        healthChecks.Add(await CheckCacheHealth());
        
        // Storage account check
        healthChecks.Add(await CheckStorageHealth());
        
        // External dependencies check
        healthChecks.Add(await CheckExternalDependencies());
        
        var overallHealth = healthChecks.All(h => h.IsHealthy) ? "Healthy" : "Unhealthy";
        var statusCode = overallHealth == "Healthy" ? 200 : 503;
        
        var response = new
        {
            Status = overallHealth,
            Timestamp = DateTime.UtcNow,
            Region = _configuration["REGION"],
            Version = _configuration["APP_VERSION"],
            Checks = healthChecks.Select(h => new
            {
                Component = h.Component,
                Status = h.IsHealthy ? "Healthy" : "Unhealthy",
                ResponseTime = h.ResponseTime,
                Message = h.Message
            })
        };
        
        return StatusCode(statusCode, response);
    }
    
    private async Task<HealthCheckResult> CheckDatabaseHealth()
    {
        var stopwatch = Stopwatch.StartNew();
        try
        {
            using var scope = _serviceProvider.CreateScope();
            var context = scope.ServiceProvider.GetRequiredService<ApplicationDbContext>();
            await context.Database.ExecuteSqlRawAsync("SELECT 1");
            
            return new HealthCheckResult
            {
                Component = "Database",
                IsHealthy = true,
                ResponseTime = stopwatch.ElapsedMilliseconds,
                Message = "Database connection successful"
            };
        }
        catch (Exception ex)
        {
            return new HealthCheckResult
            {
                Component = "Database",
                IsHealthy = false,
                ResponseTime = stopwatch.ElapsedMilliseconds,
                Message = $"Database connection failed: {ex.Message}"
            };
        }
    }
}

public class HealthCheckResult
{
    public string Component { get; set; }
    public bool IsHealthy { get; set; }
    public long ResponseTime { get; set; }
    public string Message { get; set; }
}
```

### Circuit Breaker Pattern Implementation
```csharp
// Circuit breaker for external dependencies
public class CircuitBreakerService
{
    private readonly ILogger<CircuitBreakerService> _logger;
    private readonly CircuitBreakerPolicy _circuitBreaker;
    
    public CircuitBreakerService(ILogger<CircuitBreakerService> logger)
    {
        _logger = logger;
        _circuitBreaker = Policy
            .Handle<HttpRequestException>()
            .Or<TimeoutException>()
            .CircuitBreakerAsync(
                exceptionsAllowedBeforeBreaking: 5,
                durationOfBreak: TimeSpan.FromMinutes(1),
                onBreak: OnCircuitBreakerOpen,
                onReset: OnCircuitBreakerClose);
    }
    
    public async Task<T> ExecuteAsync<T>(Func<Task<T>> operation, T fallbackValue = default(T))
    {
        try
        {
            return await _circuitBreaker.ExecuteAsync(operation);
        }
        catch (CircuitBreakerOpenException)
        {
            _logger.LogWarning("Circuit breaker is open, returning fallback value");
            return fallbackValue;
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "Operation failed even with circuit breaker");
            return fallbackValue;
        }
    }
    
    private void OnCircuitBreakerOpen(Exception exception, TimeSpan timespan)
    {
        _logger.LogError(exception, "Circuit breaker opened for {Duration}ms", timespan.TotalMilliseconds);
    }
    
    private void OnCircuitBreakerClose()
    {
        _logger.LogInformation("Circuit breaker closed - service recovered");
    }
}
```

## Infrastructure as Code for DR

### ARM Template for Multi-Region Deployment
```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    "primaryRegion": {
      "type": "string",
      "defaultValue": "East US 2"
    },
    "secondaryRegion": {
      "type": "string",
      "defaultValue": "West US 2"
    },
    "appName": {
      "type": "string"
    }
  },
  "variables": {
    "primaryResourceGroupName": "[concat('rg-', parameters('appName'), '-primary')]",
    "secondaryResourceGroupName": "[concat('rg-', parameters('appName'), '-secondary')]",
    "trafficManagerProfileName": "[concat(parameters('appName'), '-tm')]"
  },
  "resources": [
    {
      "type": "Microsoft.Resources/deployments",
      "apiVersion": "2019-10-01",
      "name": "primaryRegionDeployment",
      "resourceGroup": "[variables('primaryResourceGroupName')]",
      "properties": {
        "mode": "Incremental",
        "templateLink": {
          "uri": "https://templates.company.com/primary-region-template.json"
        },
        "parameters": {
          "location": {
            "value": "[parameters('primaryRegion')]"
          },
          "appName": {
            "value": "[parameters('appName')]"
          },
          "tier": {
            "value": "Primary"
          }
        }
      }
    },
    {
      "type": "Microsoft.Resources/deployments", 
      "apiVersion": "2019-10-01",
      "name": "secondaryRegionDeployment",
      "resourceGroup": "[variables('secondaryResourceGroupName')]",
      "properties": {
        "mode": "Incremental",
        "templateLink": {
          "uri": "https://templates.company.com/secondary-region-template.json"
        },
        "parameters": {
          "location": {
            "value": "[parameters('secondaryRegion')]"
          },
          "appName": {
            "value": "[parameters('appName')]"
          },
          "tier": {
            "value": "Secondary"
          }
        }
      }
    },
    {
      "type": "Microsoft.Network/trafficManagerProfiles",
      "apiVersion": "2018-04-01",
      "name": "[variables('trafficManagerProfileName')]",
      "location": "global",
      "dependsOn": [
        "primaryRegionDeployment",
        "secondaryRegionDeployment"
      ],
      "properties": {
        "profileStatus": "Enabled",
        "trafficRoutingMethod": "Priority",
        "dnsConfig": {
          "relativeName": "[parameters('appName')]",
          "ttl": 60
        },
        "monitorConfig": {
          "protocol": "HTTPS",
          "port": 443,
          "path": "/api/health"
        }
      }
    }
  ]
}
```

### Bicep Template for DR Setup
```bicep
// Multi-region deployment with Bicep
param primaryRegion string = 'eastus2'
param secondaryRegion string = 'westus2'
param appName string
param environment string = 'prod'

// Primary region deployment
module primaryRegionModule 'modules/region.bicep' = {
  name: 'primary-region'
  scope: resourceGroup('rg-${appName}-primary-${environment}')
  params: {
    location: primaryRegion
    appName: appName
    environment: environment
    isPrimary: true
  }
}

// Secondary region deployment
module secondaryRegionModule 'modules/region.bicep' = {
  name: 'secondary-region'
  scope: resourceGroup('rg-${appName}-secondary-${environment}')
  params: {
    location: secondaryRegion
    appName: appName
    environment: environment
    isPrimary: false
  }
}

// Traffic Manager profile
resource trafficManager 'Microsoft.Network/trafficManagerProfiles@2022-04-01' = {
  name: '${appName}-tm-${environment}'
  location: 'global'
  properties: {
    profileStatus: 'Enabled'
    trafficRoutingMethod: 'Priority'
    dnsConfig: {
      relativeName: '${appName}-${environment}'
      ttl: 60
    }
    monitorConfig: {
      protocol: 'HTTPS'
      port: 443
      path: '/api/health'
      intervalInSeconds: 30
      timeoutInSeconds: 10
      toleratedNumberOfFailures: 3
    }
    endpoints: [
      {
        name: 'primary-endpoint'
        type: 'Microsoft.Network/trafficManagerProfiles/azureEndpoints'
        properties: {
          targetResourceId: primaryRegionModule.outputs.appServiceId
          priority: 1
          weight: 100
          endpointStatus: 'Enabled'
        }
      }
      {
        name: 'secondary-endpoint'
        type: 'Microsoft.Network/trafficManagerProfiles/azureEndpoints'
        properties: {
          targetResourceId: secondaryRegionModule.outputs.appServiceId
          priority: 2
          weight: 100
          endpointStatus: 'Enabled'
        }
      }
    ]
  }
}
```

## Monitoring and Alerting for DR

### Azure Monitor Configuration
```json
{
  "alertRules": [
    {
      "name": "Primary Region Down",
      "description": "Alert when primary region health checks fail",
      "condition": {
        "metricName": "AvailabilityResults/availabilityPercentage",
        "operator": "LessThan",
        "threshold": 95,
        "timeAggregation": "Average",
        "windowSize": "PT5M"
      },
      "actions": [
        {
          "actionType": "Email",
          "receivers": ["ops-team@company.com"],
          "subject": "CRITICAL: Primary region availability degraded"
        },
        {
          "actionType": "Webhook",
          "uri": "https://company.webhook.com/dr-alert",
          "payload": {
            "alertType": "RegionDown",
            "region": "EastUS2",
            "severity": "Critical"
          }
        }
      ]
    },
    {
      "name": "Database Failover",
      "description": "Alert when database failover occurs",
      "condition": {
        "resourceType": "Microsoft.Sql/servers/databases",
        "metricName": "connection_failed",
        "operator": "GreaterThan", 
        "threshold": 10,
        "windowSize": "PT1M"
      },
      "actions": [
        {
          "actionType": "SMS",
          "phoneNumbers": ["+1234567890"],
          "message": "Database failover initiated for ProductionDB"
        }
      ]
    }
  ]
}
```

### Custom Monitoring Dashboard
```json
{
  "dashboard": {
    "name": "Disaster Recovery Monitoring",
    "widgets": [
      {
        "type": "availability_map",
        "title": "Regional Availability",
        "regions": ["East US 2", "West US 2", "Central US"],
        "services": ["App Service", "SQL Database", "Storage"]
      },
      {
        "type": "metric_chart",
        "title": "Cross-Region Replication Lag",
        "metrics": [
          "SQL Database Replication Lag",
          "Storage Account Sync Status",
          "Cosmos DB Write Latency"
        ]
      },
      {
        "type": "log_analytics",
        "title": "Traffic Manager Routing",
        "query": "AzureDiagnostics | where Category == 'TrafficManagerProbeHealthStatusEvents' | summarize count() by ResultType, bin(TimeGenerated, 5m)"
      },
      {
        "type": "alert_summary",
        "title": "Active DR Alerts",
        "severityLevels": ["Critical", "Error", "Warning"]
      }
    ]
  }
}
```

## Automated Failover Scripts

### PowerShell Failover Automation
```powershell
# Automated failover script
param(
    [Parameter(Mandatory=$true)]
    [string]$SubscriptionId,
    
    [Parameter(Mandatory=$true)]
    [string]$ResourceGroup,
    
    [Parameter(Mandatory=$true)]
    [string]$AppName,
    
    [Parameter(Mandatory=$true)]
    [ValidateSet("Database", "Application", "Region")]
    [string]$FailoverType
)

# Connect to Azure
Connect-AzAccount
Set-AzContext -SubscriptionId $SubscriptionId

Write-Host "Starting $FailoverType failover for $AppName..." -ForegroundColor Yellow

switch ($FailoverType) {
    "Database" {
        # SQL Database failover
        $sqlServer = "sql-server-secondary"
        $databaseName = "ProductionDB"
        
        Write-Host "Initiating database failover..." -ForegroundColor Blue
        Invoke-AzSqlDatabaseFailover -ResourceGroupName $ResourceGroup -ServerName $sqlServer -DatabaseName $databaseName
        
        # Verify failover
        do {
            Start-Sleep -Seconds 30
            $status = Get-AzSqlDatabase -ResourceGroupName $ResourceGroup -ServerName $sqlServer -DatabaseName $databaseName
            Write-Host "Current database status: $($status.Status)" -ForegroundColor Green
        } while ($status.Status -ne "Online")
    }
    
    "Application" {
        # Traffic Manager endpoint priority change
        $trafficManagerProfile = "$AppName-tm"
        
        Write-Host "Updating Traffic Manager routing..." -ForegroundColor Blue
        
        # Disable primary endpoint
        Disable-AzTrafficManagerEndpoint -Name "primary-endpoint" -Type AzureEndpoints -ProfileName $trafficManagerProfile -ResourceGroupName $ResourceGroup -Force
        
        # Enable secondary endpoint with priority 1
        Enable-AzTrafficManagerEndpoint -Name "secondary-endpoint" -Type AzureEndpoints -ProfileName $trafficManagerProfile -ResourceGroupName $ResourceGroup
        Set-AzTrafficManagerEndpoint -Name "secondary-endpoint" -Type AzureEndpoints -ProfileName $trafficManagerProfile -ResourceGroupName $ResourceGroup -Priority 1
    }
    
    "Region" {
        # Full regional failover
        Write-Host "Initiating full regional failover..." -ForegroundColor Red
        
        # Scale up secondary app service
        $secondaryAppService = "$AppName-secondary"
        Set-AzAppServicePlan -ResourceGroupName "$ResourceGroup-secondary" -Name "$AppName-plan-secondary" -Tier "Premium" -NumberofWorkers 3 -WorkerSize "Medium"
        
        # Failover databases
        & $PSScriptRoot\Invoke-DatabaseFailover.ps1 -ResourceGroup $ResourceGroup -AppName $AppName
        
        # Update traffic routing
        & $PSScriptRoot\Update-TrafficRouting.ps1 -ResourceGroup $ResourceGroup -AppName $AppName -NewPrimaryRegion "WestUS2"
        
        # Send notifications
        Send-MailMessage -To "ops-team@company.com" -Subject "CRITICAL: Regional failover completed for $AppName" -Body "Regional failover has been completed. Secondary region is now primary." -SmtpServer "smtp.company.com"
    }
}

Write-Host "Failover completed successfully!" -ForegroundColor Green
```

### Azure Functions for Automated Response
```csharp
[FunctionName("AutomatedFailover")]
public static async Task<IActionResult> Run(
    [HttpTrigger(AuthorizationLevel.Function, "post", Route = null)] HttpRequest req,
    ILogger log)
{
    log.LogInformation("Automated failover function triggered");
    
    string requestBody = await new StreamReader(req.Body).ReadToEndAsync();
    var alertData = JsonSerializer.Deserialize<AlertData>(requestBody);
    
    // Determine failover type based on alert
    var failoverType = DetermineFailoverType(alertData);
    
    switch (failoverType)
    {
        case FailoverType.Database:
            await ExecuteDatabaseFailover(alertData.ResourceId, log);
            break;
            
        case FailoverType.Application:
            await ExecuteApplicationFailover(alertData.ResourceGroup, log);
            break;
            
        case FailoverType.Regional:
            await ExecuteRegionalFailover(alertData.Region, log);
            break;
    }
    
    // Send notification
    await SendNotification(failoverType, alertData, log);
    
    return new OkObjectResult($"Automated failover of type {failoverType} completed");
}

private static async Task ExecuteDatabaseFailover(string resourceId, ILogger log)
{
    log.LogInformation($"Executing database failover for {resourceId}");
    
    var credential = new DefaultAzureCredential();
    var sqlClient = new SqlManagementClient(credential, subscriptionId);
    
    // Extract resource details from resourceId
    var resourceDetails = ParseResourceId(resourceId);
    
    // Initiate failover
    await sqlClient.DatabaseReplicaLinks.FailoverAsync(
        resourceDetails.ResourceGroup,
        resourceDetails.ServerName, 
        resourceDetails.DatabaseName,
        resourceDetails.LinkId);
    
    log.LogInformation("Database failover initiated successfully");
}

private static async Task ExecuteApplicationFailover(string resourceGroup, ILogger log)
{
    log.LogInformation($"Executing application failover for resource group {resourceGroup}");
    
    var credential = new DefaultAzureCredential();
    var trafficManagerClient = new TrafficManagerManagementClient(credential, subscriptionId);
    
    // Update Traffic Manager endpoint priorities
    var profile = await trafficManagerClient.Profiles.GetAsync(resourceGroup, $"{appName}-tm");
    
    foreach (var endpoint in profile.Endpoints)
    {
        if (endpoint.Name == "primary-endpoint")
        {
            endpoint.Priority = 2;
            endpoint.EndpointStatus = "Disabled";
        }
        else if (endpoint.Name == "secondary-endpoint")
        {
            endpoint.Priority = 1;
            endpoint.EndpointStatus = "Enabled";
        }
        
        await trafficManagerClient.Endpoints.UpdateAsync(
            resourceGroup,
            profile.Name,
            endpoint.Type.Split('/').Last(),
            endpoint.Name,
            endpoint);
    }
    
    log.LogInformation("Application failover completed successfully");
}
```

## DR Testing and Validation

### Disaster Recovery Testing Plan
```yaml
DRTestingSchedule:
  - Type: "Database Failover Test"
    Frequency: "Monthly"
    Duration: "2 hours"
    Scope: "Database layer only"
    Rollback: "Automatic"
    
  - Type: "Application Failover Test"
    Frequency: "Quarterly"
    Duration: "4 hours"
    Scope: "Full application stack"
    Rollback: "Manual validation required"
    
  - Type: "Regional DR Test"
    Frequency: "Annually"
    Duration: "8 hours"
    Scope: "Complete infrastructure"
    Rollback: "Planned maintenance window"

TestScenarios:
  - Scenario: "Primary Database Unavailable"
    Steps:
      - Simulate database connection failure
      - Verify automatic failover to secondary
      - Test application functionality
      - Measure RTO and RPO
      - Execute rollback procedure
      
  - Scenario: "Regional Network Outage"
    Steps:
      - Block traffic to primary region
      - Verify Traffic Manager routing
      - Test end-to-end functionality
      - Monitor performance impact
      - Restore primary region traffic
```

### Automated DR Testing Script
```bash
#!/bin/bash
# DR testing automation script

DR_TEST_TYPE=$1
APP_NAME=$2
RESOURCE_GROUP=$3

echo "Starting DR test: $DR_TEST_TYPE for $APP_NAME"

# Pre-test health check
echo "Performing pre-test health check..."
BASELINE_HEALTH=$(curl -s -o /dev/null -w "%{http_code}" https://$APP_NAME.azurewebsites.net/api/health)

if [ $BASELINE_HEALTH -ne 200 ]; then
    echo "ERROR: Baseline health check failed. Aborting DR test."
    exit 1
fi

case $DR_TEST_TYPE in
    "database")
        echo "Testing database failover..."
        
        # Record start time
        START_TIME=$(date +%s)
        
        # Trigger database failover
        az sql db replica delete --name ProductionDB --resource-group $RESOURCE_GROUP --server sql-server-primary --partner-server sql-server-secondary
        
        # Wait for failover completion and test connectivity
        while true; do
            CURRENT_TIME=$(date +%s)
            ELAPSED=$((CURRENT_TIME - START_TIME))
            
            DB_STATUS=$(az sql db show --name ProductionDB --resource-group $RESOURCE_GROUP --server sql-server-secondary --query "status" -o tsv)
            
            if [ "$DB_STATUS" == "Online" ]; then
                echo "Database failover completed in ${ELAPSED} seconds"
                break
            fi
            
            if [ $ELAPSED -gt 300 ]; then
                echo "ERROR: Database failover timeout (>5 minutes)"
                exit 1
            fi
            
            sleep 10
        done
        ;;
        
    "application")
        echo "Testing application failover..."
        
        START_TIME=$(date +%s)
        
        # Disable primary Traffic Manager endpoint
        az network traffic-manager endpoint update --name primary-endpoint --profile-name $APP_NAME-tm --resource-group $RESOURCE_GROUP --type azureEndpoints --endpoint-status Disabled
        
        # Wait for DNS propagation
        sleep 60
        
        # Test application availability
        while true; do
            CURRENT_TIME=$(date +%s)
            ELAPSED=$((CURRENT_TIME - START_TIME))
            
            HEALTH_STATUS=$(curl -s -o /dev/null -w "%{http_code}" https://$APP_NAME.trafficmanager.net/api/health)
            
            if [ $HEALTH_STATUS -eq 200 ]; then
                echo "Application failover completed in ${ELAPSED} seconds"
                break
            fi
            
            if [ $ELAPSED -gt 900 ]; then
                echo "ERROR: Application failover timeout (>15 minutes)"
                exit 1
            fi
            
            sleep 30
        done
        ;;
        
    "regional")
        echo "Testing regional failover..."
        # Implementation for full regional DR test
        ;;
esac

# Post-test validation
echo "Performing post-test validation..."
POST_TEST_HEALTH=$(curl -s -o /dev/null -w "%{http_code}" https://$APP_NAME.trafficmanager.net/api/health)

if [ $POST_TEST_HEALTH -eq 200 ]; then
    echo "DR test completed successfully"
else
    echo "ERROR: Post-test validation failed"
    exit 1
fi

# Generate test report
echo "Generating DR test report..."
cat > dr-test-report-$(date +%Y%m%d-%H%M%S).json << EOF
{
    "testType": "$DR_TEST_TYPE",
    "appName": "$APP_NAME",
    "testDate": "$(date -u +%Y-%m-%dT%H:%M:%SZ)",
    "rtoAchieved": "${ELAPSED}",
    "baselineHealth": "$BASELINE_HEALTH",
    "postTestHealth": "$POST_TEST_HEALTH",
    "status": "PASSED"
}
EOF

echo "DR test report generated successfully"
```

## Security Considerations

### Cross-Region Security Configuration
```yaml
Security:
  NetworkSecurity:
    - VNet peering between regions
    - NSGs allowing cross-region communication
    - Private endpoints for all data services
    - ExpressRoute for hybrid connectivity
    
  Identity:
    - Azure AD global administrators
    - Cross-region service principal access
    - Managed identities for all resources
    - RBAC policies consistent across regions
    
  DataProtection:
    - Encryption at rest in all regions
    - Encryption in transit between regions
    - Key Vault geo-replication
    - Backup encryption with customer-managed keys
    
  Compliance:
    - Data residency requirements
    - Regulatory compliance validation
    - Audit logs replication
    - Compliance reporting across regions
```

## Estimated Monthly Cost (Multi-Region)

| Service | Primary Region | Secondary Region | Tertiary Region | Total Monthly Cost |
|---------|----------------|-------------------|-----------------|-------------------|
| App Service Premium | $292 | $146 (scaled down) | $0 | $438 |
| SQL Database Business Critical | $1,200 | $600 (geo-replica) | $0 | $1,800 |
| AKS Cluster | $450 | $150 (minimal nodes) | $0 | $600 |
| Storage GRS/RA-GRS | $150 | $75 (read access) | $50 (archive) | $275 |
| Traffic Manager | $10 | $0 | $0 | $10 |
| Azure Front Door | $35 | $0 | $0 | $35 |
| Site Recovery | $0 | $0 | $150 | $150 |
| Azure Backup | $100 | $0 | $200 | $300 |
| Monitoring & Alerts | $200 | $100 | $50 | $350 |
| **Total** | **$2,437** | **$1,071** | **$450** | **~$3,958** |

*Additional costs may include data transfer between regions (~$0.02/GB) and temporary scale-up during DR scenarios*

## Implementation Checklist

### Phase 1: Planning and Design
- [ ] Define RTO and RPO requirements
- [ ] Identify critical vs non-critical systems
- [ ] Design multi-region architecture
- [ ] Document failover procedures
- [ ] Create testing schedules

### Phase 2: Infrastructure Setup
- [ ] Deploy primary region resources
- [ ] Set up secondary region infrastructure
- [ ] Configure cross-region networking
- [ ] Implement data replication
- [ ] Set up monitoring and alerting

### Phase 3: Application Configuration
- [ ] Implement health check endpoints
- [ ] Configure circuit breakers
- [ ] Set up Traffic Manager routing
- [ ] Test database failover procedures
- [ ] Validate application functionality

### Phase 4: Automation and Testing
- [ ] Create automated failover scripts
- [ ] Implement DR testing procedures
- [ ] Set up continuous monitoring
- [ ] Document rollback procedures
- [ ] Train operations team

### Phase 5: Validation and Maintenance
- [ ] Conduct full DR tests
- [ ] Validate RTO/RPO achievement
- [ ] Update documentation
- [ ] Schedule regular testing
- [ ] Review and optimize costs