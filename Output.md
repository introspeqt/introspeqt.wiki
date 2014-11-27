### Structure

The output has the following structure:

    App name: Name of the QApplication
    Username: The currently logged in user

    widgetType
        objectName
            Event name 
                Number of times the event has been triggered

### Example:

    App name: My test application
    Username: ukdmartine

	Window
		TestWindow
			PySide.QtCore.QEvent.Type.MouseButtonPress
				2
			PySide.QtCore.QEvent.Type.Wheel
				11
			PySide.QtCore.QEvent.Type.ContextMenu
				2
	QLineEdit
		My Line Edit
			PySide.QtCore.QEvent.Type.MouseButtonPress
				1
	QPushButton
		Btn01
			PySide.QtCore.QEvent.Type.MouseButtonPress
				1
			PySide.QtCore.QEvent.Type.ContextMenu
				1
		Btn00
			PySide.QtCore.QEvent.Type.MouseButtonPress
				2
			PySide.QtCore.QEvent.Type.Wheel
				7
			PySide.QtCore.QEvent.Type.ContextMenu
				1
		Btn03
		Btn02
			PySide.QtCore.QEvent.Type.Wheel
				4
	QDesktopWidget
		desktop


If a given object doesn't have its `objectName` set, it will be display as `<Unknown objectName>`.