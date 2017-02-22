# CAEXTables.TableUpdateEvent Event
 

Occurs when any table is updated. This Event is raised from a thread, running in Background.

**Namespace:**&nbsp;<a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation</a><br />**Assembly:**&nbsp;AMLEngine (in AMLEngine.dll) Version: 3.5.0.0 (3.5.0.0)

## Syntax

**C#**<br />
``` C#
public event EventHandler<UpdateEventArgs> TableUpdateEvent
```

**VB**<br />
``` VB
Public Event TableUpdateEvent As EventHandler(Of UpdateEventArgs)
```

**C++**<br />
``` C++
public:
 event EventHandler<UpdateEventArgs^>^ TableUpdateEvent {
	void add (EventHandler<UpdateEventArgs^>^ value);
	void remove (EventHandler<UpdateEventArgs^>^ value);
}
```

**J#**<br />
``` J#
/** @event */
public void add_TableUpdateEvent (EventHandler<UpdateEventArgs> value)
/** @event */
public void remove_TableUpdateEvent (EventHandler<UpdateEventArgs> value)

```


#### Value
Type: System.EventHandler(<a href="T_CAEX_ClassModel_Validation_UpdateEventArgs">UpdateEventArgs</a>)

## See Also


#### Reference
<a href="T_CAEX_ClassModel_Validation_CAEXTables">CAEXTables Class</a><br /><a href="N_CAEX_ClassModel_Validation">CAEX_ClassModel.Validation Namespace</a><br />