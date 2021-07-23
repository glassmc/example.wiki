# Tutorial
This will be in a slightly different format than the overview, providing more of a step-by-step procedure for creating a glass shard.
> **Note:** A decent bit of java knowledge & experience with the gradle build system are highly recommended for modding glass.

## Basic Project Setup
> This tutorial will focus on the IntelliJ IDEA ide, but any other java ide should work fine with a little tweaking.

First you will want to create a new project using gradle, you can ignore the project sdk for now, but it might need to be tweaked later in certain circumstances. Then you can name your project whatever you want. This will generate a new basic gradle project for you wth gradle.

## Getting Something Running
You are first going to want to navigate to the *build.gradle* file generated in your workspace. Here we will configure the shard.

The first modification that needs to be made is adding the kiln gradle plugin to our project. Kiln is a plugin that makes it easy to create, run, and package shards. To add it you first need to add the code below to the begginning of the build.gradle.
```groovy
buildscript {  
    repositories {  
        mavenCentral()  
        maven {  
            url = 'https://jitpack.io/'  
        }  
    }  
    dependencies {  
        classpath 'com.github.glassmc:kiln:v0.4.5'  
    }  
}
```
*(replace the v0.4.5 with the latest version found [here](https://github.com/glassmc/kiln/tags)*
In short, this is the first part of where kiln plugin is being implemented. Additionally, you need to add this to the buildscript.
```groovy
apply plugin: 'kiln-standard'
apply plugin: 'kiln-main'
```
Make sure to put that below the `plugins` block (if ther is one present) or else gradle will complain. For this tutorial, you can remove the `plugins` block altogether as the kiln plugin will do anything it does.

From this point you should be ready to get minecraft actually running in the dev env. To generate the run configuration run:
`./gradlew genRunConfiguration -PminecraftEnvironment=client -PminecraftVersion=1.8.9`
This will generate a run configuration for you to run the 1.8.9 minecraft client. This will generate a run configuration for IntelliJ IDEA (you will have to go into run configurations and select it).

When you run, you will encounter an error because we have not yet included the glass loader in our dev env, which can be done by adding the code below to our `dependencies` block.

> **Note:** All loader versions should be replaced with the latest, found [here](https://github.com/glassmc/loader/tags)
```groovy
runtimeOnly 'com.github.glassmc:loader:v0.4.0'
```
Additionally, you have to declare the repositories to get the loader from.
```groovy
mavenCentral()  
maven {  
    url = 'https://jitpack.io/'  
}
```
Now, it should finally launch minecraft when you run the configuration!

## Making A Basic Shard
We got minecraft running, but that isn't the goal here, we want to change it.

First you will want to navigate to the main resources directory, as we will be setting up some files that are used as metadata for the glass loader.

The first resource we need to add is the `shard.meta` files, which is a simple file that only contains the name of the shard, which helps the loader find the rest of the shard info. The file should be located in the resources folder in `glass/shard.meta`.

If you ran it at this stage, the game would crash, as we have told the loader where to look for our shard, but not actually put our shard there. Let's fix that by creating an `info.toml` in the `glass/example` directory in resources. *(The directory name should be the same as your shard id)*
Basic info.toml:
```json
id = "example"  
version = "0.1.0"
```
If you run this the game should boot up fine, but still nothing happens, so let's add a listener that runs when the shard is initialized. First we are going to need to implement the glass api, which we can do by adding the code below to the buildscript:
```groovy
implementation 'com.github.glassmc:loader:v0.4.0'
```
Now we need to create a class that implements `com.github.glassmc.loader.Listener` and implement its methods. Here is what our example looks like:
```java
package com.github.glassmc.example;  
  
import com.github.glassmc.loader.Listener;  
  
public class ExampleInitializeListener implements Listener {  
  
    @Override  
    public void run() {  
        System.out.println("Hello Glass!");  
    }  
}
```
Now we need to actually register the class as a listener, which we can do by adding this at the end of our info.toml file:
```json
[listeners]  
initialize = [  
    "com.github.glassmc.example.ExampleInitializeListener"  
]
```
This above is registering our listener with the `initialize` hook, which is ran right after a shard is initially loaded. At this point, you should see `Hello Glass!` printed into the chat when the game is ran.

## Environment Specification
A shard's environment specification is like its dependencies, the shard has to be in a specific environment to run correctly, which can be specified. Here is a basic example of how this can be put in action:
```json
// the rest of the shardinfo
[environment]  
    [environment.has]  
    client = "*"
```
In this example, we are specifying that the shard will only run on the client, which will be important because glass also supports server modding. If this shard was added to the server it would simply not load because it's requested environment is not satisfied.

This is another way of achieving the same result. *(although the first method is preferred)*
```json
[environment]  
    [environment.lacks]  
    server = "*"
```

## Transformers
Coming Soon!

## Implementations
Coming Soon!
