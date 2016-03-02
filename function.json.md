In a script function directory, there should be a companion **function.json** file that contains the configuration metadata for the function. A function can only have a single trigger binding, and can have multiple input/output bindings. Below are examples for each of the trigger types.

HttpTrigger Example:
```javascript
{
  "bindings": [
    {
      "type": "httpTrigger",
      "direction": "in",
      "route" "orders",
      "authLevel" "anonymous"
    },
    {
      "type": "http",
      "direction": "out"
    }
  ]
}
```

WebHook Example:
```javascript
{
  "bindings": [
    {
      "type": "httpTrigger",
      "direction": "in",
      "webHookType": "github"
    },
    {
      "type": "http",
      "direction": "out"
    }
  ]
}
```

QueueTrigger Example:
```javascript
{
  "bindings": [
    {
      "type": "queueTrigger",
      "direction": "in",
      "queueName": "samples-workitems"
    }
  ]
}
```

BlobTrigger Example:
```javascript
{
  "bindings": {
    "input": [
      {
        "type": "blobTrigger",
        "path": "samples-workitems"
      }
    ]
  }
}
```

TimerTrigger Example:
```javascript
{
  "bindings": {
    "input": [
      {
        "type": "timerTrigger",
        "schedule": "*/15 * * * * *",
        "runOnStartup": true
      }
    ]
  }
}
```

ServiceBusTrigger Example (Queue):
```javascript
{
  "bindings": {
    "input": [
      {
        "type": "serviceBusTrigger",
        "queueName": "testqueue"
      }
    ]
  }
}
```

ServiceBusTrigger Example (Topic):
```javascript
{
  "bindings": {
    "input": [
      {
        "type": "serviceBusTrigger",
        "topicName": "testtopic",
        "subscriptionName": "testsubscription"
      }
    ]
  }
}
```

ManualTrigger Example (Can only be run by invoking via WebHost admin API):
```javascript
{
  "bindings": {
    "input": [
      {
        "type": "manualTrigger"
      }
    ]
  }
}
```

Function bindings can get pretty sophisticated. In addition to trigger **input bindings**, they can also declare non-trigger input bindings which can be used to read objects from storage and make them available to script. They can also declare **output bindings** that can write result objects to storage.

Here's a canonical example for a function that receives a queue message, reads an input blob, processes that blob and writes the result to another blob:

```javascript
{
  "bindings": {
    "input": [
      {
        "type": "queueTrigger",
        "queueName": "image-resize"
      },
      {
        "type": "blob",
        "name": "original",
        "path": "images-input/{name}"
      }
    ],
    "output": [
      {
        "type": "blob",
        "name": "resized",
        "path": "images-output/{name}"
      }
    ]
  }
}
```

For all bindings, the `type` value must be one of the supported binding types (e.g. "queue", "queueTrigger", "blob", "blobTrigger", "table", etc.). The `name` value defines the identifier that the script will use to write to the binding. The remaining properties are binding type specific. For a blob binding there is a `path` property, for a queue binding a `queueName` property, etc.

In addition to binding level config, there is also **function level config** that can be specified. For example, here is a timer function that uses the `disabled`:

```javascript
{
  "disabled": true,
  "bindings": {
    "input": [
      {
        "type": "timerTrigger",
        "schedule": "05:00:00"
      }
    ]
  }
}
```

When marked as `disabled`, a function will not run. A timer function will not fire, a queue function will trigger on new queue messages, etc.