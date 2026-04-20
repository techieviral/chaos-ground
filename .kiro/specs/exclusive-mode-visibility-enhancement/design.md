# Design Document: Exclusive Mode Visibility Enhancement

## Overview

This design addresses the visibility issue when exclusive mode is activated in the Overwolf-based game overlay system. Currently, when exclusive mode activates via the Ctrl+Shift+E hotkey, the system uses a semi-transparent background (`rgba(12, 12, 12, 0.5)`), which may not provide sufficient visual clarity for the overlay content.

The solution involves modifying the background opacity configuration to use a fully opaque background (`rgba(12, 12, 12, 1.0)`) when exclusive mode is activated, ensuring the overlay window is clearly visible on top of the game without game visuals interfering.

### Key Changes

1. Update the default background opacity in `ExclusiveInputOptions` from 0.5 to 1.0
2. Fix overlay window persistence during active matches
3. Unify exclusive mode behavior between hotkey-triggered and overlay-triggered modes
4. Make the opacity value configurable through the existing configuration system
5. Ensure backward compatibility with existing overlay functionality
6. Maintain proper state management during exclusive mode transitions

## Architecture

### System Components

The exclusive mode visibility enhancement involves three main components:

1. **Overlay Input Service** (`overlay-input.service.ts`)
   - Manages exclusive mode activation and configuration
   - Stores and applies `ExclusiveInputOptions` including background opacity
   - Handles hotkey registration and exclusive mode toggling

2. **Main Window Controller** (`main-window.controller.ts`)
   - Responds to exclusive mode state changes
   - Manages overlay window visibility and positioning
   - Coordinates with Overlay Input Service for state synchronization

3. **Overwolf Overlay API**
   - Provides the underlying exclusive mode functionality
   - Accepts `ExclusiveInputOptions` with `backgroundColor` parameter
   - Handles the actual rendering and input capture

### Data Flow

```
User presses Ctrl+Shift+E
    ↓
Hotkey handler in OverlayInputService
    ↓
toggleExclusiveMode() checks current state
    ↓
enterExclusiveMode() called with inputOptions
    ↓
Overwolf API applies backgroundColor (opaque)
    ↓
game-input-exclusive-mode-changed event fires
    ↓
MainWindowController shows overlay window
    ↓
Overlay visible on top with opaque background
```

## Components and Interfaces

### OverlayInputService

**Current Implementation:**
```typescript
private inputOptions: ExclusiveInputOptions = {
  backgroundColor: 'rgba(12, 12, 12, 0.5)',
};
```

**Modified Implementation:**
```typescript
private inputOptions: ExclusiveInputOptions = {
  backgroundColor: 'rgba(12, 12, 12, 1.0)', // Fully opaque
};
```

**Key Methods:**

1. `updateExclusiveModeOptions(options: any): void`
   - Updates the `inputOptions` with new configuration
   - Allows runtime configuration of background color and opacity
   - Already exists in codebase, no changes needed

2. `enterExclusiveMode(): void`
   - Applies the configured `inputOptions` when entering exclusive mode
   - Calls `overlayApi.enterExclusiveMode(this.inputOptions)`
   - No changes needed to method logic

3. `configureExclusiveModeForFortnite(): void`
   - Sets game-specific exclusive mode configuration
   - Currently sets opacity to 0.5, needs update to 1.0
   - Modification required

### Configuration Interface

The existing configuration system already supports opacity customization through the `updateExclusiveModeOptions` method. The configuration object structure:

```typescript
interface ExclusiveModeConfig {
  color?: string;           // Full RGBA color string
  animationDuration?: number; // Fade animation duration
}
```

### State Management

**Exclusive Mode States:**
- `exclusiveModeActive` (MainWindowController): Tracks hotkey-triggered exclusive mode
- `overlayExclusiveModeActive` (MainWindowController): Tracks overlay-triggered exclusive mode
- `inputInfo.exclusiveMode` (Overwolf API): Actual exclusive mode state from Overwolf

**State Transitions:**
1. Inactive → Active (via hotkey): Apply opaque background, show overlay
2. Active → Inactive (via hotkey): Restore previous background, maintain overlay if match active
3. Overlay shown → Exclusive mode: Enter exclusive mode with transparent background (separate from hotkey mode)

## Data Models

### ExclusiveInputOptions

```typescript
interface ExclusiveInputOptions {
  backgroundColor?: string;      // RGBA color string (e.g., 'rgba(12, 12, 12, 1.0)')
  fadeAnimateInterval?: number;  // Animation duration in milliseconds
}
```

**Default Values:**
- `backgroundColor`: `'rgba(12, 12, 12, 1.0)'` (changed from 0.5)
- `fadeAnimateInterval`: undefined (uses Overwolf default)

### Configuration Object

```typescript
interface ExclusiveModeConfiguration {
  color: string;              // Full RGBA color string
  animationDuration: number;  // Fade animation duration in ms
}
```

**Mapping to ExclusiveInputOptions:**
- `color` → `backgroundColor`
- `animationDuration` → `fadeAnimateInterval`


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Opaque Background on Exclusive Mode Entry

*For any* exclusive mode activation, when entering exclusive mode, the `inputOptions.backgroundColor` should have an alpha channel value of 1.0 (fully opaque).

**Validates: Requirements 1.1, 3.2**

### Property 2: Window Properties Round Trip

*For any* initial window state, capturing window properties before entering exclusive mode, then exiting exclusive mode, should restore all window properties to their original values.

**Validates: Requirements 1.2, 3.3**

### Property 3: Overlay Visibility During Exclusive Mode

*For any* exclusive mode activation, when exclusive mode is active, the stats overlay window should be visible (isVisible() = true), have opacity = 1.0, and have zOrder = TopMost.

**Validates: Requirements 2.1, 2.2, 2.3**

### Property 4: Overlay Persistence During Match

*For any* active match, the overlay window should remain visible (isVisible() = true) continuously from match start until match end, regardless of game window changes.

**Validates: Requirements 6.1, 6.2, 6.3**

### Property 5: Hotkey Toggle State Machine

*For any* sequence of hotkey presses, pressing the exclusive mode hotkey (Ctrl+Shift+E) should toggle the exclusive mode state between active and inactive, alternating with each press.

**Validates: Requirements 3.1**

### Property 6: State Consistency Across Windows

*For any* exclusive mode state change, all overlay windows (stats overlay, indicator window, background window) should reflect the same exclusive mode state value.

**Validates: Requirements 3.4**

### Property 7: Opacity Transition

*For any* exclusive mode activation, the backgroundColor alpha channel should transition from a value less than 1.0 to exactly 1.0 when exclusive mode activates.

**Validates: Requirements 4.2**

### Property 8: Custom Configuration Override

*For any* valid custom opacity value provided in configuration, when `updateExclusiveModeOptions` is called with that value, the `inputOptions.backgroundColor` should use the custom value instead of the default.

**Validates: Requirements 5.2**

### Property 9: Configuration Change Application

*For any* configuration change, when configuration is updated and exclusive mode is subsequently activated, the new opacity value from the updated configuration should be applied.

**Validates: Requirements 5.4**

### Property 10: Backward Compatibility Preservation

*For any* existing overlay functionality (passthrough mode, indicator window behavior, main window controller operations), after implementing exclusive mode visibility changes, all existing functionality should continue to operate with the same behavior as before the changes.

**Validates: Requirements 7.1, 7.2, 7.3**

## Error Handling

### Invalid Configuration Values

**Scenario:** User provides invalid RGBA color string or opacity value outside [0.0, 1.0] range

**Handling:**
1. Validate color string format using regex: `/^rgba\(\s*\d+\s*,\s*\d+\s*,\s*\d+\s*,\s*[0-9.]+\s*\)$/`
2. Validate alpha channel is between 0.0 and 1.0
3. If invalid, log warning and fall back to default: `'rgba(12, 12, 12, 1.0)'`
4. Do not throw exceptions - graceful degradation

**Implementation:**
```typescript
private validateBackgroundColor(color: string): string {
  const rgbaRegex = /^rgba\(\s*(\d+)\s*,\s*(\d+)\s*,\s*(\d+)\s*,\s*([0-9.]+)\s*\)$/;
  const match = color.match(rgbaRegex);
  
  if (!match) {
    console.warn(`[OverlayInputService] Invalid color format: ${color}, using default`);
    return 'rgba(12, 12, 12, 1.0)';
  }
  
  const alpha = parseFloat(match[4]);
  if (isNaN(alpha) || alpha < 0 || alpha > 1) {
    console.warn(`[OverlayInputService] Invalid alpha value: ${alpha}, using default`);
    return 'rgba(12, 12, 12, 1.0)';
  }
  
  return color;
}
```

### Exclusive Mode API Failures

**Scenario:** Overwolf API fails to enter or exit exclusive mode

**Handling:**
1. Wrap `overlayApi.enterExclusiveMode()` and `overlayApi.exitExclusiveMode()` in try-catch
2. Log error with context (game info, current state)
3. Update internal state flags to reflect actual state
4. Notify user through overlay message if in active match
5. Retry once after 500ms delay

