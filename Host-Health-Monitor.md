The **Host Health Monitor** feature of the Functions Runtime monitors various VM [sandbox](https://github.com/projectkudu/kudu/wiki/Azure-Web-App-sandbox) imposed performance counters. The goal is to temporarily stop the host from doing more work when thresholds for any of the counters are about to be exceeded. This allows the host to avoid hitting hard sandbox limits which would cause a hard shutdown, and also allows the host to gracefully complete in-progress work while waiting for the counters to return to normal limits. Examples of the performance counters monitored include **Connections**, **Threads**, **Processes**, **NamedPipes**, and **Sections**. 

When one or more counters are nearing their thresholds, the host will be stopped until the counter values return to normal. The Web App continues to run, but internally the host has been stopped. If the Function App is scaled out to multiple instances, other instances will continue to run and pick up the workload. Once the counter values return to normal, the host will start processing work again automatically. If after waiting for a while the counter values do not recover, the App Domain will be recycled in an attempt to recover.

The feature is currently only active on **Consumption** plan, where sandbox limits exist. The feature is enabled by default, but can be disabled/configured via the "healthMonitor" section of host.json, e.g.

```javascript
{
    "healthMonitor": {
        "enabled": true,
        "healthCheckInterval": "00:00:10",
        "healthCheckWindow": "00:02:00",
        "healthCheckThreshold": 6,
        "counterThreshold": 0.80
    }
}
```

Description of settings:

- enabled: Whether the feature is enabled. Default is `true`.
- healthCheckInterval: The time interval between the periodic background health checks. Default is 10 seconds.
- healthCheckWindow: A sliding time window used in conjunction with the `healthCheckThreshold` setting (see below).
- healthCheckThreshold: Maximum number of times the health check can fail before a host recycle is initiated.
- counterThreshold: The threshold at which a performance counter will be considered unhealthy. Default is 0.80.