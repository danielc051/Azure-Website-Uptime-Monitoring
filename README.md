# 🌐 Azure Website Uptime Monitor

**Topics Covered:** Azure Monitor, Application Insights, Availability Tests, Action Groups, Azure Alerts, Log Analytics, Azure Dashboards, Web App Monitoring

**Certification Alignment:**
- AZ-104: Microsoft Azure Administrator
- AZ-305: Designing Microsoft Azure Infrastructure Solutions
- AZ-500: Microsoft Azure Security Engineer

---

<p align="center">
  <img src="azurewebsiteuptimemonitor.png" alt="Azure Website Uptime Monitor">
</p>

---

## 📖 Summary

This project focuses on building an Azure Website Uptime Monitoring solution that continuously checks website availability and performance.

It demonstrates how to configure Application Insights availability tests, create alert rules, monitor uptime metrics, analyze failures through Log Analytics, and build operational dashboards for real-time visibility.

---

## 🏢 Scenario

A company hosts a customer-facing website in Azure.

Management requires:

- Continuous website monitoring
- Uptime visibility
- Automated outage notifications
- Historical availability reporting
- Performance tracking

The organization decides to implement an Azure Website Uptime Monitoring solution.

---

## 🛠️ Steps

### 1️⃣ Deploy a Website and Enable Application Insights

Create an Azure Web App:

```text
Azure Portal
→ App Services
→ Create
```

Configure:

| Setting | Value |
|----------|---------|
| Resource Group | RG-MONITORING |
| App Name | companyweb-prod |
| Region | Australia East |

Enable:

```text
Application Insights
```

Verify telemetry is being collected.

---

### 2️⃣ Configure Availability Testing

Navigate to:

```text
Application Insights
→ Availability
→ Create Test
```

Configure:

```text
Test Type: Standard Test
URL: https://companyweb.com
Frequency: 5 Minutes
Locations: 5 Global Regions
```

Monitor:

- Response Time
- Availability Percentage
- Failed Requests

Validate successful test execution.

---

### 3️⃣ Create Alerts and Notifications

Navigate to:

```text
Azure Monitor
→ Alerts
→ Create Alert Rule
```

Create alerts for:

| Alert | Condition |
|---------|-----------|
| Website Down | Availability < 99% |
| Slow Response | Response Time > 2 Seconds |
| Failed Test | Availability Test Failure |

Connect alerts to:

```text
Action Groups
Email Notifications
Microsoft Teams
```

Validate alert delivery.

---

### 4️⃣ Analyze Monitoring Data

Create a Log Analytics Workspace:

```text
Azure Monitor
→ Log Analytics Workspace
→ Create
```

Connect Application Insights data.

Run sample KQL query:

```kusto
availabilityResults
| summarize Failures=countif(success == false) by name
```

Review:

- Uptime Trends
- Failed Tests
- Average Response Times
- Availability Percentage

---

### 5️⃣ Build an Operations Dashboard

Create an Azure Dashboard displaying:

#### KPIs

```text
Website Availability %
Average Response Time
Failed Availability Tests
Alert Count
```

#### Visualizations

```text
Availability Trend
Response Time Trend
Global Test Results
Recent Incidents
```

Validate dashboard accuracy and test monitoring workflows.

---

## 🎯 Learning Outcomes

By completing this project, you will be able to:

- Configure Application Insights
- Create Availability Tests
- Monitor Website Uptime
- Configure Azure Monitor Alerts
- Create Action Groups
- Query Monitoring Data with KQL
- Analyze Website Performance
- Build Azure Dashboards
- Implement Basic Operational Monitoring
- Improve Application Reliability
