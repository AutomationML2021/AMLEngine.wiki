# ValidationTypeEnum Enumeration
 

Enum ValidationTypeEnum

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public enum ValidationTypeEnum
```

**VB**<br />
``` VB
Public Enumeration ValidationTypeEnum
```

**C++**<br />
``` C++
public enum class ValidationTypeEnum
```

**J#**<br />
``` J#
public enum ValidationTypeEnum
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.IDValidation">**IDValidation**</td><td>0</td><td>The identifier validation indicates ID related issues. like a double or missing ID or a wrong formatted ID. The issues are repairable, if the ID is not referenced.</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.ClassPathValidation">**ClassPathValidation**</td><td>1</td><td>The class path validation indicates a double ClassPath or missing Path</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.AttributePathValidation">**AttributePathValidation**</td><td>2</td><td>The attribute path validation indicates a double AttributePath or missing Path</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.PathReferenceValidation">**PathReferenceValidation**</td><td>3</td><td>The path reference validation indicates a missing or unresolved reference to a class</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.NameValidation">**NameValidation**</td><td>4</td><td>The name validation indicates a missing or not allowed name</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.IDReferenceValidation">**IDReferenceValidation**</td><td>5</td><td>The ID reference validation indicates a missing or unresolved reference to an object with an ID</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.AliasValidation">**AliasValidation**</td><td>6</td><td>The alias validation</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.MergableAliasReferenceValidation">**MergableAliasReferenceValidation**</td><td>7</td><td>The validation result has constituted an alias in an external reference which is not merged</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.MissingAliasReferenceValidation">**MissingAliasReferenceValidation**</td><td>8</td><td>The validation result has constituted a missing alias in an external reference</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.FileReferenceValidation">**FileReferenceValidation**</td><td>9</td><td>The file reference validation indicates a wrong FilePath in an external reference, which couldn't be resolved to an existing file</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.RoleAttributeReferenceValidation">**RoleAttributeReferenceValidation**</td><td>10</td><td>The role attribute reference validation indicates a wrong reference to a role Attribute in a Mapping</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.RoleInterfaceReferenceValidation">**RoleInterfaceReferenceValidation**</td><td>11</td><td>The role Interface reference validation indicates a wrong reference to a role Interface in a Mapping</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.SystemUnitClassAttributeReferenceValidation">**SystemUnitClassAttributeReferenceValidation**</td><td>12</td><td>The SystemUnitClass attribute reference validation indicates a wrong reference to a SystemUnitClass Attribute in a Mapping</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.SystemUnitClassInterfaceReferenceValidation">**SystemUnitClassInterfaceReferenceValidation**</td><td>13</td><td>The SystemUnitClass Interface reference validation indicates a wrong reference to a SystemUnitClass Interface in a Mapping</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.CyclicDependency">**CyclicDependency**</td><td>14</td><td>This Flag indicates a cyclic dependency between classes</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.ValidationTypeEnum.AutomationMLMetaDataValidation">**AutomationMLMetaDataValidation**</td><td>15</td><td>The automationML meta data validation indicates a couple of validation issues with metaData, as a missing schema name or writerHeader</td></tr></table>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />