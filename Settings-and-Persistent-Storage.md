
## Settings page
Settings pages can be defined using [JetBrains Ui Components](https://plugins.jetbrains.com/docs/intellij/user-interface-components.html) (or using the the old style with Swing)
To create a Settings page it is easiest to implement a Class that takes care of the UserInterface by defining a `JPanel` and filling it using a `FormBuilder` with `JBComponents`
JBComponents can be added to the Formbuilder using `.addComponent(UIComponent)` or `.addLabeledComponent(UIComponent)`
The Settings page can have Labels, Buttons, Textfields, Checkboxes, Radiobuttons and many more which can be found [here](https://jetbrains.design/intellij/controls/button/)

## Settings Configurable
To change and save Settings there must be an implementation of a `Configurable` that implements `createComponent()`(returns the JPanel from the previously defined class that houses the Settings page), `isModified()` (should return true if at least one value on the settings page is different to the persistent storage), `apply()`(should save the current values in persistent storage) and `getDisplayName()`(does not override the name value set in plugin.xml). Additionally the `reset()` method can be implemented to reset all values on the Settings page to the last saved version.
The Settings Configurable must also be registered in `plugin.xml` in an `<applicationConfigurable/>` tag. The tags `parentId=""` attribute defines in which section of the general Settings page the Plugin's Settings page should be located(e.g. Editor, Tools, etc.), if no `parentId=""` is provided the custom Settings page is also on the first hierarchical level as Editor, Tools, etc. The `instance=""` tag defines the class that implements the `Configurable()`, `id=""` must be a unique applicationConfigurable identifier, `displayName=""` is the name displayed as the title of the Settings page and is not overwritten by the `Configurable().getDisplayName()` method.


## Settings State (Persistent Storage)
To have persistent storage there must be an implementation of `PersistentStateComponent` and `@Storage(name = "" , storage=[("")])` annotation. The `name` tag should have the class name that implements `PersistentStateComponent` and `storage` should be the filename(.xml) where the data is stored.
The class must have an inner class that holds the data that should be saved. (e.g. String, Integer, Lists and complex data [[typeconverter](https://github.com/JetBrains/intellij-community/blob/idea/222.3739.54/platform/util/src/com/intellij/util/xmlb/Converter.java) needed])
The implementation class must implement `getState()` (returns the state class) and `loadState(state: StateClass)(sets the state class)`, it is also recommended to have a static `getInstance()` method to have easy access to the state data.

Aditionally the storage must be registered in `plugin.xml` as an `<applicationService serviceImplementation=""/>` with the package and classpath of the `PersistentStateComponent` class implementation as parameter. (must be the same as `@State(name="")`)

### Example
```
companion object {
    fun getInstance(): SettingsState {
        return ApplicationManager.getApplication().getService(SettingsState::class.java)
    }
}
```
