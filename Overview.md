
# Overview

## The Basics
In Glass, everything is referred to as a **shard** (as opposed to a mod). This is because a shard may just be a sort of library or framework, as opposed to something that directly modifies the game. 

### Implementations
One of the core features of Glass, making it possible to create a shard for multiple versions of the game and package it all into one jar file. Also making it possible to easily integrate with other shards without requiring them to be present in the runtime environment.

### Shard Environment
A shard can specify other shards that need to be present, along with shards that cannot be present in order for the shard to run. If it's requested environment in not satisfied, it will not be loaded. See [here](#the-shardinfo-file)

## Actually Creating Shards
> **Disclaimer:** Creating a shard for Glass will be slightly more complex compared to creating a mod for other available mod loaders, but this complexity leads to many useful features.

It is recommended to get started by forking the [example](https://github.com/glassmc/example) repository to get a jump start into the glass ecosystem.

### Project Layout
This is the more complex part of creating a shard.

 - **exec directory:** This is the gradle project where the shard gets compiled to be ran, or to be packaged into a jar file.
 - **impl directory(s):** This is where optional implementations are stored.

### Shard Layout
The first key thing that is required for all shards is a **shard.meta** file located in the **glass** folder in resources. *ex: glass/shard.meta*. This simply contains the id of the shard, so in the case on the example shard, it is **example**.

The most important part of a shard in the **info.toml** file, which the loader uses to properly implement the shard. There can be multiple of these if [optional implementations](#optional-implementations) are used, one for each implementation.
Here are some examples of locations of the info.toml file.
 - **main info.toml -** glass/example/info.toml
 - **info.toml for client implementation -** glass/example/client/info.toml

The name of the file does not change no matter how it's being used, but the location is very important.
In the example, the client implementation depends on the minecraft client being present, meaning it won't load on a server.
> **Note:** The names for optional implementations can be anything, but generally they should be similar to the id of the shard that they are implementing.

### The ShardInfo File
The shardinfo file is a toml file containing data the loader uses to run.

Example:
```toml
id = "example"
version = "0.1.0"
namespace = "com.github.glassmc.example"

implementations = [
    "test-implementation"
]

[listeners]
initialize = [
    "ExampleInitializeListener"
]

[environment]
    [environment.has]
    client = "*"

    [environment.lacks]
    server = "*"
```

Explanations:
 - **id:** a unique identifier for the shard, **Required** (except implementations)
 - **version:** the version of the shard (semantic versioning recommended), **Required** (except implementations)
 - **namespace:** currently only used for listeners, prevents repeating package names for multiple listeners
 - **implementations:** an array of the names of implementations for the shard
 - **listeners:** allows for specifying listeners to certain hooks, listeners will be invoked when the specified hook is ran
 - **environment:** used for specifying requirements in the environment for a shard to run *(**has** means that it has to be present, **lacks** means that it cannot be present.*

> See the example shardinfo file for the actual layout

### The Loader API
The Glass loader only contains basic systems that allow for shards to be loaded and to run, so the api has relatively few features.

 - **Hooks / Listeners:** Similar to events, allows for certain processes to be ran at specific times. A hook is a simple string, and can be associated with many listeners that are invokes when the hook in ran.
 - **APIs:** Used to expose methods of a specific shards to others that might want to implement. To register one just call `GlassLoader#registerAPI(Object api)`. Then other shards will be able to access and reference it through `GlassLoader#getAPI(Class<?> apiClass)`.
 - **Interfaces:** Used to pass information from implementation to the parent. For example, getting the current biome of the current world. A specific version implementation can override the implementation and provide methods for retrieving it. To register an interface just call `GlassLoader#registerInterface(Class<?> interfaceClass, Object implementation)`. Then the parent would be able to access it through `GlassLoader.getInterface(Class<?> interfaceClass)`.
 - **Transformers:** Used to make edits to minecraft's code at runtime, to implement a shard. To register one use `GlassLoader#registerTransformer(Class<? extends Transformer> transformerClass)`. The transformer will get access to the classes that are being loaded and will be able to modify them.
