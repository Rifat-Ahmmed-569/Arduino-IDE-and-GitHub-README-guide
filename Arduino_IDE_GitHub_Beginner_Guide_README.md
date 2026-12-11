# Arduino IDE Beginner Guide

## Using Arduino Uno, Mega 2560, and Nano --- from a GitHub repository to a working board

A beginner-friendly guide for students and first-time makers. It
explains how to install Arduino IDE, identify the correct `.ino` sketch
in a GitHub repository, connect an Arduino board, select the correct
settings, and upload the program.

> **Safety first:** Ask an adult or instructor before connecting
> external power, motors, batteries, relays, or mains-voltage equipment.
> For your first upload, use only the Arduino board and a USB cable.

------------------------------------------------------------------------

## 1. What you will learn

By the end, you should be able to:

1.  Install Arduino IDE on Windows, macOS, or Linux.
2.  Recognize the Arduino Uno, Mega 2560, and Nano.
3.  Download or clone a GitHub repository.
4.  Find the correct `.ino` file.
5.  Select the correct board and COM/serial port.
6.  Verify (compile) and upload a sketch.
7.  Recognize and fix common upload errors.

## 2. What you need

-   A computer with internet access.
-   Arduino IDE 2.
-   One Arduino board: Uno, Mega 2560, or Nano.
-   A USB data cable that fits your board. Some USB cables are
    charge-only and cannot upload code.
-   The board's USB data connection and, if needed, its driver.
-   A GitHub repository containing an Arduino sketch.

### Identify your board

  -----------------------------------------------------------------------
  Board                   How to recognize it     Common USB connector
  ----------------------- ----------------------- -----------------------
  Arduino Uno R3          Medium-sized board; one USB-B
                          large ATmega328P chip   
                          (usually DIP on         
                          genuine/compatible R3   
                          boards)                 

  Arduino Mega 2560       Larger and longer than  USB-B
                          Uno; many pins;         
                          ATmega2560              

  Arduino Nano (classic)  Small narrow board with Mini-USB or Micro-USB,
                          two rows of pins        depending on version
  -----------------------------------------------------------------------

**Important:** There are many compatible boards. The USB connector and
USB-to-serial chip can vary. Check the writing printed on the board and
the seller/manufacturer documentation.

------------------------------------------------------------------------

## 3. Install Arduino IDE

1.  Open the official Arduino Software download page:\
    https://www.arduino.cc/en/software
2.  Download **Arduino IDE 2** for your operating system.
3.  Open the downloaded installer or package.
4.  Follow the installation instructions shown on your computer.
5.  Open Arduino IDE.
6.  If Windows asks to install a USB driver, approve the installation
    when you trust the board/driver source.
7.  Keep Arduino IDE open.

**Video:** Arduino's official getting-started guide includes setup
instructions:\
https://docs.arduino.cc/learn/starting-guide/getting-started-arduino/

## 4. Connect the Arduino board

1.  Place the board on a dry, non-metallic surface.
2.  Use a USB **data** cable to connect the board directly to your
    computer.
3.  Wait a few seconds for the computer to detect it.
4.  In Arduino IDE, open **Tools → Port** (or use the board/port
    selector near the top).
5.  Look for a new port such as `COM3`, `COM4`, or another COM number on
    Windows.
6.  Select the port that appeared when you connected the board.

### If no port appears

-   Try another USB cable. A charge-only cable will not work for
    uploading.
-   Try another USB port on the computer.
-   Disconnect and reconnect the board.
-   Close other programs that may be using the serial port.
-   On some compatible boards, install the USB-to-serial driver
    recommended by the board manufacturer (for example, CH340 or
    CP210x). Download drivers only from the chip or board manufacturer's
    official website.
-   Restart Arduino IDE after installing a driver.

Do not guess a COM port. If unsure, unplug the board, check the Port
list, reconnect it, and see which new port appears.

------------------------------------------------------------------------

## 5. Select the correct board

In Arduino IDE, choose **Tools → Board** or open the board selector.

### Arduino Uno R3

1.  Select **Arduino AVR Boards** if the board package is listed.
2.  Select **Arduino Uno**.
3.  Select the port belonging to your Uno.

### Arduino Mega 2560

1.  Select **Arduino AVR Boards**.
2.  Select **Arduino Mega or Mega 2560**.
3.  Select the correct processor option if the IDE displays one
    (normally **ATmega2560**).
