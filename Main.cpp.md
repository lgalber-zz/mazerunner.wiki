The project uses the GLFW library, Open Source, multi-platform library for OpenGL. It provides a simple API for creating windows, contexts and surfaces, receiving input and events.
Also the OpenGL Extension Wrangler Library (GLEW), that is a cross-platform open-source C/C++ extension loading library. GLEW provides efficient run-time mechanisms for determining which Open GL extensions are supported on the target platform.


We declare the functions prototypes to interact with the keyboard and mouse.
* void keyCallback(GLFWwindow* window, int key, int scancode, int action, int mode);
* void mouseCallback(GLFWwindow* window, double xpos, double ypos);
* void scrollCallback(GLFWwindow* window, double xoffset, double yoffset);

GLFW library is going to bind to this functions through the glfwSetKeyCallback, glfwSetCursorPosCallback, glfwSetScrollCallback functions respectively.

 
