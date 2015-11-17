In a script function directory, there should be a companion **function.json** file that contains the configuration metadata for the function. Below are examples for each of the trigger types.

QueueTrigger Example:
```javascript
  // Queue trigger example
  "trigger": {
    "type": "queue",
    "queueName": "samples-workitems"
  }
```

BlobTrigger Example:
```javascript
{
  "trigger": {
    "type": "blob",
    "blobPath": "samples-workitems"
  }
}
```

TimerTrigger Example:
```javascript
{
  "trigger": {
    "type": "timer",
    "schedule": "*/10 * * * * *",
    "runOnStartup": true
  }
}
```

WebHookTrigger Example:
```javascript
{
  "trigger": {
    "type": "webHook"
  }
}
```

ServiceBusTrigger Example (Queue):
```javascript
{
  "trigger": {
    "type": "serviceBus",
    "queueName": "samples-workitems"
  }
}
```

ServiceBusTrigger Example (Topic):
```javascript
{
  "trigger": {
    "type": "serviceBus",
    "topicName": "samples-topic",
    "subscriptionName": "samples-subscription"
  }
}
```