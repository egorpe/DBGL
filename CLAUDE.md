# CLAUDE.md - AI Assistant Guide for DBGL

This document provides comprehensive guidance for AI assistants working on the DBGL (DOSBox Game Launcher) codebase.

## Project Overview

**DBGL** is a cross-platform graphical launcher for DOSBox emulation, enabling users to manage and organize DOS games with a feature-rich interface.

- **Current Version**: 0.98
- **Language**: Java 17
- **Build System**: Apache Ant
- **UI Framework**: SWT (Standard Widget Toolkit)
- **Database**: HSQLDB (embedded)
- **Supported Platforms**: Windows, Linux 64-bit, macOS (x86 and ARM/Apple Silicon)
- **Internationalization**: 21 languages supported

### Key Features
- Game profile and template management
- DOSBox configuration management
- Multiple mount types (directory, image, FAT, ISO, PhysFS, overlay)
- Game database integration (MobyGames, TheGamesDB, Pouet)
- Import/export functionality for game collections
- Multi-format export (HTML, CSV, TXT via XSLT)
- ExoDOS integration
- Screenshot management
- Multi-language support

## Repository Structure

```
/home/user/DBGL/
├── .github/
│   └── workflows/
│       └── ant.yml                 # GitHub Actions CI/CD configuration
├── .gitignore
├── build.xml                       # Apache Ant build configuration
├── README.md
├── libtest/                        # Test dependencies
│   ├── hamcrest-core-1.3.jar
│   └── junit-4.13.2.jar
└── src/
    ├── dist/                       # Distribution resources
    │   ├── shared/                 # Cross-platform resources
    │   │   ├── db/                 # MobyGames database (HSQLDB)
    │   │   ├── lib/                # Core dependencies
    │   │   ├── templates/          # DOSBox configuration templates
    │   │   └── xsl/                # XSLT stylesheets for export
    │   ├── winshared/              # Windows-specific resources
    │   │   └── lib/                # swtwin64.jar
    │   ├── linuxshared/            # Linux-specific resources
    │   │   └── lib/                # swtlin64.jar
    │   ├── macshared/              # macOS shared resources
    │   ├── mac_x86/                # macOS x86 app bundle
    │   │   └── DBGL.app/
    │   └── mac_arm/                # macOS ARM app bundle
    │       └── DBGL.app/
    ├── java/                       # Java source code
    │   ├── org/dbgl/               # Main application packages
    │   └── exodos/                 # ExoDOS integration utilities
    └── resources/
        ├── i18n/                   # Internationalization bundles
        ├── img/                    # Image assets
        └── version.properties      # Version configuration
```

## Source Code Organization

### Package Structure (206 Java files)

#### 1. `org.dbgl.gui` (78 files)
User interface layer using SWT framework.

**Key Components:**
- `Launcher.java` - Main application entry point (src/java/org/dbgl/gui/Launcher.java)
- `SendToProfile.java` - External integration for "Send to Profile" functionality
- `dialog/` - Main windows and dialogs
  - `MainWindow.java` - Primary application window
  - `SettingsDialog.java` - Application settings
  - `EditProfileDialog.java` - Game profile editor
  - `EditTemplateDialog.java` - Template editor
  - Various specialized dialogs for import/export, search, etc.
- `controls/` - Custom UI controls and widgets
- `listeners/` - Event handling
- `thread/` - Background threading for UI responsiveness
- `interfaces/` - UI contracts and interfaces
- `abstractdialog/` - Base classes for dialog windows

#### 2. `org.dbgl.model` (58 files)
Domain models and business logic.

**Key Packages:**
- `entity/` - Core domain entities
  - `Profile` - Game profile data model
  - `Template` - DOSBox configuration template
  - `Filter` - Search/filter criteria
  - `SharedConf` - Shared configuration
  - `GamePackEntry` - Game package entry
