# Image to ASCII

A C application that converts JPG images into ASCII art using pixel brightness analysis. The project uses the Allegro library to display the generated output in a graphical interface.

## Features

- **JPG Image Loading** - Load an image from a predefined file and process its pixel data.
- **Image Resizing** - Automatically resize images while preserving their aspect ratio, with a maximum output resolution of 120 × 90 pixels.
- **ASCII Conversion** - Convert pixel brightness values into corresponding ASCII characters to recreate the image using text.
- **Display Modes** - Choose between dark and light backgrounds, as well as colored and monochrome output.
- **Graphical Interface** - Interact with the application through a mouse-controlled menu.
- **Text Export** - Save the generated ASCII art to a text file when the application is closed.

## Technologies

- C
- Allegro 5
- libjpeg
- Visual Studio
- NuGet

## Usage

Place a JPG image named `image.jpg` in the `ImageFolder` directory and run the application. The program processes the image at startup and displays a menu where you can select the desired display mode.

The generated ASCII art is saved to `ImageFolder/ascii.txt` when the application is closed.
