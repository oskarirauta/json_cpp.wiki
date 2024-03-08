## Constructors

 - JSON() - element with null value
 - JSON::Array() - Json array
 - JSON::Object() - Json Object

JSON can be also constructed from other variables or variable types, such as variable types are
 - std::string
 - nullptr
 - int <sup>*</sup>
 - double
 - bool

<sup>* can be instantiated as long long</sup>

Or you could be using literals, such as
```
JSON json = "hello";
```
or you can use bracket-enclosed lists to create even very complex objects, with literals, this will work:
```
JSON json = {{{ "hello", "world" }, { "another", "entry" }}};
```
but this won't:
```
JSON j = {{{ "hello", "world" }}};
```
Reason is that compiler cannot decide, whether you are trying create object with key "_hello_" and value "_world_", or array with entries "_hello_" and "_world_".
These literals though, do allow creating even quite complex and long trees without issues, if there is luck that compiler can decide are you trying to add a object or array, or single element (at least in case of string). But it's better to use JSON::Array and JSON::Object, also because it makes constructor much easier to read. When using literals, especially with longer json's, it might become pretty difficult to read as there will be so many curly braces.