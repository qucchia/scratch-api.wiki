## Scratch.CloudSession

<a name="CloudSession.end"></a>
#### end()

Used to disconnect from the server and end the cloud session.

<a name="CloudSession.get"></a>
#### get(name)

Returns the value of a cloud variable or undefined if it does not exist.

* `name` - The variable name including the cloud (☁) symbol.

<a name="CloudSession.set"></a>
#### set(name, value)

Sets the variable with the given name to the given value.

* `name` - The variable name including the cloud (☁) symbol.
* `value` - A new value.

<a name="CloudSession.variables"></a>
#### variables

An object used as a hash table for all cloud variables. Variables can both read set directly via this object or through the corresponding [`get`](#CloudSession.get) and [`set`](#CloudSession.set) methods.

<a name="CloudSession._set"></a>
#### Event: 'set'

Emitted when a cloud variable is changed.

* `name` - The variable name.
* `value` - The variables new value.

<a name="CloudSession._end"></a>
#### Event: 'end'

Emitted when the server closes the connection (should never happen unless the client breaks).