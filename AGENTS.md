# Agent Session Documentation

## Overview
This document tracks significant changes and insights about the AccidentalFish.AspNet.Identity.Azure project through agent-assisted development sessions.

**Last Updated**: 2025-11-15  
**Repository**: AccidentalFish.AspNet.Identity.Azure  
**Status**: Active

---

## Project Summary

AccidentalFish.AspNet.Identity.Azure is a .NET 4.5 library providing Azure integration helpers for ASP.NET 4.5 Identity framework. The library enables:

1. **Azure Active Directory (AAD) Groups as Roles**: Use AAD groups for role-based authorization with `[Authorize(Roles="...")]` attributes
2. **Azure Table Storage Provider**: Store ASP.NET Identity data in Azure Table Storage instead of Entity Framework/SQL

---

## Repository Structure

### Core Library
- **AccidentalFish.AspNet.Identity.Azure/** - Main library implementation
  - `TableUserStore.cs` - Azure Table Storage implementation of IUserStore
  - `GraphRoleClaimsAuthenticationManager.cs` - Claims manager for AAD group-based roles
  - `TableUser.cs`, `TableUserClaim.cs`, `TableUserLogin.cs`, `TableUserRole.cs` - Table entity models
  - `TableUserIndexBuilder.cs` - Index building for efficient queries
  - `GraphAPIHelper/` - Azure AD Graph API integration utilities

### Example Projects
1. **MVC5AuthenticationExample.Web** - MVC 5 basic authentication example
2. **MVC5AuthenticationIdentityProvider2Example.Web** - MVC 5 with Identity 2.0 features (email confirmation, password reset)
3. **WebAPI2AuthenticationExample.Web** - Web API 2 OAuth bearer token authentication example

---

## Key Components

### Azure Table Storage Identity Provider

**Files**: `TableUserStore.cs`, `TableUser*.cs`, `TableUserIndexBuilder.cs`

The table storage implementation provides a complete ASP.NET Identity provider using Azure Tables:

- **TableUser**: Main user entity stored with PartitionKey=UserId, RowKey=""
- **TableUserClaim**: User claims (PartitionKey=UserId, RowKey=ClaimId)
- **TableUserLogin**: External login providers (PartitionKey=UserId, RowKey=LoginProvider+ProviderKey)
- **TableUserRole**: User role assignments (PartitionKey=UserId, RowKey=RoleName)
- **Index Tables**: Email and login provider indexes for efficient lookups

**Key Features**:
- Implements all required Identity interfaces (IUserStore, IUserLoginStore, IUserClaimStore, IUserRoleStore, IUserPasswordStore, IUserSecurityStampStore, IUserEmailStore, IUserPhoneNumberStore, IUserTwoFactorStore, IUserLockoutStore)
- Automatic table creation on first use
- Index tables for username/email uniqueness and efficient queries
- Support for duplicate detection via custom exceptions

### AAD Graph API Integration

**Files**: `GraphRoleClaimsAuthenticationManager.cs`, `GraphAPIHelper/*`

Enables using Azure AD groups as application roles:

- `GraphRoleClaimsAuthenticationManager` - Claims authentication manager that queries AAD Graph API
- Fetches user group memberships on authentication
- Converts AD groups to role claims
- Configured via web.config settings (AADClientId, AADPassword, RoleClaimIssuer)

**Graph API Helper Components**:
- `DirectoryDataService_partial.cs` - Graph API service wrapper
- `DirectoryDataServiceAuthorizationHelper.cs` - OAuth token management
- `AADJWTToken.cs` - JWT token parsing
- `DirectoryServiceReference.cs` - Auto-generated Graph API reference

---

## Configuration

### Azure Table Storage Setup
```xml
<appSettings>
  <add key="my-connection-string" value="UseDevelopmentStorage=true" />
</appSettings>
```

### Azure AD Graph API Setup
```xml
<appSettings>
  <add key="AADClientId" value="your-client-id" />
  <add key="AADPassword" value="your-key" />
  <add key="RoleClaimIssuer" value="http://yourdomain.com" />
</appSettings>

<system.identityModel>
  <identityConfiguration>
    <claimsAuthenticationManager type="AccidentalFish.AspNet.Identity.Azure.GraphRoleClaimsAuthenticationManager, AccidentalFish.AspNet.Identity.Azure" />
  </identityConfiguration>
</system.identityModel>
```

---

## Initial Project Setup (March 2015)

**Commit**: `e424783` - "Merge complete" (2015-03-07)

This was the initial repository setup including:

### Library Implementation
- Complete Azure Table Storage identity provider implementation
- Azure AD Graph API integration for role claims
- Support classes and utilities (exceptions, extensions, attributes)
- NuGet package configuration

### Example Applications
- MVC 5 basic authentication example
- MVC 5 with Identity 2.0 advanced features
- Web API 2 OAuth authentication example

### Dependencies
- Microsoft.AspNet.Identity.Core
- Microsoft.AspNet.Identity.Owin
- WindowsAzure.Storage
- Azure Configuration Manager
- System.IdentityModel libraries

---

## Technical Notes

### Table Storage Schema Design
The provider uses a multi-table approach:
- Main user table stores core user data
- Separate tables for claims, logins, and roles (allows efficient partitioning)
- Index tables enable username/email lookups without scanning

### Partitioning Strategy
- User data partitioned by UserId for optimal single-user queries
- Index tables use email/username as PartitionKey for direct lookups
- Login indexes use provider-specific partitioning

### Known Considerations
- NoSQL nature means some operations require multiple table operations
- Index maintenance is done synchronously (could impact write performance at scale)
- Email uniqueness enforced via index table (raises `DuplicateEmailException`)
- Username uniqueness handled similarly (raises `DuplicateUsernameException`)

---

## Development Environment

- **Framework**: .NET 4.5
- **Build System**: MSBuild with NuGet package restore
- **Solution**: Visual Studio 2013+ compatible
- **Azure SDK**: Required for local storage emulator

---

## Agent Session Log

### Session 1: Initial Documentation (2025-11-15)

**Agent**: Continue CLI  
**Task**: Create AGENTS.md documentation based on repository history

**Actions Taken**:
- Analyzed repository structure and git history
- Reviewed core implementation files
- Documented project architecture and key components
- Created initial AGENTS.md file

**Findings**:
- Repository has single initial commit with complete project setup
- Well-structured library with clear separation of concerns
- Comprehensive example projects covering different authentication scenarios
- Documentation in README.md is detailed but could benefit from architectural overview

**Decisions**:
- Created AGENTS.md to track future agent-assisted changes
- Focused on architectural and component documentation
- Included configuration examples and technical notes
- Added section structure for future session logs

---

## Future Considerations

Areas for potential improvement or investigation:
- Migration path to modern ASP.NET Core Identity
- Performance optimization for index table operations
- Async/await patterns (library predates modern async)
- Azure AD Graph API is deprecated - migration to Microsoft Graph API
- .NET Framework 4.5 is end-of-life - consider .NET Standard/.NET Core version

---

## Resources

- [NuGet Package](https://www.nuget.org/packages/accidentalfish.aspnet.identity.azure/)
- [Azure From The Trenches Blog](http://www.azurefromthetrenches.com)
- [ASP.NET Identity Documentation](https://docs.microsoft.com/en-us/aspnet/identity/)
- [Azure Table Storage Documentation](https://docs.microsoft.com/en-us/azure/storage/tables/)

---

*This document is maintained by AI agents working with human developers. Each session's changes are logged above with context and rationale.*
