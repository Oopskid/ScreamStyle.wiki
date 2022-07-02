Indentation implies up to three spaces (but no less than one) or one tab.

All standard blocks of code, including functions, conditionals and loops must single out braces on their own line and add indentation to the contained content.

```
<block header>
{
   //Code indented here
   a = b;
}
```
* _Pre-processor code is exempt from indentation however it is preferred to signify flow_
  * _Header guards and similar code can therefore avoid indentation which would otherwise oversaturate the file_
* _Namespaces do not require indentation unless multiple independent namespaces would otherwise share the same level in a file_
* _The else keyword must be on its own line as it starts a new block_

Packed blocks are acceptable where the contents contain zero flow and easily distinguished code by context (such as assignment). This is where all content including braces are moved into a single line, separated by a space.

`<block header> { a = b; c = d; }`

* _Note the if and else blocks can be packed independently of each other_
  * _However else must always be next line_

Implicitly inline code (e.g. struct construction and lambda functions) can follow a different convention where packed is too dense. The first brace gets coupled with the block header while the last brace still gets its own line. Where contained by curly brackets, these snap to the line the neighbouring brace is on.

```
obj.do([=](){
   //Stuff goes here, remember indentation
   a = b;
   c = d;
   
   //Normal rules now apply
   if(a)
   {
      b = d ? c : d;
   }
   else { d = a; }
}); //Bracket snaps to the brace
```
* _Implicitly inline code can be packed if self contained and fully scrutinised, to conserve space_

Groups of code should be separated by a single line and a line comment where required. Where variables are created within the group, it should be scoped - following typical indentation rules.