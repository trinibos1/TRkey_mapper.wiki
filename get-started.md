⚙️ Trkey Wiki - Getting Started
To unlock the full potential of Trkey, follow these setup steps.

1. Essential Tools & Hardware
A Compatible Web Browser: Trkey leverages the Web Serial API, which is best supported by Chromium-based browsers (e.g., Google Chrome, Microsoft Edge).

Your Trkey Macropad: This guide assumes you have a Raspberry Pi Pico-based macropad.

CircuitPython Firmware: Ensure your Pico is running the latest stable version of CircuitPython firmware. You can find installation instructions and downloads on the [CircuitPython website](https://circuitpython.org/downloads).

2. Prepare Your Pico's Brains: usb_file_server.py
Your Pico needs a special Python script to understand and respond to the commands sent by the Trkey Configurator. This script, usb_file_server.py, acts as a communication bridge.

# usb_file_server.py

import os
import usb_cdc
import supervisor # Needed for supervisor.runtime.serial_bytes_available
import time       # Needed for time.sleep

class USBFileServer:
    """
    A simple file server for CircuitPython that communicates over USB CDC.
    It handles LIST, DEL, PUT, and GET commands for managing files on the device.
    """
    def __init__(self, uart=None):
        # Use usb_cdc.data if available (for devices with multiple CDC ports),
        # otherwise fallback to usb_cdc.console (standard REPL/console port).
        self.uart = uart if uart else (usb_cdc.data if hasattr(usb_cdc, 'data') else usb_cdc.console)
        self.buffer = b"" # Buffer to store incoming serial data
        self.receiving_file = False # Flag to indicate if currently receiving file data
        self.file = None # File object for writing incoming data
        self.filename = "" # Name of the file being received

    def poll(self):
        """
        Call this method repeatedly inside your main application loop.
        It checks for incoming commands or continues receiving file data.
        """
        if self.receiving_file:
            self._receive_file_data()
        else:
            self._read_command()

    def _read_command(self):
        """
        Reads incoming bytes from the UART until a newline is encountered,
        then processes the accumulated command.
        """
        # Process all available bytes in the buffer
        while self.uart.in_waiting:
            char = self.uart.read(1)
            # Ignore carriage return characters
            if char == b'\r':
                continue
            # If a newline is found, process the command
            if char == b'\n':
                try:
                    cmd = self.buffer.decode('utf-8').strip() # Decode buffer to string
                    if cmd: # Ensure command is not empty
                        self._handle_command(cmd)
                except Exception as e:
                    # Send error message back over serial if command processing fails
                    self.uart.write(b"ERR: " + str(e).encode('utf-8') + b"\n")
                self.buffer = b"" # Clear buffer after command is handled
            else:
                self.buffer += char # Accumulate characters in buffer

    def _receive_file_data(self):
        """
        Continuously reads data from the UART, appending it to the buffer,
        until the <EOF> marker is detected. Writes data to the opened file.
        """
        if self.uart.in_waiting:
            data = self.uart.read(self.uart.in_waiting)
            self.buffer += data

        # Check if the End-Of-File marker is in the buffer
        if b"<EOF>" in self.buffer:
            # Split the buffer at the first occurrence of <EOF>
            # This handles cases where a new command might follow <EOF> immediately
            parts = self.buffer.split(b"<EOF>", 1)
            if self.file:
                # Write the data before <EOF> to the file
                self.file.write(parts[0])
                self.file.close() # Close the file
                self.file = None # Reset file handle
            self.receiving_file = False # Exit file receiving mode
            self.uart.write(b"FILE RECEIVED\n") # Send acknowledgement
            self.buffer = parts[1] # Keep any data that came after <EOF>

            # Immediately process any leftover commands that were in the buffer after <EOF>
            if self.buffer.strip():
                try:
                    self._handle_command(self.buffer.decode('utf-8').strip())
                except Exception as e:
                    self.uart.write(b"ERR: " + str(e).encode('utf-8') + b"\n")
                self.buffer = b"" # Clear buffer after processing
        else:
            # If <EOF> is not yet found, and there's accumulated data, write it to the file
            if self.file and self.buffer:
                self.file.write(self.buffer)
                self.buffer = b""  # Flush the buffer after writing

    def _handle_command(self, cmd):
        """
        Parses and executes commands received over serial.
        Supported commands: LIST, DEL <filename>, PUT <filename>, GET <filename>.
        """
        if cmd == "LIST":
            try:
                self.uart.write(b"Files:\n")
                for f in os.listdir("/"): # List files in the root directory
                    self.uart.write((f + "\n").encode('utf-8'))
                self.uart.write(b"<END>\n") # Send end marker for listing
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        elif cmd.startswith("DEL "):
            fname = cmd[4:].strip() # Extract filename
            try:
                os.remove("/" + fname) # Delete the file
                self.uart.write(b"DELETED\n") # Send acknowledgement
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        elif cmd.startswith("PUT "):
            self.filename = cmd[4:].strip() # Extract filename
            try:
                # Open file in binary write mode
                self.file = open("/" + self.filename, "wb")
                self.receiving_file = True # Set flag to start receiving file data
                self.buffer = b"" # Clear buffer for incoming file data
                self.uart.write(b"READY\n") # Signal readiness to receive file
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        elif cmd.startswith("GET "):
            fname = cmd[4:].strip() # Extract filename
            try:
                with open("/" + fname, "rb") as f: # Open file in binary read mode
                    while True:
                        chunk = f.read(512) # Read file in chunks
                        if not chunk:
                            break # End of file
                        self.uart.write(chunk) # Send chunk over serial
                self.uart.write(b"<EOF>\n") # Send end marker for file transfer
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        else:
            self.uart.write(b"UNKNOWN COMMAND\n") # Respond for unsupported commands