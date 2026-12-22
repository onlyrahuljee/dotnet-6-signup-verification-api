# M-UPGRADE: WEBAPIdotnet-6 (.NET 6.0 to 10.0)

## Job
- Application: WEBAPIdotnet-6; component: WEBAPIdotnet-6; stack: .NET; build tool: MSBuild (dotnet build)
- Current version: 6.0 (net6.0); target version: 10.0 (net10.0)

## Analysis summary
- totalIssues 4 (critical 1, high 3, medium 0, low 0); estimatedEffort 2-4 hours; upgradeComplexity Simple
- deprecatedApisFound 0; breakingChanges 1; compatibilityScore 80

## Analysis issues
| id | severity | category | title | file | line | description | remediation |
|---|---|---|---|---|---|---|---|
| issue-1 | critical | project-configuration | TargetFramework net6.0 is below the target | WebApi.csproj | 3 | Project targets net6.0, does not build/run on .NET 10 | Change TargetFramework to net10.0 |
| issue-2 | high | package-references | Microsoft.EntityFrameworkCore.Sqlite 6.0.2 clashes with .NET 10 framework packages | WebApi.csproj | 16 | EF Core 6.0.2 conflicts with Microsoft.Extensions.* of net10.0 | Update to 10.0.x |
| issue-3 | high | package-references | Microsoft.EntityFrameworkCore.Design 6.0.2 does not match EF Core 10 | WebApi.csproj | 12 | Version conflict with EF Core 10 | Update to 10.0.x |
| issue-4 | high | package-references | Microsoft.AspNetCore.Authentication.JwtBearer 6.0.2 clashes with ASP.NET Core 10 | WebApi.csproj | 11 | Package downgrade error on net10.0 | Update to 10.0.x |

## Dependencies
- Incompatible: none.
- Upgradeable (analysis): AutoMapper 11.0.1, AutoMapper.Extensions.Microsoft.DependencyInjection 11.0.0, BCrypt.Net-Next 4.0.2, MailKit 3.1.1, Swashbuckle.AspNetCore 6.2.3, System.IdentityModel.Tokens.Jwt 6.16.0.
- Build tool analysis: SDK-style project, Microsoft.NET.Sdk.Web, built with the .NET 10 SDK.

## Transformation summary
- updatesCompleted 5, updatesFailed 5, filesModified 2 (WebApi.csproj, M-UPGRADE.md), successRate 50
- Retargeted WebApi.csproj to net10.0, moved the three Microsoft.* packages to 10.0.16, and System.IdentityModel.Tokens.Jwt to 8.19.2 because the build rejected 6.16.0 (NU1605).

## Changes made
1. TargetFramework (WebApi.csproj line 3, Critical, project-configuration, issue-1): `net6.0` -> `net10.0`.
2. Microsoft.EntityFrameworkCore.Sqlite (line 16, High, package-references, issue-2): `6.0.2` -> `10.0.16`.
3. Microsoft.EntityFrameworkCore.Design (line 12, High, package-references, issue-3): `6.0.2` -> `10.0.16`.
4. Microsoft.AspNetCore.Authentication.JwtBearer (line 11, High, package-references, issue-4): `6.0.2` -> `10.0.16`.
5. System.IdentityModel.Tokens.Jwt (line 19, High, package-references, no issue id): `6.16.0` -> `8.19.2`; fixes "error NU1605: Detected package downgrade: System.IdentityModel.Tokens.Jwt from 8.19.2 to 6.16.0".

## Changes not made
All "Not needed:" (restore and build on net10.0): AutoMapper 11.0.1, AutoMapper.Extensions.Microsoft.DependencyInjection 11.0.0, BCrypt.Net-Next 4.0.2, MailKit 3.1.1, Swashbuckle.AspNetCore 6.2.3 (WebApi.csproj, Medium/Low, dependencies). Suggested approach: upgrade separately, noting NU1902/NU1903 advisories for AutoMapper, MailKit/MimeKit and Swashbuckle SwaggerUI.

## Files changed
- WebApi.csproj
- M-UPGRADE.md

## Build, tests and target
- `dotnet build WebApi.csproj` compiles with 0 errors (18 NuGet vulnerability warnings, all on packages left as they were or their transitives).
- No test project exists. The application was not started; the database migration was not run here.
- check_target: all project files target 10.0.

## After the upgrade
- Run the app once: EF Core 9+ makes `Database.Migrate()` throw if the model differs from the migration snapshot (not run here). If so, add a migration.
- Review the NuGet vulnerability warnings (AutoMapper, MailKit/MimeKit, Swashbuckle SwaggerUI).
- System.IdentityModel.Tokens.Jwt is now 8.x; token creation and validation were not run here.
