
# ⚙️ Trkey Wiki – Getting Started

Unlock the full potential of Trkey by following these setup steps. This guide assumes you are using a Raspberry Pi Pico-based macropad and a Chromium-based browser.

---

## 1. Essential Tools & Hardware

* **Compatible Web Browser:** Trkey relies on the Web Serial API, best supported by Chromium-based browsers such as **Google Chrome** or **Microsoft Edge**.
* **Trkey Macropad:** A Raspberry Pi Pico-based macropad is required.
* **CircuitPython Firmware:** Make sure your Pico runs the latest stable version of CircuitPython. Installation instructions and downloads are available on the [[CircuitPython website](https://circuitpython.org/downloads)](https://circuitpython.org/downloads).

---

## 2. Prepare Your Pico's “Brain” – `usb_file_server.py`

Your Pico needs a Python script to handle commands from the Trkey Configurator. The `usb_file_server.py` script acts as a USB communication bridge.

### `usb_file_server.py`

```python
import os
import usb_cdc
import supervisor
import time

class USBFileServer:
    """
    A simple CircuitPython file server over USB CDC.
    Supports LIST, DEL, PUT, and GET commands.
    """
    def __init__(self, uart=None):
        self.uart = uart if uart else (usb_cdc.data if hasattr(usb_cdc, 'data') else usb_cdc.console)
        self.buffer = b""
        self.receiving_file = False
        self.file = None
        self.filename = ""

    def poll(self):
        """Call this repeatedly in your main loop."""
        if self.receiving_file:
            self._receive_file_data()
        else:
            self._read_command()

    def _read_command(self):
        while self.uart.in_waiting:
            char = self.uart.read(1)
            if char == b'\r':  # Ignore carriage returns
                continue
            if char == b'\n':
                try:
                    cmd = self.buffer.decode('utf-8').strip()
                    if cmd:
                        self._handle_command(cmd)
                except Exception as e:
                    self.uart.write(b"ERR: " + str(e).encode('utf-8') + b"\n")
                self.buffer = b""
            else:
                self.buffer += char

    def _receive_file_data(self):
        if self.uart.in_waiting:
            self.buffer += self.uart.read(self.uart.in_waiting)

        if b"<EOF>" in self.buffer:
            parts = self.buffer.split(b"<EOF>", 1)
            if self.file:
                self.file.write(parts[0])
                self.file.close()
                self.file = None
            self.receiving_file = False
            self.uart.write(b"FILE RECEIVED\n")
            self.buffer = parts[1]

            if self.buffer.strip():
                try:
                    self._handle_command(self.buffer.decode('utf-8').strip())
                except Exception as e:
                    self.uart.write(b"ERR: " + str(e).encode('utf-8') + b"\n")
                self.buffer = b""
        elif self.file and self.buffer:
            self.file.write(self.buffer)
            self.buffer = b""

    def _handle_command(self, cmd):
        if cmd == "LIST":
            try:
                self.uart.write(b"Files:\n")
                for f in os.listdir("/"):
                    self.uart.write((f + "\n").encode('utf-8'))
                self.uart.write(b"<END>\n")
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        elif cmd.startswith("DEL "):
            fname = cmd[4:].strip()
            try:
                os.remove("/" + fname)
                self.uart.write(b"DELETED\n")
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        elif cmd.startswith("PUT "):
            self.filename = cmd[4:].strip()
            try:
                self.file = open("/" + self.filename, "wb")
                self.receiving_file = True
                self.buffer = b""
                self.uart.write(b"READY\n")
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")

        elif cmd.startswith("GET "):
            fname = cmd[4:].strip()
            try:
                with open("/" + fname, "rb") as f:
                    while chunk := f.read(512):
                        self.uart.write(chunk)
                self.uart.write(b"<EOF>\n")
            except Exception as e:
                self.uart.write(b"ERROR: " + str(e).encode('utf-8') + b"\n")
        else:
            self.uart.write(b"UNKNOWN COMMAND\n")
```

**Notes:**

* Call `USBFileServer.poll()` inside your main loop to keep the communication alive.
* Supported commands:

  * `LIST` → List files
  * `DEL <filename>` → Delete a file
  * `PUT <filename>` → Upload a file
  * `GET <filename>` → Download a file

---

## 3. Configure Your Macropad with JSON

Trkey uses **JSON files** for keymaps, supporting **grid sizes from 2×2 to 5×5** and **up to 5 layers**.

### Example JSON Keymap (3×3, 2 layers)

```json
{
  "grid_size": 3,
  "physical_layout": [
    {"index":0,"row":0,"col":0},{"index":1,"row":0,"col":1},{"index":2,"row":0,"col":2},
    {"index":3,"row":1,"col":0},{"index":4,"row":1,"col":1},{"index":5,"row":1,"col":2},
    {"index":6,"row":2,"col":0},{"index":7,"row":2,"col":1},{"index":8,"row":2,"col":2}
  ],
  "layers": [
    {
      "name": "Layer 0",
      "labels": ["","","","","","","","",""],
      "keys": ["NO_OP","NO_OP","NO_OP","NO_OP","NO_OP","NO_OP","NO_OP","NO_OP","NO_OP"],
      "macros": [
        {"name": "Macro 1", "sequence": "Hello World!"},
        {"name": "Macro 2", "sequence": "control+alt+t"}
      ]
    },
    {
      "name": "Layer 1",
      "labels": ["A","B","C","Vol Up","Vol Down","Mute","","",""],
      "keys": ["A","B","C","VOLUME_INCREMENT","VOLUME_DECREMENT","MUTE","NO_OP","NO_OP","NO_OP"]
    }
  ]
}
```

---

### JSON Rules

1. **`grid_size`** – 2–5 keys per row/column.
2. **`physical_layout`** – Defines each key’s position (`index`, `row`, `col`). Must match `grid_size × grid_size`.
3. **`layers`** – Up to 5 layers:

   * `name` → Layer label
   * `labels` → Optional key labels
   * `keys` → Keycode or `"NO_OP"`
   * `macros` → Optional, `{name, sequence}`

---

### Loading JSON on Pico

```python
import json

with open("/keymap.json", "r") as f:
    keymap = json.load(f)
```

* Use `PUT keymap.json` via `usb_file_server.py` to upload your file.
* Restart the Pico to apply changes.

---

## 4. Example: Using JSON in Firmware

```python
grid_size = keymap["grid_size"]
physical_layout = keymap["physical_layout"]
layers = keymap["layers"]

# Print layout
for key in physical_layout:
    print(f"Index: {key['index']}, Row: {key['row']}, Col: {key['col']}")

# Print layers and key actions
for i, layer in enumerate(layers):
    print(f"\nLayer {i} - {layer['name']}")
    for idx, key_action in enumerate(layer["keys"]):
        label = layer["labels"][idx] if "labels" in layer else ""
        print(f"Key {idx}: Action={key_action}, Label={label}")

# Macros
for layer in layers:
    for macro in layer.get("macros", []):
        print(f"Macro '{macro['name']}' -> Sequence: {macro['sequence']}")

# Helper: Get key action for any layer/key
def get_key_action(layer_idx, key_idx):
    if layer_idx >= len(layers):
        return "NO_OP"
    layer = layers[layer_idx]
    return layer["keys"][key_idx] if key_idx < len(layer["keys"]) else "NO_OP"

# Example: Key press simulation
current_layer = 1
key_pressed = 3
action = get_key_action(current_layer, key_pressed)
print(f"Key Pressed -> Layer {current_layer}, Key {key_pressed}: Action={action}")
```

---

### ✅ Summary

1. **Install CircuitPython** and upload `usb_file_server.py`.
2. **Upload JSON keymap** via `PUT keymap.json`.
3. **Load JSON in your firmware** to assign keycodes and macros.
4. **Use helper functions** to read actions, handle layers, and trigger macros.



---

