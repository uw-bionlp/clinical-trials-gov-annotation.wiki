`Drugs` refer to medication orders, administrations, outpatient pharmacy "fills" for a given type of therapeutic medication, and non-pharmaceutical drugs (i.e., recreational or related to substance abuse). The `Drug` annotation can be a generic name, a brand name, or a category of drug.

## Trigger
Same as the `Drug-Name`.

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/86167404-51b27a00-bacb-11ea-8661-08d0ed112e3b.png" />
    </div>
    <sub>Example of 'Drug' for Prednisolone.
    </sub>
</div>
<br>

## Arguments
- **Class** - An [Equality Comparison](../wiki/eq-comparison) representing a class of a drug.
- **Dose** - An [Equality Comparison](../wiki/eq-comparison) or [Polarity](../wiki/polarity) representing the dose given - e.g., "500 mg daily".
- **Duration** - An [Equality Comparison](../wiki/eq-comparison) representing the duration a `Drug` was given.
- **Location** - The physical [Location](../wiki/location) the drug was ordered or given at.
- **Minimum-Count** - An [Equality Comparison](../wiki/eq-comparison) representing the The minimum number of times a `Drug` event must occur, e.g., "... **at least twice** in the past year".
- **Name** - A `Drug-Name`.
- **Provider** - The [Provider](../wiki/provider) giving a prescription or order of the `Drug`.
- **Recency** - An optional [Recency](../wiki/recency) annotation indicating whether use of a `Drug` must be the first or most recent.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) representing the time period a `Drug` event occurred in.
