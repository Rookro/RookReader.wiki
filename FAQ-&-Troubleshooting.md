## Frequently Asked Questions

### Where is my data (database and settings) saved?
RookReader stores its application data (including the SQLite database for bookshelves and settings) in your operating system's standard application data directory:
- **Windows**: `C:\Users\<YourUser>\AppData\Roaming\io.github.rookro.rookreader`
- **Linux**: `~/.local/share/io.github.rookro.rookreader` (or `$XDG_DATA_HOME/io.github.rookro.rookreader`)

### The EPUB novel reading feature is not displaying correctly.
The EPUB support is currently an **experimental feature**. Complex formatting, custom CSS, or certain text alignments might not render perfectly yet. We are actively working on improving the EPUB parser and rendering engine.

### Does RookReader support Left-to-Right reading?
Yes. While optimized for right-to-left Japanese content, you can easily switch the reading direction at any time. Simply click the direction toggle button located in the top app bar while reading a book.

## Troubleshooting

### Application crashes on startup (Linux)
Ensure that you have all the required dependencies installed, such as WebKit2GTK. If you are using an AppImage, you may need to install `libfuse2` depending on your distribution version.

### Blank screen or window does not appear (Linux AppImage)
Depending on your Wayland/X11 environment, the AppImage might fail to render the window correctly, resulting in a blank white screen or the window not appearing at all. 
If you encounter this issue, try running the AppImage from the terminal with the following environment variable:
```bash
LD_PRELOAD=/usr/lib/libwayland-client.so ./RookReader_x.x.x_amd64.AppImage
```
Alternatively, we recommend trying a distribution-specific package (such as `.deb` or `.rpm`) instead of the AppImage.

### Where can I find error logs?
You can view the application logs to diagnose issues.
- In Development mode, logs are printed to the terminal console.
- In Production, critical errors and logs are written to a log file. You can find the `logs` directory in the following locations depending on your OS:
  - **Windows**: `C:\Users\<YourUser>\AppData\Local\io.github.rookro.rookreader\logs`
  - **Linux**: `~/.local/share/io.github.rookro.rookreader/logs` (or `$XDG_DATA_HOME/io.github.rookro.rookreader/logs`)
