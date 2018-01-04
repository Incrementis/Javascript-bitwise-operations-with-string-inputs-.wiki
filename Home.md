# Welcome to the Javascript-bitwise-operations-with-string-inputs- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-overloaded-plus-operator-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-bitwise-operations-with-string-inputs-/wiki)
***

A convenient feature of javascript is the possibility to use some specific [bitwise operators](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Bitwise_Operators) with _**string**_ operand(s).
The operand(s) will be automatically converted when using the following operators:
<br>
<br>

| Operator            | Name           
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

```javascript
"2" * "2" //result should be 4
```

```javascript
"14" | "9" //result should be 15
```

Also mixing string with integer values should lead to a correct result:

```javascript
"2" * 2 //result should be 4
```

## Content
The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-bitwise-operations-with-string-inputs-/blob/master/wiki_images/Figure1.jpg)

There is also a helpfull describing note which can be found when starting "**index.html**".

The results could be displayed as shown in the picture below.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-bitwise-operations-with-string-inputs-/blob/master/wiki_images/Figure2.jpg)


The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.