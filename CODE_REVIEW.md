# Code Review Report: BrightnessCLI

## Summary

This is a well-structured, focused CLI tool for controlling brightness on Linux systems. However, there are several issues ranging from typos to dead code that should be addressed.

---

## Priority 1: Critical Issues (Fix Immediately)

### 1.1 Typo in Package Name
**Location:** `brightnes/brightness.go:1`, `go.mod:1`

The package is named `brightnes` (missing 's') and the module is `brightnescli`. This is unprofessional and confusing.

**Fix:** Rename to `brightness` and `brightnesscli`

---

### 1.2 Dead/Duplicate Code - `IncreaseBrightness` Function
**Location:** `brightnes/brightness.go:65-73`

The `IncreaseBrightness` method is **identical** to `SetBrightness` and is **never used**. Despite its name, it doesn't increase brightness relative to current - it just sets an absolute value.

```go
// This is IDENTICAL to SetBrightness - misleading name, dead code
func (d *Device) IncreaseBrightness(level int) error {
    level = max(0, min(100, level))
    brightness := (level * d.maxBrightness) / 100
    brightnessStr := strconv.Itoa(brightness)
    return os.WriteFile(d.brightnessPath, []byte(brightnessStr), 0644)
}
```

**Fix:** Remove this function entirely, or implement actual relative increase logic.

---

### 1.3 Incorrect Output in `up`/`down` Commands
**Location:** `main.go:64`, `main.go:87`

The commands print the calculated value, not the actual clamped value. Example:
- Current brightness: 2%
- User runs: `brightnesscli down`
- Output: `-3` (wrong!)
- Actual brightness set: `0%`

```go
// BUG: Prints level - 5 even if clamped to 0
fmt.Print(level - 5)
```

**Fix:** Either call `GetBrightness()` after setting, or calculate the clamped value before printing.

---

## Priority 2: Code Quality Issues (Fix Soon)

### 2.1 Inconsistent Error Handling in `getCmd`
**Location:** `main.go:124-130`

All other commands use `ErrLogger.Error()` but `getCmd` uses `fmt.Println()`:

```go
// Inconsistent - uses fmt.Println instead of ErrLogger
if err != nil {
    fmt.Println("Error getting brightness device")
    os.Exit(1)
}
```

**Fix:** Use `ErrLogger.Error()` consistently across all commands.

---

### 2.2 Unused Struct Field
**Location:** `brightnes/brightness.go:19`

The `currBrightness` field in `Device` struct is declared but never used:

```go
type Device struct {
    class          string
    id             string
    currBrightness int  // NEVER USED
    maxBrightness  int
    brightnessPath string
}
```

**Fix:** Remove unused field.

---

### 2.3 Redundant `sudo` in `install-rules`
**Location:** `main.go:174`, `main.go:181`

The command already elevates with sudo at line 149, so subsequent sudo calls are unnecessary:

```go
// Already running as root via line 149
triggerCommand := exec.Command("sudo", "udevadm", "trigger")  // Redundant sudo
usermodCommand := exec.Command("sudo", "usermod", ...)        // Redundant sudo
```

**Fix:** Remove redundant `sudo` prefixes.

---

### 2.4 Go Version in go.mod
**Location:** `go.mod:3`

Uses release candidate version `go 1.21rc2` instead of stable release.

**Fix:** Update to stable version (e.g., `go 1.21` or `go 1.22`).

---

## Priority 3: Enhancements (Nice to Have)

### 3.1 Hardcoded 5% Step Value
**Location:** `main.go:60`, `main.go:83`

The increment/decrement step is hardcoded to 5%. Consider making it configurable via flag.

```go
// Could be: brightnesscli up --step 10
if err := brightness.SetBrightness(level + 5); err != nil {
```

---

### 3.2 Limited Backlight Interface Detection
**Location:** `brightnes/brightness.go:45`

Only 4 hardcoded interfaces are checked. Could dynamically list all available:

```go
interfaces := []string{"intel_backlight", "acpi_video0", "acpi_video1", "radeon_bl0"}
```

**Enhancement:** Read `/sys/class/backlight/` directory to find all available interfaces.

---

### 3.3 Potential Division by Zero
**Location:** `brightnes/brightness.go:86`

If `maxBrightness` is somehow 0, this causes a panic:

```go
return (currBrightness * 100) / d.maxBrightness, nil
```

**Enhancement:** Add validation when creating Device.

---

### 3.4 No Input Validation Feedback in `set` Command
**Location:** `main.go:112`

When user provides value outside 0-100, it silently clamps. User should be informed:

```go
// User runs: brightnesscli set 150
// Output: 150 (misleading - actually set to 100)
fmt.Print(value)
```

---

## Implementation Order

| Order | Issue | Priority | Effort | Impact |
|-------|-------|----------|--------|--------|
| 1 | Fix typo in package name | P1 | Low | High |
| 2 | Remove dead `IncreaseBrightness` code | P1 | Low | Medium |
| 3 | Fix incorrect output in up/down | P1 | Low | High |
| 4 | Fix inconsistent error handling | P2 | Low | Medium |
| 5 | Remove unused `currBrightness` field | P2 | Low | Low |
| 6 | Remove redundant sudo calls | P2 | Low | Low |
| 7 | Update Go version | P2 | Low | Low |
| 8 | Add configurable step value | P3 | Medium | Medium |
| 9 | Dynamic interface detection | P3 | Medium | Medium |
| 10 | Add division by zero protection | P3 | Low | Low |

---

## Quick Wins (Do First)

1. **Rename package** `brightnes` → `brightness` (and update imports)
2. **Delete** `IncreaseBrightness` function
3. **Fix** up/down output to show actual value after clamping
4. **Replace** `fmt.Println` with `ErrLogger.Error` in `getCmd`
5. **Remove** unused `currBrightness` field
6. **Remove** redundant `sudo` in install-rules

These 6 changes can be done in under 30 minutes and significantly improve code quality.
