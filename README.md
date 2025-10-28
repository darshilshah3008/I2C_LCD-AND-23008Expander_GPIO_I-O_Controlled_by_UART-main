# I²C LCD & MCP23008 GPIO Expander Controlled by UART

This project enables controlling a graphical/text LCD and a parallel I/O expander (MCP23008) via UART commands over I²C.  
It allows a microcontroller to send UART commands which then drive an LCD and manage multiple GPIO pins using the MCP23008 I²C port-expander.

---

## ✅ Features

- I²C communication with LCD module  
- I²C control of MCP23008 8-bit GPIO expander  
- UART command interface for external host (PC / serial terminal)  
- Dynamic GPIO switching (input/output) and LCD updates  
- Expand microcontroller I/O capacity using I²C bus  
- Easy command syntax for controlling display and I/O from the terminal  

---

## 🛠️ Hardware Overview

- **LCD (I²C interface)** – displays status, messages, or GPIO states  
- **MCP23008 GPIO expander** – connected via I²C, provides 8 additional I/O pins  
- **Microcontroller** – receives UART commands, communicates with I²C bus  
- **UART interface** – PC/host sends commands over serial to control both LCD and expander  
- **I²C bus** – shared by LCD and MCP23008 (SDA & SCL lines)  

---

## 🔍 Software Overview

### Key Functionality
- Initialize I²C bus, LCD and MCP23008  
- Configure MCP23008 pins as input or output at runtime  
- UART parsing: accept commands to write to LCD, read/write GPIO pins, set direction  
- Display feedback/status on LCD and/or serial terminal  
- Abstraction layer to simplify I²C expander and LCD operations  

### Example Usage
- Set pin 0 of MCP23008 to output and turn it ON  
- Read input state of pin 3 on MCP23008  
- Write message to LCD: “GPIO Status: OK”  
- Toggle multiple GPIOs via a single UART command  
