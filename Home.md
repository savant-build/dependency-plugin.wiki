The Savant Dependency Management Plugin provides the ability to work with project dependencies. The features of the plugin are also the public methods of the plugin class so you can refer to the JavaDoc (https://inversoft.github.io/savant-dependency-plugin/index.html) for more information.

**LATEST VERSION: 0.1.1**


# Loading the Plugin

Here is how you load this plugin:

```groovy
dependency = loadPlugin(id: "org.savantbuild.plugin:dependency:0.1.1")
```


# Dependencies

All of the features of the plugin use a shorthand dependency reference notation. The notation for referencing dependencies looks like this:

```groovy
dependencies(group: "compile", transitive: true, fetchSource: true, transitiveGroups: ["compile", "runtime"])
```

This **dependencies** block states that all of the project's **compile** dependencies should be included AND all of the transitive dependencies in the groups **compile** and **runtime** should also be included. Additionally, the source JAR for each of the dependencies should also be downloaded.

## Copying Dependencies

The **copy** method on the plugin allows you to copy dependencies to a directory. You must specify a **to** directory and one or more **dependencies**.

Here is an example:

```groovy
dependencyPlugin.copy(to: "build/distributions/lib") {
  dependencies(group: "compile", transitive: true, fetchSource: true, transitiveGroups: ["compile", "runtime"])
}
```

This will copy all of the **compile** dependencies (and transitively their **compile** and **runtime** dependencies) to the **build/distributions/lib** directory.

## Classpaths

The **classpath** method on the plugin allows you to build a classpath from the project's dependencies. Here is an example of using this method:

```groovy
Classpath classpath = dependency.classpath {
 dependencies(group: "compile", transitive: true, fetchSource: true, transitiveGroups: ["compile", "runtime"])
}
```

Once you have the Classpath object, you can convert it to a String or interate through the elements of the classpath.

## Resolving

The **resolve** method on the plugin allows you to resolve the project's dependencies. Here is an example of using this method:

```groovy
ResolvedArtifactGraph graph = dependency.resolve {
 dependencies(group: "compile", transitive: true, fetchSource: true, transitiveGroups: ["compile", "runtime"])
}
```

The **ResolvedArtifactGraph** instance is a graph that also contains the location of each artifact. You can use the graph to build Classpaths or iterate over the dependencies.

## Integration Builds

The **integrate** method on the plugin performs an integration build of the project. This uses the Publications that are defined in the build.savant build script and the publish part of the project's main Workflow. Here is an example of using this method:

```groovy
dependency.integrate()
```