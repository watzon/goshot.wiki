# Syntax Highlighting

Goshot provides powerful syntax highlighting capabilities through both the high-level `render` package and the lower-level `syntax` package. This guide covers how to use and customize syntax highlighting in your code screenshots.

## Basic Usage

There are two ways to use syntax highlighting in Goshot:

### Using the Canvas (Recommended)

The `render.Canvas` type provides a high-level interface that integrates syntax highlighting with window chrome and backgrounds:

```go
import (
    "github.com/watzon/goshot/pkg/render"
)

// Create a new canvas with default settings
canvas := render.NewCanvas()

// Customize code styling
canvas.SetCodeStyle(&render.CodeStyle{
    Theme:           "dracula",
    Language:        "go",
    TabWidth:        4,
    ShowLineNumbers: true,
    FontSize:        14,
    LineHeight:      1.5,
    PaddingX:        16,
    PaddingY:        16,
})

// Render to image
img, err := canvas.RenderToImage(code)
if err != nil {
    log.Fatal(err)
}
```

### Using the Syntax Package Directly

For more fine-grained control, you can use the `syntax` package directly:

```go
import "github.com/watzon/goshot/pkg/syntax"

// Create highlighting options
opts := &syntax.HighlightOptions{
    Style:            "dracula",
    Language:         "go",
    TabWidth:         4,
    ShowLineNums:     true,
    HighlightedLines: []int{2, 3, 4},
}

// Highlight the code
highlighted, err := syntax.Highlight(code, opts)
if err != nil {
    log.Fatal(err)
}

// Configure rendering
config := syntax.DefaultConfig().
    SetFontSize(14).
    SetLineHeight(1.5).
    SetPaddingX(20).
    SetPaddingY(20).
    SetShowLineNumbers(true)

// Render to image
img, err := highlighted.RenderToImage(config)
if err != nil {
    log.Fatal(err)
}
```

## Language Support

Goshot supports a wide range of programming languages through Chroma. You can:

```go
// Get a list of all supported languages
languages := syntax.GetAvailableLanguages(false)

// Get language information including aliases
langInfo := syntax.GetLanguageInfo()
for lang, aliases := range langInfo {
    fmt.Printf("Language: %s, Aliases: %v\n", lang, aliases)
}

// Look up a language by its alias
canonical := syntax.GetLanguageByAlias("py") // Returns "Python"
```

### Language Detection

If you don't specify a language, Goshot will attempt to detect it:

```go
opts := &syntax.HighlightOptions{
    Style:        "dracula",
    Language:     "", // Empty string enables auto-detection
    TabWidth:     4,
    ShowLineNums: true,
}
```

## Available Themes

Goshot includes many syntax highlighting themes:

```go
// Get a list of all available themes
themes := syntax.GetAvailableStyles()
```

Popular themes include:
- `dracula` - Dark theme with vibrant colors
- `monokai` - Dark theme with warm colors
- `github` - Light theme based on GitHub's style
- `solarized-dark` - Dark theme with muted colors
- `solarized-light` - Light theme with muted colors
- `vs` - Light theme based on Visual Studio
- `nord` - Dark theme with cool colors

## Customizing Rendering

### Using Canvas

The `CodeStyle` struct provides a simple way to customize rendering:

```go
style := &render.CodeStyle{
    // Syntax highlighting options
    Theme:               "dracula",
    Language:            "go",
    TabWidth:            4,
    ShowLineNumbers:     true,
    LineNumberRange:     render.LineRange{Start: 1, End: 20},
    LineHighlightRanges: []render.LineRange{{Start: 5, End: 8}},

    // Rendering options
    FontSize:          14,
    LineHeight:        1.5,
    PaddingX:         16,
    PaddingY:         16,
    MinWidth:         200,
    MaxWidth:         1460,
    LineNumberPadding: 16,
}

canvas.SetCodeStyle(style)
```

### Using Syntax Package

The `RenderConfig` struct provides more detailed control using a fluent interface:

```go
config := syntax.DefaultConfig().
    // Font and Layout Settings
    SetFontSize(14).                    // Font size in points
    SetLineHeight(1.5).                 // Line height multiplier
    SetPaddingX(20).                    // Horizontal padding in pixels
    SetPaddingY(20).                    // Vertical padding in pixels
    SetTabWidth(4).                     // Width of tab characters in spaces
    SetMinWidth(200).                   // Minimum width in pixels
    SetMaxWidth(1460).                  // Maximum width in pixels

    // Line Number Settings
    SetShowLineNumbers(true).
    SetLineNumberColor(color.Gray{128}).
    SetLineNumberPadding(10).
    SetLineNumberBg(color.Gray{240}).
    SetStartLineNumber(1).              // First line number to display
    SetEndLineNumber(0).                // Last line number (0 means all lines)

    // Line Highlighting
    SetLineHighlightColor(color.RGBA{255, 255, 0, 32}) // Color for highlighted lines

// Optionally set a custom font
config, err = config.WithFont(ttfData)
if err != nil {
    log.Fatal(err)
}
```

### Line Numbers and Highlighting

#### Using Canvas

```go
style := &render.CodeStyle{
    ShowLineNumbers: true,
    LineNumberRange: render.LineRange{
        Start: 10,  // Start numbering from line 10
        End:   20,  // End at line 20
    },
    LineHighlightRanges: []render.LineRange{
        {Start: 12, End: 15}, // Highlight lines 12-15
        {Start: 18, End: 18}, // Highlight line 18
    },
}

canvas.SetCodeStyle(style)
```

#### Using Syntax Package

```go
// During highlighting
opts := &syntax.HighlightOptions{
    Style:            "dracula",
    Language:         "go",
    ShowLineNums:     true,
    HighlightedLines: []int{2, 3, 4}, // Lines to highlight
}

// During rendering
config := syntax.DefaultConfig().
    SetShowLineNumbers(true).
    SetStartLineNumber(10).            // Start numbering from line 10
    SetEndLineNumber(20).             // End at line 20
    SetLineHighlightColor(color.RGBA{255, 255, 0, 32})
```

## Token Structure

The syntax highlighting system breaks code into tokens, each with its own styling:

```go
type Token struct {
    Text   string      // The text content
    Color  color.Color // The token's color
    Bold   bool        // Bold formatting
    Italic bool        // Italic formatting
}
```

## Advanced Usage

### Custom Token Processing

For debugging purposes, you can print all tokens:

```go
import "github.com/watzon/goshot/pkg/syntax"

func processCode(code string) error {
    // Print all tokens for debugging
    return syntax.PrintTokens(code)
}
```

### Reusable Configurations

You can create reusable configurations by combining `HighlightOptions` and `RenderConfig`:

```go
type CodeConfig struct {
    HighlightOpts *syntax.HighlightOptions
    RenderConfig  *syntax.RenderConfig
}

func NewDefaultCodeConfig() *CodeConfig {
    return &CodeConfig{
        HighlightOpts: &syntax.HighlightOptions{
            Style:        "dracula",
            TabWidth:     4,
            ShowLineNums: true,
        },
        RenderConfig: syntax.DefaultConfig().
            SetFontSize(14).
            SetLineHeight(1.5),
    }
}
