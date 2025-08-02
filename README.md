# Vultisig Test Fixtures

A shared, open-source repository of `.vult` vault files for cross-project testing, regression, and analysis.

---

## Why This Repo Exists

- **Single Source of Truth:** All Vultisig-compatible projects—CLI, UI, SDKs, QA—use *the same* battle-tested vault files.
- **Version Controlled:** Track fixture changes, add new edge cases, and see why test data evolves.
- **Community Friendly:** Anyone can contribute new vault files: real bugs, new formats, or weird edge cases.
- **Enables Robust Testing:** Used for automated CI/CD, security checks, and regression validation by `vultool`, `vulticore`, and any Vultisig tool.

---

## Test Files

### GG20 Vaults (Traditional MPC Protocol)
- `testGG20-part1of2.vult` - Part 1 of 2-of-2 GG20 vault ("*Test private key vault*")
- `testGG20-part2of2.vult` - Part 2 of 2-of-2 GG20 vault ("*Test private key vault*")

### DKLS Vaults (Modern MPC Protocol)
- `testDKLS-1of2.vult` - Part 1 of 2-of-2 DKLS vault ("*Test Fast Vault DKLS*")
- `testDKLS-2of2.vult` - Part 2 of 2-of-2 DKLS vault ("*Test Fast Vault DKLS*")

### Extension Handling: .bak Files
- `testDKLS-1of2.bak` - Byte-for-byte identical to `testDKLS-1of2.vult` (alternate extension)
- `testDKLS-2of2.bak` - Byte-for-byte identical to `testDKLS-2of2.vult` (alternate extension)

### Additional Test Cases
- `qa-fast-share1of2.vult` - DKLS vault share 1 (unencrypted)
- `qa-fast-share2of2.vult` - DKLS vault share 2 (password-protected: `vulticli01`)

### Secure Vault (3-Part DKLS)
- `qa-secure-share1of3.vult` - Part 1 of 3-of-3 DKLS "Secure Vault" ("*QA Secure Vault 01*")
- `qa-secure-share2of3.vult` - Part 2 of 3-of-3 DKLS "Secure Vault" ("*QA Secure Vault 01*")
- `qa-secure-share3of3.vult` - Part 3 of 3-of-3 DKLS "Secure Vault" ("*QA Secure Vault 01*")

---

## Vault Specifications

| File                        | Type | Encryption | Signers | Shares | Notes                                 |
|-----------------------------|------|------------|---------|--------|---------------------------------------|
| `testGG20-part1of2.vult`    | GG20 | No         | 2       | 2      |                                       |
| `testGG20-part2of2.vult`    | GG20 | No         | 2       | 2      |                                       |
| `testDKLS-1of2.vult`        | DKLS | No         | 2       | 2      |                                       |
| `testDKLS-2of2.vult`        | DKLS | No         | 2       | 2      |                                       |
| `testDKLS-1of2.bak`         | DKLS | No         | 2       | 2      | Same as `testDKLS-1of2.vult`          |
| `testDKLS-2of2.bak`         | DKLS | No         | 2       | 2      | Same as `testDKLS-2of2.vult`          |
| `qa-fast-share1of2.vult`    | DKLS | No         | 2       | 2      |                                       |
| `qa-fast-share2of2.vult`    | DKLS | Yes        | 2       | 2      | Password: `vulticli01`                |
| `qa-secure-share1of3.vult`  | DKLS | No         | 3       | 3      |                                       |
| `qa-secure-share2of3.vult`  | DKLS | No         | 3       | 3      |                                       |
| `qa-secure-share3of3.vult`  | DKLS | No         | 3       | 3      |                                       |

**Note:**  
The `.bak` files are included to ensure robust file extension handling in test suites. They are **byte-for-byte identical** to their `.vult` counterparts but use a different extension, simulating scenarios where vault files may be renamed or exported with alternate extensions by backup software or user error.

---

## Usage in Tests

These files are used by `vultool`, `vulticore`, and any compatible testing suite to verify:
- Vault parsing functionality (GG20 & DKLS)
- Protocol detection & interoperability
- Export/format validation (JSON, summary)
- Password-protected vault logic
- Edge-case and multi-sig scenarios
- Automated CI/CD and regression testing

---

## How To Use

### As a Git Submodule (Recommended)
```bash
git submodule add https://github.com/rowbotony/vultisig-test-fixtures.git test/fixtures
````

### Manual Clone

```bash
git clone https://github.com/rowbotony/vultisig-test-fixtures.git
```

Copy files as needed for local development or CI.

---

## How To Contribute

**Have a bug, an edge case, or a new vault type? Add it!**

1. **Create or export a .vult file** in Vultisig or a compatible wallet.
2. **Add a short Markdown file** describing:

   * Vault type and test purpose
   * Any special password (if encrypted)
   * Any related bug/issue link
3. **Open a Pull Request** with your fixture(s) and documentation.

**No real funds or sensitive data, please! All test vaults must be safe for public use.**

---

## Test File Attribution

Several test files in this repository—specifically `testGG20-part1of2.vult`, `testGG20-part2of2.vult`, `testDKLS-1of2.vult`, and `testDKLS-2of2.vult`—were sourced from [SxMShaDoW/Vultisig-Share-Decoder](https://github.com/SxMShaDoW/Vultisig-Share-Decoder).
**Special thanks to SxMShaDoW for their contribution to the Vultisig testing ecosystem.**

---

## Security Note

⚠️ **These are test files only**

They are provided for testing and validation purposes, and are **not intended for actual value storage**.  
**Note:** As these vault files are compatible with the Vultisig wallet, it is technically possible that real crypto funds may be sent to or from addresses associated with these test vaults (including small “dust” transactions).  
**Never use these vaults for securing meaningful value. Assume all test vaults are public and non-secure.**

The password-protected file (`qa-fast-share2of2.vult`) uses password: `vulticli01`.

---

## Credits

Maintained by [RowboTony](https://github.com/RowboTony) and the open Vultisig community.