- `aggregate/` - Aggregate root models
  - `DosboxVersion` - DOSBox version management
  - `Template` - Template aggregates
  - `Profile` - Profile aggregates
- `factory/` - Factory classes for entity creation
- `repository/` - Data access patterns
- `conf/` - Configuration models
  - Mount types (directory, image, FAT, ISO, PhysFS, overlay)
  - DOSBox configuration
  - DFend import compatibility
- `helper/` - Domain helpers (e.g., `DriveLetterHelper`)

#### 3. `org.dbgl.util` (36 files, 6,114 lines)
Utility classes for various operations.

**Key Utilities:**
- `FilesUtils` - File operations and management
- `ExecuteUtils` - Process execution
- `SystemUtils` - System-level operations
- `XmlUtils` - XML parsing and manipulation
- `fat/` - FAT filesystem utilities
- `archive/` - Archive handling (ZIP, etc.)
- `searchengine/` - Game database search integration
- `gif/` - GIF generation for screenshots
- `iso/` - ISO image handling

#### 4. `org.dbgl.service` (12 files)
Business services layer.

**Key Services:**
- `DatabaseService` - Database operations
- `MetropolisDatabaseService` - Metropolis database integration
- `ImportExportProfilesService` - Profile import/export
- `ImportExportTemplatesService` - Template import/export
- `SettingsService` - Settings management
- `TextService` - Internationalization and text handling

#### 5. `org.dbgl.test` (6 files)
Unit tests using JUnit 4.

**Test Classes:**
- `AllTests.java` - Test suite runner
- `DBConfWSTest.java` - Database configuration tests
- `MobyGamesTest.java` - MobyGames API integration tests
- `PouetTest.java` - Pouet API integration tests
- `TheGamesDBTest.java` - TheGamesDB API integration tests
- `TemplateTests.java` - Template tests (1,209 lines)

#### 6. Other Packages
- `org.dbgl.app` (2 files) - Utility applications
  - `Repair.java` - Database repair utility
  - `SetupGameMD5s.java` - MD5 hash setup for games
- `org.dbgl.preprocess` (2 files) - Build-time preprocessing (resource bundle compaction)
- `org.dbgl.connect` (1 file) - Messaging/communication
- `org.dbgl.constants` (1 file) - Application constants
- `org.dbgl.exception` (2 files) - Custom exceptions
  - `InvalidMountstringException`
  - `DrivelettersExhaustedException`
- `exodos` (8 files) - ExoDOS format import/conversion

## Dependencies

### Core Libraries (in `src/dist/shared/lib/`)
- **commons-io-2.15.1.jar** - Apache Commons I/O utilities
- **commons-lang3-3.14.0.jar** - Apache Commons language utilities
- **commons-text-1.11.0.jar** - Apache Commons text processing
- **hsqldb-2.7.2.jar** - HyperSQL Database (embedded relational database)
- **json-20231013.jar** - JSON processing
- **jersey-2.41.jar** - JAX-RS REST client (fat jar combining multiple Jersey components)
- **gallery-2.3.0.jar** - Image gallery/slideshow library

### Platform-Specific Libraries
- **swtwin64.jar** - SWT for Windows 64-bit (in `src/dist/winshared/lib/`)
- **swtlin64.jar** - SWT for Linux 64-bit (in `src/dist/linuxshared/lib/`)
- **swtmac64.jar** - SWT for macOS x86 and ARM (in `src/dist/mac_*/DBGL.app/Contents/MacOS/lib/`)
  - **Note**: The original version had a buggy SWT for Apple Silicon; this fork uses a nightly build

### Test Dependencies (in `libtest/`)
- **junit-4.13.2.jar** - JUnit 4 testing framework
- **hamcrest-core-1.3.jar** - Hamcrest matchers for assertions

## Build System (Apache Ant)

### Build Configuration
- **File**: `build.xml` (220 lines)
- **Java Compiler**: Java 17 with release flag
- **Vendor**: Ronald Blankendaal
- **Bundled DOSBox**: DOSBox-0.74-3

