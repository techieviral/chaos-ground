# Requirements Document

## Introduction

This document specifies requirements for enhancing the visibility of the game overlay when exclusive mode is activated. The system currently uses a semi-transparent background (rgba(12, 12, 12, 0.5)) which may not provide sufficient visual clarity. This feature will make the game non-transparent and ensure the overlay window is clearly visible on top when exclusive mode activates.

## Glossary

- **Exclusive_Mode**: A state where the overlay captures all input and displays prominently over the game
- **Overlay_Window**: The UI window displayed on top of the game showing stats and information
- **Background_Opacity**: The alpha channel value controlling transparency (0.0 = fully transparent, 1.0 = fully opaque)
- **Overlay_Input_Service**: The service managing exclusive mode activation and overlay window behavior
- **Stats_Overlay**: The specific overlay window showing game statistics in exclusive mode
- **Passthrough_Mode**: A window state that allows or blocks input events from reaching the game

## Requirements

### Requirement 1: Non-Transparent Background

**User Story:** As a player, I want the game to become non-transparent when exclusive mode activates, so that I can clearly see the overlay content without game visuals interfering.

#### Acceptance Criteria

1. WHEN exclusive mode is activated, THE Overlay_Input_Service SHALL set the Background_Opacity to 1.0 (fully opaque)
2. WHEN exclusive mode is deactivated, THE Overlay_Input_Service SHALL restore the Background_Opacity to its previous value
3. THE Overlay_Input_Service SHALL apply the Background_Opacity change within 100ms of exclusive mode activation

### Requirement 2: Overlay Window Visibility

**User Story:** As a player, I want the overlay window to be clearly visible on top of the game, so that I can read and interact with the overlay content without visual obstruction.

#### Acceptance Criteria

1. WHEN exclusive mode is activated, THE Stats_Overlay SHALL be displayed with full opacity
2. WHEN exclusive mode is activated, THE Stats_Overlay SHALL be positioned on top of all game windows
3. WHILE exclusive mode is active, THE Stats_Overlay SHALL remain visible and not be obscured by game rendering

### Requirement 3: Exclusive Mode State Management

**User Story:** As a developer, I want exclusive mode state to be consistently managed, so that the overlay behavior is predictable and reliable.

#### Acceptance Criteria

1. WHEN the exclusive mode hotkey (Ctrl+Shift+E) is pressed, THE Overlay_Input_Service SHALL toggle exclusive mode state
2. WHEN entering exclusive mode, THE Overlay_Input_Service SHALL configure ExclusiveInputOptions with opaque background settings
3. WHEN exiting exclusive mode, THE Overlay_Input_Service SHALL restore all window properties to their pre-exclusive-mode values
4. THE Overlay_Input_Service SHALL maintain exclusive mode state consistently across all overlay windows

### Requirement 4: Visual Feedback

**User Story:** As a player, I want immediate visual feedback when exclusive mode activates, so that I know the mode change was successful.

#### Acceptance Criteria

1. WHEN exclusive mode is activated, THE system SHALL complete all visual changes within 100ms
2. WHEN exclusive mode is activated, THE background SHALL transition from semi-transparent to opaque
3. THE system SHALL provide consistent visual appearance across all supported games

### Requirement 5: Configuration Flexibility

**User Story:** As a developer, I want the background opacity to be configurable, so that future adjustments can be made without code changes.

#### Acceptance Criteria

1. THE Overlay_Input_Service SHALL read Background_Opacity value from a configuration source
2. WHERE custom opacity is specified, THE Overlay_Input_Service SHALL use the configured value
3. WHERE no custom opacity is specified, THE Overlay_Input_Service SHALL default to 1.0 (fully opaque)
4. WHEN configuration changes, THE Overlay_Input_Service SHALL apply new opacity values on next exclusive mode activation

### Requirement 6: Overlay Persistence During Match

**User Story:** As a player, I want the overlay to remain visible throughout the entire match, so that I can see my stats and information continuously during gameplay.

#### Acceptance Criteria

1. WHEN a match starts, THE overlay window SHALL become visible and remain visible
2. WHILE a match is active, THE overlay window SHALL NOT be hidden automatically
3. WHEN the game window changes size or position, THE overlay window SHALL remain visible and properly positioned
4. THE visibility check interval SHALL run continuously during active matches to ensure overlay persistence

### Requirement 7: Backward Compatibility

**User Story:** As a developer, I want the changes to maintain compatibility with existing overlay functionality, so that other features continue to work correctly.

#### Acceptance Criteria

1. WHEN exclusive mode changes are implemented, THE existing passthrough mode functionality SHALL continue to operate unchanged
2. WHEN exclusive mode changes are implemented, THE indicator window behavior SHALL remain unaffected
3. WHEN exclusive mode changes are implemented, THE main window controller SHALL continue to function as before
4. THE system SHALL maintain compatibility with all currently supported Overwolf API versions
