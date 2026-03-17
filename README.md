![header minitalk](assets/header_minitalk.png)

Minitalk is an introductory 42 School project focused on inter-process communication (IPC) in UNIX systems.

Its main goal is to build a small data exchange system by creating two separate programs: a client and a server.

All communication between these programs must be handled asynchronously using only the SIGUSR1 and SIGUSR2 UNIX signals.

### How It Works
In Minitalk, the client encodes characters into binary form and sends them to the server one bit at a time using signals.

The server starts first, prints its process ID (PID), and then waits continuously for incoming messages.
​
The client takes the server PID and a text message as arguments, then sends the message bit by bit using the allowed signals.

### Build and Usage
The project is compiled from the root directory with make, which generates the required executables.

To test it, first run ./server to display the server PID in the terminal.
​
Then, in another terminal, run ./client <PID> "Message" to send a message to the server.