### Key Build Targets

#### Primary Targets
- `ant clean` - Remove build and dist directories
- `ant compile` - Compile Java source code
- `ant jar` - Create main dbgl.jar file
- `ant dist` - Build all platform distributions (default target)

#### Platform-Specific Targets
- `ant distwindows` - Windows distribution (ZIP file)
- `ant distlinux` - Linux 64-bit distribution (tar.gz)
- `ant distmac_x86` - macOS x86 distribution (DMG) - **requires macOS**
- `ant distmac_arm` - macOS ARM distribution (DMG) - **requires macOS**

#### Additional Targets
- `ant distsrc` - Source code packages (full source, Java source, JAR)
- `ant disti18n` - Internationalization package
- `ant jersey` - Build fat Jersey JAR from components (in `libjersey/`)

### Build Process Details

1. **Compilation**:
   - Sources from `src/java/`
   - Outputs to `build_ant/`
   - Uses Java 17 with deprecation warnings enabled
   - Includes all platform-specific SWT JARs in classpath

2. **JAR Creation**:
   - Resource bundle compaction (preprocessing step)
   - Excludes test, preprocess, and app packages
   - Maximum compression (level 9)
   - Main-Class: `org.dbgl.gui.Launcher`

3. **Distribution**:
   - Creates platform-specific directory structures
   - Includes shared resources, templates, XSL stylesheets, database
   - Platform-specific SWT libraries
   - Line ending fixes for Unix/Linux platforms (`fixcrlf`)
   - macOS: Creates app bundles, sets permissions, creates DMG images

### Version Management
- Version defined in `src/resources/version.properties`
- Format: `majorversion.minorversion` (e.g., 0.98)
- Used in filenames: `dbgl098.zip`, `dbgl098-arm.dmg`, etc.

## Development Workflows

### Setting Up Development Environment

1. **Prerequisites**:
   - JDK 17 (Temurin distribution recommended)
   - Apache Ant
   - Git
   - (For macOS builds) macOS system with `hdiutil`

2. **Clone and Build**:
   ```bash
   git clone <repository-url>
   cd DBGL
   ant dist
   ```

3. **IDE Setup**:
   - Import as Ant project
   - Set Java compiler to Java 17
   - Add libraries from `src/dist/*/lib/` to classpath
   - Add test libraries from `libtest/`

### Running Tests

```bash
# Compile with tests included
ant compile

# Run specific test class
java -cp build_ant:src/dist/shared/lib/*:libtest/* org.junit.runner.JUnitCore org.dbgl.test.AllTests
```

### Making Changes

#### Code Style Conventions
- **Indentation**: Tabs (observed from existing code)
- **Naming**:
  - Classes: PascalCase
  - Methods/variables: camelCase
  - Constants: UPPER_SNAKE_CASE
- **Package structure**: Follow existing patterns
  - GUI code in `org.dbgl.gui`
  - Models in `org.dbgl.model`
  - Services in `org.dbgl.service`
  - Utilities in `org.dbgl.util`

#### Adding New Features

1. **Identify the layer**:
   - UI changes → `org.dbgl.gui`
   - Data models → `org.dbgl.model.entity`
   - Business logic → `org.dbgl.service`
   - Utilities → `org.dbgl.util`

2. **Follow design patterns**:
   - Use factories for complex object creation (`org.dbgl.model.factory`)
   - Use repositories for data access (`org.dbgl.model.repository`)
   - Use services for business logic (`org.dbgl.service`)

3. **Internationalization**:
   - Add text keys to `src/resources/i18n/MessagesBundle.properties`
   - Provide translations in language-specific bundles
   - Access via `TextService`

4. **Testing**:
   - Add unit tests in `org.dbgl.test`
   - Update `AllTests.java` suite
   - Use JUnit 4 annotations (@Test, @Before, @After)

