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
- **Classes, namespaces, structs, enums, typedefs**: Pascal case. Start with upper case, then use lower case. Internal words also start with upper case. E.g. `PlayerStats`
- **Functions**: Camel case. Start with lower case. Internal words after the first start with upper case. E.g. `playerMovement`
- **Variables**: Primarily camel case. Use unique and descriptive names. Avoid using type prefixes, unless absolutely necessary.
- **Scope prefixes**:
  - **Global scope**: Prefix with `g_`
  - **Static scope**: Prefix with `s_`
  - **Non-static scope**: No prefix
- **Local variables as loop counters**: These may use very short names, perhaps even just a single character. E.g. `i, j, k` in for-loops.