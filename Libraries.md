A library is a plugin for Diiagramr that provides a collection of new nodes that can be placed on the diagram.

## Library Manager
Libraries can be installed and uninstalled directly from the Library Manager window in Diiagramr. Installing/Uninstalling a library from Diiagramr requires you to restart Diiagramr.

## Technical Details 
A library is a C# class library targeting the .NET Framework built into a .dll file. The built .dll can be dropped into the `Plugins` folder where Diiagramr is installed. The Library Manager manages adding and removing plugins from the `Plugins` folder for you, but you can manually or remove .dll's from the `Plugins` folder.

## Creating Your Own Library
### Setting up your development environment
1. Download Visual Studio
1. In Visual Studio, go to `File` > `New` > `Project`
1. Select C# Class Library (.NET Framework)
1. Give your project a name and click `Ok`
1. Go to `Tools` > `NuGet Package Manager` > `Manage NuGet Packages For Solution...`
1. Click on `Browse` and search for `DiiagramrAPI`
1. Select `DiiagramrAPI` by Christian and on the right check the box next to your project
1. Click `Install` and in the dependencies dialog that pops up, click `Ok`

### Making your first node
#### The View Model
1. Go to `Project` > `Add Class...`
1. Name your class whatever you want to followed by `ViewModel`, e.g. `AddNodeViewModel`
1. Click `Add`
1. Here is a template of what a simple node class file looks like:
```
using DiiagramrAPI.PluginNodeApi;

namespace ExampleLibrary
{
    public class ExampleNodeViewModel : Node
    {
        private Terminal<int> _inputTerminal;
        private Terminal<int> _outputTerminal;
        public int ExampleValue { get; set; }

        public override void SetupNode(NodeSetup setup)
        {
            setup.NodeSize(40, 40);
            setup.NodeName("Example");
            _inputTerminal = setup.InputTerminal<int>("Input", Direction.North);
            _outputTerminal = setup.OutputTerminal<int>("Output", Direction.South);

            _inputTerminal.DataChanged += InputTerminalOnDataChanged;
        }

        private void InputTerminalOnDataChanged(int data)
        {
            ExampleValue = data;
            _outputTerminal.Data = ExampleValue;
        }
    }
}
```
#### The View
1. Go to `Project` > `Add User Control...`
1. Name your user control the same thing to named your ViewModel file, without the Model , e.g. `AddNodeView`
1. Click `Add`
1. Here is a template of what a simple node view file looks like:
```
<UserControl
    x:Class="ExampleLibrary.ExampleNodeView"
    xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
    xmlns:s="https://github.com/canton7/Stylet">
    <Label
        HorizontalContentAlignment="Center"
        VerticalContentAlignment="Center"
        Content="{Binding ExampleValue}" />
</UserControl>
```
1. Go to `Build` > `Build Solution` to build your library into a .dll

### Testing your node
1. Have Diiagramr installed on your computer
1. In Diiagramr go to `Tools` > `Libraries`
1. Click on `Open Libraries Folder`
1. Copy your built .dll into the `Plugins` folder
1. Restart Diiagramr
1. You should see your nodes in the node palette
    a. If you don't see your nodes, that means that your code threw an exception. I'm working on providing you with that exception but for now you're in the dark.

### Publishing your library
1. Package your library into a NuGet package
1. Publish you library on your own private NuGet server
1. TODO: How to set up a private NuGet server
1. Share the feed with other Diiagramr users
1. TODO: How to add a feed from the source manager