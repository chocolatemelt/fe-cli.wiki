# Style Guide
This is just a super quick rundown of the current programming style I have been using. Generally, refer to Google's [style guide](https://google.github.io/styleguide/cppguide.html).

### Whitespace
Tab for indentation, spaces to align variable name.

### Access modifiers
I think there's a nontrivial number of editors that bring these to the back, but I'd prefer them tabbed as well:
```
class Class {
	public:
	private:
}
```

### Brackets
Same line please!

### Class Documentation
Favor writing in header files when possible (unless there is none, like in many of the test sources).
If you really want to, you can put original author as well - seeing as how people tend to contribute and modify these
files anyway, I've always found it to be somewhat redundant / useless to include that.
```
/**
 * folder/filename
 * @author Kevin Zhang
 * Description of the class and any other interesting notes you may want to include.
 */
```

### Function Documentation
```
/**
 * int function()
 * Some description of the function, if necessary.
 * @param
 *    variable: some description
 *
 * @modifies
 *    modifiedVariable: some explanation
 *
 * @return some variable or other return value, if necessary
 */
int feClass:function(const int variable, int &modifiedVariable) {
...
}
```

### Ordering
Prefer alphabetical order when possible (for example, imports, functions, member variables).

### Naming
Camelcase for everything:
```
int someVariableName;
```

Highly prefer fully written variables:
```
int critical;
int getCritical() { return critical; }
```

Avoid single letter arguments:
```
void useCritical(int critical) {
...
}
```

### Parentheses

No space between keyword / function and parentheses, but a space to separate the bracket:
```
void function(args) {
...
}
```

### Pointer Tokens
`&` and `*` should always directly precede the variable or argument; I don't even understand why this isn't standard
practice.
```$xslt
int a = 0;
int *b = &a;
void function(int &arg) { ... }
```