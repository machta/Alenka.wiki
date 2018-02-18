## Clang-format
I use the default [clang-format](https://clang.llvm.org/docs/ClangFormat.html) style called "LLVM". I prepared a helper [script](https://github.com/machta/Alenka/blob/master/misc/scripts/install-clang-format.sh) that automatically installs the newest clang-format.

It takes care of all formatting and most code-style related stuff. So if you don't want to read further at least use clang-format. That way you can't do much damage.

## Additional Rules
* Doxygen comments belong in headers
* don't use naked pointers
* file-naming convention: 
  * all lower case
  * the same name as the class plus .h/.cpp extension

### Class definition example
``` c++
#ifndef SOMECLASS_H
#define SOMECLASS_H

class SomeClass {
  // Private variables

public:
  // Public variables
  // Public functions

  // Public static variables
  // Public static functions

private:
  // The rest of private members
};

#endif // SOMECLASS_H
```

I will update the rules as I go along.
