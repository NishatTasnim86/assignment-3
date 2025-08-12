OpenGL Shape Drawing – Cyan Square and Triangle
This project is a simple OpenGL program that renders a cyan-colored square and an attached triangle on a white background using modern OpenGL (version 3.3 Core). The application is built with GLFW and GLAD and demonstrates basic shader setup, vertex buffer handling, and input processing.

 Features
Renders a cyan square using two triangles.

Renders an additional cyan triangle above the square (sharing top-left and top-right vertices).

Uses GLFW for window management and GLAD for OpenGL function loading.

White background for clear visibility.

Exits the program when either ESC or N is pressed.

Custom window title: "Nishat Tasnim"

 Requirements
Before building the project, ensure you have:

A C++ compiler that supports C++11 or later

OpenGL 3.3 compatible GPU

GLFW

GLAD

CMake (optional but recommended)

 
 Build Instructions
Using CMake (Recommended)
Create a folder for the build:

bash
Copy
Edit
mkdir build && cd build
Run CMake and build:

bash
Copy
Edit
cmake ..
make
Run the executable:

bash
Copy
Edit
./OpenGLApp
Make sure you link against OpenGL, GLAD, and GLFW in your CMakeLists.txt.

 Controls
Key	Action
ESC	Exit the program
N	Exit the program (N for "Nishat")

 Visual Output
The program will display:

A cyan square centered in the window.

A cyan triangle on top, forming a house-like shape.

All rendering is done in wireframe-free, filled triangle mode.

📋 Notes
Uses OpenGL Core Profile (3.3)

Vertex data is manually provided without using Element Buffer Objects (EBOs)

Minimal error logging for shader compilation

🧑‍💻 Author
Nishat Tasnim
Feel free to customize the code further or expand it with additional shapes and features.