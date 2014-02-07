# Savant Dependency Management Plugin

The Savant Dependency Management Plugin provides the ability to work with project dependencies. The features of the plugin are also the public methods of the plugin class so you can refer to the JavaDoc (https://inversoft.github.io/savant-dependency-plugin/index.html) for more information.

# Dependencies

All of the features of the plugin use a shorthand dependency reference notation. The notation for referencing dependencies looks like this:

'''
dependencies(group: "compile", transitive: true, fetchSource: true, transitiveGroups: ["compile", "runtime"])
'''

This **dependencies** block states that all of the project's **compile** dependencies should be included AND all of the transitive dependencies in the groups **compile** and **runtime** should also be included. Additionally, the source JAR for each of the dependencies should also be downloaded.

## Copying Dependencies

The **copy** method on the plugin allows you to copy dependencies to a directory. You must specify a **to** directory and one or more **dependencies**.

Here is an example:

'''
dependencyPlugin.copy(to: "build/distributions/lib") {
  dependencies(group: "compile", transitive: true, fetchSource: true, transitiveGroups: ["compile", "runtime"])
}
'''

This will copy all of the **compile** dependencies (and transitively their **compile** and **runtime** dependencies) to the **build/distributions/lib** directory.

