# Welcome to the Javascript-bitwise-operations-with-string-inputs- wiki!

A convenient feature of javascript is the possibility to use some specific [bitwise operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators) with _**string**_ operand(s).
The operand(s) will be automatically converted when using the following operators:
<br>
<br>

| Operator            | name           
| ------------------- |:--------------------:|
| "_**~**_"           | NOT                  | 
| "_**^**_"           | XOR                  |  
| "_**&**_"           | AND                  |   
| "_**\|**_"          | OR                   |
| "_**<<**_"          | Left Shift           |
| "_**>>**_"          | Right Shift          |
| "_**>>>**_"         | Zero Fill Right Shift|
| "_**\***_"          | Multiplication       |

On closer examination it is obvious that the last operator in the table is not a bitwise one. Nevertheless the "_**\***_" has the same abilities to handle operands as the rest.

For a better understanding here are some js examples:

`"2" * "2" //result should be 4`

`"2" | "2" //result should be 9`

Also mixing string with integer values should also lead to a correct result:

`"2" * 2 //result should be 4`





STILL IN WORK!