4.  Select the port belonging to your Mega.

### Classic Arduino Nano

1.  Select **Arduino AVR Boards**.
2.  Select **Arduino Nano**.
3.  Open **Tools → Processor**.
4.  Try **ATmega328P** first.
5.  If upload fails with a programmer/initialization or `avrdude` sync
    error on an older Nano, try **ATmega328P (Old Bootloader)**.
6.  Select the port belonging to your Nano.

> **Nano note:** The old-bootloader setting applies to some classic
> Nano-compatible boards. Do not select it automatically for every Nano.
> Newer Nano families (such as Nano Every, Nano 33, and Nano ESP32) use
> different board packages and settings. Check the exact model printed
> on the board.

### If the board package is missing

1.  Open **Tools → Board → Boards Manager** (or click the board selector
    and choose Boards Manager).
2.  Search for **Arduino AVR Boards**.
3.  Install the package published by Arduino.
4.  Return to the board selector and choose your board.

Official board setup reference:\
https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-board-manager/

------------------------------------------------------------------------

## 6. Understand a GitHub repository

A **GitHub repository** (repo) is a project folder stored online. It may
contain source code, images, wiring diagrams, documentation, and other
files.

Example repository layout:

``` text
My-Arduino-Project/
├── README.md
├── docs/
│   └── wiring-diagram.png
├── images/
│   └── project-photo.jpg
└── My-Arduino-Project/
    └── My-Arduino-Project.ino
```

The most important file for a basic Arduino sketch is usually the file
ending in **`.ino`**.

### What is an `.ino` file?

An `.ino` file contains Arduino sketch code. A basic sketch commonly
includes:

-   `#include` lines: add libraries.
-   Global variables: values used by the program.
-   `setup()`: runs once after the board starts or resets.
-   `loop()`: runs repeatedly while the board is powered.

Example:

``` cpp
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(500);
  digitalWrite(LED_BUILTIN, LOW);
  delay(500);
}
```

This example blinks the board's built-in LED on many Arduino boards. LED
pin details can vary by board.

### How to identify the correct `.ino` file

1.  Open the repository page on GitHub.
2.  Read the repository's `README.md` first. Look for **Installation**,
    **Usage**, **Arduino**, **Firmware**, or **Upload** instructions.
3.  Look through the folders for names such as `Arduino`, `firmware`,
    `uno`, `mega`, `nano`, or the project name.
4.  Find files ending in `.ino`.
5.  Check whether the `.ino` filename matches its containing sketch
    folder. Arduino sketches are normally organized in a folder with the
    same name as the main `.ino` file.
6.  Read the README and comments to confirm which board the sketch
    supports.
7.  Check for required libraries and wiring instructions before
    uploading.

**Do not choose a random `.ino` file.** A repository may contain
separate sketches for different boards, sensors, tests, or project
versions. The repository's own instructions take priority.

------------------------------------------------------------------------

## 7. Download a GitHub repository

### Method A --- Download ZIP (easiest for beginners)

1.  Open the GitHub repository in your browser.
2.  Click the green **Code** button.
3.  Choose **Download ZIP**.
4.  Wait for the ZIP file to download.
5.  Open your computer's Downloads folder.
6.  Right-click the ZIP file and choose **Extract All** (Windows), or
    use the archive utility on your operating system.
7.  Open the extracted project folder.
8.  Find the correct `.ino` file using Section 6.

### Method B --- Download one file

1.  Open the `.ino` file on GitHub.
2.  Click **Raw**.
3.  Save the page as a file ending in `.ino` (not `.txt`).
4.  Put it in a folder with the same name as the `.ino` file.

This method may not be enough if the sketch depends on other files in
the repository. Download the whole ZIP when in doubt.

### Method C --- Git clone (optional)

If Git is installed:

``` bash
git clone https://github.com/OWNER/REPOSITORY.git
```

Replace `OWNER` and `REPOSITORY` with the actual GitHub account and
repository names. Beginners can use **Download ZIP** instead.

------------------------------------------------------------------------

## 8. Open the `.ino` file in Arduino IDE

1.  Open Arduino IDE.
2.  Choose **File → Open**.
3.  Browse to the extracted repository folder.
4.  Open the correct `.ino` file.
5.  Check that the sketch name and code appear in the IDE.
6.  If the project has multiple `.ino` tabs, keep them together in the
    same sketch folder.
