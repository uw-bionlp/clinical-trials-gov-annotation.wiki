A `Temporal Connection` refers to a trigger span, such as "before" or "during", which signifies that two or more [Events](../wiki/event) occurred within a chronological sequence. The types of `Temporal Connections` are:
- **before**
- **during**
- **after**
- **encounter**

Note that **encounter** refers to two events that take place in the **same** [Encounter](../wiki/encounter), though not necessarily simultaneously.

## Trigger
A phrase such as ***before***, ***after***, or ***during***, or ***of*** (if, for example, preceded by 'within 3 days ***of***....).

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84841839-5faaca00-aff8-11ea-8056-0f4c8c14921f.png" />
    </div>
    <sub>Example of 'Temporal Connection' for intraocular surgery *before* presentation (of a condition or disease)
    </sub>
</div>
</br>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84841858-6cc7b900-aff8-11ea-8153-9093b6ebaa60.png" />
    </div>
    <sub>Example of 'Temporal Connection' for ECG *during* baseline evaluation
    </sub>
</div>
<br>

## Arguments
- **Temporal-Connection-Type** - The type of temporal connection. These can be:
  - **before**
  - **during**
  - **after**
  - **encounter**
- **Arg1** - The first [Event](../wiki/event).
- **Arg2** - The second [Event](../wiki/event) (before, after, during, or in the same encounter as the first).