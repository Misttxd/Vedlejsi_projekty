# Task Manager (Qt)

A desktop task management application created in C++ and Qt Widgets. The project brings the task manager concept to a native Qt interface.

## Functionality Description
- Displays a main window with a header, sidebar, and task list.
- Allows new tasks to be added through a separate dialog.
- Supports the **All Tasks**, **Today**, and **Important** filters.
- Tasks are represented by a custom `TaskCard` component.
- Includes a settings dialog and theme switching.
- Works with task completion dates and categories.

## Technologies
- C++17
- Qt Widgets
- qmake

## Files
- **main.cpp**: The application entry point.
- **mainwindow.\***: The main window and task filtering logic.
- **taskdialog.***: A dialog for creating a new task.
- **settingsdialog.***: The settings dialog.
- **taskcard.***: A component for displaying a single task.
- **task.h**: The task data structure.

## Building and Running

The **Qt 5** (or **Qt 6**) framework with the **qmake** tool must be installed to run the application.

### Building from the command line:
1. Generate a Makefile using qmake:
   ```bash
   qmake PROJECT.pro
   ```
2. Run the build (using `nmake` or `mingw32-make` on Windows, `make` on Linux):
   ```bash
   make
   ```
3. Run the resulting executable:
   ```bash
   ./PROJECT
   ```

The application can also be easily opened and run in the **Qt Creator** integrated development environment by opening `PROJECT.pro`.

