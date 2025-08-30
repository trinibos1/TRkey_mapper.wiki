⚙️ Trkey Wiki - Troubleshooting
If you run into any issues, consult these common solutions.

Connection Problems:

Browser Compatibility: Ensure you're using a Chromium-based browser (Chrome, Edge) as the Web Serial API might not be fully supported elsewhere.

USB Cable: Try a different, known-good USB cable. Some cables are "charge-only" and don't transmit data.

Browser Permissions: When connecting, make sure you grant your browser permission to access the selected serial port.

Baud Rate: Verify that the communication settings on both the web app and your Pico are set to a baud rate of 115200.

Pico Not Responding / UNKNOWN COMMAND:

usb_file_server.py Present: Double-check that you have correctly uploaded the usb_file_server.py script to the root of your Pico's CIRCUITPY drive.

code.py Correctly Calling poll(): Ensure your code.py (or main.py) file imports USBFileServer and is calling file_server.poll() repeatedly within its main while True: loop, as shown in the example code.py in the Getting Started page. Without this, the Pico won't actively listen for commands.

Pico Restart: After updating code.py or usb_file_server.py, the Pico usually restarts automatically. If not, unplug and replug it.

Read-only Filesystem Error:

This error ([Errno 30] Read-only filesystem) typically means the Pico's filesystem is in a read-only state. This can sometimes be resolved by safely ejecting the CIRCUITPY drive from your operating system, or by ensuring the boot.py (if present) is not forcing a read-only state. Sometimes, a full re-flash of CircuitPython can resolve stubborn issues.

UI Glitches:

A simple page refresh (Ctrl+R or F5) in your browser can often resolve transient user interface issues.

JSON Errors:

When manually importing JSON in the "SETTINGS" tab, ensure the structure is strictly valid JSON. Pay attention to quotation marks, commas, brackets, and braces. Refer to the layers.json documentation for the expected format.