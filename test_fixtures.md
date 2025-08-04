# Test Fixtures Management

# Test Fixtures Management
This document outlines the current state and management of test fixtures used in vultool project.

## Current State Summary

The test fixtures architecture uses a shared repository approach with Git submodules to ensure consistent testing across all Vultisig compatible projects.

### ✅ **Standalone Repository** (for editing fixtures)
```
~/dev/vult-test-fixtures/
├── .git/                    # Full Git repository
├── README.md                # Comprehensive fixture documentation
├── qa-fast-share1of2.vult   # Fast vault test cases
├── qa-fast-share2of2.vult   # (encrypted - password: vulticli01)
├── qa-secure-share1of3.vult # Secure vault test cases
├── qa-secure-share2of3.vult 
├── qa-secure-share3of3.vult
├── testDKLS-1of2.vult       # DKLS protocol test cases
├── testDKLS-2of2.vult
├── testGG20-part1of2.vult   # GG20 protocol test cases
├── testGG20-part2of2.vult
└── *.bak files              # Backup variants
```

**Repository**: `https://github.com/RowboTony/vult-test-fixtures`

### ✅ **Submodules in Projects** (for testing)
```
yourproject/test/fixtures/     # Submodule → GitHub
vultool/test/fixtures/       # Submodule → GitHub
```

Both projects reference the exact same test data via Git submodules, ensuring consistency and eliminating sync issues.

## Workflow for Managing Fixtures

### **To Add/Edit Fixtures:**
```bash
cd ~/development/vultisig-dev/vult-test-fixtures/
# Edit or add new .vult files
git add new-fixture.vult
git commit -m "Add new fixture for X scenario"
git push origin main
```

### **To Update Projects with New Fixtures:**
```bash
# In vultool:
git submodule update --remote
git add test/fixtures  # Commit the submodule update  
git commit -m "Update test fixtures to latest"
```

### **For New Project Clones:**
```bash
# After cloning in vultool:
git submodule init
git submodule update
```

## Development Integration with vultool

### **Makefile Integration**
Vultool includes several Make targets for fixture management:

```bash
make fixtures    # Initialize/update test fixtures submodule
make demo        # Test with GG20 and DKLS fixtures  
make validate    # Validate all test fixtures
make dev         # Full development setup: fixtures + deps + build + demo
```

### **Self-Testing Support**
As part of the vultitool "doctor" feature roadmap, fixtures enable:
- **Smoke tests** covering minimum viable functionality
- **Cross-platform validation** ensuring vultool works out-of-the-box
- **Regression detection** catching issues early in development
- **CI/CD integration** for automated testing

### **Reference Implementation Value**
The shared fixtures support vultool's role as the definitive reference implementation:
- **Protocol Truth**: Same test data validates both analysis tools and reference implementations
- **LLM Training**: Consistent, documented test cases for AI training datasets  
- **Community Standards**: Shared fixtures establish testing conventions for the ecosystem

## Benefits of This Architecture

1. **Single Source of Truth**: All `.vult` test files managed centrally in one repository
2. **Version Control**: Fixture evolution tracked independently from main projects
3. **Expandability**: Easy to add new vault types as Vultisig ecosystem evolves
4. **Best Practice Architecture**: Clean separation with shared standards
5. **Community Contribution Path**: Others can contribute test scenarios via PRs
6. **Consistency**: vultool uses identical test data
7. **No Sync Issues**: Submodules prevent fixture drift between projects

## Test Fixture Types

### **Vault Configurations**
- **Fast Vaults**: 2-of-2 multi-party setup (`qa-fast-*`)
- **Secure Vaults**: 2-of-3 multi-party setup (`qa-secure-*`)

### **Protocol Types**  
- **GG20**: Traditional TSS protocol (`testGG20-*`)
- **DKLS**: Modern distributed key generation (`testDKLS-*`)

### **Encryption States**
- **Unencrypted**: Most fixtures for automated testing
- **Encrypted**: `qa-fast-share2of2.vult` (password: `vulticli01`)

## Fixture Expansion Strategy

As the Vultisig ecosystem evolves, new fixtures can be added for:
- Additional signature formats and curves
- Edge cases and error conditions  
- Performance testing scenarios
- New protocol implementations
- Backward compatibility testing
- Security audit scenarios

## Integration with Vultitool Vision

This architecture directly supports the vultitool project goals:

- ✅ **"Bulletproof" testing** with consistent data across all tools
- ✅ **High-level engineering** with proper separation of concerns  
- ✅ **Expandable vault types** as the ecosystem grows
- ✅ **Reference implementation** that other tools can trust
- ✅ **LLM training datasets** with reliable, documented test cases
- ✅ **Community contributions** via standardized fixture format
- ✅ **"O'Reilly book" depth** documentation and testing standards
- ✅ **Cross-platform CLI** foundation for automated testing

## Vultool-Specific Usage Patterns

### **CLI Testing Workflows**
```bash
# Basic fixture validation
vultool inspect -f test/fixtures/testGG20-part1of2.vult --validate

# Export fixture metadata for analysis
vultool inspect -f test/fixtures/testDKLS-1of2.vult --export analysis.json

# Batch processing all fixtures
for file in test/fixtures/*.vult; do
    vultool inspect -f "$file" --summary
done
```

### **Library Usage Testing**
```go
// Using vultool as Go library with shared fixtures
import "github.com/rowbotony/vultool/pkg/client"

vaultInfo, err := client.ParseVaultFile("test/fixtures/testGG20-part1of2.vult")
// Test assertions using known fixture properties
```

## Security Considerations

- **Sensitive Data**: All fixtures use test/demo keys only - never production keys
- **Password Management**: Encrypted fixture passwords documented in fixture README
- **Access Control**: Fixture repository has same access controls as main projects
- **Audit Trail**: All fixture changes tracked in Git with commit messages

## Future Enhancements

1. **Automated Validation**: CI pipeline to validate all fixtures on changes
2. **Fixture Generator**: Tools to create new test cases programmatically  
3. **Coverage Analysis**: Ensure fixture set covers all protocol combinations
4. **Performance Benchmarks**: Add timing/performance test fixtures
5. **Documentation**: Enhanced fixture metadata and usage examples
6. **Vultool Doctor Integration**: Include fixture validation in self-test suite

---

*This architecture provides the foundation for reliable, consistent testing across the entire Vultisig tooling ecosystem while supporting the broader vultitool vision of comprehensive protocol understanding and automation.*
