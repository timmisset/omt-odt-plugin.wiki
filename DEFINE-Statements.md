DEFINE Statements can be decorated with a JavaDoc setup to provide the plugin with type information which the ODT language itself doesn't support. This will help you make commands and queries more specific and type-check calls to the statements.

`/**`
 `* @base (string)             <-- tells the plugin the query is applied to a value of type string`
 `* @param $param (string)     <-- tells the plugin the input parameter $param is of type string`
 `* @return (string)           <-- tells the plugin the query returns a value of type string`
 `*/`
`DEFINE QUERY query($param) => '';`

