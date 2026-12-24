# M-UPGRADE: dotnet-6-signup-verification

## Job
- Application: dotnet-6-signup-verification
- Component: dotnet-6-signup-verification-a
- Stack: .NET, build tool MSBuild
- Current version: 6.0 (net6.0)
- Target version: 10.0 (net10.0)

## Analysis summary
- totalIssues 4 (critical 1, high 3, medium 0, low 0)
- estimatedEffort 2-4 hours, upgradeComplexity Simple
- deprecatedApisFound 0, breakingChanges 4, compatibilityScore 85

## Analysis issues
| id | severity | category | title | filePath | line | description | remediation |
|---|---|---|---|---|---|---|---|
| issue-1 | critical | project-configuration | TargetFramework is net6.0 | WebApi.csproj | 3 | The project targets net6.0, so it runs on the .NET 6 runtime, not .NET 10. | Change TargetFramework to net10.0; keep ImplicitUsings as it is. |
| issue-2 | high | package-references | Microsoft.AspNetCore.Authentication.JwtBearer 6.0.2 is a net6.0 framework package | WebApi.csproj | 11 | The 6.x package clashes with the ASP.NET Core 10 shared framework and can fail restore. | Move to the newest 10.0.x; keep System.IdentityModel.Tokens.Jwt matching the Microsoft.IdentityModel.* packages. |
| issue-3 | high | package-references | Microsoft.EntityFrameworkCore.Design 6.0.2 older than the target | WebApi.csproj | 12 | The 6.x design-time package mismatches EF Core 10. | Move to the newest 10.0.x; keep IncludeAssets and PrivateAssets. |
| issue-4 | high | package-references | Microsoft.EntityFrameworkCore.Sqlite 6.0.2 older than the target | WebApi.csproj | 16 | The 6.x provider clashes with the EF Core 10 packages. | Move to the newest 10.0.x. |

## Dependencies
- Incompatible: none.
- Upgradeable: AutoMapper 11.0.1, AutoMapper.Extensions.Microsoft.DependencyInjection 11.0.0, BCrypt.Net-Next 4.0.2, MailKit 3.1.1, Swashbuckle.AspNetCore 6.2.3, System.IdentityModel.Tokens.Jwt 6.16.0.
- Build-tool analysis: single project WebApi.csproj (Microsoft.NET.Sdk.Web); no global.json, Dockerfile, CI file or Directory.Build.props.

## Transformation summary
- updatesCompleted 5, updatesFailed 1, filesModified 2 (WebApi.csproj, M-UPGRADE.md), successRate 83
- Retargeted WebApi.csproj to net10.0, moved JwtBearer and the two EF Core packages to 10.0.16, and moved System.IdentityModel.Tokens.Jwt to 8.19.2, which the restore requires.

## Changes made
- Retarget to net10.0 (WebApi.csproj, line 3, Critical, project-configuration, issue-1): `<TargetFramework>net6.0</TargetFramework>` -> `net10.0`.
- JwtBearer (WebApi.csproj, line 11, High, package-references, issue-2): `Version="6.0.2"` -> `Version="10.0.16"`.
- EF Core Design (WebApi.csproj, line 12, High, package-references, issue-3): `Version="6.0.2"` -> `Version="10.0.16"`.
- EF Core Sqlite (WebApi.csproj, line 16, High, package-references, issue-4): `Version="6.0.2"` -> `Version="10.0.16"`.
- System.IdentityModel.Tokens.Jwt (WebApi.csproj, line 18, High, package-references, no issue id): `Version="6.16.0"` -> `Version="8.19.2"`. Without it the restore fails with NU1605 (package downgrade from 8.19.2 to 6.16.0).

## Changes not made
- Other packages (AutoMapper, AutoMapper.Extensions.Microsoft.DependencyInjection, BCrypt.Net-Next, MailKit, Swashbuckle.AspNetCore), WebApi.csproj, Medium: "Not needed:" they restore and build on net10.0. Suggested approach: update them later for the NU1902/NU1903 vulnerability warnings the build shows. Not tied to an issue id (the analysis lists them only as upgradeable).

## Files changed
- WebApi.csproj
- M-UPGRADE.md

## Build, tests and target
- `dotnet build WebApi.csproj` compiles, 0 errors, 18 warnings (NU1902/NU1903 vulnerability notices for old packages).
- No test project exists.
- check_target: every project file names 10.0.
- Not run here: the API was not started, so sign-up, login, refresh-token requests, Database.Migrate() and Swagger UI with Swashbuckle 6.2.3 were not checked at run time.

## After the upgrade
- Start the API and check sign-up, login, refresh-token, Database.Migrate() and Swagger UI.
- Consider updating AutoMapper, MailKit and Swashbuckle for the vulnerability warnings.
- No API replacement was needed; the code is unchanged.
