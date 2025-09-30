# Implementation Plan

- [x] 1. Update target frameworks for all projects





  - Update TargetFramework properties in all .csproj files from net6.0 to net9.0 (or net9.0-windows for WPF)
  - Ensure consistent framework targeting across main projects and their corresponding test projects
  - _Requirements: 1.1, 1.2, 1.3, 1.4_

- [x] 1.1 Update MvcMovie project target framework


  - Change TargetFramework from net6.0 to net9.0 in MvcMovie.csproj
  - _Requirements: 1.1, 1.2_

- [x] 1.2 Update RazorMovie project target framework  


  - Change TargetFramework from net6.0 to net9.0 in RazorMovie.csproj
  - _Requirements: 1.1, 1.2_

- [x] 1.3 Update WpfMovie project target framework


  - Change TargetFramework from net6.0-windows to net9.0-windows in WpfMovie.csproj
  - _Requirements: 1.1, 1.3_

- [x] 1.4 Update test project target frameworks


  - Update MvcMovie.Tests.csproj to target net9.0
  - Update RazorMovie.Tests.csproj to target net9.0  
  - Update WpfMovie.Tests.csproj to target net9.0-windows
  - _Requirements: 1.4_

- [x] 2. Update Entity Framework Core packages in MvcMovie project





  - Update Microsoft.EntityFrameworkCore.Design to latest 9.0.x version
  - Update Microsoft.EntityFrameworkCore.SqlServer to latest 9.0.x version
  - Update Microsoft.EntityFrameworkCore.Tools to latest 9.0.x version
  - Update Microsoft.VisualStudio.Web.CodeGeneration.Design to latest 9.0.x version
  - _Requirements: 2.1, 2.3_

- [x] 3. Update database and third-party packages in MvcMovie project





  - Update Microsoft.Data.SqlClient to latest 5.x version compatible with .NET 9
  - Verify DequeNET package compatibility with .NET 9 and update if needed
  - _Requirements: 2.4, 2.5_

- [x] 4. Update ASP.NET Core packages in RazorMovie project




  - Verify AspNetCoreRateLimit compatibility with .NET 9 and update to latest compatible version
  - Update HtmlSanitizer to latest version compatible with .NET 9
  - _Requirements: 2.3, 2.4_

- [x] 5. Update test framework packages across all test projects





  - Update Microsoft.NET.Test.Sdk to latest version in all test projects
  - Update NUnit packages to latest 4.x versions in NUnit-based test projects
  - Update MSTest packages to latest 3.x version in MSTest-based projects
  - Update Moq to latest 4.x version in RazorMovie.Tests
  - Update coverlet.collector to latest version
  - _Requirements: 2.2, 2.4_
-

- [x] 6. Update remaining third-party packages



  - Update Newtonsoft.Json in WpfMovie project to latest 13.x version
  - Verify all package versions are compatible with .NET 9
  - _Requirements: 2.4, 2.5_

- [x] 7. Build and validate solution





  - Perform clean build of entire solution in Debug configuration
  - Perform clean build of entire solution in Release configuration
  - Verify all NuGet packages restore without conflicts
  - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [x] 8. Run and validate all tests




  - Execute all tests in MvcMovie.Tests project and verify they pass
  - Execute all tests in RazorMovie.Tests project and verify they pass
  - Execute all tests in WpfMovie.Tests project and verify they pass
  - Fix any test failures caused by framework upgrade while maintaining test coverage
  - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [x] 9. Address any compilation or runtime issues





  - Fix any compilation errors caused by API changes between .NET 6 and .NET 9
  - Replace any obsolete APIs with their .NET 9 equivalents where applicable
  - Update code to leverage .NET 9 performance improvements where beneficial
  - _Requirements: 5.1, 5.2, 5.3, 5.4_

- [x] 10. Perform application validation testing




  - Start and test MvcMovie web application functionality
  - Start and test RazorMovie web application functionality  
  - Launch and test WpfMovie desktop application functionality
  - Verify all core features work as expected after upgrade
  - Compare performance with .NET 6 version to ensure no regressions
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_