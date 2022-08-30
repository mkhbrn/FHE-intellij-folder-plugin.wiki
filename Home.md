This Plugin can be used to create virutal folders subfolders by splitting up filenames by custom delimiters.
It is intended to be used on the resources folder in AndroidStudio.

This Plugin was created as part of an Univercity Project at [FHE](https://www.fh-erfurt.de/)

## Steps I took to create the plugin
- made actions (clickable menu items)
- getting data from treestructure
- editing treestructure
- make virtual folders so the treestructure appears changed
- make a settings page
- save settings and modified treestructure data in persistent Storage
- relocation user accessable string to MyBundle.properties

## Roadmap for future versions
- [ ] multiple file seperators
- [ ] single file collapse
- [ ] only folding a single folder level 
- [ ] vitual have the same right click menu as the file or real folder above
- [ ] creating a new .xml file preloads the current filestructure in the name parameter


## Using Gradle
- the Plugin can be tested in a new IntelliJ instance by running Gradle.runIde
- the Plugin can be exported as a .zip by running Gradle.buildPlugin and can be found i `build` -> `distributions` -> `.zip file`
- the exported .zip can be installed in an ide by going to `Settings` -> `Plugins` -> `Settings`(middle top) -> `Intall Plugin from Disk...`

![image](https://user-images.githubusercontent.com/61619428/187281634-bbae408b-722f-4094-a8ee-3792258fdf1b.png)

## How it works

- uncomposed files\
![uncomposed_folder](https://user-images.githubusercontent.com/61619428/187520066-6218d302-0c73-4301-9825-730bdd7d0fdc.PNG)


- click on the menu\
![menu_item](https://user-images.githubusercontent.com/61619428/187520052-6850e590-f3c9-4ba6-bb28-e37067744e51.PNG)

- composed files\
![composed_folders](https://user-images.githubusercontent.com/61619428/187520037-f67eaf6e-0691-47e3-b25e-73adc78f297c.PNG)


## Known warnings
These warnings can be safely ignored as of [this thread](https://intellij-support.jetbrains.com/hc/en-us/community/posts/360010413299-Unexplained-Illegal-Reflective-Access-Operation-on-JreHiDpiUtil)

```WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by com.intellij.ui.JreHiDpiUtil to method sun.java2d.SunGraphicsEnvironment.isUIScaleEnabled()
WARNING: Please consider reporting this to the maintainers of com.intellij.ui.JreHiDpiUtil
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
2022-04-30 12:28:07,028 [   1546]   WARN - j.internal.DebugAttachDetector - Unable to start DebugAttachDetector, please add `--add-exports java.base/jdk.internal.vm=ALL-UNNAMED` to VM options 
```

