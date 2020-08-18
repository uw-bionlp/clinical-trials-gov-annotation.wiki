There are two general varieties of comma-separated [Events](../wiki/event) that appear in clinical trials criteria documents: **(1)** example lists, and **(2)** implicit Or lists.

How best to handle these?

1. **If a single category followed by examples** - use [Example Of](../wiki/example-of) for each, linking to the initial anchor [Event](../wiki/event).
2. **If multiple criteria, implicitly or'd** - only use [Or](../wiki/or) between criteria if the span between is *"or"* or *"and/or"*. In other words, **only annotate if *"or"* is explicit.**

Why not annotate commas as [Or](../wiki/or)? For one, it gets messy and unreadable quite quickly. Also, the patterns of implicit [Or](../wiki/or)'s are consistent enough that generally their logical normalization can be handled in post-processing.

## Example-Of example
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85185828-96781e80-b24a-11ea-8a61-23d1244a68c2.png" />
    </div>
    <sub>Anchor span 'brain disease', followed by examples. Each example 'Condition' is linked to 'brain disease' by 'Example-of' annotations.
    </sub>
</div>

---

## Implicit Or example
<div>
    <div>
        <img src="https://user-images.githubusercontent.com/10424962/85184947-c0c7dd00-b246-11ea-8ac1-cd09c651de2f.png" />
    </div>
    <sub>Implicitly Or'd criteria. 'cognitive disorders', 'psychotic disorders', and 'bipolar disorder' have commas separating them, but are not annotated. Only the 'Or' between 'bipolar disorder' and 'substance abuse' is annotated, because it is explicit.
    </sub>
</div>