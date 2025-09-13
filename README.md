# TesselCraft 🎨

*A native macOS application for creating beautiful tessellations that would make M.C. Escher proud*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Status: In Development](https://img.shields.io/badge/Status-In%20Development-orange.svg)]()
[![Platform: macOS](https://img.shields.io/badge/Platform-macOS%2014+-blue.svg)]()
[![Swift: 6.0](https://img.shields.io/badge/Swift-6.0-orange.svg)]()

## 🌟 Vision

TesselCraft is a living piece of digital art that harnesses the full power of Apple Silicon and macOS to create stunning tessellations with mathematical precision and artistic beauty. Built with SwiftUI and Metal, we're crafting the most elegant and performant tessellation creator that feels truly native to the Mac.

## ✨ Features (Planned)

### Core Functionality
- **Intuitive Pattern Creation**: Native drag-and-drop with haptic feedback and precision controls
- **Real-time Tessellation**: Metal-accelerated rendering with instant pattern preview
- **Mathematical Precision**: Core Graphics and Accelerate framework ensure perfect tiling
- **Infinite Canvas**: Smooth zoom and pan leveraging Apple's advanced scrolling APIs

### Advanced Tools
- **Shape Library**: Pre-built shapes inspired by Escher and Islamic art
- **Symmetry Groups**: Support for all 17 plane symmetry groups with GPU acceleration
- **Color Palettes**: Native macOS color picker with P3 wide color gamut support
- **Animation**: Core Animation and Metal shaders for fluid tessellation transitions
- **Export Options**: Native sharing, high-DPI PNG, vector PDF, and print integration

### Native macOS Experience
- **Zero Learning Curve**: Familiar macOS patterns with guided onboarding
- **Native Performance**: 120fps ProMotion support and Apple Silicon optimization
- **Accessibility Excellence**: Full VoiceOver, Switch Control, and assistive technology support
- **System Integration**: Spotlight search, Quick Look, drag-and-drop, and Continuity

## 🚀 Getting Started

### Prerequisites
- macOS 14.0 (Sonoma) or later
- Xcode 16.0 or later
- Apple Silicon Mac (recommended) or Intel Mac with Metal support

### Installation

```bash
# Clone the repository
git clone https://github.com/cgcardona/tesselcraft.git
cd tesselcraft

# Open in Xcode
open tesselcraft.xcodeproj

# Build and run (⌘+R)
# Or install via Mac App Store (coming soon)
```

### Quick Start

1. **Create Your First Shape**: Use the native drawing tools or import from Sketch/Illustrator
2. **Set Tessellation Rules**: Choose symmetry groups with live mathematical preview
3. **Watch the Magic**: Metal-rendered patterns fill your canvas in real-time
4. **Customize**: Native color picker, gradients, and Core Image effects
5. **Share**: Export to Files app, AirDrop, or share directly to social media

## 🏗️ Technology Stack

### Native macOS Frameworks
- **SwiftUI**: Declarative UI with native performance and accessibility
- **Swift 6**: Modern language with strict concurrency and memory safety
- **Metal**: GPU-accelerated rendering and compute shaders for complex tessellations
- **Core Graphics**: Precision 2D drawing and PDF generation
- **Core Animation**: Smooth 120fps animations and transitions

### Mathematics & Algorithms
- **Accelerate Framework**: Vectorized mathematical operations using SIMD
- **Computational Geometry**: Native Swift implementations with SIMD optimization
- **Symmetry Groups**: GPU-accelerated crystallographic group operations
- **Tessellation Engine**: Metal compute shaders for real-time pattern generation
- **Spatial Indexing**: Efficient collision detection and shape interaction

### Performance & Integration
- **Combine**: Reactive programming for real-time UI updates
- **Swift Concurrency**: Actor-based threading for mathematical computations
- **Memory Management**: ARC optimization and Metal resource management
- **System Integration**: CloudKit sync, Spotlight indexing, and Quick Look support

## 📁 Project Structure

```
tesselcraft/
├── tesselcraft/            # Main app target
│   ├── Views/              # SwiftUI views and components
│   │   ├── Canvas/         # Main tessellation canvas
│   │   ├── Toolbar/        # Native toolbar and controls
│   │   ├── ShapeLibrary/   # Shape browser and templates
│   │   └── Panels/         # Inspector and property panels
│   ├── Engine/             # Core tessellation engine
│   │   ├── Geometry/       # Swift geometric primitives
│   │   ├── Tessellation/   # Pattern generation algorithms
│   │   └── Rendering/      # Metal shaders and Core Graphics
│   ├── Models/             # Data models and Core Data stack
│   ├── Extensions/         # Swift extensions and utilities
│   ├── Resources/          # Assets, colors, and localizations
│   └── App/                # App lifecycle and configuration
├── tesselcraft.xcodeproj/  # Xcode project
├── Packages/               # Swift Package dependencies
├── Tests/                  # Unit and UI tests
└── Documentation/          # DocC documentation
```

## 🎯 Development Roadmap

See our detailed [roadmap.md](./roadmap.md) for the complete development plan across multiple phases.

**Current Phase**: Foundation & Core Engine (Phase 1)
**Next Milestone**: Basic shape creation and tessellation preview

## 🤝 Contributing

We welcome contributions! Please see our [Contributing Guidelines](./CONTRIBUTING.md) for details.

### Development Setup

```bash
# Open project in Xcode
open tesselcraft.xcodeproj

# Run tests (⌘+U)
xcodebuild test -scheme tesselcraft

# Run SwiftLint
swiftlint

# Build for release
xcodebuild -scheme tesselcraft -configuration Release
```

## 📚 Documentation

- [Swift API Documentation](./Documentation/API.md) (Generated with DocC)
- [Architecture Guide](./Documentation/Architecture.md)
- [Tessellation Mathematics](./Documentation/Mathematics.md)
- [Metal Shaders Guide](./Documentation/MetalShaders.md)
- [Agent Onboarding](./agent-onboarding.md)

## 🎨 Inspiration

This project draws inspiration from:
- **M.C. Escher**: Master of impossible tessellations and mathematical art
- **Islamic Geometric Art**: Centuries of sophisticated pattern-making
- **Crystallography**: The mathematical foundation of repeating patterns
- **Apple's Design Philosophy**: Intuitive interfaces that feel inevitable and delightful
- **Pro Creative Apps**: The precision and power of Final Cut Pro and Logic Pro

## 📄 License

This project is licensed under the MIT License - see the [LICENSE.md](LICENSE.md) file for details.

## 🙏 Acknowledgments

- The mathematical foundations provided by crystallographic research
- The artistic legacy of M.C. Escher and Islamic geometric artists
- The open-source community for the amazing tools that make this possible

## 📞 Contact

- **Project Lead**: Carlos Gabriel Cardona
- **Repository**: [GitHub](https://github.com/cgcardona/tesselcraft)
- **Issues**: [GitHub Issues](https://github.com/cgcardona/tesselcraft/issues)

---

*"In mathematical quarters, the regular division of the plane has been considered theoretically... [but] in practice, it is used almost exclusively for decorative purposes."* - M.C. Escher

Let's change that. Let's make tessellation creation accessible, beautiful, and inspiring for everyone.
