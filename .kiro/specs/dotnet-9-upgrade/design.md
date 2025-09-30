# Design Document

## Overview

The .NET 9 upgrade involves systematically updating all projects in the MvcMovieNet6 solution from .NET 6 to .NET 9. This includes updating target frameworks, NuGet package references, and addressing any breaking changes. The upgrade will be performed in a structured manner to ensure compatibility and maintain existing functionality.

## Architecture

The solution contains the following project types that require different upgrade approaches:

- **Web Projects (MVC & Razor Pages)**: Target `net9.0` framework
- **Desktop Projects (WPF)**: Target `net9.0-windows` framework  
- **Test Projects**: Target the same framework as their corresponding main projects

### Project Dependencies

```
MvcMovieNet6.sln
├── MvcMovie (net9.0) 
│   └── MvcMovie.Tests (net9.0)
├── RazorMovie (net9.0)
│   └── RazorMovie.Tests (net9.0)  
└── WpfMovie (net9.0-windows)
    └── WpfMovie.Tests (net9.0-windows)
```

## Components and Interfaces

### Target Framework Updates

1. **Web Applications**: 
   - Change `<TargetFramework>net6.0</TargetFramework>` to `<TargetFramework>net9.0</TargetFramework>`

2. **WPF Applications**:
   - Change `<TargetFramework>net6.0-windows</TargetFramework>` to `<TargetFramework>net9.0-windows</TargetFramework>`

3. **Test Projects**:
   - Update to match their corresponding main project frameworks

### Package Reference Updates

#### Entity Framework Core (MvcMovie project)
- `Microsoft.EntityFrameworkCore.Design`: Update to 9.0.x
- `Microsoft.EntityFrameworkCore.SqlServer`: Update to 9.0.x  
- `Microsoft.EntityFrameworkCore.Tools`: Update to 9.0.x
- `Microsoft.VisualStudio.Web.CodeGeneration.Design`: Update to 9.0.x

#### ASP.NET Core Packages (RazorMovie project)
- `AspNetCoreRateLimit`: Verify compatibility with .NET 9
- `HtmlSanitizer`: Update to latest compatible version

#### Test Framework Packages
- `Microsoft.NET.Test.Sdk`: Update to latest version (17.12.0 or newer)
- `NUnit`: Update to latest 4.x version for .NET 9 compatibility
- `NUnit3TestAdapter`: Update to latest version
- `MSTest`: Update to latest 3.x version

#### Third-party Packages
- `Microsoft.Data.SqlClient`: Update to latest 5.x version
- `DequeNET`: Verify .NET 9 compatibility
- `Newtonsoft.Json`: Update to latest 13.x version
- `Moq`: Update to latest 4.x version

## Data Models

No changes to data models are expected as part of the framework upgrade. Entity Framework Core 9.0 maintains compatibility with existing model definitions from EF Core 6.0.

## Error Handling

### Potential Breaking Changes

1. **API Changes**: Some APIs may have been deprecated or changed between .NET 6 and .NET 9
2. **Package Incompatibilities**: Some third-party packages may not yet support .NET 9
3. **Build Warnings**: New analyzers in .NET 9 may generate additional warnings

### Mitigation Strategies

1. **Incremental Updates**: Update one project at a time to isolate issues
2. **Package Compatibility Check**: Verify each package supports .NET 9 before updating
3. **Fallback Versions**: Keep track of working package versions in case rollback is needed
4. **Code Analysis**: Use .NET 9 analyzers to identify potential issues

## Testing Strategy

### Build Verification
1. Clean and rebuild solution after each project update
2. Verify no compilation errors in both Debug and Release configurations
3. Ensure all NuGet packages restore successfully

### Functional Testing
1. Run all existing unit tests to verify functionality
2. Perform smoke testing of each application:
   - MvcMovie: Verify web application starts and basic CRUD operations work
   - RazorMovie: Verify Razor Pages application starts and renders correctly
   - WpfMovie: Verify desktop application launches and UI functions properly

### Performance Validation
1. Compare application startup times before and after upgrade
2. Monitor memory usage patterns
3. Verify no performance regressions in critical paths

## Implementation Approach

### Phase 1: Framework Updates
Update target frameworks in all project files from .NET 6 to .NET 9

### Phase 2: Package Updates  
Systematically update NuGet package references to .NET 9 compatible versions

### Phase 3: Build and Test
Build solution and run tests to identify any issues requiring code changes

### Phase 4: Issue Resolution
Address any compilation errors, test failures, or runtime issues

### Phase 5: Validation
Perform comprehensive testing to ensure all functionality works correctly

## Risk Assessment

**Low Risk**: 
- Target framework updates
- Microsoft package updates (EF Core, ASP.NET Core)
- Test framework updates

**Medium Risk**:
- Third-party package compatibility
- Potential API changes requiring code modifications

**Mitigation**: Thorough testing at each step and maintaining ability to rollback changes if needed.