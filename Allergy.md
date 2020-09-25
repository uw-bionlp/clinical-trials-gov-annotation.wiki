`Allergies` refer to immune system reactions to foreign substances.

## Trigger
If phrases such as ***allergy to*** or ***allergic to*** are used, annotate those as the trigger span, else use the `Allergy-Name`.

## Examples 
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85193586-f12b6d80-b27e-11ea-8a3c-220937d43590.png"/>
    </div>
    <sub>Example of 'Allergy' to aztreonam. Note that 'Name' arguments can be an 'Allergy-Name' or 'Drug'.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85193646-6139f380-b27f-11ea-84ca-a6b42db542db.png" />
    </div>
    <sub>Example of 'Allergy' to local anesthetics, fentanyl, or hydromorphone.
    </sub>
</div>
<br>

## Arguments
- **Name** - One or more `Allergy-Names`, [Drugs](../wiki/drug), or [Procedures](../wiki/procedure) representing a substance or operation causing an allergic reaction.
- **Minimum-Count** - An [Equality Comparison](../wiki/eq-comparison) representing the minimum number of times an `Allergy` or allergies must be recorded.
- **Severity** - The [Severity](../wiki/severity) of the `Allergy`.
- **Temporality** - An [Eq-Comparison](../wiki/eq-comparison) referring to the date the allergy was identified or began.