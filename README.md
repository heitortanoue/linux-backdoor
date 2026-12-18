# Kernel Module for Keyboard Capture and Video Memory Snapshot via Socket

This is a Linux kernel module that captures keyboard events as well as screen snapshots and sends those events to another machine over a network socket.

## Prerequisites

- Linux operating system.
- Configured kernel development environment.

## Installation

1. Download the module source code to your machine.
2. Open a terminal and navigate to the directory where the module source code is located.
3. Build the module by running `make`.
4. Load the module into the kernel using `make install`.
5. Check the kernel logs to verify that the module loaded properly.

## Usage

Once installed and loaded, the module begins capturing keyboard events. Events are sent to another machine over a network socket. To consume the sent data, you must run a socket server on the target machine.

## Socket Server Setup

1. On the target machine, run a socket server to receive keyboard events.
2. Configure the server to listen for network connections on the port specified in the kernel module.
3. Receive the data sent by the module and process it according to your needs.

## Uninstallation

1. To remove the module from the kernel, run `make uninstall`.
2. Check the kernel logs to confirm that the module was removed cleanly.

## Notes

- This module is provided strictly for educational and demonstration purposes. Unauthorized use of keyboard capture functionality is strictly prohibited and may violate others' privacy.
- Make sure to comply with all applicable laws and regulations when using this module.
- The authors take no responsibility for any misuse or illegal use of this module.

## Authors

- Beatriz Cardoso de Oliveira - 12566400.
- Beatriz Aimee Teixeira Furtado Braga - 12547934.
- Heitor Tanoue de Mello - 12547260.

## Previous Versions (Deprecated)

This repository also includes a `deprecated` folder containing earlier versions of the code that do not work properly. In that earlier attempt, reading the video memory snapshot used the `fb0` framebuffer and the server was embedded in the kernel. However, those earlier versions had issues and were discarded.

## Changes in the Final Code

The final version of this module includes the following changes:

- Added a keylogger: the keylogger buffers keystroke information and sends it when the user presses the "Enter" key.
- Sending a screenshot every 10 seconds: screen capture is performed via a terminal command invocation that takes a screenshot, running in userspace.
- The server in this version also runs in userspace.

## Receiver Code

Additionally, the repository contains a file named `receiver.c`, which receives the sent events and must be compiled with the `-lX11` flag. This file contains the logic to receive data from the module and process it as needed.

https://github.com/totoi690/linux-backdoor/tree/master