7.  Read the repository's library and wiring instructions before
    compiling or uploading.

**Important folder rule:** For a normal Arduino sketch, the main file
should be named the same as its sketch folder. Example:
`TrafficLight/TrafficLight.ino`.

------------------------------------------------------------------------

## 9. Install libraries required by the project

A library gives your sketch extra functions for parts such as displays,
sensors, and motors.

1.  Read the repository README and look for a section called
    **Libraries**, **Dependencies**, or **Required libraries**.
2.  In Arduino IDE, open **Sketch → Include Library → Manage
    Libraries**.
3.  Search for the exact library name.
4.  Check the library author/publisher and choose the correct one.
5.  Click **Install**.
6.  Repeat for every required library.
7.  Close and reopen the sketch if the IDE does not recognize the
    library.

If the project provides a library ZIP: 1. Download the ZIP from the
library's trusted source. 2. In Arduino IDE, choose **Sketch → Include
Library → Add .ZIP Library**. 3. Select the downloaded ZIP.

Do not install libraries just because their names look similar. Use the
exact dependencies specified by the project author.

Official library manager guide:\
https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-installing-a-library/

------------------------------------------------------------------------

## 10. Verify the code before uploading

**Verify** means compile the sketch and check for errors. It does not
upload anything to the board.

1.  Confirm the correct `.ino` file is open.
2.  Select the correct board.
3.  Select the correct port.
4.  Click the **Verify** button (checkmark).
5.  Wait for compilation to finish.
6.  If the IDE says **Done compiling**, the code compiled successfully.
7.  If an error appears, read the first error message and check the
    required library, board selection, and code.

A successful compile does not guarantee that the wiring is correct or
that the project will work as expected.

------------------------------------------------------------------------

## 11. Upload the code

1.  Connect the board using the USB data cable.
2.  Select the correct board.
3.  Select the correct port.
4.  Click **Upload** (right-arrow button).
5.  Wait while the IDE compiles and transfers the sketch.
6.  When the IDE reports **Done uploading**, the upload has completed.
7.  Observe the board. The program should start running.

For your first test, use the Blink example:

1.  Choose **File → Examples → 01.Basics → Blink**.
2.  Verify the example.
3.  Upload it.
4.  The built-in LED should blink on boards that support the example as
    written.

------------------------------------------------------------------------

## 12. Common problems and simple fixes

  ------------------------------------------------------------------------------
  Problem                                    What to try
  ------------------------------------------ -----------------------------------
  No port appears                            Try a data cable, another USB port,
                                             and the correct USB driver.

  `avrdude: ser_open(): can't open device`   The selected port may be wrong or
                                             already in use. Reconnect the board
                                             and select the detected port.

  `avrdude: stk500_recv()` or `not in sync`  Check board, port, cable, and
                                             processor. For a classic Nano, try
                                             the Old Bootloader option if
                                             appropriate.

  `exit status 1`                            Read the earlier error lines. This
                                             is a general failure message, not
                                             the actual cause.

  `No such file or directory` for a header   Install the exact missing library
                                             or check that the project files are
                                             in the correct folders.

  Code compiles but board does not behave    Check wiring, power, pin numbers,
  correctly                                  component polarity, and the
                                             project's supported board.

  Upload stops while Serial Monitor is open  Close Serial Monitor and try
                                             uploading again.
  ------------------------------------------------------------------------------

**Never connect a motor, relay, battery, or external supply just to
solve a USB upload problem.** Check the circuit and power requirements
separately.

------------------------------------------------------------------------

## 13. Video lessons and online tutorials

These links are references for learning. Video titles and availability
may change, so use the linked search or official page to select the
appropriate lesson.

### Arduino IDE and board setup

