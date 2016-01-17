The `PropertyGroup` abstract class lets you define your program's configuration properties with little boilerplate.

Define property groups of property keys by deriving objects from `PropertyGroup` and defining read-only properties (vals) of the object that delegate to a property type.

For example, the following declaration defines three properties, a URI property named `database.uri` and two string properties named `database.username` and `database.password`.

```kotlin
object database : PropertyGroup() {
    val uri by uriType
    val username by stringType
    val password by stringType
}
```

Keys are referred to by the same name in both code and property files.   For example, to read the properties defined above from a Configuration object:

```kotlin
val config : Configuration = loadConfigurationSomehow()

val datasource = ExampleDataSource().apply {
    uri = config[database.uri]
    username = config[database.username]
    password = config[database.password]
}
```

