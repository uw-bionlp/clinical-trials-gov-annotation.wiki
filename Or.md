Similar to `And`, `Or` rather serves as a ***dis***junctive between a combination of [Event](../wiki/event) or [Entity](../wiki/entity) annotations. 

## Trigger
The word ***or***, or phrase such as ***and/or***. If the surrounding criteria logically mean 'Or' (even if written as 'and'), 'and' may also be annotated as `Or`. (see second example)

## Examples
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84844500-5709c200-afff-11ea-9734-a1e04232473b.png" />
    </div>
    <sub>Example of delirium 'Or' depression conditions.
    </sub>
</div>

---

<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/84858199-8e886680-b01f-11ea-9bd9-d661eeac98fd.png" />
    </div>
    <sub>Example of the token 'and' which, when interpreted into Boolean Logic, interestingly means *Or* rather than *And*, despite the surface-level appearance otherwise. 
    </sub>
</div>
<br>

## Exceptions
If examples or instances of an `Event` ***follow in parentheses***, `Or` ***should not*** be annotated, and instead individual examples (sepsis, pneumonia, urinary tract infection) should each be annotated as an [Example Of](../wiki/example-of) the condition (e.g., bacterial infection):

<div>
    <div>
        <img src="../raw/master/images/or2.png" />
    </div>
    <sub>Example of 'Example of' conditions. Because the examples refer to a single primary 'Event' annotation, they are not joined by 'Or' annotations
    </sub>
</div>
<br>

See the [Commas that mean Or section](../wiki/commas-that-mean-or) for more information.

## Arguments
- **Arg1** - the [Event](../wiki/event) annotation ***preceeding*** `Or`.
- **Arg2** - the [Event](../wiki/event) annotation ***following*** `Or`.