# Dependency Audit Report

**Date**: 2026-01-16
**Project**: quant-projects
**Python Version**: 3.11.14

## Executive Summary

This audit reveals critical issues with dependency management in the quant-projects repository. The project lacks proper dependency documentation, has missing required packages, and contains unnecessary imports. Additionally, the system environment has several packages with known security vulnerabilities.

---

## Critical Issues Found

### 1. Missing Dependency Management ⚠️

**Severity**: CRITICAL

**Issue**: The project has NO dependency management file (requirements.txt, pyproject.toml, setup.py, etc.)

**Impact**:
- Project cannot be reliably installed or reproduced
- No version pinning leads to potential compatibility issues
- Impossible to audit dependencies without manual code inspection
- New contributors cannot easily set up the development environment

**Resolution**: Created `requirements.txt` with proper dependency specifications

---

### 2. Missing Required Dependencies ⚠️

**Severity**: CRITICAL

**Issue**: Required packages are NOT installed in the current environment

**Missing Packages**:
- `numpy` - Used in all source files (brownian_1d.py, brownian_nd.py, pricers.py)
- `scipy` - Used in brownian_nd.py for multivariate_normal
- `matplotlib` - Imported in test files (but never actually used)

**Impact**: The project cannot run at all without these dependencies

**Current Versions Available**:
- numpy: 2.4.1 (latest)
- scipy: 1.17.0 (latest)
- matplotlib: 3.10.8 (latest)

**Resolution**: Added to requirements.txt with version constraints

---

### 3. Unnecessary Bloat 🗑️

**Severity**: MEDIUM

**Issue**: matplotlib is imported but never used

**Details**:
- `brownian_tests.py:6` - `import matplotlib.pyplot as plt` (unused)
- `brownian_tests_nd.py:6` - `import matplotlib.pyplot as plt` (unused)

**Impact**:
- Adds unnecessary installation overhead (~60MB package)
- Increases environment complexity
- Confuses project scope (is plotting a feature or not?)

**Recommendation**:
- Remove unused imports from test files
- If plotting is needed, add matplotlib to a separate `requirements-dev.txt` file
- Use matplotlib only when actually generating plots

---

### 4. Security Vulnerabilities in System Environment 🔒

**Severity**: HIGH (system-level, not project-specific)

**Current Environment Vulnerabilities**:

| Package | Current Version | Vulnerabilities | Fix Version |
|---------|----------------|-----------------|-------------|
| cryptography | 41.0.7 | CVE-2023-50782, CVE-2024-0727, PYSEC-2024-225, GHSA-h4gh-qq45-vh27 | 43.0.1+ |
| pip | 24.0 | CVE-2025-8869 | 25.3 |
| setuptools | 68.1.2 | CVE-2024-6345, PYSEC-2025-49 | 78.1.1+ |

**Impact**: While these are system packages (not direct project dependencies), they pose security risks to the development environment.

**Recommendation**: Upgrade system packages:
```bash
pip install --upgrade pip setuptools cryptography
```

---

## Code Quality Issues

### 5. Hard-coded Platform-Specific Paths ⚠️

**Severity**: MEDIUM

**Location**:
- `tests/brownian_tests.py:3`
- `tests/brownian_tests_nd.py:3`

**Issue**:
```python
sys.path.append(r'C:\Users\shiva\OneDrive\Documents\Quant Finance\quant-projects\src')
```

**Impact**:
- Tests will fail on any system other than the original developer's Windows machine
- Breaks portability and collaboration
- Indicates improper Python package structure

**Recommendation**:
- Remove hard-coded paths entirely
- Set up proper Python package structure with `__init__.py` files
- Install project in development mode: `pip install -e .`
- Or use relative imports from the project root

---

## Detailed Dependency Analysis

### Required Dependencies

#### numpy (2.4.1)
- **Usage**: Core dependency for all numerical computations
- **Used in**: brownian_1d.py, brownian_nd.py, pricers.py, all test files
- **Key functions**: random number generation, array operations, mathematical functions
- **Status**: ✅ Essential, well-maintained
- **Security**: No known vulnerabilities
- **Recommendation**: Pin to `>=2.4.0,<3.0.0` for stability with latest features

