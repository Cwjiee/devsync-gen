# DevSync Gen

A lightweight Bash utility designed to streamline full-stack local development. This tool generates a dynamic `Makefile` that concurrently runs both your backend server and frontend client, handles process management, and provides beautifully formatted, color-coded terminal output.

## Description

Managing multiple terminal windows for a full-stack application can be tedious. This script automates the creation of a `Makefile` that solves common local development headaches:
* **Concurrent Execution:** Runs both the server and client in the background from a single terminal window.
* **Smart Initialization:** Automatically waits for your backend server port to be active before launching the frontend client using `nc` (netcat).
* **Log Prefixing:** Clearly separates backend and frontend logs using color-coded prefixes (Cyan for server, Magenta for client).
* **Graceful Cleanup:** Monitors both processes and automatically kills both the server and the client when you stop the command or if one of the processes crashes.
* **State Saving:** Saves your inputs to a `.makefile-gen-config` file for future reference.

## Prerequisites

To use the generated `Makefile`, your system must have the following Unix utilities installed (most are default on macOS and Linux):
* `bash`
* `make`
* `nc` (netcat - used for checking port availability)
* `sed` (macOS/BSD version used by default)

*Note: This script is designed for macOS/Linux environments and requires WSL or Git Bash to run on Windows.*

## Setup

1. Place the `makefile_generation` script in the root directory of your full-stack project.
2. Make the script executable by running the following command in your terminal:
   ```bash
   chmod +x makefile_generation
   ```

## Usage

### 1. Generate the Makefile
Run the interactive generation script:
```bash
./makefile_generation
```
The script will prompt you for the details of your stack. Example inputs:
* **input server command:** `python server.py` (or `npm run start:dev`, `go run main.go`, etc.)
* **input client command:** `npm run dev` (or `yarn dev`)
* **which port will the server use:** `8000` (the script uses this to know when the backend is ready)
* **input backend directory:** `backend` (or `.` if at the root)
* **input frontend directory:** `frontend` (or `.` if at the root)

*Note: If a `Makefile` already exists in the directory, the script will abort to prevent overwriting it.*

### 2. Start Development
Once the `Makefile` is generated, simply run:
```bash
make dev
```
This will initialize your environment, boot up the backend, wait for it to be ready on the specified port, and then launch the frontend. Press `Ctrl+C` at any time to safely shut down both processes.
