# Syntax Highlighting

Goshot provides powerful syntax highlighting capabilities through the `syntax` package, which is built on top of [Chroma](https://github.com/alecthomas/chroma). This guide covers how to use and customize syntax highlighting in your code screenshots.

## Basic Usage

```go
import (
    "github.com/watzon/goshot/pkg/render"
    "github.com/watzon/goshot/pkg/syntax"
)

// Using syntax highlighting through the canvas
canvas := render.NewCanvas().
    SetCodeStyle(&render.CodeStyle{
        Theme:           "dracula",
        Language:        "go",
        TabWidth:        4,
        ShowLineNumbers: true,
    })

// Or using the syntax package directly
opts := &syntax.HighlightOptions{
    Style:            "dracula",
    Language:         "go",
    TabWidth:         4,
    ShowLineNums:     true,
    HighlightedLines: []int{2, 3, 4},
}

highlighted, err := syntax.Highlight(code, opts)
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
canvas.SetCodeStyle(&render.CodeStyle{
    Language: "", // Empty string enables auto-detection
})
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

The `RenderConfig` struct provides extensive customization options for syntax highlighting:

```go
config := &syntax.RenderConfig{
    // Font and Layout Settings
    FontSize:   14,        // Font size in points
    LineHeight: 1.2,       // Line height multiplier
    PaddingX:   20,        // Horizontal padding in pixels
    PaddingY:   20,        // Vertical padding in pixels
    FontFamily: font,      // Custom font (truetype.Font)
    Background: bgImage,   // Optional background image
    TabWidth:   4,         // Width of tab characters in spaces
    MinWidth:   0,         // Minimum width in pixels (0 means no minimum)
    MaxWidth:   0,         // Maximum width in pixels (0 means no limit)

    // Line Number Settings
    ShowLineNumbers:   true,
    LineNumberColor:   color.Gray{128},
    LineNumberPadding: 10,              // Padding around line numbers in pixels
    LineNumberBg:      color.Gray{240}, // Background color for line numbers
    StartLineNumber:   1,               // First line number to display
    EndLineNumber:     0,               // Last line number (0 means all lines)

    // Line Highlighting
    LineHighlightColor: color.RGBA{255, 255, 0, 32}, // Color for highlighted lines
}
```

### Line Numbers

You can customize line number display:

```go
config := &syntax.RenderConfig{
    ShowLineNumbers:   true,
    LineNumberColor:   color.Gray{128},
    LineNumberPadding: 10,
    LineNumberBg:      color.Gray{240},
    StartLineNumber:   10,  // Start numbering from line 10
    EndLineNumber:     20,  // End at line 20
}
```

### Line Highlighting

To highlight specific lines:

```go
config := &syntax.RenderConfig{
    LineHighlightColor: color.RGBA{255, 255, 0, 32}, // Yellow with 32 alpha
}
```

## Customizing Line Display

### Line Numbers

```go
canvas.SetCodeStyle(&render.CodeStyle{
    ShowLineNumbers: true,
    LineNumberRange: render.LineRange{
        Start: 10,  // Start numbering from line 10
        End:   20,  // End at line 20
    },
})
```

### Line Highlighting

```go
canvas.SetCodeStyle(&render.CodeStyle{
    LineHighlightRanges: []render.LineRange{
        {Start: 12, End: 15}, // Highlight lines 12-15
        {Start: 18, End: 18}, // Highlight line 18
    },
})
```

## Token Styling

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

If you need to process tokens manually:

```go
import "github.com/watzon/goshot/pkg/syntax"

func processCode(code string) error {
    // Print all tokens for debugging
    return syntax.PrintTokens(code)
}
```

### Creating Reusable Configurations

```go
type SyntaxConfig struct {
    Theme           string
    Language        string
    HighlightLines  []int
    StartLineNumber int
}

func createCodeStyle(config SyntaxConfig) *render.CodeStyle {
    return &render.CodeStyle{
        Theme:    config.Theme,
        Language: config.Language,
        LineHighlightRanges: []render.LineRange{
            {Start: config.HighlightLines[0], End: config.HighlightLines[len(config.HighlightLines)-1]},
        },
        LineNumberRange: render.LineRange{
            Start: config.StartLineNumber,
        },
        ShowLineNumbers: true,
        TabWidth:        4,
    }
}

// Usage
config := SyntaxConfig{
    Theme:           "dracula",
    Language:        "go",
    HighlightLines:  []int{5, 6, 7},
    StartLineNumber: 1,
}

canvas.SetCodeStyle(createCodeStyle(config))
```

## Best Practices

1. **Language Selection**
   - Use explicit language selection when known
   - Fall back to auto-detection for unknown content
   - Consider file extensions when selecting languages

2. **Theme Selection**
   - Match theme with your window chrome style
   - Use dark themes for dark mode
   - Consider contrast and readability

3. **Performance**
   - Cache highlighted code for repeated use
   - Use line highlighting judiciously
   - Consider memory usage with large code blocks

4. **Error Handling**
   ```go
   highlighted, err := syntax.Highlight(code, opts)
   if err != nil {
       switch {
       case strings.Contains(err.Error(), "language"):
           // Handle unknown language
           opts.Language = "" // Fall back to auto-detection
           highlighted, err = syntax.Highlight(code, opts)
       case strings.Contains(err.Error(), "style"):
           // Handle unknown style
           opts.Style = "dracula" // Fall back to default style
           highlighted, err = syntax.Highlight(code, opts)
       default:
           return err
       }
   }
   ```

## Common Patterns

### Theme Switching

```go
func switchTheme(isDark bool) string {
    if isDark {
        return "dracula"
    }
    return "github"
}

canvas.SetCodeStyle(&render.CodeStyle{
    Theme: switchTheme(isDarkMode),
})
```

### Language-Specific Configurations

```go
var languageConfigs = map[string]*render.CodeStyle{
    "go": {
        Theme:           "dracula",
        TabWidth:        4,
        ShowLineNumbers: true,
    },
    "python": {
        Theme:           "monokai",
        TabWidth:        4,
        ShowLineNumbers: true,
    },
    "javascript": {
        Theme:           "nord",
        TabWidth:        2,
        ShowLineNumbers: true,
    },
}

func getLanguageStyle(lang string) *render.CodeStyle {
    if style, ok := languageConfigs[lang]; ok {
        return style
    }
    return languageConfigs["go"] // Default to Go style
}
