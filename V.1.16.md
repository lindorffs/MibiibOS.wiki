Version 1.1.6 introduces a complete tear down and rebuild of kernel.c, os.c, and tty.c.

V1.1.6 features include:
10,240 Byte stack space.

User, Operating System, and Kernel memory spaces. Via char nSpace[size] arrays cleared on kernel initialization.

Streamlined get_input functions.

Limited "file" editing.

Limited "GUI" capabilites including: border(x,y,w,h) and region(x,y,w,h) [clears vga entires]