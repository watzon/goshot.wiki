# Library Usage

Goshot's library provides a flexible and powerful API for creating code screenshots programmatically. This guide covers the main components and how to use them effectively in your Go applications.

## Overview

The library is organized into several main components:

- **Canvas** - The main rendering surface where your code screenshot is composed
- **Chrome** - Window decorations (macOS, Windows, or Linux style)
- **Background** - Various background options (solid colors, gradients, images)
- **Syntax** - Code syntax highlighting and rendering
- **Fonts** - Font management and customization

## Quick Links

- [Canvas Usage](Library-Usage-Canvas) - Learn how to create and configure the canvas
- [Window Chrome](Library-Usage-Chrome) - Customize the window decorations
- [Backgrounds](Library-Usage-Backgrounds) - Different background options and configurations
- [Syntax Highlighting](Library-Usage-Syntax) - Code syntax highlighting and themes
- [Font Management](Library-Usage-Fonts) - Working with fonts and text rendering

## Basic Example

Here's a simple example that demonstrates the basic usage of Goshot:

```go
package main

import (
    "image/color"
    "log"

    "github.com/watzon/goshot/pkg/background"
    "github.com/watzon/goshot/pkg/chrome"
    "github.com/watzon/goshot/pkg/render"
)

func main() {
    // Create a new canvas
    canvas := render.NewCanvas().
        // Add macOS-style window chrome
        SetChrome(chrome.NewMacChrome(chrome.WithTitle("Hello World"))).
        // Set a gradient background
        SetBackground(
            background.NewGradientBackground(
                background.LinearGradient,
                background.GradientStop{Color: color.RGBA{R: 26, G: 27, B: 38, A: 255}, Position: 0},
                background.GradientStop{Color: color.RGBA{R: 40, G: 42, B: 54, A: 255}, Position: 1},
            ).SetAngle(45).SetPadding(40),
        ).
        // Configure code style
        SetCodeStyle(&render.CodeStyle{
            Language:        "go",
            Theme:           "dracula",
            TabWidth:        4,
            ShowLineNumbers: true,
        })

    // Your code to render
    code := `func main() {
        fmt.Println("Hello, World!")
    }`

    // Render to an image
    img, err := canvas.RenderToImage(code)
    if err != nil {
        log.Fatal(err)
    }

    // Save the image to a file
    if err := render.SaveAsPNG(img, "output.png"); err != nil {
        log.Fatal(err)
    }
}
```

## Next Steps

Choose a component from the Quick Links section above to learn more about specific features and capabilities. Each component page includes detailed examples and configuration options.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.