#### scipy (1.17.0)
- **Usage**: Statistical distributions
- **Used in**: brownian_nd.py (multivariate_normal)
- **Status**: ✅ Essential for n-dimensional Brownian motion
- **Security**: No known vulnerabilities
- **Recommendation**: Pin to `>=1.17.0,<2.0.0`

#### matplotlib (3.10.8)
- **Usage**: NONE (imported but never called)
- **Used in**: Imported in test files but no actual plotting code exists
- **Status**: ❌ Unnecessary bloat
- **Size**: ~60MB installed
- **Recommendation**: Remove imports or move to optional dev dependencies

---

## Recommendations

### Immediate Actions (Priority 1)

1. **Install Required Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

2. **Remove Unused Imports**:
   - Delete `import matplotlib.pyplot as plt` from test files
   - Or add actual plotting functionality if needed

3. **Fix Path Issues**:
   - Remove hard-coded Windows paths from test files
   - Use proper Python package structure or relative imports

### Short-term Actions (Priority 2)

4. **Upgrade System Packages** (for security):
   ```bash
   pip install --upgrade pip setuptools cryptography
   ```

5. **Add Development Dependencies File** (if needed):
   Create `requirements-dev.txt`:
   ```
   -r requirements.txt
   pytest>=8.0.0
   matplotlib>=3.10.0  # Only if plotting features are added
   ```

6. **Set Up Proper Package Structure**:
   - Add `__init__.py` files to make src a proper package
   - Create `setup.py` or `pyproject.toml` for proper installation
   - Use relative imports instead of sys.path manipulation

### Long-term Actions (Priority 3)

7. **Add Pre-commit Hooks**:
   - Run security scans automatically
   - Check for unused imports
   - Enforce code style

8. **Continuous Dependency Monitoring**:
   - Set up GitHub Dependabot or similar tool
   - Run `pip-audit` in CI/CD pipeline
   - Review dependency updates quarterly

9. **Documentation**:
   - Document installation process in README.md
   - Specify Python version requirements
   - Add troubleshooting guide

---

## Summary Statistics

| Metric | Count |
|--------|-------|
| Required dependencies | 2 (numpy, scipy) |
| Unnecessary dependencies | 1 (matplotlib - unused) |
| System vulnerabilities found | 7 (across 3 packages) |
| Hard-coded paths | 2 files |
| Files with unused imports | 2 files |

---

## Dependency Tree

```
quant-projects
├── numpy>=2.4.0,<3.0.0          [REQUIRED] ✅
├── scipy>=1.17.0,<2.0.0         [REQUIRED] ✅
└── matplotlib>=3.10.0,<4.0.0    [OPTIONAL/UNUSED] ⚠️
```

---

## Conclusion

The project's core functionality requires only two dependencies (numpy and scipy), which are both well-maintained, secure, and essential for quantitative finance calculations. The main issues are:

1. Lack of dependency management (now resolved with requirements.txt)
2. Missing actual installation of required packages
3. Unnecessary matplotlib imports adding bloat
4. Platform-specific path issues in test files

Once the immediate actions are implemented, the project will have a clean, minimal, and maintainable dependency footprint suitable for quantitative finance applications.

---

## Verification Steps

After implementing the recommendations:

1. **Test installation in clean environment**:
   ```bash
   python -m venv test_env
   source test_env/bin/activate  # or test_env\Scripts\activate on Windows
   pip install -r requirements.txt
   python -m pytest tests/
   ```

2. **Verify no unused dependencies**:
   ```bash
   pip install pipreqs
   pipreqs --force .
   diff requirements.txt requirements.txt.bak
   ```

3. **Run security audit**:
   ```bash
   pip-audit
   ```

4. **Check import usage**:
   ```bash
   pip install vulture
   vulture src/ tests/
   ```
