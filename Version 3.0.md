# Version 3.1

Version 3.1 was released on 06.03.2015



## Changes in This Release
&nbsp;<ul><li>
optimized for better performance</li><li>
changed implementation of Hash-Tables for fast Access. These Tables no longer store the CAEX-Wrapper Classes but the Xml-Nodes. The cAEX-Wrapper Classes are created only when they are retrieved in an Access method


The Tables are accessable from the <a href="T_CAEX_ClassModel_CAEXDocument">CAEXDocument</a> (moved from <a href="T_CAEX_ClassModel_CAEXFileType">CAEXFileType</a>).</li><li>
additional <a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a>- and Repairoptions (see: <a href="T_CAEX_ClassModel_Validation_RepairTypeEnum">RepairTypeEnum</a>) for a CAEX-Document</li><li>
additional tables <a href="P_CAEX_ClassModel_Validation_CAEXTables_IDRefTable">IDRefTable</a> and <a href="P_CAEX_ClassModel_Validation_CAEXTables_PathRefTable">PathRefTable</a> which can be used to manage references between CAEX-Elements.</li><li>
additional save Methods:
&nbsp;<ul><li><a href="M_CAEX_ClassModel_CAEXDocument_SaveToString">SaveToString(Boolean)</a></li><li><a href="M_CAEX_ClassModel_CAEXDocument_SaveToStream">SaveToStream(Boolean)</a></li><li><a href="M_CAEX_ClassModel_CAEXDocument_SaveToByteArray">SaveToByteArray(Boolean)</a></li></ul></li><li>
new Methods to browse the XML-Tree:
&nbsp;<ul><li><a href="M_CAEX_ClassModel_CAEXBasicObject_Children">Children(Type)</a></li><li><a href="M_CAEX_ClassModel_CAEXBasicObject_Descendants">Descendants(Type)</a></li></ul></li><li>
option to change the default position, when inserting new Elements, from 'asFirst' to 'asLast'.</li></ul>

## See Also


#### Other Resources
<a href="Version history">Version History</a><br />