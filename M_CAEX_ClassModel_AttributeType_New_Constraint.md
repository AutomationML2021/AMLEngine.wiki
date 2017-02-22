# AttributeType.New_Constraint Method 
 

Adding a Constraint node to this attribute. Use this method with caution. A constraint node has to be further specified by one of the three types: OrdinalScaledType, NominalScaledType or UnknownType. You can use the appropriate methods New_OrdinalScaledConstraint, New_NominalScaledConstraint or New_UnknownConstraint to add a constraint with the desired type in one step. If you forget to add a type to this constraint you will be no more conform to the schema!

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel">CAEX_ClassModel</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public AttributeValueRequirementType New_Constraint(
	string name
)
```

**VB**<br />
``` VB
Public Function New_Constraint ( 
	name As String
) As AttributeValueRequirementType
```

**C++**<br />
``` C++
public:
AttributeValueRequirementType^ New_Constraint(
	String^ name
)
```

**J#**<br />
``` J#
public AttributeValueRequirementType New_Constraint(
	String name
)
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: System.String<br />The name of the constraint</dd></dl>

#### Return Value
Type: <a href="T_CAEX_ClassModel_AttributeValueRequirementType">AttributeValueRequirementType</a><br />The new constraint node

## See Also


#### Reference
<a href="T_CAEX_ClassModel_AttributeType">AttributeType Class</a><br /><a href="N_CAEX_ClassModel">CAEX_ClassModel Namespace</a><br />