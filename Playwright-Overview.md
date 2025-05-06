Welcome to my playwright wiki!

Automation Testing Overview


Automation Tools

Playwright Overview:
Playwright is a Microsoft developed open source automation framework used to test and automate the web applications.

Why use playwright
Open Source
Cross Browser and cross platform compatibility
used with multiple programming language
page context isolation
supports headless testing
screenshots 

Installing using command prompt in windows
command: node -v
Command: npm init playwright@latest and follow the instructions

playwright advantages over selenium
Playwright bundles the browser binaries directly with its library, giving
it more direct control over browser behavior. Instead of relying on an external
WebDriver server, Playwright communicates directly with the browser instances.

Playwright uses a single connection to the browser and sends commands over that
connection as needed. This allows for faster and more efficient communication
between your test script and the browser. Rather than sending each interaction as a
separate HTTP request, Playwright can batch multiple actions together, reducing
overhead.

Playwrights use WebSocket-based protocol for communication between the client
(your test script) and the server (Playwright server). This architecture is one of the
key factors contributing to Playwright's efficiency and speed. When you start a test
using Playwright, your test script uses a WebSocket connection to transmit
commands to the Playwright server. These commands, which direct the server to
perform different tasks like visiting a URL, interacting with objects, or capturing
screenshots, are often transmitted in JSON format.

