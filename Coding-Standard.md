# Coding Standard for CRF
[Conding standard or convention](https://en.wikipedia.org/wiki/Coding_conventions) for project Chronica Regna Factorum (**CRF**).

Conventions based on [Mantid CPP Standards](https://developer.mantidproject.org/Standards/CPPStandards.html)

## Names

All names should be simple, yet descriptive. Avoid long, complicated names. If needed, use abbreviations.

| Example names | Description |
| :-- | :-- |
| `function` | Short enough, but not descriptive |
| `realTimeMovementCalculationForGame` | Descriptive enough, but too long |
| `movementCalc` | Descriptive, yet short enough. This is good |


- **Constants**: All upper case. Internal words are separated by underscore. E.g. `DEFAULT_SPEED`
- **Classes, namespaces, structs, enums, typedefs**: Pascal case