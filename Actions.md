
Actions are clickable menu items that can be defined in already existing menus (e.g. right click on item in project view, submenu in the tools tab, ...) that can run custom code when clicked
To make an action there `AnAction` Class must be implemented and registered in `plugin.xml` 

[Official Action Documentation](https://plugins.jetbrains.com/docs/intellij/basic-action-system.html#action-implementation)

## Declaration in `plugin.xml`
- to define an action there must be a declaration in the plugin.xml file
- actions must be placed in `<actions></actions>` tags and can be grouped together in submenus with `<group></group>`
- single or multiple actions can be placed in groups and be separated with a horizontal line `<separator></separator>`
- a groups position in a menu can be set with `<add-to-group group-id=""/>` tag
- the action must define `id=""` (must be a unique string that no other action uses) and `class=""` attributes (must be the package class path that implements `AnAction()`)
- other useful action attributes are `text=""` (displayed text in menu item) and `icon=""` (path to an icon)

### Example
```
    <actions>
        <group
                id="unique.action.group.id"
                text="Display Text"
                popup="true"
        >
            <add-to-group group-id="ProjectViewPopupMenu"/>
            <action
                    id="unique.action.identifier1"
                    class="com.example.AnActionImplementation1"
                    text="Display Text"
                    icon="Iconpath"
                    description="Description text"
            />

            <separator></separator>
            <action
                    id="unique.action.identifier2"
                    class="com.example.AnActionImplementation1"
                    text="Display Text"
            />
        </group>
    </actions>
```

## Implementing `AnAction`
- implement `AnAction()` Class 
- must implement `fun actionPerformed(action: AnActionEvent)` method, this is only called when the menu item is clicked, here should be code that might take a long time
- should implement `fun update(action: AnActionEvent)` method, this is called every time the menu item is shown, therefore it should only do light/fast operations
- `AnActionEvent` parameter contains neccesary data (eg. filename, filetype,..) and it can change the appearance of the menu item(eg. text, visibility,...) with `AnActionEvent.presentation`
- action.getData([Example_Keys](https://upsource.jetbrains.com/idea-ce/file/idea-ce-4d741bc560dd19306d4624d7c8a88aea537f4e6f/platform/editor-ui-api/src/com/intellij/openapi/actionSystem/CommonDataKeys.java?_ga=2.128695436.1017619852.1651310593-1403583720.1649957955))


### Example
```
class ExampleAction : AnAction() {
    override fun actionPerformed(action: AnActionEvent) {
        // heavy lifting method
    }

    override fun update(action: AnActionEvent) {
        super.update(e)
        // method that should run quickly because it is called often
    }
}

```

