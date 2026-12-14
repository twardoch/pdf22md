# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **MkDocs documentation site** (`mkdocs.yml` + `docs/`) with Material theme covering installation, usage reference, and a detailed conversion quality/limitations guide
- **PDF test fixture** (`test-resources/pdfs/README.pdf`) — minimal valid PDF with extractable text, enabling all 5 previously-skipped integration tests to run
- **`docs/quality.md`** — comprehensive guide to conversion quality per method (PDFKit, Vision OCR, AI correction) with known limitations and workarounds
- **`docs/usage.md`** — full CLI reference with flag table and worked examples
- **`docs/index.md`** — documentation home page with quick-start commands
- **Tag-driven release workflow** (`.github/workflows/release.yml`) — builds a universal (arm64 + x86_64) binary on `v*` tag push and attaches a checksummed tarball to a GitHub release
- **Heading-heuristic and OCR-cache documentation comments** in `FontStatistics` (frequency/rank-based `#`…`######` mapping) and `OCRCache` (SHA-256 content-addressed cache key and its invalidation behaviour)

### Fixed

- Removed `continue-on-error: true` from CI workflow — tests now gate the build properly
- Removed the broken `example-test` CI job that invoked a non-existent `example.sh`
- Suppressed Package.swift warning about unhandled `Version.swift.template` file via `exclude:`
- Relaxed overly strict image-count assertions in `testBasicConversion` and `testCustomDPI` for text-only PDF fixtures

### Changed

- README status line updated to v1.7.0 with link to documentation site
- `.gitignore` now guards in-repo OCR cache directories (`.cache/`, `*.ocrcache/`)

## [1.7.0] - 2026-01-27

### Added

- **Progress Bar with ETA**: Real-time progress tracking for multi-page PDFs
  - New `ProgressTracker` utility with phase tracking (extraction, AI processing, generation)
  - Line-by-line progress: `Extracting page 3/10 ETA: 15s`
  - Completion summary: `Complete (10 pages in 12.3s)`
  - Thread-safe with NSLock for concurrent TaskGroup updates
- **Dry-Run Mode**: Preview conversion without writing output (`--dry-run`)
  - Shows page count, Vision OCR usage, image count, output size estimate
  - AI cost estimate with token count and pricing (GPT models)
  - Skips AI processing and file writing (instant preview)
  - Example: `pdf22md -i file.pdf --dry-run --ai`
- **AI Workflow V3 (Multi-Pass Pipeline)**: Complete redesign for improved accuracy
  - New `TextValidator` with word frequency cosine similarity (0.85 threshold)
  - New `ParagraphChunker` for sentence-aware splitting (≤3500 chars)
  - New `PassPrompts` with 3 simple prompts: dehyphenation, OCR correction, cleanup
  - New `MultiPassProcessor` orchestrating 3-pass pipeline with validation fallback
  - Word retention improved from 78% (V2) to 93% (V3), char retention 97%
  - Validation rejects hallucinated AI output, falls back to input text
- **AI Workflow V2 (Issue 405 Fix)**: Complete redesign of AI processing chain
  - New `TokenBudget` for per-provider token limits (Apple: 3500, OpenAI: 13000)
  - New `PageGrouper` groups COMPLETE pages, never splits across chunks
  - New `PageFormatter` wraps content in `<page num="N">` tags
  - New `PromptTemplateV2` with simplified instructions, no `<IMPROVED_PREVIOUS>` poison
  - Previous page is now READ-ONLY context (no recursive contamination)
  - Adaptive splitting: on context overflow, groups split in half
- **AI Context Window Management**: Automatic chunking for large pages to prevent context overflow
  - New `ContextLimits` configuration for provider-specific token limits
  - New `TokenEstimator` for pre-flight token estimation (4 chars/token heuristic with 20% safety margin)
  - New `TextChunker` with sentence-aware splitting and 15% overlap for continuity
  - Automatic chunking in `AppleIntelligenceProcessor` when text exceeds context limits
  - OpenAI context error detection mapping HTTP errors to `contextWindowExceeded`
- **Verbose AI Logging**: New `--verbose` output shows AI request/response content
  - `[System]` prefix shows system prompt (first call only)
  - `[AI→]` prefix shows input sent to AI with character count
  - `[←AI]` prefix shows response received with character count
  - Smart truncation: 300 chars start + 300 chars end, elide middle if >600
  - `[Chunk N/M]` prefix when text is chunked for context limits
  - New `AILogger` utility for consistent AI logging format
