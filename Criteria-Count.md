`Criteria Count` refers to a minimum number of criteria which must be met in order for a patient to be included in a cohort.

## Trigger
A phrase such as ***the following criteria***.

## Examples 
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/94324579-54e4c700-ff4f-11ea-9e15-22c9146a758b.png" />
    </div>
    <sub>Example of 'Criteria Count' with 3 of 4 criteria.
    </sub>
</div>
<br>

## Arguments
- **Min-Value** - An [Equality Comparison](../wiki/eq-comparison) which represents the minimum number of criteria that must be met.
- **Max-Value** - An [Equality Comparison](../wiki/eq-comparison) which represents the maximum number of criteria that may be met.
- **Criteria** - One or more [Events](../wiki/event) which represent criteria.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) period the `Criteria-Count` occurred or was diagnosed in.