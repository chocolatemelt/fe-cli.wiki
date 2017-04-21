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
 * @returns some variable or other return value, if necessary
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