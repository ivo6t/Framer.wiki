Framer Wiki — Home
Welcome to Framer

Framer is a cross-platform C++/Objective-C++ framework built on SDL2 and SDL2_ttf for creating games, GUI apps, and interactive programs with ease.
It’s designed to be lightweight, OOP-friendly, and works on:

Linux (X11 or Wayland)

macOS (Cocoa)

Windows (Win32/SDL)

Framer handles windows, rendering, text input, and basic UI so you can focus on your app logic.

Features

Cross-platform framework

TextBox input fields ready to use

Custom window management

SDL2 integration for graphics and input

OOP-friendly: Write classes and reuse them across projects

No main() required: Framework is a library

Installation

Clone the repository:
git clone https://github.com/<your-username>/Framer.git
cd Framer
Make the build script executable and run it:
chmod +x run.sh
./run.sh
This builds:

Linux/macOS: libframer.a

Windows: framer.lib

Quick Start
Basic Setup
`#include "includes/framer.h"

int main() {
    x_eleven(true); // Force X11 on Linux
    init();         // Initialize SDL and TTF

    SDL_Window* win = nullptr;
    createWindow("My App", 800, 600, &win);

    TextBox box(100, 100, 300, 40);

    bool running = true;
    SDL_Event e;
    while (running) {
        while (SDL_PollEvent(&e)) {
            if (e.type == SDL_QUIT) running = false;
            box.handleEvent(e);
        }

        SDL_SetRenderDrawColor(gRenderer, 50, 50, 50, 255);
        SDL_RenderClear(gRenderer);

        box.draw();

        SDL_RenderPresent(gRenderer);
    }

    SDL_DestroyRenderer(gRenderer);
    SDL_DestroyWindow(win);
    TTF_Quit();
    SDL_Quit();

    return 0;
}
`Compile and link your program:
`g++ main.cpp -Iincludes -L. -lframer `sdl2-config --cflags --libs` -lSDL2_ttf -o myApp
./myApp
`
<h2 data-start="2131" data-end="2147">API Reference</h2>
<h3 data-start="2149" data-end="2173"><strong data-start="2153" data-end="2173">Global Functions</strong></h3>
<div class="_tableContainer_sk2ct_1"><div tabindex="-1" class="_tableWrapper_sk2ct_13 group flex w-fit flex-col-reverse">
Function | Description
-- | --
void init() | Initializes SDL2 and TTF subsystems
void createWindow(const string& title, int width, int height, SDL_Window** window) | Creates a window and renderer
void x_eleven(bool forceX11) | Forces Linux to use X11 (true) or Wayland (false)

</div></div>
TextBox box(int x, int y, int width, int height);
<p data-start="2642" data-end="2654"><strong data-start="2642" data-end="2654">Methods:</strong></p>
<div class="_tableContainer_sk2ct_1"><div tabindex="-1" class="_tableWrapper_sk2ct_13 group flex w-fit flex-col-reverse">
Method | Description
-- | --
void handleEvent(SDL_Event& e) | Handles keyboard input and updates text
void draw() | Renders the text box and text
string getText() | Returns the current text inside the box

</div></div>
WARNING: this is only tested on linux,fedora,on x11 !
