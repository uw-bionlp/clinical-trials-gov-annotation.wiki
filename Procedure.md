`Procedures` represent any kind of treatment for an illness given to a patient involving some sort of physical or mental intervention, excluding [Medications](../wiki/medication) and [Immunizations](../wiki/immunization). This may include:
- Surgical procedures
- Physical or psychological therapies
- Acupuncture 
- Other kinds of treatment or therapy

## Trigger
The same as the `Procedure-Name`.

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84920789-7ee93c00-b078-11ea-8112-2b5b5836581a.png" />
    </div>
    <sub>Example of 'Procedure' for hormone replacement surgery.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/86165735-94268780-bac8-11ea-8a17-d74c2209afe0.png" />
    </div>
    <sub>Example of 'Procedure' for total knee arthroplasty.
    </sub>
</div>
<br>

## Arguments
- **Code**- An optional `Procedure-Code`, such as a [CPT](https://en.wikipedia.org/wiki/Current_Procedural_Terminology) or [ICD10 PCS](https://en.wikipedia.org/wiki/ICD-10_Procedure_Coding_System) code.
- **Duration** - An [Equality Comparison](../wiki/eq-comparison) representing a duration of time that the `Procedure` was performed.
- **Location** - The physical [Location](../wiki/location) a `Procedure` occurred at.
- **Minimum-Count** - An [Equality Comparison](../wiki/eq-comparison) representing the minimum number of times a `Procedure` event must occur, e.g., "... **at least twice** in the past year".
- **Name** - The `Procedure-Name`.
- **Recency** - An optional [Recency](../wiki/recency) annotation indicating whether a `Procedure` must be the first or most recent.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) representing the time period the `Procedure` event occurred in.