### Working with External APIs

The application integrates with several game databases:

- **MobyGames**: `org.dbgl.util.searchengine.MobyGamesSearchEngine`
- **TheGamesDB**: `org.dbgl.util.searchengine.TheGamesDBSearchEngine`
- **Pouet**: `org.dbgl.util.searchengine.PouetSearchEngine`

Uses Jersey client (JAX-RS) for HTTP requests and JSON parsing.

### Database Management

- **Engine**: HSQLDB (embedded)
- **Location**: `src/dist/shared/db/mobygames.*`
- **Size**: ~32MB data file
- **Purpose**: Game metadata storage
- **Service**: `DatabaseService`, `MetropolisDatabaseService`

### Configuration Files

- **Templates**: `src/dist/shared/templates/default.xml` - Default DOSBox configurations
- **XSLT**: `src/dist/shared/xsl/*.xsl` - Export transformation stylesheets
- **Properties**: `src/resources/version.properties` - Version tracking

## CI/CD Pipeline

### GitHub Actions Workflow

**File**: `.github/workflows/ant.yml`

**Triggers**:
- Push to `main` branch
- Pull requests to `main` branch

**Environment**:
- Runner: `ubuntu-latest`
- JDK: 17 (Temurin distribution)

**Steps**:
1. Checkout code
2. Setup JDK 17
3. Run `ant -noinput -buildfile build.xml`

**Note**: macOS-specific builds (DMG creation) are not run in CI as they require macOS runners.

## Git Conventions

### .gitignore

Excluded from version control:
- `.idea/` - IntelliJ IDEA project files
- `*.iml` - IntelliJ IDEA module files
- `settings.conf` - User-specific settings
- `out/` - Build output
- Runtime directories: `db/`, `captures/`, `dosroot/`, `export/`, `profiles/`
- `templates/`, `xsl/` - Generated/copied from dist
- `dist/` - Build distributions

### Branch Strategy

- Main branch: (as specified in ant.yml triggers)
- Feature branches: Use descriptive names
- Claude AI branches: Prefix with `claude/` (e.g., `claude/add-claude-documentation-oRyva`)

## Key Considerations for AI Assistants

### When Modifying Code

1. **Always read files before modifying** - Never propose changes to code you haven't read
2. **Respect the architecture** - Follow the existing layered structure (GUI → Service → Model → Util)
3. **Maintain Java 17 compatibility** - Don't use features beyond Java 17
4. **Consider cross-platform compatibility** - Test changes don't break Windows, Linux, or macOS
5. **Update internationalization** - Add new text strings to all language bundles
6. **Follow SWT patterns** - Use SWT widgets and patterns consistently
7. **Handle resources properly** - Dispose SWT resources to prevent memory leaks
8. **Update tests** - Add or update tests for new functionality

### Security Considerations

1. **Avoid path traversal** - Validate user-provided paths
2. **Sanitize shell commands** - Be careful with `ExecuteUtils` and DOSBox command execution
3. **Validate XML input** - Use safe XML parsing to prevent XXE attacks
4. **Database safety** - Use parameterized queries with HSQLDB
5. **File permissions** - Respect file system permissions, especially on Unix-like systems

### Performance Considerations

1. **UI responsiveness** - Use background threads for long operations (`org.dbgl.gui.thread`)
2. **Database optimization** - Index queries appropriately
3. **Memory management** - Dispose SWT resources, close streams
4. **Large file handling** - Stream large files instead of loading entirely into memory

### Platform-Specific Considerations

