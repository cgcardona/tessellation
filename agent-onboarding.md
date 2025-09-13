# Agent Onboarding Guide 🤖

*Quick start guide for AI agents joining the TesselCraft native macOS project*

## 🎯 Project Overview

**TesselCraft** is a native macOS application for creating beautiful tessellations that would make M.C. Escher proud. We're building a living piece of digital art that harnesses the full power of Apple Silicon, with a SwiftUI interface so intuitive that it feels inevitable.

### Key Project Goals
- **Mathematical Precision**: Perfect geometric tessellations with Metal compute shaders
- **Intuitive UX**: 60-second learning curve leveraging familiar macOS patterns
- **Artistic Beauty**: Professional-quality output with P3 wide color gamut
- **Performance**: 120fps ProMotion on Apple Silicon with complex patterns
- **Accessibility**: Full VoiceOver, Switch Control, and assistive technology support

## 📚 Essential Reading (5-minute scan)

### 1. Core Documents
- **README.md**: Complete project overview, features, and technical stack
- **roadmap.md**: 5-phase development plan with current status
- **LICENSE.md**: MIT license for open-source development

### 2. Current Status
- **Phase**: SwiftUI Foundation & Metal Engine (Phase 1 of 5)
- **Focus**: Native macOS architecture and Metal-powered mathematical engine
- **Tech Stack**: SwiftUI + Swift 6 + Metal + Core Graphics + Combine
- **Architecture**: MVVM with Combine, Core Data persistence, Metal compute pipeline

## 🏗️ Project Architecture

### Directory Structure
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

### Key Technologies
- **UI Framework**: SwiftUI with native macOS controls and animations
- **Graphics**: Metal for GPU acceleration + Core Graphics for precision drawing
- **Language**: Swift 6 with strict concurrency and memory safety
- **Mathematics**: SIMD-optimized geometric engine with Accelerate framework
- **Performance**: Metal compute shaders and Swift concurrency actors

## 🔧 Development Environment

### Prerequisites
```bash
# Required tools
- macOS 14.0 (Sonoma) or later
- Xcode 16.0 or later
- Apple Silicon Mac (recommended) or Intel Mac with Metal support
- Git for version control
```

### Quick Setup
```bash
# Clone and setup
git clone https://github.com/cgcardona/tesselcraft.git
cd tesselcraft
open tesselcraft.xcodeproj

# Development commands
xcodebuild test -scheme tesselcraft    # Run test suite
swiftlint                              # Code quality checks
xcodebuild -configuration Release      # Production build
```

### Current Development Status
- **Repository**: Xcode project initialized with basic SwiftUI structure
- **Environment**: Native macOS development with Xcode
- **Testing**: XCTest framework with UI testing capabilities
- **CI/CD**: Xcode Cloud pipeline for automated builds and testing

## 🧮 Mathematical Foundation

### Core Concepts
1. **Tessellations**: Patterns that tile the plane without gaps or overlaps
2. **Symmetry Groups**: 17 plane symmetry groups (wallpaper groups)
3. **Transformations**: Translation, rotation, reflection, glide reflection
4. **Fundamental Domain**: Minimal repeating unit of a pattern

### Key Algorithms
- **Geometric Primitives**: Point, Line, Polygon operations
- **Boolean Operations**: Union, intersection, difference for shapes
- **Collision Detection**: Efficient spatial indexing
- **Pattern Generation**: Real-time tessellation from base shapes

### Mathematical Accuracy
- Zero tolerance for mathematical errors
- Comprehensive test suite for all geometric operations
- Validation of tessellation constraints
- Performance optimization without precision loss

## 🎨 User Experience Philosophy

### Design Principles
1. **Immediate Gratification**: See results within seconds
2. **Progressive Disclosure**: Simple start, advanced features discoverable
3. **Visual Feedback**: Real-time preview of all changes
4. **Forgiving Interface**: Easy undo/redo, hard to break
5. **Accessibility First**: Keyboard navigation, screen reader support

### Target Users
- **Artists**: Professional and amateur geometric artists
- **Educators**: Mathematics and art teachers
- **Students**: Learning about geometry and patterns
- **Enthusiasts**: Anyone fascinated by tessellations

## 🚀 Current Phase Details

### Phase 1: SwiftUI Foundation & Metal Engine (In Progress)
**Duration**: 4-6 weeks  
**Status**: 🚧 Week 1 - Native macOS Setup

#### Immediate Priorities
1. **Native macOS Development Setup**
   - SwiftUI app with macOS 14+ deployment target
   - Swift Package Manager dependencies
   - Xcode Cloud CI/CD pipeline

