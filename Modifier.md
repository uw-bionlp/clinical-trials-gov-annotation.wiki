As the name implies a `Modifier` modifies an [Event](../wiki/event), and is typically an adjective which precedes a noun or noun phrase.

`Modifiers` serve two primary use cases:
1. To specify the **state** of a [Condition](../wiki/condition) or other [Event](../wiki/event) **not including severity**.
2. To indicate that a `Name` (e.g., `Condition-Name`) is split into multiple spans separated by [Or](../wiki/or).

## Trigger
- **If indicating state**, annotate phrases such as ***chronic*** or ***untreated***.
- **If indicating that a `Name` is split into multiple spans**, annotate each part of the `Name`.

## Examples 
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84837921-1190c900-afee-11ea-89a2-736dfa4eb8bd.png" />
    </div>
    <sub>Example of a 'Modifier' for 'untreated'.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85324022-ed196e80-b47d-11ea-9f01-2e74ceca3ba7.png" />
    </div>
    <sub>Example of 'Modifiers'. 'alcohol' and 'drug' modify the 'Condition-Name'.
    </sub>
</div>

## Arguments
- **Modifies** - An [Event](../wiki/event) which the `Modifier` modifies in some way.