**Implementation:**
```typescript
private async enterExclusiveMode(): Promise<void> {
  try {
    await this.overlayApi?.enterExclusiveMode(this.inputOptions);
  } catch (error) {
    console.error('[OverlayInputService] Failed to enter exclusive mode:', error);
    
    // Retry once
    setTimeout(async () => {
      try {
        await this.overlayApi?.enterExclusiveMode(this.inputOptions);
      } catch (retryError) {
        console.error('[OverlayInputService] Retry failed:', retryError);
        this.showExclusiveModeUnavailableMessage();
      }
    }, 500);
  }
}
```

### Window Destroyed During Operation

**Scenario:** Overlay window is destroyed while trying to update visibility or properties

**Handling:**
1. Check `window.isDestroyed()` before all window operations
2. If destroyed, set window reference to null
3. Recreate window if match is active or exclusive mode is active
4. Do not throw exceptions - graceful recovery

**Implementation:**
```typescript
private ensureOverlayVisible(win: OverlayBrowserWindow | null): void {
  if (!win || win.window.isDestroyed()) {
    if (this.matchActive || this.exclusiveModeActive) {
      this.miOverlayWindow = null;
      this.ensureMiOverlayWindow();
    }
    return;
  }
  
  // Continue with visibility operations...
}
```

### Game Not Injected

**Scenario:** User tries to activate exclusive mode when no game is running

**Handling:**
1. Check `overlayApi.getActiveGameInfo()` before entering exclusive mode
2. If no active game, log warning and return early
3. Do not show error to user (expected behavior)
4. Hotkey registration remains active for when game launches

## Testing Strategy

### Dual Testing Approach

This feature requires both unit tests and property-based tests for comprehensive coverage:

**Unit Tests:**
- Specific examples of configuration values (default, custom, edge cases)
- Integration points between OverlayInputService and MainWindowController
- Error conditions (invalid config, API failures, destroyed windows)
- Specific game scenarios (Fortnite injection, match start/end)

**Property-Based Tests:**
- Universal properties that hold for all inputs (opacity values, state transitions)
- Comprehensive input coverage through randomization (random opacity values, random state sequences)
- Round-trip properties (enter/exit exclusive mode, configuration changes)
- State machine properties (hotkey toggle sequences)

### Property Test Configuration

All property-based tests must:
- Run minimum 100 iterations per test (due to randomization)
- Reference the design document property number
- Use tag format: **Feature: exclusive-mode-visibility-enhancement, Property {number}: {property_text}**

### Test Libraries

**TypeScript/JavaScript:**
- Property-based testing: `fast-check` library
- Unit testing: `jest` or `vitest`
- Mocking: `jest.mock()` for Overwolf API

**Example Property Test Structure:**
```typescript
import fc from 'fast-check';

describe('Feature: exclusive-mode-visibility-enhancement', () => {
  test('Property 1: Opaque Background on Exclusive Mode Entry', () => {
    fc.assert(
      fc.property(fc.anything(), async () => {
        // Setup: Create service instance
        const service = new OverlayInputService(mockOverlayService);
        
        // Action: Enter exclusive mode
        await service.enterExclusiveMode();
        
        // Assert: Background should be opaque
        const alpha = extractAlpha(service.inputOptions.backgroundColor);
        expect(alpha).toBe(1.0);
      }),
      { numRuns: 100 }
    );
  });
});
```

### Unit Test Coverage

**OverlayInputService:**
- `updateExclusiveModeOptions()` with valid and invalid configurations
- `enterExclusiveMode()` with and without active game
- `exitExclusiveMode()` state restoration
- `configureExclusiveModeForFortnite()` default values
- Error handling for API failures

**MainWindowController:**
- Exclusive mode event handler with overlay window visibility
- Window property restoration after exclusive mode exit
- Visibility check interval behavior
- Integration with OverlayInputService state

### Integration Tests

**End-to-End Scenarios:**
1. Launch game → Activate exclusive mode → Verify opaque background → Deactivate → Verify restoration
2. Configure custom opacity → Activate exclusive mode → Verify custom value used
3. Match start → Auto-show overlay → Activate exclusive mode → Verify overlay visible
4. Exclusive mode active → Window resize → Verify overlay stays visible and positioned correctly

### Manual Testing Checklist

Due to the visual nature of this feature, manual testing is required:

- [ ] Launch Fortnite in fullscreen borderless mode
- [ ] Press Ctrl+Shift+E to activate exclusive mode
- [ ] Verify game background becomes fully opaque (not semi-transparent)
- [ ] Verify overlay window is clearly visible on top
- [ ] Verify overlay content is readable without game interference
- [ ] Press Ctrl+Shift+E again to deactivate
- [ ] Verify game returns to normal rendering
- [ ] Test with custom opacity configuration
- [ ] Test during active match with stats overlay
- [ ] Test window resize during exclusive mode
- [ ] Test rapid hotkey toggling (stress test)
