Pyut Plugin Development
----------------------



## Introduction

Developing a plugin is the easiest way to enhance [Pyut](https://github.com/hasii2011/pyut) functionality.  Developers can extend the types of data Pyut can export and the types of data or documents it can produce.  Additionally, Pyut plugins can extend the functionality and behavior of the editor.

## Plugin Types

Developers implement a particular interface depending on the type behavior or input/output that a developer wishes to implement.

## Plugin Adapter

In order to keep the plugins loosely coupled from the Pyut internals, plugins request information and data from Pyut via a Plugin Adapter.  The following diagram shows the class diagram depiction.

Notice that various methods require a callback.  Again in order to loosely couple the plugins from Pyut the PluginManager sends request events to Pyut.  Pyut responds by supplying the information via a parameter on the callback.


```mermaid
classDiagram
    direction RL
    %% Links follow
    IPluginAdapter  --  ScreenMetrics : 
    class ScreenMetrics { 
        +int screenWidth
        +int screenHeight
        +int dpiX
        +int dpiY
    }
    class IPluginAdapter { 
        +str pyutVersion
        +ScreenMetrics screenMetrics
        +str currentDirectory
        + __init__()
        + getFrameSize(callback)
        + getFrameInformation(callback)
        + getSelectedOglObjects(callback)
        + getObjectBoundaries(callback)
        + refreshFrame()
        + selectAllOglObjects()
        + deselectAllOglObjects()
        + addShape(shape)
        + loadProject(pluginProject)
        + requestCurrentProject(callback)
        + indicatePluginModifiedProject()
        + deleteLink(oglLink)
        + createLink(linkInformation, callback)
    }
```

### Tool Plugins

Tool plugins are the simplest to write.  Essentally, they manipulate the current UML frame.

Developers implement a Pyut Tool by creating a class that implements `ToolPluginInterface`.  The developer fills in the code in the `.doAction()` method.  If the plugin requires some intervention prior to executing the developer implements that code in the `.setOptions()` method.  For example, the plugin may ask a question or present a dialog of options to set prior to execution.  If the method returns *False* the PluginManager assumes the request was cancelled.


```mermaid
classDiagram
    direction RL
    %% Links follow
    BasePluginInterface<|--ToolPluginInterface
    class ToolPluginInterface { 
        +str menuTitle
        + __init__(pluginAdapter)
        + executeTool()
        +bool setOptions()
        + doAction()
    }
    class BasePluginInterface { 
        +PluginName name
        +str author
        +str version
        +InputFormat inputFormat
        +OutputFormat outputFormat
        + __init__(pluginAdapter)
        + displayNoUmlFrame(cls)
        + displayNoSelectedOglObjects(cls)
        +SingleFileRequestResponse askForFileToImport(startDirectory)
        +MultipleFileRequestResponse askToImportMultipleFiles(startDirectory)
        +SingleFileRequestResponse askForFileToExport(defaultFileName, defaultPath)
        +ImportDirectoryResponse askForImportDirectoryName()
        +ExportDirectoryResponse askForExportDirectoryName(preferredDefaultPath)
        # _layoutUmlClasses(oglClasses)
        # _layoutLinks(oglLinks)
        -str __composeWildCardSpecification()
    }
```



### Input/Output Plugins

I/O plugins are more complex to author.  Their purpose is to allow import of external data that can be transformed into a UML diagram. Conversely, the plugin may export Pyut UML diagrams into an external format. 

To export Pyut UML objects to a different format the developer implements the `.write()` method.  To import some external data and create Pyut UML objects the developer implements the `.read()` method.  If the developer needs additional information from the end user prior to the .write() method he should implement the `.setExportOptions()` method.  Conversely, implement the `.setImportOptions()` method to get additional information prior to the `.read()` method.

The developer can choose to implement either of the methods or both if appropriate.  Note that the .write() and .read() methods return a boolean value that indicates success or failure.   The Plugin Manager determines what type of plugin the developer implemented based on whether the `.inputFormat` or .`outputFormat` properties return non-null values.


```mermaid
classDiagram
    direction RL
    %% Links follow
    BasePluginInterface<|--IOPluginInterface
    class BasePluginInterface { 
        +PluginName name
        +str author
        +str version
        +InputFormat inputFormat
        +OutputFormat outputFormat
        + __init__(pluginAdapter)
        + displayNoUmlFrame(cls)
        + displayNoSelectedOglObjects(cls)
        +SingleFileRequestResponse askForFileToImport(startDirectory)
        +MultipleFileRequestResponse askToImportMultipleFiles(startDirectory)
        +SingleFileRequestResponse askForFileToExport(defaultFileName, defaultPath)
        +ImportDirectoryResponse askForImportDirectoryName()
        +ExportDirectoryResponse askForExportDirectoryName(preferredDefaultPath)
        # _layoutUmlClasses(oglClasses)
        # _layoutLinks(oglLinks)
        -str __composeWildCardSpecification()
    }
    class IOPluginInterface { 
        + __init__(pluginAdapter)
        + executeImport()
        # _executeImport(frameInformation)
        + executeExport()
        # _executeExport(frameInformation)
        +bool setImportOptions()
        +bool setExportOptions()
        +bool read()
        + write(oglObjects)
    }
```



### Simple Tool Plugin

This section details a simple tool plugin that does a simple transform on the currently selected Ogl objects on the current UML Frame.  

The first task is to create the class and subclass it from the abstract class `ToolPluginInterface`.  Additionally, the developer should set the following protected classs variables to rationale values.

#### Class Constructor

*  `._name` -- The plugin name
*  `._author` -- The plugin's author
*  `._versions` -- The plugin version
*  `._menuTitle` -- The text to display on the Pyut Tools Menu


```python
class ToolTransforms(ToolPluginInterface):
    """
     A plugin for making transformations : translation, rotations, ...
    """
    def __init__(self, pluginAdapter: IPluginAdapter):

        super().__init__(pluginAdapter=pluginAdapter)

        self.logger: Logger = getLogger(__name__)

        self._name      = PluginName('Transformations')
        self._author    = 'C.Dutoit/Humberto A. Sanchez II'
        self._version   = '1.5'

        self._menuTitle = 'Transformation X/Y'

        self._transformX: int = 0
        self._transformY: int = 0

```



Notice we declared a couple of tool instance variable that we will reference later.

#### Implement the .setOptions() method

This tool plugin needs to know how much to transform the UML objects in the x and y direction.  I am not going to show the DlgTransform implementation.  I will leave it as an exercise for the reader.  Essentially, the plugin needs to know how much to translate the selected objects in either the X or Y direction.  Notice that we save the input values to the instance variables we created in the constructor.

```python
    def setOptions(self) -> bool:

        with DlgTransforms(parent=NO_PARENT_WINDOW) as dlg:
            if dlg.ShowModal() == OK:
                self._transformX = dlg.transformX
                self._transformY = dlg.transformY
                proceed: bool = True
            else:
                proceed = False

        return proceed

```



#### Implement the .doAction method

Notice that the default for plugins is to require object selection.  Thus the `ToolPluginInterface` plumbing has populated the `._selectedOglObjects` variable.  The code iterates through the selected objects and changes their x,y positions.  At the end the method uses the PluginAdapter to indicate to Pyut that it modified the project.  Additionally, it asks Pyut to refresh the UML frame since it moved various objects.

```python
    def doAction(self):

        selectedObjects: OglObjects = self._selectedOglObjects

        for obj in selectedObjects:
            oglObject: OglObject = cast(OglObject, obj)
            x, y = oglObject.GetPosition()
            newX: int = x + self._transformX
            newY: int = y + self._transformY

            self.logger.info(f'x,y: {x},{y} - {newX=} {newY=}')
            oglObject.SetPosition(newX, newY)

        self._pluginAdapter.indicatePluginModifiedProject()
        self._pluginAdapter.refreshFrame()

```
