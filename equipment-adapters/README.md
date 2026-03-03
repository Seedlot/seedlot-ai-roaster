# Equipment Adapters

This directory contains adapter configurations for different coffee roasters. Each adapter translates the general roasting principles in the knowledge base into equipment-specific parameters.

## Currently Supported

### ROEST (S100/S200/L200)
Full support is built into the knowledge base at `knowledge/equipment/roest/`.
- Batch sizes: 50g, 100g, 200g with scaling formulas
- Interface controls and shortcuts
- Reference profile analysis
- Profile type selection (air temp vs inlet temp)

## How to Add a New Roaster

To add support for a new roaster, create a directory with these files:

```
equipment-adapters/
└── your-roaster/
    ├── README.md          # Overview and capabilities
    ├── parameters.md      # Power, airflow, drum speed mappings
    ├── batch-sizes.md     # Batch size scaling formulas
    ├── profile-import.md  # How to import/export profiles
    └── reference.md       # Reference profiles and patterns
```

### What to Document

1. **Parameter Mapping**: How your roaster's controls map to general concepts:
   - Power/gas → energy input
   - Fan/airflow → convection
   - Drum speed → agitation
   - Temperature probes → which temp readings are available

2. **Batch Size Scaling**: How parameters change with batch size:
   - What batch sizes does it support?
   - How do power/fan/drum scale?
   - Any batch-size-specific quirks?

3. **Profile Format**: How to import/export profiles:
   - What file format does it use? (JSON, CSV, XML, .alog)
   - What data points are included?
   - How to convert from/to the standard curve format

4. **Reference Profiles**: Include 2-3 reference profiles:
   - A standard/baseline profile
   - A light roast profile
   - A dark roast profile

### Roasters We'd Love to See

Community contributions for these roasters would be especially valuable:

- **Aillio Bullet** (R1/R2) - Popular home/prosumer roaster
- **Ikawa** (Home/Pro) - Air roaster with app control
- **Probat** (various) - Industry standard drum roasters
- **Giesen** (various) - Dutch drum roasters
- **Loring** (S15/S35/S70) - Smart roasters
- **Hottop** - Home drum roaster
- **Fresh Roast** (SR series) - Entry-level air roaster
- **Behmor** - Home drum roaster

### Translation Guide

When adapting profiles from ROEST parameters:

| ROEST Concept | General Concept | Notes |
|---------------|-----------------|-------|
| Power % | Energy input | Map to gas valve position, heating element %, etc. |
| Fan % | Airflow | May be CFM, RPM, or percentage depending on roaster |
| Drum RPM | Agitation | Some roasters have fixed drum speed |
| Air temp profile | Temperature curve | Most universal curve type |
| Inlet temp profile | Heating element control | Not all roasters expose this |
| Bean temp | Bean probe reading | Probe placement varies between roasters |

## Contributing

See `CONTRIBUTING.md` in the project root for contribution guidelines.

When contributing an equipment adapter:
1. Test with at least 3 roasts before submitting
2. Include both light and dark roast examples
3. Document any quirks or limitations
4. Note the specific model and firmware version tested
