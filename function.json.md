In a script function directory, there should be a companion **function.json** file that contains the configuration metadata for the function. Below are examples for each of the trigger types.

QueueTrigger Example:
```javascript
{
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

Functions can also declare **output bindings**. Here's an example function declaring a single blob output binding:

```javascript
{
  "trigger": {
    "type": "queue",
    "queueName": "samples-batch"
  },
  "outputs": [{
      "type": "blob",
      "name": "output",
      "path": "samples-output/{id}"
    }]
}
```

The `type` value must be one of the supported output binding types (e.g. "queue", "blob", "table", etc.). The `name` value defines the identifier that the script will use to write to the binding. The remaining properties are binding type specific. For a blob binding there is a `path` property, for a queue binding a queueName property, etc.