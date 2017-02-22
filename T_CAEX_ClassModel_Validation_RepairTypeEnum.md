# RepairTypeEnum Enumeration
 

Enum RepairTypeEnum

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
[FlagsAttribute]
public enum RepairTypeEnum
```

**VB**<br />
``` VB
<FlagsAttribute>
Public Enumeration RepairTypeEnum
```

**C++**<br />
``` C++
[FlagsAttribute]
public enum class RepairTypeEnum
```

**J#**<br />
``` J#
/** @attribute FlagsAttribute */
public enum RepairTypeEnum
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.GenerateUniqueIDWhenEmpty">**GenerateUniqueIDWhenEmpty**</td><td>1</td><td>This Flag cause the generation of a unique ID for all Empty IDs</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.GenerateUniqueIDForDoubles">**GenerateUniqueIDForDoubles**</td><td>4</td><td>This Flag cause the generation of a unique ID for all Double IDs</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.GenerateNameWhenEmpty">**GenerateNameWhenEmpty**</td><td>8</td><td>This Flag cause the renaming of all empty Names with an automatic name generation algorithm</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.RemoveEmptyReference">**RemoveEmptyReference**</td><td>16</td><td>This Flag cause the removal of all references where the Reference Value is empty</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.RemoveUnresolvedIDReference">**RemoveUnresolvedIDReference**</td><td>32</td><td>This Flag cause the removal of all ID References where the ID Value has not been resolved</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.RemoveUnresolvedPathReference">**RemoveUnresolvedPathReference**</td><td>64</td><td>This Flag cause the removal of all Path References where the Path reference Value has not been resolved</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.RenameClassPathForDoubles">**RenameClassPathForDoubles**</td><td>128</td><td>This Flag cause the generation of a new name for an element, when it's CAEX-Path is double so that the Path is unique</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.CreateWriterHeader">**CreateWriterHeader**</td><td>256</td><td>This Flag cause the generation of a writer header</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.CreateAutomationMLVersion">**CreateAutomationMLVersion**</td><td>512</td><td>This Flag cause the generation of an AutomationML Version header</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.AddSchemaLocation">**AddSchemaLocation**</td><td>1024</td><td>This Flag cause the correction of the Schema Location</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.SetSchemaVersion">**SetSchemaVersion**</td><td>2048</td><td>This Flag cause the correction of the Schema Version</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.MergeExternalReference">**MergeExternalReference**</td><td>4096</td><td>This Flag cause the external references merged to the current document</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.GenerateValidGUID">**GenerateValidGUID**</td><td>8192</td><td>This Flag cause the generation of a new GUID for Guids with invalid formats</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.TryFindInterfaceInInternalLink">**TryFindInterfaceInInternalLink**</td><td>16384</td><td>This Flag cause the generation of a new InterfaceReference for an InternalLink</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.RemoveAlias">**RemoveAlias**</td><td>32768</td><td>This Flag cause the generation of a new reference without the alias</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.TryFindClassReference">**TryFindClassReference**</td><td>65536</td><td>This Flag cause the generation of a new ClassReference for a Class</td></tr><tr><td /><td target="F:CAEX_ClassModel.Validation.RepairTypeEnum.None">**None**</td><td>0</td><td>The Option None indicates, that nothing should be done</td></tr></table>

## See Also


#### Reference
<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br /><a href="M_CAEX_ClassModel_CAEXDocument_Repair">CAEXDocument.Repair(ValidationElement, RepairTypeEnum)</a><br />