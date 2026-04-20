# Implementation Plan: Exclusive Mode Visibility Enhancement

## Overview

This implementation plan converts the design for exclusive mode visibility enhancement into discrete coding tasks. The approach focuses on changing the default background opacity from 0.5 to 1.0, adding configuration validation, and ensuring backward compatibility with existing overlay functionality.

## Tasks

- [x] 1. Update default background opacity in OverlayInputService
  - Change the default `backgroundColor` in `inputOptions` from `'rgba(12, 12, 12, 0.5)'` to `'rgba(12, 12, 12, 1.0)'`
  - Update the `configureExclusiveModeForFortnite()` method to use opacity 1.0
  - _Requirements: 1.1, 3.2, 5.3_

- [ ]* 1.1 Write property test for opaque background on entry
  - **Property 1: Opaque Background on Exclusive Mode Entry**
  - **Validates: Requirements 1.1, 3.2**

- [x] 2. Fix overlay window persistence during matches
  - [x] 2.1 Update `enterOverlayExclusiveMode()` to use opaque background
    - Change `backgroundColor` from `'rgba(0, 0, 0, 0)'` to `'rgba(12, 12, 12, 1.0)'`
    - Ensure consistency with hotkey-triggered exclusive mode
    - _Requirements: 1.1, 6.1, 6.2_
  
  - [x] 2.2 Fix visibility check logic in `startOverlayVisibilityCheck()`
    - Ensure overlay stays visible throughout entire match
    - Remove any logic that might hide the overlay during gameplay
    - Add logging to track visibility state changes
    - _Requirements: 6.1, 6.2, 6.3, 6.4_
  
  - [x] 2.3 Ensure overlay window is not hidden by game events
    - Review all event handlers that might hide the overlay
    - Ensure match-active state properly maintains overlay visibility
    - Add safeguards against accidental hiding
    - _Requirements: 6.1, 6.2_

- [ ]* 2.4 Write property test for overlay persistence
  - **Property 4: Overlay Persistence During Match**
  - **Validates: Requirements 6.1, 6.2, 6.3**

- [x] 3. Add configuration validation for background color
  - [x] 3.1 Implement `validateBackgroundColor()` method
    - Add regex validation for RGBA color format
    - Validate alpha channel is between 0.0 and 1.0
    - Return default value if validation fails
    - Log warnings for invalid configurations
    - _Requirements: 5.1, 5.2_

  - [ ]* 3.2 Write property test for custom configuration override
    - **Property 8: Custom Configuration Override**
    - **Validates: Requirements 5.2**

  - [ ]* 3.3 Write unit tests for validation edge cases
    - Test invalid RGBA format strings
    - Test alpha values outside [0.0, 1.0] range
    - Test malformed color strings
    - Test null/undefined inputs
    - _Requirements: 5.1, 5.2_

- [x] 4. Update `updateExclusiveModeOptions()` to use validation
  - Call `validateBackgroundColor()` before setting `inputOptions.backgroundColor`
  - Ensure validated color is applied to `inputOptions`
  - _Requirements: 5.1, 5.2, 5.4_

- [ ]* 4.1 Write property test for configuration change application
  - **Property 9: Configuration Change Application**
  - **Validates: Requirements 5.4**

- [ ] 5. Add error handling for exclusive mode API calls
  - [~] 5.1 Wrap `enterExclusiveMode()` in try-catch with retry logic
    - Add try-catch around `overlayApi.enterExclusiveMode()`
    - Implement single retry after 500ms delay
    - Log errors with context
    - Show unavailable message on failure
    - _Requirements: 1.1, 3.2_

  - [~] 5.2 Wrap `exitExclusiveMode()` in try-catch
    - Add try-catch around `overlayApi.exitExclusiveMode()`
    - Log errors with context
    - Update state flags on failure
    - _Requirements: 1.2, 3.3_

  - [ ]* 5.3 Write unit tests for API failure scenarios
    - Test enterExclusiveMode failure and retry
    - Test exitExclusiveMode failure
    - Test state consistency after failures
    - _Requirements: 1.1, 1.2, 3.2, 3.3_

- [~] 6. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [~] 7. Enhance window destroyed checks in MainWindowController
  - [~] 7.1 Add `isDestroyed()` checks before all window operations
    - Update `ensureOverlayVisible()` to check destroyed state
    - Update `updateMiOverlayWindowSize()` to check destroyed state
    - Recreate window if destroyed during active match or exclusive mode
    - _Requirements: 2.1, 2.2, 2.3_

  - [ ]* 7.2 Write property test for overlay visibility during exclusive mode
    - **Property 3: Overlay Visibility During Exclusive Mode**
    - **Validates: Requirements 2.1, 2.2, 2.3**

  - [ ]* 7.3 Write unit tests for window destroyed scenarios
    - Test window destroyed during visibility check
    - Test window recreation logic
    - Test graceful handling without exceptions
    - _Requirements: 2.1, 2.2, 2.3_

- [~] 8. Implement state consistency verification
  - [~] 8.1 Add method to verify state across all overlay windows
    - Create `verifyStateConsistency()` method
    - Check exclusive mode state in stats overlay, indicator, and background windows
    - Log warnings if states are inconsistent
    - _Requirements: 3.4_

  - [ ]* 8.2 Write property test for state consistency
    - **Property 6: State Consistency Across Windows**
    - **Validates: Requirements 3.4**

- [~] 9. Add backward compatibility tests
  - [ ]* 9.1 Write property test for backward compatibility
    - **Property 10: Backward Compatibility Preservation**
    - **Validates: Requirements 7.1, 7.2, 7.3**

  - [ ]* 9.2 Write unit tests for existing functionality
    - Test passthrough mode still works correctly
    - Test indicator window show/hide behavior
    - Test main window controller IPC handlers
    - Test hotkey registration and handling
    - _Requirements: 7.1, 7.2, 7.3_

- [~] 10. Checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [~] 11. Add property tests for state machine behavior
  - [ ]* 11.1 Write property test for hotkey toggle
    - **Property 5: Hotkey Toggle State Machine**
    - **Validates: Requirements 3.1**

  - [ ]* 11.2 Write property test for window properties round trip
    - **Property 2: Window Properties Round Trip**
    - **Validates: Requirements 1.2, 3.3**

  - [ ]* 11.3 Write property test for opacity transition
    - **Property 7: Opacity Transition**
    - **Validates: Requirements 4.2**

- [~] 12. Final integration and manual testing
  - [~] 12.1 Test with Fortnite in fullscreen borderless mode
    - Verify opaque background when exclusive mode activates
    - Verify overlay is clearly visible
    - Verify overlay persists throughout entire match
    - Verify smooth transitions
    - _Requirements: 1.1, 2.1, 2.2, 2.3, 4.2, 6.1, 6.2_

  - [~] 12.2 Test configuration customization
    - Test custom opacity values
    - Test invalid configuration handling
    - Test configuration changes during runtime
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [~] 12.3 Test backward compatibility
    - Verify existing overlay features work
    - Verify passthrough mode works
    - Verify indicator window works
    - _Requirements: 7.1, 7.2, 7.3_

- [~] 13. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties
- Unit tests validate specific examples and edge cases
- Manual testing is required due to the visual nature of the feature