- **Code Refactoring**: Extracted components for maintainability
  - New `FontAnalyzer` extracted from PDFMarkdownConverter
  - New `MarkdownGenerator` extracted from PDFMarkdownConverter
  - New `TextExtractor` extracted from PDFPageProcessor
  - New `VectorGraphicsExtractor` extracted from PDFPageProcessor
  - PDFMarkdownConverter.swift: 393→199 lines
  - PDFPageProcessor.swift: 317→150 lines

### Changed

- **CLI Simplification (Issue #402)**: Removed `--optimized` and `--ultra-optimized` flags. Vision OCR is now enabled by default (use `--fast` to skip). Updated `--verbose` to show warnings instead of progress.
- CLI output: suppress noisy PDFKit/CoreText stderr lines; show progress by default.
- ProcessingOptions: added `showProgress` flag for CLI-controlled progress output.
- **Apple Intelligence Response Tokens**: Reduced `maximumResponseTokens` from 4000 → 1000 (leaves 3096 tokens for input in 4096 limit)
- **OpenAI Default Tokens**: Changed `maxTokens` from `nil` → `4000`
- **Retry Logic**: Context window errors and guardrail violations no longer retry (deterministic failures)
- **AI Processing**: All 3 AI code paths now use V3 multi-pass processor

### Fixed

- **Apple Intelligence Context Overflow**: Pages with large text content (>4096 tokens) no longer fail with "context limit exceeded" errors
- Proactive chunking prevents context errors before they occur
- Unused variable warnings in `AppleIntelligenceProcessor` and `TextChunker`
- **PromptTemplateV2 parseResponse()**: Fixed handling of unclosed tags in AI responses
- **Test Infrastructure**: Fixed 8 failing tests (Apple Intelligence availability, error messages, URL validation, missing test PDFs)

### Performance

- **VectorGraphicsExtractor Optimization**: Reduced O(n²) grid scanning overhead
  - Doubled grid cell size: 100pt → 200pt (4x fewer cells)
  - Extract and cache text bounds once (avoid repeated PDFSelection calls)
  - Skip grid cells overlapping text regions (early rejection)
  - Merge overlapping character bounds to reduce comparisons
  - A4 page (595×842pt): 50 cells → 12 cells (76% reduction)

### Removed

- `PDFMarkdownConverterOptimized` class - consolidated into main converter
- `PDFMarkdownConverterUltraOptimized` class - consolidated into main converter
- `PDFPageProcessorOptimized` class - unused after consolidation

## [1.6.1] - 2026-01-11

### Added

- **Batch Testing Script**: `example.sh` for comparing conversion methods
  - CLI options: `-q` quiet, `-t` timeout, `-m` methods, `-h` help
  - Timing information per conversion
  - Summary with file counts and sizes
  - Filters noisy system debug output

### Documentation

- Added benchmark results comparing conversion methods:
  - ultra: 0-1s per file (fastest)
  - optimized: 0-1s per file
  - standard: 3-400s per file (full OCR)
  - fast: instant (PDF text only)

## [1.6.0] - 2025-01-11

### Added

- **Vision Framework OCR**: Added Apple Vision Framework integration for OCR text extraction from PDFs
  - New `VisionTextExtractor` class using `VNRecognizeTextRequest`
  - Dual text extraction: PDF text (via PDFKit) + Vision OCR text
  - Smart text selection: uses Vision text if significantly more content than PDF text
- **AI Text Correction**: Added AI-powered text correction with sliding window context
  - New `AITextProcessor` with support for OpenAI-compatible APIs
  - New `OpenAIClient` for HTTP communication with LLM APIs
  - Sliding window context: each page corrected with context from previous page
  - New `AppleIntelligenceProcessor` stub for future macOS 26+ support (FoundationModels API)
- **New CLI Options**:
  - `--fast`: Skip Vision OCR, use PDF text extraction only (faster)
  - `--ai`: Enable AI text correction
  - `--api <model:key@url>`: Configure external AI API
  - `--languages <codes>`: Set languages for Vision OCR (e.g., "en,fr,de")
  - `--verbose`/`-v`: Show progress during conversion
  - `--max-pages <n>`: Limit processing to first N pages (useful for previewing)
  - `--threshold <n>`: Customize Vision vs PDF text selection ratio (default: 1.5)
- **CLI Usage Examples**: Added comprehensive examples in `--help` output
- **Input Validation**: Clear error messages for missing input files or empty stdin input
- **Progress Logging**: Enhanced verbose mode with phase-by-phase progress reporting
- **Environment Variable**: `PDF22MD_API` for API configuration
- **Unit Tests**: Extended test coverage for API parsing, text selection, OpenAIClient serialization
- **Password Support**: `--password` option for encrypted PDFs
- **Batch Processing**: `--batch` flag to convert all PDFs in a directory
- **Parallel Batch**: `-j/--jobs` option for concurrent file processing
- **Quiet Mode**: `-q/--quiet` flag to suppress non-error output
- **AI Integration Tests**: Tests for sliding window context pattern and AI error handling
- **Language Documentation**: Added supported OCR languages list to README

### Changed

- **Documentation**: Complete rewrite of `README.md` with comprehensive project documentation (#2)
  - Added detailed feature descriptions and usage examples
  - Improved installation instructions for Homebrew tap
  - Enhanced building from source documentation
  - Updated project description to emphasize Swift implementation

### Added

- **Makefile**: Comprehensive build automation with targets for building, installing, and packaging
- **GitHub Actions**: Automated release workflow that creates DMG installers on version tags
- **Proper XObject Image Extraction**: Implemented extraction of embedded images from PDF XObject streams
- **Conditional Asset Processing**: Only process images when `-a`/`--assets` flag is provided
- **Improved Asset Naming**: Assets now named as `basename-pagenumber-assetnumber.ext` with proper padding

## [1.4.2] - 2024-11-07

### Changed

- **IMPLEMENTATION RENAMING**:
  - Renamed Objective-C implementation from `pdf22md-objc` to `pdf21md` (directory and binary)
  - Renamed Swift implementation binary from `pdf22md` to `pdf22md`
  - Updated all class prefixes from `PDF22MD` to `PDF21MD` in Objective-C implementation
  - Updated all build scripts and documentation to reflect new naming
- **MAJOR CODEBASE RESTRUCTURING**: Complete reorganization into two self-contained implementations
- **Dual Implementation Architecture**:
  - `pdf21md/`: Production-ready Objective-C implementation with full functionality
  - `pdf22md/`: Modern Swift library foundation with Swift Package Manager
- **Shared Component Integration**: Moved shared components to implementation-specific directories:
  - `pdf21md/shared-core/`: FileSystemUtils, Constants, ErrorFactory, ConcurrencyManager
  - `pdf21md/shared-algorithms/`: ImageFormatDetection
- **Build System Consolidation**:
  - Created self-contained Makefile for Objective-C implementation
  - Simplified Swift Package Manager manifest for Swift implementation
  - Removed redundant root-level build scripts
- **Import Path Updates**: Fixed all import statements to reference new shared component locations
- **Documentation Overhaul**:
  - Updated main README.md to showcase dual implementation approach
  - Created comprehensive README.md for each implementation
  - Updated project structure to reflect new organization

### Added

- **Self-Contained Implementations**: Both implementations now include their own:
  - Build systems (Makefile for ObjC, Package.swift for Swift)
  - Test resources and test suites
  - Documentation and usage examples
  - Shared components integrated locally
- **Production-Ready Objective-C**: Fully functional `pdf21md` executable with:
  - Complete PDF-to-Markdown conversion
  - Parallel processing with GCD
  - Smart image extraction and format detection
  - Command-line interface with proper argument parsing
- **Modern Swift Foundation**: Swift Package Manager library with:
  - Proper module structure for programmatic usage
  - Test framework foundation
  - Modern Swift patterns ready for implementation

### Removed

- **Eliminated Directory Redundancy**:
  - Removed obsolete `swift/`, `shared/`, `build/`, `test/` directories
  - Consolidated all functionality into two main implementation folders
- **Cleaned Up Build Artifacts**:
  - Removed root-level Makefile, build.sh, pdf22md executable
  - Eliminated duplicate test resources and documentation
- **Streamlined Structure**: Removed intermediate directories and scattered files

### Fixed

- **Build System Issues**:
  - Resolved module cache issues in Swift build.
  - Resolved duplicate main symbol errors in Objective-C build
  - Fixed import path references for shared components
  - Corrected Swift Package Manager manifest syntax errors
- **File System Organization**:
  - Fixed relative path issues in shared component imports
  - Resolved compilation errors from directory restructuring
  - Ensured both implementations build and test successfully

### Added

- **PDF22MDFileSystemUtils**: Unified file system operations consolidating scattered NSFileManager patterns
- **PDF22MDConstants**: Centralized configuration constants eliminating magic numbers across 15+ files
- Enhanced error handling with new file system error codes (InvalidPath, DirectoryNotFound, PermissionDenied)
- Comprehensive codebase analysis using repomix (72,530 tokens, 52 files) for streamlining optimization
- Detailed TASKS.md for systematic code streamlining approach
- Updated TODO.md with final 3% streamlining tasks to reach 100% excellence
- Comprehensive streamlining plan (TASKS.md) for codebase optimization
- Unified build system using single Makefile and build.sh script
- Shared component library (shared/ directory) for common algorithms
- PDF22MDImageFormatDetection utility for optimal image format selection
- Unified test resource directory (shared/test-resources/) for all implementations
- **PDF22MDErrorFactory**: Unified error creation factory eliminating error handling duplication across 9+ files with specialized methods for configuration, file system, and processing errors
- **PDF22MDConcurrencyManager**: Standardized GCD patterns and queue management for consistent concurrency across implementations with shared queues and parallel processing utilities
- **Complete Modern Objective-C Implementation**: Full feature-parity rewrite in modern Objective-C with nullability annotations, lightweight generics, and proper designated initializers
- **Complete Swift Implementation**: Modern Swift implementation with async/await, actors, and Swift Package Manager support
- **Multi-Implementation Architecture**: Three implementations (C/ObjC, Modern ObjC, Swift) for different use cases and platform requirements
- **Advanced Error Handling**: Custom error domains and comprehensive error reporting across all implementations
- **Thread-Safe Asset Management**: Concurrent image processing with proper synchronization
- **Modern Build Infrastructure**: Support for both Makefile and Xcode/SPM build systems
- TROUBLESHOOTING.md documentation for common build and runtime issues
- Enhanced Swift toolchain detection in build scripts
- Better error messages for SWBBuildService.framework missing issue
- pdf22md-benchmark utility for performance testing
- Builder pattern for PDF22MDConversionOptions configuration
- Verbose logging options for PDF loading and conversion processes
- Timeout handling for conversion process to prevent hangs
- Comprehensive test data with sample PDFs and expected output
- Semantic versioning support based on git tags
- Version display option (-v, -V) in the command-line tool
- Release automation script (release.sh) for macOS
- GitHub Actions workflow for automated releases
- Package installer (.pkg) generation for macOS
- **Plan**: Detailed roadmap for robust raster-image extraction across Swift and Objective-C implementations appended to TASKS.md.
- **TODO**: Simplified checklist for the above work inserted into TODO.md.

### Changed

- Restructured project with separate directories for each implementation (pdf21md, pdf22md)
- Moved test files and resources to implementation-specific directories
- Updated object file compilation commands in build scripts

### Improved

- Build scripts now provide clearer guidance when Swift toolchain is corrupted
- Swift build failures are handled more gracefully with specific remediation steps
- Build process for pdf21md to resolve duplicate symbol errors
- Error reporting now includes process IDs for easier debugging
- Conversion feedback with detailed status messages during operations

### Fixed

- Duplicate symbol errors in pdf21md build process
- Build script compatibility issues with object file handling
- PDF processing hang issue with timeout implementation
- Memory leaks in asset management
- **Swift Markdown Output**: Ensured the Swift converter now creates parent directories before writing and reliably writes the generated Markdown file instead of silently failing when the directory is missing.
- **Code Quality**: Removed unused `fontName` variable in `PDFPageProcessorOptimized` to silence compiler warnings.

### Removed

- Legacy archived-old-implementation directory (2,000+ lines of obsolete code)
- Duplicate build scripts (pdf21md/build.sh, release.sh, run-tests.sh)
- Duplicate README files and documentation
- Duplicate PARALLEL_PROCESSING.md files across implementations
- Resolved issue files (102, 201) after fixing Swift toolchain problems
- Obsolete pdf22md-benchmark binary file from version control
- **210+ duplicate test images** across 3 implementations (58MB saved)
- **Duplicate PDF test files** across implementations
- **Duplicate man pages** from implementation directories
- **Duplicate Swift build scripts** (pdf22md/build.sh, release.sh)

### Streamlined

- **File system operations**: Consolidated NSFileManager patterns from 4+ files into PDF22MDFileSystemUtils (~150 lines eliminated)
- **Configuration constants**: Centralized all magic numbers (144.0 DPI, 2.0 threshold, etc.) from 15+ files into PDF22MDConstants
- **Asset management**: Updated PDF22MDAssetManager to use shared file utilities and constants
- **Validation logic**: Unified path validation and directory operations across implementations
- Consolidated build system into single authoritative Makefile and build.sh
- Unified documentation in single root README.md
- Removed code duplication between root and implementation directories
- Extracted image format detection algorithm into shared utility (~100 lines deduplicated)
- Build system automatically compiles shared components with proper dependencies
- **Error handling patterns**: Replaced manual NSError creation with standardized factory methods across all validation and processing code (40-60% reduction in error handling boilerplate)
- **Concurrency patterns**: Unified GCD usage with shared queue management and standardized parallel processing patterns (eliminated duplicate queue creation across 4+ files)
- **Shared component architecture**: Established professional foundation with Core/ directory containing ErrorFactory, ConcurrencyManager, FileSystemUtils, and Constants
- **Test resource consolidation**: Single shared/test-resources/ directory (58MB space saved)
- **Documentation consolidation**: Single man page source (docs/pdf22md.1)
- **Build script unification**: No implementation-specific build scripts
- Universal binary support (Intel and Apple Silicon)
- Man page generation in release packages
- MIT License file for open-source compliance
- GitHub issue templates for bug reports and feature requests
- Comprehensive .gitignore file with proper exclusions
- Build directory structure to separate source from build artifacts
- CHANGELOG.md to track version history
- Professional project documentation standards

### Changed

- **Architectural Modernization**: Complete rewrite of core components using modern Objective-C and Swift patterns
- **Enhanced Font Analysis**: Improved heading detection algorithm with configurable thresholds
- **Robust Asset Processing**: Smart image format selection with transparency detection and quality optimization
- **Memory Management**: Enhanced memory efficiency with proper autorelease pool usage and actor-based resource management (Swift)
- Makefile now supports VERSION variable for build-time versioning
- Makefile now uses a dedicated `build/` directory for object files
- .gitignore updated to properly exclude build artifacts and editor files
- GitHub Actions workflow fixed to use correct binary name
- Project structure reorganized following professional standards

### Fixed

- **Critical Build Issues**: Resolved all compilation errors in modern Objective-C implementation including:
  - Fixed designated initializer chain issues
  - Resolved private instance variable access violations
  - Fixed NSValue CGRect compatibility issues using NSData approach
  - Corrected deprecated UTType constant usage
  - Fixed method signature mismatches and unused variable warnings
- **Memory Safety**: All CGImageRef memory leaks resolved with proper resource management
- **Concurrency Issues**: Thread-safe operations with proper GCD usage and Swift actor patterns
- Build artifacts (.o files) no longer pollute the repository root
- GitHub Actions workflow now correctly references the pdf22md binary
- Make variable in .gitignore replaced with actual filename
- Removed all DEBUG logging statements from production code
- Fixed CLI deadlock caused by main-queue dispatch in `PDFMarkdownConverter`; completions now called directly
- Fixed hanging issue on certain malformed PDFs by replacing low-level CGPDFScanner-based extraction with PDFKit high-level API (see `PDFPageProcessor`)
- Removed unused CGPDFScanner operator callback functions and PDFScannerState struct that were part of the deprecated implementation
- Fixed segmentation fault during asset extraction (Phase 1a): removed premature CGImageRelease calls in `PDFPageProcessor` that deallocated images still in use
- **Build Script Compatibility**: Fixed bash incompatibility in build.sh by replacing `declare -A` associative arrays with simple variables for broader shell compatibility
- **Swift Build Resilience**: Enhanced build.sh with Swift toolchain health checks and graceful fallback handling when Swift toolchain is corrupted
- **Comprehensive Testing Infrastructure**: Implemented complete test framework with unit tests, integration tests, and working test runner for MVP 1.0 readiness
  - Created PDF22MDConverterTests.m for core conversion logic validation
  - Created PDF22MDAssetManagerTests.m for image extraction and management testing
  - Created PDF22MDFontAnalyzerTests.m for heading detection algorithm validation
  - Created EndToEndConversionTests.m for complete pipeline testing
  - Created SimpleConverterTest.m working test executable proving framework functionality
- **Enhanced Error Handling System**: Expanded error definitions with user-friendly messages and actionable suggestions
  - Added 8 specific error codes including encrypted PDF, memory pressure, and processing timeout
  - Implemented PDF22MDErrorHelper with comprehensive user-friendly error messages
  - Added actionable recovery suggestions for all error conditions (e.g., "Try opening in another PDF viewer to verify it's not corrupted")
  - Fixed API compatibility issues in error method naming

### Removed

- Object files from repository root (moved to build directory)

## [1.0.0] - 2024-01-01

### Added

- Initial release of pdf22md
- PDF to Markdown conversion with parallel processing
- Intelligent heading detection based on font size analysis
- Asset extraction with smart image format selection (JPEG/PNG)
- Support for both file and stdin/stdout I/O
- Customizable DPI for vector graphics rasterization
- Grand Central Dispatch (GCD) for multi-core performance
- Comprehensive documentation

### Changed

- **Swift Raster Extraction (Phase 1)**: Added `CGPDFImageExtractor` and integrated it into both page processors; now ignores tiny annotation icons and discards blank/white images to prevent false assets.
