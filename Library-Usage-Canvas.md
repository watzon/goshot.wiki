# Canvas

The Canvas is the core component of Goshot that brings together all other components to create your code screenshots. It manages the rendering process and provides a fluent interface for configuration.

## Basic Usage

```go
import (
    "github.com/watzon/goshot/pkg/render"
    "github.com/watzon/goshot/pkg/chrome"
    "github.com/watzon/goshot/pkg/background"
)

// Create a new canvas with default settings
canvas := render.NewCanvas()

// Configure the canvas
canvas.SetChrome(chrome.NewMacChrome(chrome.WithTitle("main.go"))).
    SetBackground(background.NewColorBackground().
        SetColor(color.RGBA{R: 30, G: 30, B: 30, A: 255})).
    SetCodeStyle(&render.CodeStyle{
        Theme:           "dracula",
        Language:        "go",
        TabWidth:        4,
        ShowLineNumbers: true,
    })

// Render code to an image
code := `func main() {
    fmt.Println("Hello, World!")
}`

img, err := canvas.RenderToImage(code)
if err != nil {
    log.Fatal(err)
}

// Save the image
err = render.SaveAsPNG(img, "output.png")
if err != nil {
    log.Fatal(err)
}
```

## Code Style Configuration

The `CodeStyle` struct provides various options for customizing code appearance:

```go
style := &render.CodeStyle{
    Theme:               "dracula",    // Syntax highlighting theme
    Language:            "go",         // Programming language
    TabWidth:            4,            // Number of spaces per tab
    ShowLineNumbers:     true,         // Show line numbers
    LineNumberRange: render.LineRange{ // Custom line number range
        Start: 10,
        End:   20,
    },
    LineHighlightRanges: []render.LineRange{ // Highlight specific lines
        {Start: 12, End: 15},
        {Start: 18, End: 18},
    },
}

canvas.SetCodeStyle(style)
```

### Available Options

- **Theme**: The syntax highlighting theme (e.g., "dracula", "monokai", etc.)
- **Language**: The programming language for syntax highlighting
- **TabWidth**: Number of spaces to use for tab characters
- **ShowLineNumbers**: Whether to display line numbers
- **LineNumberRange**: Custom range for line numbering
- **LineHighlightRanges**: Ranges of lines to highlight

## Rendering Process

The canvas follows this rendering order:

1. Code syntax highlighting and rendering
2. Window chrome application (if set)
3. Background rendering (if set)

## Export Options

Goshot supports multiple export formats:

```go
// Export as PNG (recommended for code screenshots)
render.SaveAsPNG(img, "output.png")

// Export as JPEG (smaller file size, but may affect text quality)
render.SaveAsJPEG(img, "output.jpg")
```

## Best Practices

1. **Memory Management**
   ```go
   // Reuse the canvas for multiple renderings
   canvas := render.NewCanvas().
       SetChrome(chrome.NewMacChrome()).
       SetBackground(background.NewColorBackground())

   // Render multiple files
   for _, file := range files {
       img, _ := canvas.RenderToImage(file.Content)
       render.SaveAsPNG(img, file.OutputPath)
   }
   ```

2. **Error Handling**
   ```go
   img, err := canvas.RenderToImage(code)
   if err != nil {
       switch {
       case strings.Contains(err.Error(), "highlighting"):
           // Handle syntax highlighting errors
           log.Printf("Syntax error: %v", err)
       case strings.Contains(err.Error(), "chrome"):
           // Handle chrome rendering errors
           log.Printf("Chrome error: %v", err)
       default:
           // Handle other errors
           log.Printf("Rendering error: %v", err)
       }
       return
   }
   ```

3. **Language Detection**
   ```go
   // Let Goshot auto-detect the language
   canvas.SetCodeStyle(&render.CodeStyle{
       Language: "", // Empty string enables auto-detection
   })

   // Or specify the language explicitly
   canvas.SetCodeStyle(&render.CodeStyle{
       Language: "go",
   })
   ```

## Common Patterns

### Creating a Reusable Canvas Factory

```go
type CanvasConfig struct {
    Theme      string
    Dark       bool
    ShowLines  bool
    Language   string
}

func NewConfiguredCanvas(config CanvasConfig) *render.Canvas {
    chrome := chrome.NewMacChrome(
        chrome.WithDarkMode(config.Dark),
    )

    bg := background.NewColorBackground().
        SetColor(getBgColor(config.Dark))

    return render.NewCanvas().
        SetChrome(chrome).
        SetBackground(bg).
        SetCodeStyle(&render.CodeStyle{
            Theme:           config.Theme,
            Language:        config.Language,
            ShowLineNumbers: config.ShowLines,
        })
}

// Usage
canvas := NewConfiguredCanvas(CanvasConfig{
    Theme:     "dracula",
    Dark:      true,
    ShowLines: true,
    Language:  "go",
})
```

### Batch Processing with Different Styles

```go
func RenderWithStyles(code string, styles []render.CodeStyle) error {
    canvas := render.NewCanvas()
    
    for i, style := range styles {
        canvas.SetCodeStyle(&style)
        
        img, err := canvas.RenderToImage(code)
        if err != nil {
            return fmt.Errorf("style %d: %v", i, err)
        }
        
        filename := fmt.Sprintf("output-%d.png", i)
        if err := render.SaveAsPNG(img, filename); err != nil {
            return fmt.Errorf("saving style %d: %v", i, err)
        }
    }
    
    return nil
}
```
