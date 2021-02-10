Capabilities are well-known keys that the host and worker can send to each other to change behavior.
List of capabilities is here, in [RpcWorkerConstants](https://github.com/Azure/azure-functions-host/blob/51e7a2ead2327889da27c28681f89e60bd75a46f/src/WebJobs.Script/Workers/Rpc/RpcWorkerConstants.cs#L34)

Below is a description of some of these capabilities.

### RawHttpBodyBytes
Always serialize HTTP body as raw bytes.

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/e132a60ef123242fac03dd158155ea433b7a8b1f)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L233)

### TypedDataCollection
Knows how to handle TypedData collections [like this](https://github.com/Azure/azure-functions-language-worker-protobuf/blob/dev/src/proto/FunctionRpc.proto#L329-L332). For example, with EventHub Cardinality=Many, we want to support an array of binary data and not a char[]. Supports string[], byte[][], long[], double[].

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/79752f28226953e74c336b6310a2828422fd9aa3)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L72)

### RpcHttpBodyOnly
De-dupe body (doesn't send "raw_body")

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/02f83defd79ce149f04ef0b52307e152fe7f79a8)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L217)

### RpcHttpTriggerMetadataRemoved
Dedupe HTTP content from trigger metadata

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/f6aeef80d966a5a6b332328fce38d96c3d7fe582)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac28fdfd52be7baa3a8f25906370a0fc11aaf77/src/WebJobs.Script.Grpc/Extensions/ScriptInvocationContextExtensions.cs#L98)

### IgnoreEmptyValuedRpcHttpHeaders
Ignores headers with empty string as value.

This was done to avoid (this issue)[https://github.com/Azure/azure-functions-language-worker-protobuf/issues/21]: a buffer overrun that happens with null values in a "map" type (that we use for things like headers). The more correct way to work around this is to use "UseNullableValueDictionaryForHttp"

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/75d32b0a82c4a39ec7963a5bfeaac2a5fd8b24f5)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L152)

### WorkerStatus
Part of throughput improvements to push back worker status info.

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/826c0b520c1e81d2f3106d08711c08f1bce4aa95)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac28fdfd52be7baa3a8f25906370a0fc11aaf77/src/WebJobs.Script.Grpc/Channel/GrpcWorkerChannel.cs#L153)

### UseNullableValueDictionaryForHttp
Appropriately serializes protobuf "map" types that have empty values. 

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/7c81c0d416dc3402cbd3c023ca80e0778322d6ba)
Relevant code for [query](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L131), for [headers](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L146), and for [parameters](https://github.com/Azure/azure-functions-host/blob/9ac904e34b744d95a6f746921556235d4b2b3f0f/src/WebJobs.Script.Grpc/MessageExtensions/GrpcMessageConversionExtensions.cs#L168).

### SharedMemoryDataTransfer
Performance to not have to pass data over the wire and instead pass reference.

[Introduced here.](https://github.com/Azure/azure-functions-host/commit/9ac28fdfd52be7baa3a8f25906370a0fc11aaf77)
[Relevant code.](https://github.com/Azure/azure-functions-host/blob/9ac28fdfd52be7baa3a8f25906370a0fc11aaf77/src/WebJobs.Script.Grpc/Extensions/ScriptInvocationContextExtensions.cs#L38-L48)