2. **SwiftUI Architecture Design**
   - MVVM architecture with Combine reactive programming
   - Core Data stack for pattern persistence
   - Swift protocols for geometric entities
   - OSLog structured logging framework

3. **Metal Mathematical Engine Foundation**
   - SIMD-optimized geometric primitive structs
   - Accelerate framework for vector mathematics
   - Metal compute shaders for tessellation algorithms

### Next Milestones
- **Week 2-3**: Complete mathematical engine
- **Week 3-4**: Rendering foundation with Canvas/WebGL
- **Week 4**: Core data structures and performance optimization

## 🔄 Workflow & Best Practices

### Code Quality Standards
- **Swift**: Strict concurrency, comprehensive type safety with Swift 6
- **Testing**: XCTest for all mathematical operations with SIMD validation
- **Documentation**: DocC comments for all public APIs
- **Performance**: 120fps ProMotion target, ARC memory management
- **Accessibility**: VoiceOver, Switch Control, and assistive technology support

### Git Workflow
- **Main Branch**: Production-ready code only
- **Feature Branches**: Individual features and fixes
- **Pull Requests**: Required for all changes
- **Commit Messages**: Conventional commits format

### Communication
- **Progress Updates**: Regular status in commit messages
- **Documentation**: Keep README and roadmap current
- **Issue Tracking**: GitHub Issues for bugs and features
- **Code Reviews**: Peer review for all changes

## 🐛 Common Issues & Solutions

### Development Challenges
1. **Mathematical Precision**: Use exact arithmetic where possible
2. **Performance**: Profile early, optimize rendering pipeline
3. **Browser Compatibility**: Test across major browsers
4. **Mobile Support**: Touch interactions and responsive design

### Debugging Tools
- **Browser DevTools**: Performance profiling and debugging
- **React DevTools**: Component state inspection
- **WebGL Inspector**: Graphics debugging
- **Mathematical Validation**: Custom test harnesses

## 📋 Quick Reference

### Key Files to Understand
1. **README.md**: Project overview and setup
2. **roadmap.md**: Development phases and milestones
3. **src/types/**: TypeScript definitions
4. **src/engine/**: Core mathematical operations
5. **src/components/Canvas/**: Main user interface

### Important Concepts
- **Tessellation Validity**: Patterns must tile perfectly
- **Performance Budget**: 60fps with 1000+ elements
- **Accessibility**: Full keyboard navigation required
- **Mathematical Accuracy**: Zero tolerance for errors

### Development Commands
```bash
open tesselcraft.xcodeproj    # Open in Xcode
xcodebuild test               # Run test suite (⌘+U in Xcode)
swiftlint                     # Check code quality
swift build                   # Swift Package Manager build
xcodebuild -configuration Release  # Production build
```

## 🎯 Success Criteria

### Technical Metrics
- [ ] All mathematical operations pass XCTest suite with SIMD validation
- [ ] Metal rendering achieves 120fps ProMotion with complex patterns
- [ ] Memory usage remains stable with ARC optimization
- [ ] Full VoiceOver and assistive technology compatibility

### User Experience Metrics
- [ ] Users create first tessellation within 60 seconds
- [ ] Zero crashes or mathematical errors in production
- [ ] Intuitive interface requires minimal documentation
- [ ] Professional artists can create publication-ready work

## 🚨 Critical Considerations

### Never Compromise On
1. **Mathematical Accuracy**: Metal compute shader precision is non-negotiable
2. **Performance**: Smooth 120fps ProMotion interaction is essential
3. **Accessibility**: Must work seamlessly with all assistive technologies
4. **Native Experience**: macOS conventions over custom implementations

### Always Remember
- This is art software - beauty and performance matter equally
- M.C. Escher's precision meets Apple's design philosophy
- Every interaction should feel inevitable and delightful
- Native macOS patterns create intuitive user experiences

## 📞 Getting Help

### Resources
- **Documentation**: All docs in `/docs` directory
- **Code Examples**: Reference implementations in `/examples`
- **Test Cases**: Comprehensive examples in `/tests`
- **Community**: GitHub Discussions for questions

### When Stuck
1. Check existing documentation and code
2. Run the test suite to understand expected behavior
3. Review similar implementations in the codebase
4. Create minimal reproduction cases for debugging

---

**Welcome to TesselCraft!** 🎨  
*Let's build something that would make both mathematicians and artists proud.*

**Agent Onboarding Version**: 0.1.1
