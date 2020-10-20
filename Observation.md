`Observations` are to some extent a "catch-all" for clinical measurements, laboratory results, scores, and other evaluative measure which do not fit neatly in to a standalone category. `Observation` categories are:
- **lab** - e.g., "WBC" or "red blood cell count"
- **vital** - e.g., "BMI" or "height"
- **measurement** - e.g., a value measured by ECG
- **social-habit** - e.g., "alcoholic drinks" or "smoking"
- **clinical-score** - e.g., "Glasgow Coma score"
- **survey-or-questionnaire** - e.g., "personal health survey"

## Trigger
Same as the `Observation-Name`.

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84841370-f5455a00-aff6-11ea-9c7e-4a246c1a3584.png" />
    </div>
    <sub>Example of an 'Observation' for Karnofsky performance status greater than or equal to 70%. Note than Karnofsky performance status is a 'clinical-score'.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84843593-2aed4180-affd-11ea-8516-d4b3ac8f06aa.png" />
    </div>
    <sub>Example of an 'Observation' of BMI greater than 29.9 kg/m2. Note that BMI is a 'vital'.
    </sub>
</div>
<br>

## Arguments
- **Duration** - An [Equality Comparison](../wiki/eq-comparison) representing a duration of time that the `Observation` occurred.
- **Eq-Comparison** - An [Equality Comparison](../wiki/eq-comparison) in relation to the `Observation`. This is often a numeric value, operator, and unit, e.g., "> 40 kg".
- **Location** - The physical location the `Observation` occurred at.
- **Minimum-Count** - An [Equality Comparison](../wiki/eq-comparison) representing the minimum number of times an `Observation` event must occur, e.g., "... **at least twice** in the past year".
- **Name** - The `Observation-Name`, e.g., "hemoglobin", or "BMI". The `Observation-Name` also includes the `Observation-Type` as an attribute (e.g., "lab", or "vital").
- **Polarity** - The `Observation` [Polarity](../wiki/polarity).
- **Provider** - A [Provider](../wiki/provider) responsible for the `Observation`.
- **Severity** - The [Severity](../wiki/severity) of the `Observation`. 
- **Specimen** - The `Observation-Specimen`, e.g., "tissue".
- **Stage** - An [Equality Comparison](../wiki/eq-comparison) indicating the ***stage*** or ***grade*** of an `Observation`.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) representing the time period an `Observation` event occurred in.
