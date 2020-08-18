`Immunizations` are innoculations given to fortify the immune system against an immunogen. 

## Trigger
If phrases such as ***innoculated with***, ***administered***, or ***given*** are used, annotate those as the trigger span, else use the `Immunization-Name`.

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85181069-e6021e80-b239-11ea-806b-3eb5213014d4.png" />
    </div>
    <sub>Example of 'Immunization' for tetanus in the past 7 years.
    </sub>
</div>
<br>

## Arguments
- **Location** - The physical [Location](../wiki/location) the immunization was given.
- **Minimum-Count** - An [Equality Comparison](../wiki/eq-comparison) representing the minimum number of times an `Immunization` must have been given.
- **Name** - The `Immunization-Name`.
- **Recency** - An optional [Recency](../wiki/recency) annotation indicating whether an `Immunization` must be the first or most recent.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) representing the time period the `Immunization` was given.