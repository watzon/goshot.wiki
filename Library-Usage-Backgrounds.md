# Background Options

Goshot provides several types of backgrounds to make your code screenshots visually appealing. This guide covers all available background types and their configuration options.

## Available Background Types

1. [Solid Color](#solid-color-background)
2. [Gradient](#gradient-backgrounds)
   - Linear Gradient
   - Radial Gradient
   - Angular Gradient
   - Diamond Gradient
   - Spiral Gradient
   - Square Gradient
   - Star Gradient
3. [Image](#image-background)

## Solid Color Background

The simplest background type - a solid color with optional padding and corner radius.

```go
import (
    "image/color"
    "github.com/watzon/goshot/pkg/background"
)

bg := background.NewColorBackground().
    SetColor(color.RGBA{R: 30, G: 30, B: 30, A: 255}).
    SetPadding(40).
    SetCornerRadius(10)
```

### Configuration Options
- `SetColor(color.Color)` - Set the background color
- `SetPadding(float64)` - Set padding around the content
- `SetCornerRadius(float64)` - Set the corner radius

## Gradient Backgrounds

Goshot supports various gradient types, each with its own configuration options.

### Linear Gradient
```go
bg := background.NewGradientBackground(
    background.LinearGradient,
    background.GradientStop{Color: color.RGBA{R: 30, G: 30, B: 30, A: 255}, Position: 0},
    background.GradientStop{Color: color.RGBA{R: 60, G: 60, B: 60, A: 255}, Position: 1},
).SetAngle(45).SetPadding(40)
```

### Radial Gradient
```go
bg := background.NewGradientBackground(
    background.RadialGradient,
    background.GradientStop{Color: color.RGBA{R: 30, G: 30, B: 30, A: 255}, Position: 0},
    background.GradientStop{Color: color.RGBA{R: 60, G: 60, B: 60, A: 255}, Position: 1},
).SetCenter(0.5, 0.5).SetPadding(40)
```

### Angular Gradient
```go
bg := background.NewGradientBackground(
    background.AngularGradient,
    background.GradientStop{Color: color.RGBA{R: 255, G: 0, B: 0, A: 255}, Position: 0},
    background.GradientStop{Color: color.RGBA{R: 0, G: 255, B: 0, A: 255}, Position: 0.33},
    background.GradientStop{Color: color.RGBA{R: 0, G: 0, B: 255, A: 255}, Position: 0.66},
).SetAngle(45).SetPadding(40)
```

### Configuration Options for Gradients
- `SetAngle(float64)` - Set the gradient angle (for linear and angular gradients)
- `SetCenter(x, y float64)` - Set the center point (for radial and other centered gradients)
- `SetPadding(float64)` - Set padding around the content
- `SetCornerRadius(float64)` - Set the corner radius
- `SetIntensity(float64)` - Set the intensity (for spiral and star gradients)

## Image Background

Use an image as the background with various scaling and positioning options.

```go
import (
    "os"
    "image"
    _ "image/jpeg" // Import for JPEG support
    "github.com/watzon/goshot/pkg/background"
)

// Load an image
file, _ := os.Open("background.jpg")
img, _, _ := image.Decode(file)
defer file.Close()

bg := background.NewImageBackground(img).
    SetScaleMode(background.ImageScaleFill).
    SetBlurRadius(3.0).
    SetOpacity(0.9).
    SetPadding(40).
    SetCornerRadius(10)
```

### Configuration Options
- `SetScaleMode(ScaleMode)` - Set how the image should be scaled
  - `ImageScaleFit` - Maintain aspect ratio, fit within bounds
  - `ImageScaleFill` - Maintain aspect ratio, fill bounds
  - `ImageScaleStretch` - Stretch to fill bounds
- `SetBlurRadius(float64)` - Add gaussian blur effect
- `SetOpacity(float64)` - Set background image opacity (0.0 - 1.0)
- `SetPadding(float64)` - Set padding around the content
- `SetCornerRadius(float64)` - Set the corner radius

## Best Practices

1. **Memory Efficiency**
   - When using image backgrounds, consider resizing large images before using them
   - Use JPEG for photographic backgrounds and PNG for graphics with transparency

2. **Visual Appeal**
   - Use subtle gradients for a professional look
   - Keep padding consistent across different screenshots
   - Consider using corner radius to match your window chrome style

3. **Performance**
   - Cache background objects if you're generating multiple screenshots
   - Use simpler backgrounds (solid colors or basic gradients) for batch processing
