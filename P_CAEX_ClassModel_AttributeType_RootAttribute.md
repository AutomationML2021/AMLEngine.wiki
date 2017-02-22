# AttributeType.RootAttribute Property 
 

Gets the root attribute of a sub attribute. If this instance is a sub attribute of a structured attribute, the top level root attribute is returned. If this instance is not a sub attribute, the root attribute is identical to this instance.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public AttributeType RootAttribute { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property RootAttribute As AttributeType
	Get
```

**C++**<br />
``` C++
public:
property AttributeType^ RootAttribute {
	AttributeType^ get ();
}
```

**J#**<br />
``` J#
/** @property */
public AttributeType get_RootAttribute()

```


#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeType">AttributeType</a><br />AttributeType for the root attribute.

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />