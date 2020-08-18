`Study` refers to clinical trial enrollment and participation. 

**When should `Study` be annotated?**

- **If the date of *another* criteria is in relation to study date**, annotate `Study`.
- **Else do not annotate.**

## Trigger
Phrases such as ***enrollment***, **intervention**, ***screening***, ***study***, or ***baseline***.

(*Note: while "enrollment", "intervention", "study", "screening", and "baseline" are chronologically separate or conceptually differnent in the course of a trial, for the purposes of annotation we'll treat them as the same*).

## Examples 
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85210228-f0342380-b2f2-11ea-970d-c64fcff7bba6.png" />
    </div>
    <sub>Example of 'Study' where another event is relative to study date.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85211133-d3035300-b2fa-11ea-8a7f-b7c0e1d79b25.png" />
    </div>
    <sub>Example of 'Study' where CD4 count relative to study date.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85210252-4608cb80-b2f3-11ea-939c-3f155b99e53d.png" />
    </div>
    <sub>Example of 'Study' where dates if centrally-active drug use are relative to the study date.
    </sub>
</div>
<br>

## Arguments
- **Duration** - An [Equality-Comparison](../wiki/eq-comparison) representing the duration of the `Study` or participation in the `Study`.
- **Temporality** - An [Equality Comparison](../wiki/eq-comparison) referring to date of participation in the `Study`, or `Study` start.