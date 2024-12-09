# Contributing to Goshot

Thank you for your interest in contributing to Goshot! This guide will help you get started with contributing to the project.

## Code of Conduct

By participating in this project, you are expected to uphold our Code of Conduct:

- Be respectful and inclusive
- Exercise consideration and empathy
- Focus on what is best for the community
- Use welcoming and inclusive language
- Be collaborative
- Gracefully accept constructive criticism

## 📁 Project Structure

```
.
├── cmd/
│   ├── goshot/          # CLI implementation
│   └── examples/        # Example code and demos
├── pkg/
│   ├── background/      # Background processing
│   │   ├── background.go # Main background interface
│   │   ├── color.go     # Solid color backgrounds
│   │   ├── gradient.go  # Gradient backgrounds
│   │   ├── image.go     # Image backgrounds
│   │   └── shadow.go    # Shadow effects
│   ├── chrome/          # Window styling and rendering
│   │   ├── chrome.go    # Window chrome interface
│   │   ├── mac.go       # macOS window chrome
│   │   ├── windows.go   # Windows window chrome
│   │   ├── gnome.go     # GNOME window chrome
│   │   └── utils.go     # Utility functions
│   ├── content/         # Content rendering
│   │   ├── content.go   # Content interface
│   │   ├── code/        # Code rendering
│   │   │   ├── code.go      # Code renderer
│   │   │   ├── formatter.go # Code formatting
│   │   │   ├── redactor.go  # Code redaction
│   │   │   └── themes/      # Syntax themes
│   │   └── term/        # Terminal rendering
│   │       ├── term.go      # Terminal renderer
│   │       └── themes/      # Terminal themes
│   ├── fonts/           # Font loading and management
│   │   ├── fonts.go     # Core font functionality
│   │   ├── embedded/    # Embedded fonts
│   │   └── utils.go     # Font utilities
│   ├── render/          # Final image composition
│   │   ├── canvas.go    # Main rendering canvas
│   │   └── export.go    # Export functionality
│   ├── utils/           # Shared utilities
│   └── version/         # Version information
├── go.mod
├── go.sum
└── README.md
```

## Getting Started

1. **Fork the Repository**
   - Visit [Goshot on GitHub](https://github.com/watzon/goshot)
   - Click the "Fork" button in the top-right corner
   - Clone your fork locally:
     ```bash
     git clone https://github.com/YOUR_USERNAME/goshot.git
     cd goshot
     ```

2. **Set Up Development Environment**
   - Install Go (1.21 or later)
   - Install required dependencies:
     ```bash
     go mod download
     ```

3. **Create a Branch**
   - Create a branch for your work:
     ```bash
     git checkout -b feature/your-feature-name
     # or
     git checkout -b fix/your-bug-fix
     ```

## Development Workflow

1. **Make Your Changes**
   - Write clear, concise commit messages
   - Follow the existing code style
   - Add tests for new functionality
   - Update documentation as needed

2. **Test Your Changes**
   ```bash
   # Run tests
   go test ./...
   
   # Run linter
   go vet ./...
   ```

3. **Submit a Pull Request**
   - Push your changes to your fork
   - Create a Pull Request from your branch
   - Fill out the PR template with all relevant information
   - Link any related issues

## Coding Guidelines

1. **Code Style**
   - Follow standard Go code formatting (`go fmt`)
   - Use meaningful variable and function names
   - Add comments for complex logic
   - Keep functions focused and concise

2. **Error Handling**
   - Return errors instead of panicking
   - Use descriptive error messages
   - Wrap errors with context when appropriate
   ```go
   if err != nil {
       return fmt.Errorf("failed to render code: %w", err)
   }
   ```

3. **Interface Design**
   - Keep interfaces small and focused
   - Use the `With*` pattern for option methods
   - Provide sensible defaults
   ```go
   type Renderer interface {
       Render() (image.Image, error)
   }

   func (r *MyRenderer) WithOption(opt string) *MyRenderer {
       r.option = opt
       return r
   }
   ```

## Testing Guidelines

1. **Unit Tests**
   - Write tests for new functionality
   - Follow table-driven test patterns
   - Use meaningful test names
   ```go
   func TestRenderer_WithOption(t *testing.T) {
       tests := []struct {
           name     string
           option   string
           expected string
       }{
           {
               name:     "valid option",
               option:   "test",
               expected: "test",
           },
       }

       for _, tt := range tests {
           t.Run(tt.name, func(t *testing.T) {
               r := NewRenderer()
               r.WithOption(tt.option)
               if r.option != tt.expected {
                   t.Errorf("got %v, want %v", r.option, tt.expected)
               }
           })
       }
   }
   ```

2. **Visual Testing**
   - Add example images for visual changes
   - Test with different themes and configurations
   - Consider accessibility in visual designs

## Documentation Guidelines

1. **Code Documentation**
   - Document all exported types and functions
   - Include examples for complex functionality
   - Keep comments up to date with code changes

2. **Wiki Documentation**
   - Update relevant wiki pages
   - Include code examples
   - Add visual examples where appropriate
   - Keep the sidebar up to date

3. **Examples**
   - Add examples for new features
   - Update existing examples
   - Include comments explaining the code

## Best Practices

1. **Performance**
   - Profile code for performance bottlenecks
   - Optimize image operations
   - Reuse objects when possible
   - Close resources properly

2. **Memory Management**
   - Be mindful of large image allocations
   - Clean up resources in defer statements
   - Use appropriate buffer sizes

3. **Compatibility**
   - Test on different platforms
   - Consider font availability
   - Handle different color spaces
   - Support various image formats

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
