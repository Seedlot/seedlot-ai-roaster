# ROEST Interface Controls

Quick reference for ROEST web interface at connect.roestcoffee.com

**Related**: [[batch-sizes]] | [[reference-profiles]]

## Profile Editor

### Edit Series Dropdown
- **Air temp**: Main temperature curve (most common)
- **Fan**: Airflow percentage
- **RPM**: Drum rotation speed

### Keyboard Shortcuts
| Shortcut | Action |
|----------|--------|
| Shift + click | Select multiple points |
| Arrow keys | Move selected points |
| Ctrl + Arrow | Move points ×10 |
| Ctrl + click | Add new point at position |
| Ctrl + Z | Undo |
| Ctrl + Shift + Z | Redo |
| Del | Delete selected points |

### Buttons
- **ADD POINT**: Add time/temp point manually
- **ADJUST ALL POINTS**: Bulk adjust all points by fixed value or percentage
- **UNDO/REDO**: Reverse changes
- **SAVE AS NEW**: Create editable copy (required for shared profiles)
- **UPDATE PROFILE**: Save changes
- **ASSIGN TO MACHINE**: Link profile to your ROEST machine

## Important Notes

1. **Shared profiles are read-only**: Must "Save as New" to modify
2. **5 profile slots on machine**: May need to replace existing profile
3. **Click on value to edit**: Time and temp values are editable buttons
4. **Curve updates live**: Changes show immediately on graph

## Profile Types

- **Air temperature profile**: Controls air temp curve (most common)
- **Inlet temperature profile**: Controls inlet temp (behaves differently)
- **Bean/inlet temp profile**: Bean temperature control

## End Conditions

Options for automatic drop:
- **None**: Manual drop (recommended for learning)
- **Time**: Drop at specific time
- **Temperature**: Drop at bean/air temp
- **First crack + time**: Drop X seconds after FC

---
*[VERIFIED]: Controls working as documented*
