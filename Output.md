## Output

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
    Username: David Martinez

    QDesktopWidget
        desktop
    QLineEdit
        My Line Edit
            PySide.QtCore.QEvent.Type.MouseButtonPress
                7
    QPushButton
        Btn01
            PySide.QtCore.QEvent.Type.MouseButtonPress
                1
        Btn00
            PySide.QtCore.QEvent.Type.MouseButtonPress
                1
        Btn03
            PySide.QtCore.QEvent.Type.MouseButtonPress
                2
        Btn02
    MainWindow
        <Unknown objectName>

Notice that if a given object doesn't have its `objectName` set, it will be display as `<Unknown objectName>`.