-   [Arduino official --- Getting
    Started](https://docs.arduino.cc/learn/starting-guide/getting-started-arduino/)
-   [Arduino IDE 2 --- Official
    documentation](https://docs.arduino.cc/software/ide-v2/)
-   [YouTube: Arduino IDE 2 beginner tutorial --- install, select board
    and
    upload](https://www.youtube.com/results?search_query=Arduino+IDE+2+beginner+tutorial+install+select+board+upload)
-   [YouTube: Arduino Uno first program / Blink
    tutorial](https://www.youtube.com/results?search_query=Arduino+Uno+first+program+Blink+beginner+tutorial)
-   [YouTube: Arduino Mega 2560 setup and upload
    tutorial](https://www.youtube.com/results?search_query=Arduino+Mega+2560+setup+upload+tutorial)
-   [YouTube: Arduino Nano old bootloader upload
    tutorial](https://www.youtube.com/results?search_query=Arduino+Nano+old+bootloader+upload+tutorial)

### GitHub basics

-   [GitHub Docs --- Downloading files from a
    repository](https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives)
-   [YouTube: How to download a GitHub repository
    ZIP](https://www.youtube.com/results?search_query=how+to+download+GitHub+repository+ZIP+beginner)
-   [YouTube: How to find and open Arduino INO files from
    GitHub](https://www.youtube.com/results?search_query=how+to+open+Arduino+INO+file+from+GitHub)

### KidsMake learning resources

-   [KidsMake --- Website](https://kidsmake.com/)
-   [YouTube: KidsMake Arduino
    tutorials](https://www.youtube.com/results?search_query=KidsMake+Arduino+tutorial)
-   [YouTube: KidsMake Arduino Uno beginner
    projects](https://www.youtube.com/results?search_query=KidsMake+Arduino+Uno+beginner+project)

If a KidsMake link is unavailable in your region or has moved, use the
site's own search/navigation or the YouTube search link above. An online
tutorial may use a different Arduino IDE version; the core steps (select
board, select port, verify, upload) remain similar.

------------------------------------------------------------------------

## 14. Quick checklist before every upload

-   [ ] I read the repository README.
-   [ ] I identified the correct `.ino` file.
-   [ ] I checked which Arduino board the code supports.
-   [ ] I installed the required libraries.
-   [ ] I connected the board with a USB data cable.
-   [ ] I selected the correct board.
-   [ ] I selected the correct processor option, if applicable.
-   [ ] I selected the correct port.
-   [ ] I clicked Verify and checked for compile errors.
-   [ ] I uploaded the code and waited for **Done uploading**.
-   [ ] I checked the wiring and power requirements before connecting
    external hardware.

## 15. Mini practice activity

**Goal:** Upload Blink to an Arduino board.

1.  Connect an Uno, Mega 2560, or classic Nano to your computer.
2.  Open Arduino IDE.
3.  Open **File → Examples → 01.Basics → Blink**.
4.  Select the correct board and port.
5.  Click Verify.
6.  Click Upload.
7.  Watch the built-in LED.
8.  Change `delay(1000)` to `delay(250)`, upload again, and observe the
    difference.

**Think about it:** What happens when the delay value becomes smaller?
What does `setup()` do? Why does `loop()` keep running?

------------------------------------------------------------------------

## 16. References

1.  Arduino --- Software downloads: https://www.arduino.cc/en/software
2.  Arduino --- Getting Started:
    https://docs.arduino.cc/learn/starting-guide/getting-started-arduino/
3.  Arduino --- IDE 2 documentation:
    https://docs.arduino.cc/software/ide-v2/
4.  Arduino --- Boards Manager:
    https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-board-manager/
5.  Arduino --- Library Manager:
    https://docs.arduino.cc/software/ide-v2/tutorials/ide-v2-installing-a-library/
6.  GitHub Docs --- Downloading source code archives:
    https://docs.github.com/en/repositories/working-with-files/using-files/downloading-source-code-archives
7.  KidsMake --- https://kidsmake.com/

------------------------------------------------------------------------

## 17. How to use this README in a new GitHub repository

1.  Create a new repository on GitHub.
2.  Give it a clear name, such as `Arduino-Beginner-Guide`.
3.  Select **Add a README file** when creating the repository, or create
    a new file named `README.md`.
4.  Open this guide file and copy all its contents.
5.  Paste the contents into your repository's `README.md`.
6.  Scroll down and click **Commit changes**.
7.  Add your own project photos, wiring diagrams, and tested video links
    when available.

**Suggested repository structure:**

``` text
Arduino-Beginner-Guide/
├── README.md
├── images/
│   ├── arduino-uno.jpg
│   ├── arduino-mega.jpg
│   └── arduino-nano.jpg
└── examples/
    └── Blink/
        └── Blink.ino
```

**Attribution:** This guide links to official Arduino, GitHub, and
KidsMake learning resources. It is an independent beginner guide, not an
official Arduino or KidsMake publication.
