`And` serves as a conjuctive between two [Event](../wiki/event) or [Entity](../wiki/entity) annotations.

## Trigger
A span such as ***and*** or ***with***.

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84838566-97614400-afef-11ea-86ae-9b46284b4e73.png" />
    </div>
    <sub>Example of 'And' between criteria 1 (postmenopausal) and criteria 2 (hormone replacement therapy).
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85323217-7e87e100-b47c-11ea-9dc3-bc8f4b040dc4.png" />
    </div>
    <sub>Example of 'And' with the trigger 'with' between stroke and first-ever aphasic symptoms.
    </sub>
</div>
<br>

## Exceptions
When `And` is used in an [Equality Comparison](../wiki/equality-comparison) (i.e., between two numeric values) it **should not be annotated**. Example:

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84843536-042f0b00-affd-11ea-9e0e-da265c3dac97.png" />
    </div>
    <sub>Example of 'And' between criteria 1 (postmenopausal) and criteria 2 (hormone replacement therapy).
    </sub>
</div>
<br>

## Arguments
- **Arg1** - the [Event](../wiki/event) or [Entity](../wiki/entity) annotation **preceeding** `And`.
- **Arg2** - the [Event](../wiki/event) or [Entity](../wiki/entity) annotation **following** `And`.