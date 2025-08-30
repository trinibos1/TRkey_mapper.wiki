⚙️ Trkey Wiki - Technical Details
How It All Works (Architecture & Data Flow)
Trkey's architecture seamlessly integrates a client-side web application with a CircuitPython-powered device. Here's a breakdown of the data flow:

User Interaction (Frontend):

You interact with the Trkey web application (running in your browser) to design your keymaps, configure your physical layout, and create macros.

All these settings are dynamically managed within the browser's React state.

Configuration Persistence (Browser Local Storage):

Your customized configuration (keymaps, layouts, macros, number of layers, grid size) can be saved directly in your browser's localStorage. This allows you to close and reopen the application without losing your work.

Generating the Blueprint (layers.json):

When you're satisfied with your settings, the web application generates a layers.json file. This JSON file is a comprehensive text-based blueprint of your macropad's desired behavior.

Transfer to Pico (Web Serial API):

Using the Web Serial API, the layers.json file is transferred directly from your browser to your Raspberry Pi Pico via a USB serial connection.

This communication involves specific commands (PUT, GET, DEL, LIST) and robust error handling to ensure reliable file transfer.

Pico Learns Your Commands (Firmware code.py):

The code.py (or main.py) script running on your Pico device is the brain that receives and interprets this layers.json file.

It parses the JSON data to understand the grid_size, physical_layout, layers (with their labels and keys), and macros.

Based on your configuration, the Pico's firmware then translates physical button presses into appropriate USB HID reports (keyboard keycodes, mouse movements/clicks, media controls, or macro executions) that your computer understands.

Detailed Serial Protocol (Pico Firmware)
The communication between the Trkey Configurator and your Pico relies on a custom serial protocol handled by the usb_file_server.py script running on your CircuitPython device.

The usb_file_server.py script creates a USBFileServer instance that continuously monitors the USB serial port for incoming data.

Key Components of usb_file_server.py:
USBFileServer.__init__(self, uart=None): Initializes the server, prioritizing usb_cdc.data for communication if available, otherwise defaulting to usb_cdc.console. This is the channel for sending and receiving commands and data.

USBFileServer.poll(self): This method is crucial and must be called repeatedly within your Pico's main code.py loop. It intelligently switches between reading incoming commands and receiving file data.

USBFileServer._read_command(self): Actively listens for characters on the serial port, buffering them until a newline character (\n) is received, indicating the end of a command.

USBFileServer._receive_file_data(self): Activated when receiving a file. It reads all incoming data, writes it to the open file, and crucially, watches for the <EOF> marker to finalize the file write.

Supported Commands & Responses:
The _handle_command(self, cmd) method interprets and executes specific string-based commands from the Trkey Configurator:

LIST Command:

Sent by Configurator: LIST\n

Pico Action: Lists all non-hidden files in the root directory.

Pico Response: A list of file names, each on a new line, ending with <END>\n.

DEL <filename> Command:

Sent by Configurator: DEL layers.json\n

Pico Action: Deletes the specified file.

Pico Response: DELETED\n (on success) or ERROR: <error_message>\n (on failure).

PUT <filename> Command:

Sent by Configurator (Phase 1): PUT layers.json\n

Pico Action (Phase 1): Opens the file for writing and sends READY\n.

Sent by Configurator (Phase 2): Sends the file content, followed by \n<EOF>\n.

Pico Action (Phase 2): Writes the data to the file and closes it upon detecting <EOF>.

Pico Response: FILE RECEIVED\n (on successful transfer) or ERROR: <error_message>\n (on failure).

GET <filename> Command:

Sent by Configurator: GET layers.json\n

Pico Action: Reads the file content in chunks.

Pico Response: Streams the file content back over serial, followed by \n<EOF>\n.