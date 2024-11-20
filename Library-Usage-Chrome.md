# Window Chrome

Window chrome adds decorative elements to your code screenshots, making them look like they're being displayed in a real application window. Goshot provides several window chrome styles and extensive customization options.

## Available Chrome Styles

1. [macOS Style](#macos-style)
2. [Windows 11 Style](#windows-11-style)

## Basic Usage

```go
import (
    "github.com/watzon/goshot/pkg/chrome"
    "github.com/watzon/goshot/pkg/render"
)

// Create a canvas with macOS-style chrome
canvas := render.NewCanvas().
    SetChrome(chrome.NewMacChrome(
        chrome.WithTitle("main.go"),
        chrome.WithDarkMode(true),
    ))
```

## Chrome Options

All chrome styles support these common configuration options:

```go
chrome.WithTitle("my-file.go")      // Set window title
chrome.WithDarkMode(true)           // Enable dark mode
chrome.WithTitleBar(true)           // Show/hide title bar
chrome.WithCornerRadius(10)         // Set window corner radius
```

## macOS Style

The macOS style chrome mimics the appearance of macOS windows, including the iconic traffic light controls.

```go
chrome := chrome.NewMacChrome(
    chrome.WithTitle("main.go"),
    chrome.WithDarkMode(true),
    chrome.WithCornerRadius(6),
)
```

### Customizing macOS Theme

You can customize the appearance by setting a custom theme:

```go
theme := chrome.Theme{
    TitleFont:         "SF Pro",
    TitleBackground:   color.RGBA{R: 40, G: 40, B: 40, A: 255},
    TitleText:         color.RGBA{R: 200, G: 200, B: 200, A: 255},
    ControlsColor:     color.RGBA{R: 255, G: 255, B: 255, A: 255},
    ContentBackground: color.RGBA{R: 30, G: 30, B: 30, A: 255},
    TextColor:         color.RGBA{R: 200, G: 200, B: 200, A: 255},
    DarkTextColor:     color.RGBA{R: 50, G: 50, B: 50, A: 255},
}

chrome := chrome.NewMacChrome(
    chrome.WithTitle("main.go"),
).SetTheme(theme)
```

## Windows 11 Style

The Windows 11 style chrome replicates the modern Windows 11 window appearance.

```go
chrome := chrome.NewWindows11Chrome(
    chrome.WithTitle("main.go"),
    chrome.WithDarkMode(true),
    chrome.WithCornerRadius(8),
)
```

### Customizing Windows 11 Theme

Similar to macOS, you can customize the Windows 11 theme:

```go
theme := chrome.Theme{
    TitleFont:         "Segoe UI",
    TitleBackground:   color.RGBA{R: 32, G: 32, B: 32, A: 255},
    TitleText:         color.RGBA{R: 255, G: 255, B: 255, A: 255},
    ControlsColor:     color.RGBA{R: 255, G: 255, B: 255, A: 255},
    ContentBackground: color.RGBA{R: 25, G: 25, B: 25, A: 255},
    TextColor:         color.RGBA{R: 255, G: 255, B: 255, A: 255},
    DarkTextColor:     color.RGBA{R: 50, G: 50, B: 50, A: 255},
}

chrome := chrome.NewWindows11Chrome(
    chrome.WithTitle("main.go"),
).SetTheme(theme)
```

## Creating Custom Chrome Styles

You can create your own window chrome styles by implementing the `Chrome` interface. This allows you to create unique window decorations that match your specific needs or brand.

### Implementing the Chrome Interface

To create a custom chrome style, you need to implement the following interface:

```go
type Chrome interface {
    // Render renders the window chrome around the given content
    Render(content image.Image) (image.Image, error)

    // MinimumSize returns the minimum size required for the chrome
    MinimumSize() (width, height int)

    // ContentInsets returns the insets for the content area
    ContentInsets() (top, right, bottom, left int)

    // SetTheme sets the theme for the window chrome
    SetTheme(theme Theme) Chrome

    // SetDarkTheme sets the dark theme for the window chrome
    SetDarkTheme(theme Theme) Chrome

    // SetTitle sets the window title
    SetTitle(title string) Chrome

    // SetCornerRadius sets the corner radius for the window
    SetCornerRadius(radius float64) Chrome

    // SetDarkMode enables or disables dark mode
    SetDarkMode(darkMode bool) Chrome

    // SetTitleBar enables or disables the title bar
    SetTitleBar(enabled bool) Chrome

    // DefaultTheme returns the default light theme
    DefaultTheme() Theme

    // DarkTheme returns the default dark theme
    DarkTheme() Theme
}
```

### Example Custom Chrome Implementation

Here's an example of a minimal custom chrome implementation that creates a simple title bar:

```go
package custom

import (
    "image"
    "image/color"
    "image/draw"

    "github.com/watzon/goshot/pkg/chrome"
    "github.com/fogleman/gg"
)

type SimpleChrome struct {
    title        string
    darkMode     bool
    cornerRadius float64
    theme        chrome.Theme
    darkTheme    chrome.Theme
}

func NewSimpleChrome(options ...chrome.ChromeOption) *SimpleChrome {
    c := &SimpleChrome{
        title:        "Untitled",
        darkMode:     false,
        cornerRadius: 6,
        theme: chrome.Theme{
            TitleFont:         "Arial",
            TitleBackground:   color.RGBA{R: 240, G: 240, B: 240, A: 255},
            TitleText:         color.RGBA{R: 0, G: 0, B: 0, A: 255},
            ContentBackground: color.RGBA{R: 255, G: 255, B: 255, A: 255},
        },
        darkTheme: chrome.Theme{
            TitleFont:         "Arial",
            TitleBackground:   color.RGBA{R: 40, G: 40, B: 40, A: 255},
            TitleText:         color.RGBA{R: 255, G: 255, B: 255, A: 255},
            ContentBackground: color.RGBA{R: 30, G: 30, B: 30, A: 255},
        },
    }

    // Apply options
    for _, opt := range options {
        c = opt(c).(*SimpleChrome)
    }

    return c
}

func (c *SimpleChrome) Render(content image.Image) (image.Image, error) {
    // Get content dimensions
    bounds := content.Bounds()
    width, height := bounds.Dx(), bounds.Dy()

    // Add space for title bar
    titleHeight := 30
    totalHeight := height + titleHeight

    // Create context
    dc := gg.NewContext(width, totalHeight)

    // Draw title bar background
    theme := c.currentTheme()
    dc.SetColor(theme.TitleBackground)
    dc.DrawRectangle(0, 0, float64(width), float64(titleHeight))
    dc.Fill()

    // Draw title text
    dc.SetColor(theme.TitleText)
    if err := dc.LoadFontFace(theme.TitleFont, 14); err != nil {
        // Fallback to a basic font if loading fails
        dc.SetFontFace(gg.NewFace(gg.NewDefaultFontFamily(), 14))
    }
    dc.DrawString(c.title, 10, float64(titleHeight)/2+5)

    // Draw content
    draw.Draw(dc.Image(), image.Rect(0, titleHeight, width, totalHeight),
        content, bounds.Min, draw.Over)

    return dc.Image(), nil
}

func (c *SimpleChrome) MinimumSize() (width, height int) {
    return 100, 30 // Minimum size to accommodate title bar
}

func (c *SimpleChrome) ContentInsets() (top, right, bottom, left int) {
    return 30, 0, 0, 0 // 30px top inset for title bar
}

func (c *SimpleChrome) SetTheme(theme chrome.Theme) chrome.Chrome {
    c.theme = theme
    return c
}

func (c *SimpleChrome) SetDarkTheme(theme chrome.Theme) chrome.Chrome {
    c.darkTheme = theme
    return c
}

func (c *SimpleChrome) SetTitle(title string) chrome.Chrome {
    c.title = title
    return c
}

func (c *SimpleChrome) SetCornerRadius(radius float64) chrome.Chrome {
    c.cornerRadius = radius
    return c
}

func (c *SimpleChrome) SetDarkMode(darkMode bool) chrome.Chrome {
    c.darkMode = darkMode
    return c
}

func (c *SimpleChrome) SetTitleBar(enabled bool) chrome.Chrome {
    // In this simple implementation, title bar is always enabled
    return c
}

func (c *SimpleChrome) DefaultTheme() chrome.Theme {
    return c.theme
}

func (c *SimpleChrome) DarkTheme() chrome.Theme {
    return c.darkTheme
}

func (c *SimpleChrome) currentTheme() chrome.Theme {
    if c.darkMode {
        return c.darkTheme
    }
    return c.theme
}
```

### Using Custom Chrome

```go
import (
    "github.com/watzon/goshot/pkg/chrome"
    "github.com/watzon/goshot/pkg/render"
    "./custom" // Your custom chrome package
)

// Create a canvas with custom chrome
canvas := render.NewCanvas().
    SetChrome(custom.NewSimpleChrome(
        chrome.WithTitle("Custom Window"),
        chrome.WithDarkMode(true),
    ))
```

### Best Practices for Custom Chrome

1. **Theme Support**
   - Always implement both light and dark themes
   - Make themes fully customizable
   - Provide sensible defaults

2. **Performance**
   - Cache rendered elements when possible
   - Use efficient drawing operations
   - Consider implementing image buffering for complex decorations

3. **Flexibility**
   - Make your chrome style configurable through options
   - Support all standard chrome features (title, corner radius, etc.)
   - Handle different content sizes gracefully

4. **Error Handling**
   - Gracefully handle font loading failures
   - Provide fallbacks for missing resources
   - Return meaningful error messages

5. **Testing**
   - Test with various content sizes
   - Verify both light and dark mode rendering
   - Ensure proper memory management

## Best Practices

1. **Theme Consistency**
   - Match your chrome style with your target audience or platform
   - Keep dark/light mode consistent with your background and syntax theme
   - Use appropriate corner radius values for each style (6px for macOS, 8px for Windows 11)

2. **Title Bar Content**
   - Use descriptive but concise window titles
   - Include file extensions in titles when showing code files
   - Consider using emoji or icons in titles for visual interest

3. **Performance**
   - Chrome objects can be reused across multiple renderings
   - Pre-configure themes if you're generating multiple screenshots with the same style

## Common Patterns

### Creating a Reusable Chrome Configuration

```go
// Create a reusable chrome configuration
func createChrome(filename string, isDark bool) chrome.Chrome {
    options := []chrome.ChromeOption{
        chrome.WithTitle(filename),
        chrome.WithDarkMode(isDark),
        chrome.WithCornerRadius(6),
    }
    
    return chrome.NewMacChrome(options...)
}

// Use the configuration
canvas := render.NewCanvas().
    SetChrome(createChrome("main.go", true))
```

### Switching Between Light and Dark Themes

```go
chrome := chrome.NewMacChrome(
    chrome.WithTitle("main.go"),
)

// Switch between light and dark modes
func toggleTheme(isDark bool) {
    if isDark {
        chrome.SetDarkMode(true).SetTheme(chrome.DarkTheme())
    } else {
        chrome.SetDarkMode(false).SetTheme(chrome.DefaultTheme())
    }
}
