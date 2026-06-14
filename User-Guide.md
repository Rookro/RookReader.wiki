Welcome to the RookReader User Guide. This document provides detailed information on how to use the application.

## Installation & Setup

Pre-built binaries and installers for RookReader are available on our [GitHub Releases page](https://github.com/Rookro/RookReader/releases/latest).

### Windows

Download the `RookReader_x.x.x_x64-setup.exe` from the Releases page and run the installer.

### Linux

We provide various packages on the Releases page depending on your distribution:
- **Debian/Ubuntu/Mint**: Download the `.deb` file and install via `sudo dpkg -i <filename>`.
- **Fedora/RHEL/openSUSE**: Download the `.rpm` file and install via `sudo dnf install <filename>`.
- **Arch Linux/Manjaro**: Use the provided `PKGBUILD` and `makepkg -si`.
- **Universal**: Download the `.AppImage` file, make it executable (`chmod +x <filename>`), and run it.

## Basic Usage

### Opening Files

You can open supported archive files (zip, rar), PDF documents, EPUB files, and **directories (folders) containing image sequences** by:
- Navigating through the File Navigator in the left pane and clicking on a file or folder.
- Dragging and dropping a file or a folder directly onto the application window. This is especially useful for quickly viewing a folder full of downloaded manga or comic images without needing to archive them first.

### Reader Layout

The reader is made up of three areas:
- **Side panels** (left): switch between them with the side tabs. Click a tab to open its panel. Clicking the **active tab** again collapses the panel, and clicking once more reopens it — useful for maximizing the reading area.
  - **File Navigator** — browse folders and open files.
  - **Pages** — jump to any page using thumbnail previews.
  - **History** — recently read books (shown when reading history is enabled).
- **Reading area** (center) — where pages are displayed.
- **Page slider** (bottom) — drag to quickly jump to any page in the current book.

The **direction toggle button** in the top app bar switches the reading/spread direction between **Right-to-Left** (for Japanese comics) and **Left-to-Right** at any time.

### Keyboard Shortcuts & Controls

| Action | Mouse | Keyboard |
| :--- | :--- | :--- |
| **Next Page** | Left-click (image area) or Scroll Down | `Left Arrow` or `Right Arrow` |
| **Previous Page** | Right-click (image area) or Scroll Up | `Right Arrow` or `Left Arrow` |

> [!NOTE]
> The behavior of the `Left Arrow` and `Right Arrow` keys adapts automatically based on the reading direction (Right-to-Left vs. Left-to-Right) selected via the toggle button in the top app bar. For Japanese vertical reading (Right-to-Left), the Left Arrow goes to the Next Page, and the Right Arrow goes to the Previous Page.

## Page Display

### Two-Page Spread

RookReader can display two pages side by side, like an open book. Use the **direction toggle button** in the top app bar to switch the spread direction, and fine-tune the behavior in **Settings → Reader** — including whether the cover (first page) is shown on its own rather than paired.

### Magnifier (Loupe)

Magnify part of a page to read small text or inspect fine detail. Press the configured key or mouse button — the **middle mouse button** by default — to toggle the loupe on, then move the cursor over the page to magnify the area under it. Press again to turn it off. You can change the **zoom level**, the **size (radius)**, and the **toggle key/button** in **Settings → Reader**.

## Continuous Reading (Auto-open Adjacent Book)

When you reach the end of a volume in a multi-volume series, RookReader can automatically open the **next book** so you can keep reading without returning to the bookshelf or file list. Paging back from the first page opens the **previous book**.

Choose a mode under **Settings → Reader → Auto-open Adjacent Book**:

| Mode | Behavior |
| :--- | :--- |
| **Off** | Do nothing at the start/end of a book (the page simply stops). |
| **Ask before opening** | Show a confirmation dialog before opening the adjacent book. *(Default)* |
| **Auto-open** | Open the adjacent book immediately. |

- Turning the page forward on the **last page** opens the next book on its **first page**; turning back on the **first page** opens the previous book on its **last page**. This works with clicks, the scroll wheel, and the arrow keys. A short notification appears while the book is opening.
- **Which book is opened next?** It depends on how the current book was opened:
  - **From a Bookshelf**: If the book belongs to a registered **series**, the next/previous **volume** in the series is opened. Otherwise, the next/previous book in the bookshelf's current **sort order** is used.
  - **From the File Navigator, History, drag & drop, or restored on startup**: The next/previous item in the **same folder** is opened (image folders are included), following the File Navigator's current sort order.

> [!NOTE]
> If there is no adjacent book to open, a "No next book found." (or "No previous book found.") message is shown and you stay on the current page. This feature applies to the comic / image reader (ZIP, RAR, PDF, and image folders); the EPUB novel reader is not covered yet.

## Bookshelf Management

Organize your library using the Bookshelf feature.
- **Create a Bookshelf**: Click the "New Bookshelf" button and give it a name and a custom icon.
- **Add Books**: Browse your local files and add them to a specific bookshelf. Alternatively, you can **drag and drop** files and folders directly from your computer into an open bookshelf to instantly add them to your collection.
- **Sort and Search**: Quickly find books using the search bar or sort them by name or date added.

### Series

Group the volumes of the same title into a **series**. A series appears as a single cover on the bookshelf; open it to see its volumes, and use **Edit Series Order** to arrange them in reading order. Opening a series volume from the bookshelf lets *Auto-open Adjacent Book* follow the correct volume order, regardless of file names.

## Tagging System

Categorize your collection using tags.
- Create custom tags and assign them to books.
- Use tags to filter your library and easily navigate through large collections.

## Reading History & Resume

When **reading history** is enabled (Settings → Reader), RookReader remembers the books you open and the page you stopped on, so reopening a book resumes from where you left off. You can browse and reopen recently read books from the **History** panel in the reader.

## Novels (EPUB)

RookReader opens EPUB files in a dedicated text reader. You can adjust the **font family** and **font size** for novels in **Settings → Reader**.

> [!WARNING]
> EPUB support is currently **experimental**. Complex formatting or custom styling may not render perfectly yet.

## Settings & Customization

Settings are grouped into tabs: **General, Bookshelf, File Navigator, Reader, Rendering, Developer,** and **About**. Highlights include:

- **Theme**: Switch between Light and Dark mode (or follow the system theme).
- **Language**: Switch the interface language (English / 日本語).
- **Startup**: Choose the initial view (Reader or Bookshelf), restore the last opened book, and check for updates on launch.
- **Reading / Spread Direction**: Change the page spread direction instantly with the direction toggle button in the top app bar.
- **Auto-open Adjacent Book**: Continue to the next/previous book at the end/start of a book — see **Continuous Reading** above.
- **Magnifier (Loupe)**: Adjust the zoom level, size, and toggle key/button — see **Magnifier (Loupe)** above.
- **Reading History**: Enable or disable tracking of your reading progress and recently read books.
- **File Navigator**: Set a Home directory, the default sort order, and optionally watch the current folder for file changes.
- **Performance & Rendering** (Rendering tab): Show low-resolution previews while pages load, tune the image cache size and page preload count, set the PDF rendering resolution and maximum image height, and pick the image resampling method.
