sdfs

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
    {
      // Timer (Cron) example
      "source": "timerTrigger.js",
      "trigger": {
        "type": "timer",
        "schedule": "*/10 * * * * *",
        "runOnStartup": true
      }
    },
    {
      // WebHook example
      "source": "webHookTrigger.js",
      "trigger": {
        "type": "webHook"
      }
    },
    {
      // ServiceBus trigger example (Queue)
      "source": "serviceBusQueueTrigger.js",
      "trigger": {
        "type": "serviceBus",
        "queueName": "samples-workitems"
      }
    },
    {
      // ServiceBus trigger example (Topic)
      "source": "serviceBusTopicTrigger.js",
      "trigger": {
        "type": "serviceBus",
        "topicName": "samples-topic",
        "subscriptionName": "samples-subscription"
      }
    }
  ]