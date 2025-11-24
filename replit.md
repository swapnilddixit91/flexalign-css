# FlexAlign.css

## Overview

FlexAlign.css is a lightweight, zero-dependency CSS utility library focused on flexbox alignment. It provides simple, intuitive class names for common flexbox layout patterns, making it easy to align and distribute items without writing custom CSS. The library is designed to be framework-agnostic and can be integrated into any web project, whether using vanilla HTML or modern JavaScript frameworks.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture

**Static CSS Library Pattern**
- The project follows a simple static CSS utility library architecture
- Core functionality is contained in a single CSS file (`flexalign.css`) with a minified production version (`flexalign.min.css`)
- No build process or compilation required - pure CSS that can be directly included in HTML
- Utility-first approach where each class applies a single, specific flexbox property

**Class Naming Convention**
- Follows semantic, descriptive naming patterns (e.g., `justify-center`, `align-start`)
- Class names directly map to CSS flexbox properties for intuitive usage
- Prefix-based organization: `flex-*` for display properties, `justify-*` for justify-content, `align-*` for align-items

**Distribution Strategy**
- Multiple distribution methods supported: CDN, NPM, and direct download
- Designed for easy integration with minimal configuration
- No JavaScript dependencies or runtime requirements

### Demo and Development

**Local Development**
- Simple HTTP server setup using Python's built-in server (`python3 -m http.server`)
- Demo page (`index.html`) showcases library functionality with visual examples
- Self-contained demo with inline styles to avoid external dependencies

### Package Management

**NPM Package Structure**
- Configured as a standard NPM package with main entry point set to the CSS file
- Includes essential files only (CSS files, license, and documentation)
- Version 1.0.0 following semantic versioning

## External Dependencies

**None** - This is a zero-dependency project. The library is pure CSS with no external frameworks, preprocessors, or build tools required.

**Development Tools:**
- Python 3 (for local development server only)
- Standard web browser (for viewing demo)

**Distribution Platforms:**
- NPM registry (for package distribution)
- jsDelivr CDN (for CDN hosting via GitHub)
- GitHub (source code repository)
