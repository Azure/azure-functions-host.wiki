The various trigger bindings make many interesting trigger value metadata values available as part of the binding process. Since Azure Functions is built on the WebJobs SDK the same set of metadata properties made available by the SDK are available in functions. See the WebJobs SDK [documentation here](https://github.com/Azure/azure-webjobs-sdk/wiki/Trigger-Binding-Data) for the list of properties supported per binding.

For C# functions, the above linked documentation and examples are the same. However for other languages like Node.js, these values are made available to your function in different ways. For example, for Node.js functions, you can access these via `context.bindingData`. Here are examples showing EventHub functions binding to single/multiple events:

```javascript
module.exports = function (context, events) {
    for (i = 0; i < events.length; i++)
    {
        // EventData properties can be accessed via binding data,
        // including custom properties, system properties, etc.
        var bindingData = context.bindingData,
            eventProperties = bindingData.propertiesArray[i],
            systemProperties = bindingData.systemPropertiesArray[i],
            id = input[i].value;

        context.log('EventId: %s, EnqueuedTime: %s, Sequence: %d, Index: %s',
            id,
            bindingData.enqueuedTimeUtcArray[i],
            bindingData.sequenceNumberArray[i],
            eventProperties.testIndex);
    }

    context.done();
}
```