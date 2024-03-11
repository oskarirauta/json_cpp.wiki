Support for alternative build methods, such as **_cmake_**; is not supported by documentation, but using it in different kinds of build processes should not be difficult, even if ready made templates are not provided.

Library is relatively easy to import in your own projects by adding it as a sub-module to directory json and using following variables:
 - $(CXX) (compiler)
 - $(CXXFLAGS) (at least -std=c++17)
 - $(INCLUDES)

Then you only need to include _json/Makefile.inc_ in your project and link with **$(JSON_OBJS)**.<br>
You can also change sub-module directory, if before _including_ **json/Makefile.inc** you set variable **JSON_DIR** to directory where you added it as sub-module.<br>
Check [Makefile](../blob/main/Makefile) of example code to see how library is imported.