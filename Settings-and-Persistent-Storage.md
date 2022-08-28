
## Settings page
Settings pages can be defined using [JetBrains Ui Components](https://plugins.jetbrains.com/docs/intellij/user-interface-components.html) (or using the the old style with Swing)
To create a Settings page it is easiest to implement a Class that takes care of the UserInterface by defining a `JPanel` and filling it using a `FormBuilder` with `JBComponents`
JBComponents can be added to the Formbuilder using `.addComponent(UIComponent)` or `.addLabeledComponent(UIComponent)`
The Settings page can have Labels, Buttons, Textfields, Checkboxes, Radiobuttons and many more which can be found [here](https://jetbrains.design/intellij/controls/button/)

## Settings Configurable
To change and save Settings there must be an implementation of a `Configurable` that implements `createComponent()`(returns the JPanel from the previously defined class that houses the Settings page), `isModified()` (should return true if at least one value on the settings page is different to the persistent storage), `apply()`(should save the current values in persistent storage) and `getDisplayName()`(does not override the name value set in plugin.xml). Additionally the `reset()` method can be implemented to reset all values on the Settings page to the last saved version.
The Settings Configurable must also be registered in `plugin.xml` in an '<applicationConfigurable/>' tag. The tags `parentId=""` attribute defines in which section of the general Settings page the Plugin's Settings page should be located(e.g. Editor, Tools, etc.), if no `parentId=""` is provided the custom Settings page is also on the first hierarchical level as Editor, Tools, etc. The `instance=""` tag defines the class that implements the `Configurable()`, `id=""` must be a unique applicationConfigurable identifier, `displayName=""` is the name displayed as the title of the Settings page and is not overwritten by the `Configurable().getDisplayName()` method.


## Settings State (Persistent Storage)


## Implement Classes for Settings page


### Ui - Settings Component [example](my class bla bla)
- uses JetBrains UI componets to structure the page (e.g. JBLabel, JButton, JBCheckBox, JBPasswordField, JBRadioButton, JBTextArea, ...)
- defines which UI components are used and in which order using `FormBuilder()` builder pattern; the component that is added first will be on top of the page
- declares at least one panel (multiple panels/pages can be used) and needs to be accessable to read/get for Configurable Class

### Configurable
- has a referance to the SettingsComponent(UI) 



## Settings plugin.xml example
 

# Storage

Allowes Storage of Settings and other Data (Strings, Numbers, Lists)