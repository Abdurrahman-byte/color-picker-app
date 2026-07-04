Color Picker App (Tkinter)

A simple Python GUI application built with Tkinter that allows users to open a color selection dialog and choose a color.



Overview

The Color Picker App demonstrates how to use Tkinter's built-in `colorchooser` module to allow users to select colors through a graphical interface.

When a user clicks the button, a color selection window appears. The application then retrieves and displays information about the selected color.

This project serves as an introduction to dialog boxes and user-driven color selection in GUI applications.



Features

* 🎨 Open a color selection dialog
* 🖱️ Simple button-based interface
* 📋 Retrieve RGB color values
* 🔢 Retrieve hexadecimal color codes
* 🖼️ Beginner-friendly GUI design



Technologies Used

* Python 3
* Tkinter
* Tkinter Color Chooser



How to Run

1. Clone the repository

```bash id="color1"
git clone https://github.com/Abdurrahman-byte/color-picker-app.git
```

2. Navigate into the project folder

```bash id="color2"
cd color-picker-app
```

3. Run the application

```bash id="color3"
python main.py
```



How to Use

1. Launch the application.
2. Click the **Open** button.
3. Select a color from the color picker dialog.
4. View the selected color information in the console.

### Example Output

```text id="color4"
((255.0, 0.0, 0.0), '#ff0000')

#ff0000
```



Project Structure

```text id="color5"
color-picker-app/
│
├── main.py
└── README.md
```



Concepts Practiced

This project helped reinforce:

* GUI development with Tkinter
* Working with dialog windows
* Using the Color Chooser module
* Event-driven programming
* Handling user-selected values
* Working with RGB and hexadecimal color formats



How It Works

The application:

1. Creates a GUI window.
2. Displays a button.
3. Opens a color chooser dialog when clicked.
4. Retrieves the selected color.
5. Displays:

   * RGB values
   * Hexadecimal color code



Future Improvements

* 🎨 Change the window background to the selected color
* 🖌️ Preview selected colors inside the GUI
* 📋 Copy hex color codes to clipboard
* 🏷️ Display color values in labels
* 🌈 Create a color palette generator
* 🎨 Build a simple paint application



Known Limitations

* Selected colors are printed to the console only
* No color preview inside the GUI
* No color history tracking
* Basic interface design



Author

Abdurrahman

Python Developer | Aspiring AI/ML Engineer



Project Goal

This project was built to learn how to use Tkinter dialog boxes and work with user-selected color values. It demonstrates how graphical applications can collect and process input through built-in GUI tools.
