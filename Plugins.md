You are able to create and load plugins to UBUCON.
This possibility is a real amazing feature you can have, because QML is really awesome ;-)  

At the moment there are only a few functions that we can call on from QML.

```c++
    Q_INVOKABLE QString CreateUuid();
    Q_INVOKABLE QString GetPluginDir();

```
There are also a couple of properties you can use in QML.  
```c++
    Q_PROPERTY(QString lastError READ lastError WRITE setLastError NOTIFY lastErrorChanged)
    Q_PROPERTY(MenuModel *menuModel READ getMenuModel CONSTANT)
    Q_PROPERTY(QString version READ getVersion CONSTANT)
    Q_PROPERTY(QString message READ getMessage CONSTANT)
    Q_PROPERTY(bool writepermission READ getWritepermission CONSTANT)

```

Let us know if you require more native methods.

To create a plugin you have to create a new folder under the data directory /storage/emulated/0/crowdware/shift/plugins.
In the following case I have created a folder named Diaspora.
Inside of this directory I have created a plugin-description file named *plugin.qml* (this file should exactly be named like this).

```qml
import at.crowdware.backend 1.0

Plugin 
{
    title: "MyPlugin"
    source: backend.GetPluginDir() + "/MyPlugin/myplugin.qml"
}
```

The plugin itself will also be stored in a QML file. I named it myplugin.qml for this example.
```qml
import QtQuick 2.12
import QtQuick.Layouts 1.12
import QtQuick.Controls 2.12
import QtQuick.Controls.Material 2.12
import at.crowdware.backend 1.0

Page 
{
	id: page
	title: "MyPlugin"

	Text 
	{	
		id: caption	
		anchors.top: parent.top
		anchors.left: parent.left
		anchors.right: parent.right
	   	text: "MyPlugin is a sample plugin."
	   	font.pixelSize: page.height / 40
		anchors.topMargin: page.width / 20
		anchors.leftMargin: page.width / 10
		anchors.rightMargin: page.width / 10
		wrapMode: Text.WordWrap
	}

	Button
	{
		anchors.bottom: parent.bottom
                font.pointSize: 20
		anchors.leftMargin: page.width / 10
		anchors.rightMargin: page.width / 10
		anchors.bottomMargin: page.width / 20
     	        anchors.left: parent.left
                anchors.right: parent.right
		height: page.height / 8
                text: "CLICK ME"
		Material.background: Material.Blue
		
		onClicked: caption.text = "Button pressed"
	}
}
```