1. **File paths** - Use `File.separator` or `Path` APIs, never hardcode `/` or `\`
2. **Line endings** - The build process handles this with `fixcrlf`
3. **SWT libraries** - Each platform has its own SWT JAR
4. **macOS app bundles** - Special structure with Info.plist and resource directories
5. **Executable permissions** - Scripts need `chmod +x` on Unix-like systems

### Common Tasks

#### Adding a New UI Dialog
1. Create class in `org.dbgl.gui.dialog` extending appropriate base
2. Use SWT layout managers (GridLayout, FormLayout)
3. Implement resource disposal
4. Add internationalized strings
5. Wire up event listeners

#### Adding a New DOSBox Mount Type
1. Add enum to `org.dbgl.model.conf.mount`
2. Update mount string parsing logic
3. Update UI controls for mount configuration
4. Update template handling
5. Add tests

#### Adding a New Export Format
1. Create XSLT stylesheet in `src/dist/shared/xsl/`
2. Update export service to include new format
3. Add UI option for new format
4. Update documentation

#### Updating Dependencies
1. Replace JAR in appropriate `lib/` directory
2. Update `build.xml` if needed
3. Test compilation and runtime
4. Update this documentation

## Internationalization (i18n)

### Supported Languages (21)

- Arabic (ar)
- Chinese Simplified (zh)
- Chinese Traditional (zh_TW)
- Danish (da)
- Dutch (nl)
- English (en, default)
- Finnish (fi)
- French (fr)
- German (de)
- Greek (el)
- Italian (it)
- Korean (ko)
- Polish (pl)
- Portuguese Brazilian (pt_BR)
- Russian (ru)
- Slovak (sk)
- Slovenian (sl)
- Spanish (es)
- Spanish Capitalized (es__Capitalizado)
- Swedish (sv)

### Adding Translations

1. Add key-value pairs to `src/resources/i18n/MessagesBundle.properties` (English default)
2. Translate to other language files (`MessagesBundle_<lang>.properties`)
3. Access in code via `TextService`
4. Use Unicode escapes for non-ASCII characters or save as UTF-8

### Resource Bundle Compaction

Build process runs `org.dbgl.preprocess.CompactResourceBundles` to optimize bundles before packaging.

## External Integrations

### ExoDOS Support
- Package: `exodos`
- Purpose: Import and convert ExoDOS game collections
- ExoDOS is a comprehensive DOS game collection distribution

### Game Databases
- **MobyGames**: Comprehensive game metadata
- **TheGamesDB**: Game information and artwork
- **Pouet**: Demoscene productions database

## Troubleshooting

### Build Issues

**Problem**: Compilation fails with "release version 17 not supported"
- **Solution**: Ensure JDK 17+ is installed and `JAVA_HOME` is set correctly

**Problem**: macOS DMG creation fails
- **Solution**: DMG targets only work on macOS with `hdiutil` available

**Problem**: Missing dependencies
- **Solution**: Ensure all JARs in `src/dist/*/lib/` are present

### Runtime Issues

**Problem**: SWT native library errors
- **Solution**: Ensure correct platform-specific SWT JAR is in classpath

**Problem**: Database errors
- **Solution**: Check HSQLDB files in `db/` directory aren't corrupted

**Problem**: DOSBox not launching
- **Solution**: Verify DOSBox path in settings, check permissions on Unix

## Resources

- **Project Website**: http://dbgl.org
- **DOSBox**: https://www.dosbox.com/
- **SWT Documentation**: https://www.eclipse.org/swt/
- **HSQLDB Documentation**: http://hsqldb.org/

## Notes for Claude AI Assistants

1. **This is a mature, stable project** - Avoid unnecessary refactoring
2. **Respect the existing patterns** - The codebase uses consistent design patterns
3. **Cross-platform compatibility is critical** - Always consider Windows, Linux, and macOS
4. **The user base is international** - Maintain i18n support
5. **DOSBox integration is the core feature** - Changes must not break DOSBox compatibility
6. **Performance matters** - This manages large game collections
7. **Backward compatibility** - Consider existing user configurations and data

## Version History

- **0.98** (Current) - Apple Silicon support with updated SWT nightly build

---

*This document was generated on 2026-01-22 for DBGL version 0.98*
