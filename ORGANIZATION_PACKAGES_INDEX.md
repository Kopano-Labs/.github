# 📦 Kopano Labs NPM Packages Registry

Central registry of all npm packages published by Kopano Labs to GitHub Packages.

## 🎯 Overview

- **Registry:** https://npm.pkg.github.com
- **Scope:** `@kopano-labs`
- **Dashboard:** https://github.com/orgs/Kopano-Labs/packages

## 📋 Published Packages

### Template for New Packages

| Package Name | Version | Repository | Status | Description |
|---|---|---|---|---|
| `@kopano-labs/template` | TBD | [Link](https://github.com/Kopano-Labs/template) | ⏳ Planning | Template for new packages |

---

## 🚀 Quick Start

### Install a Package

```bash
npm install @kopano-labs/package-name
```

### View All Packages

```bash
npm view @kopano-labs/
```

### Search Packages

```bash
npm search @kopano-labs
```

## 📝 Package Categories

### Core Utilities
Reusable utility functions and helpers

### Authentication & Security
Authentication, authorization, and security tools

### UI Components
Reusable React/Vue/Angular components

### Data Handling
Data processing, validation, and transformation

### API Clients
API client libraries and integrations

## 🔐 Access Permissions

### Public Packages
- Anyone can install (even without authentication)
- Good for general-purpose libraries

### Private Packages
- Only organization members can install
- Requires `read:packages` scope in Personal Access Token

### Internal Packages
- GitHub Enterprise only
- For internal organizational use

## 📊 Organization Statistics

- **Total Repositories:** 18
- **Published Packages:** 0 (Ready for your contributions)
- **Active Contributors:** See `.github/CONTRIBUTING.md`

## 🛠️ Contributing

### Steps to Publish a Package

1. Create a repository in Kopano-Labs organization
2. Follow [Contributing Guidelines](./CONTRIBUTING-NPM.md)
3. Configure `package.json` and `.npmrc`
4. Push code with version tag
5. Create GitHub Release
6. Package auto-publishes via GitHub Actions

### Resources

- 📖 [Setup Guide](./NPM_GITHUB_PACKAGES_SETUP.md)
- 🤝 [Contributing Guide](./CONTRIBUTING-NPM.md)
- 📋 [Package Template](./TEMPLATES/package.json.template)
- 🔧 [Workflow Templates](./workflows/)

## 🔍 Repository Scan

Repositories eligible for npm package publishing:

### JavaScript/TypeScript Projects
- ✅ Bookit-5s-Arena
- ✅ 5s-Arena-Blog
- ✅ Portfolio
- ✅ Portfolio-MBR
- ✅ Harvest-4-All
- ✅ KasiLink
- ✅ Cape-Compass
- ✅ slack-agent-template
- ✅ next-video-starter
- ✅ unity-platforms
- ✅ starfall-salvage

### Python Projects
- 📦 Introduction-to-MCP

### Shared Packages
- 📦 .github (Workflows & Templates)
- 📦 clear-code-see-throughs
- 📦 orch-code-implementation
- 📦 codex-plugin-cc-

## 📦 Package Checklist

Before publishing, ensure:

- ✅ `package.json` has `@kopano-labs` scope
- ✅ `.npmrc` configured in repository
- ✅ README.md with clear documentation
- ✅ Unit tests included (80%+ coverage)
- ✅ TypeScript or JavaScript transpiled
- ✅ Version follows semver (MAJOR.MINOR.PATCH)
- ✅ GitHub Actions workflow setup
- ✅ `.gitignore` includes `.npmrc`
- ✅ LICENSE file included (MIT)
- ✅ No tokens committed to repository

## 🚨 Security Best Practices

1. **Never commit tokens** - Use GitHub Actions `GITHUB_TOKEN`
2. **Scope your packages** - Always use `@kopano-labs/`
3. **Limit PAT scopes** - Only request necessary permissions
4. **Rotate tokens** - Regular security audits
5. **Sign commits** - Use GPG signatures
6. **Review dependencies** - Check for vulnerabilities

```bash
# Check for vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix
```

## 🔗 Related Links

- [GitHub Packages Documentation](https://docs.github.com/en/packages)
- [npm Documentation](https://docs.npmjs.com/)
- [Semantic Versioning](https://semver.org/)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)

## 📞 Support

### Getting Help

1. Check the [Setup Guide](./NPM_GITHUB_PACKAGES_SETUP.md)
2. Review [Contributing Guidelines](./CONTRIBUTING-NPM.md)
3. Check [Troubleshooting Section](./NPM_GITHUB_PACKAGES_SETUP.md#troubleshooting)
4. Open issue in `.github` repository

### Common Questions

**Q: How do I install a package?**
A: `npm install @kopano-labs/package-name`

**Q: How do I publish a package?**
A: Follow the [Setup Guide](./NPM_GITHUB_PACKAGES_SETUP.md#publishing-packages)

**Q: What if publishing fails?**
A: Check the [Troubleshooting Guide](./NPM_GITHUB_PACKAGES_SETUP.md#troubleshooting)

**Q: Can I publish to npmjs.org?**
A: No, we use GitHub Packages exclusively. This keeps packages within the organization and simplifies access control.

---

**Last Updated:** 2026-05-15

**Maintainer:** Kopano Labs Team

**Status:** 🟢 Active
