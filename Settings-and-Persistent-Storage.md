# Settings

-Settings can be made in code(intellij swing component implenentation [easy]) or with swing layout
- created with JB ui.components
- added to the settingspage with add...(component variable name, ...)
- 


## Overridable functions

## Define Settings Page in plugin.xml
- define extention
> define applicationConfigurable
> > parent: in which subcategory (e.g. `tools`, `editor`, ...) should the settings page location be (if no parent is defined the settings page is in the first level in the hirachy, like [here]())
> > instance: location of the SettingsConfigurable Class that implements Configurable (`getDisplay()` does not change the name set in plugin.xml)
> > id: must be a unique idenifier for applicationConfigurable
> > displayName: name that is displayed in the settings page and not overwritten in SettingsConfigurable Class

## Implement Classes for Settings page


### Ui - Settings Component [example](my class bla bla)
- uses JetBrains UI componets to structure the page (e.g. JBLabel, JButton, JBCheckBox, JBPasswordField, JBRadioButton, JBTextArea, ...)
- defines which UI components are used and in which order using `FormBuilder()` builder pattern; the component that is added first will be on top of the page
- declares at least one panel (multiple panels/pages can be used) and needs to be accessable to read/get for Configurable Class

### Configurable
- has a referance to the SettingsComponent(UI) 




 

# Storage

Allowes Storage of Settings and other Data (Strings, Numbers, Lists)