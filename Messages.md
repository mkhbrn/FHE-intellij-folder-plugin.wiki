User readable texts for Buttons, Labels, Errors, etc. should be easily translatable. To make this easier all strings can be saved in a bundle and retrieved with an implementation of a `DynamicBundle(BundleName) Class.

[Official Localization Guide](https://plugins.jetbrains.com/docs/intellij/localization-guide.html)

# `Bundle.properties` 
In the `Bundle.properties` file key value pairs can be defined that can be retrieved in code with the key.
Additionally placeholders can be defined with curly braces `{Number}` that can be filled with text Strings. 
The bundle must be defined under `resources` -> `messages` -> `BundleName.properties` 

### Example
```
name=My Plugin name
exampleKey=Example Text
exampleKeyParams= Text with one {0} and another {1} parameter
```

# Implementation of `DynamicBundle`
An implementation of this class is used to retrieve Strings from a bundle using a key and if provided additional text input parameters. Strings can be accessed with `MyBundle.message(keyString)`

### Example implementation
```
@NonNls
private const val BUNDLE = "messages.BundleName"

object MyBundle : DynamicBundle(BUNDLE) {

    /**
     * @param key key to get a String from bundle
     * @param params parameters that can be inserted into a String
     */
    @Suppress("SpreadOperator")
    @JvmStatic
    fun message(@PropertyKey(resourceBundle = BUNDLE) key: String, vararg params: Any): @Nls String {
        return getMessage(key, *params)
    }
}
```
