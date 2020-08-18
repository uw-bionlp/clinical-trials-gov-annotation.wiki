`Conditions` refer to a disease or medical condition. In terms of the Electronic Health Record, `Condition` should be understood in this context as largely synonymous with a *diagnosis* or *problem list item*.

## Trigger
Same as the `Condition-Name`.

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/86165528-44e05700-bac8-11ea-971c-1cec5d82e9a5.png" />
    </div>
    <sub>Example of 'Condition' of ischemic stroke, specifying diagnosis type (discharge) and code (ICD10: I63).</sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/86165185-ce435980-bac7-11ea-8881-f8fbaceaed0d.png" />
    </div>
    <sub>Example of 'Condition' as diagnosis of Atopic Dermatitis.</sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84837921-1190c900-afee-11ea-89a2-736dfa4eb8bd.png" />
    </div>
    <sub>Example of 'Condition' as diagnosis of substance abuse. Note that if no verb related to diagnosis is present, the 'Condition' span should be the same as the 'Condition-Name'.</sub>
</div>
<br>

## Arguments
- **Code**- An optional `Condition-Code`, typically an [ICD10](https://en.wikipedia.org/wiki/International_Classification_of_Diseases#ICD-10) code.
- **Duration** - An [Equality Comparison](../wiki/eq-comparison) representing a duration of time that the `Condition` occurred.
- **Name** - A `Condition-Name`. This should be the span that contains the actual condition in question.
- **Minimum-Count** - An [Equality Comparison](../wiki/eq-comparison) representing the minimum number of times a `Condition` must occur, e.g., "... admitted for stroke **at least twice** in the past year".
- **Location** - The physical [Location](../wiki/location) a `Condition` was diagnosed in (typically a clinic or hospital) **not** anatomical.
- **Polarity** - The `Condition` [Polarity](../wiki/polarity).
- **Provider** - The [Provider](../wiki/provider) giving a diagnosis of the `Condition`.
- **Severity** - The [Severity](../wiki/severity) of the `Condition`. 
- **Stage** - An [Equality Comparison](../wiki/eq-comparison) indicating the ***stage*** or ***grade*** of a `Condition`.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) period the `Condition` occurred or was diagnosed in.
- **Type** - A `Condition-Type`. This is the domain or context in which the condition was diagnosed. In this sense the type is not related to anatomical structure but rather data provenance. Allowed types are:
  - **admitting**
  - **discharge**
  - **problem-list**
