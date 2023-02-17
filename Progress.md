# C11 Language
## Expressions
1. Primary expressions
- [x] identifier
- [x] constant
- [x] string-literal
- [x] ( expression )
- [] generic-seletion

2. Postfix operators
- [x] Array subscripting
- [x] Function calls
- [] Structure and union members
- [x] Postfix increment and decrement operators
- [] Compound literals

3. Unary operators
- [x] Prefix increment and decrement operators
- [x] Address and indirection operators
- [] Unary arithmetic operators: & * + - ~ !
- [x] The sizeof and _Alignof operators

4. Binary operators
- [x] Cast operators
- [x] Multiplicative operators: * / %
- [x] Additive operators: + -
- [x] Bitwise shift operators: << >>
- [x] Relational operators: < <= > >=
- [x] Equality operators: == !=
- [x] Bitwise AND operator: &
- [x] Bitwise exclusive OR operator: ^
- [x] Bitwise inclusive OR operator: |
- [x] Logical AND operator: &&
- [x] Logical OR operator: ||
5. Conditional operator
- [x] conditional-expression: ? :
6. Assignment operators
- [x] Simple assignment: =
- [x] Compound assignment: *= /= %= += -= <<= >>= &= ^= |=
7. Comma operator
- [x] ( , )

## Declarations
### Storage-class specifiers
- [x] typedef
- [] extern
- [x] static
- [] _Thread_local
- [] auto
- [] register
###Type specifiers
- [] void
- [x] char
- [x] short
- [x] int
- [x] long
- [x] float
- [x] double
- [x] signed
- [x] unsigned
- [x] _Bool
- [] _Complex
- [] atomic-type-specifier
- [] struct-or-union-specifier
- [x] enum-specifier
- [] typedef-name
##Function specifiers
- [] inline
- [] _Noreturn

## Statements and blocks
- [x] Labeled statements
- [x] Compound statement
- [x] Expression and null statements
- [x] If statement
- [x] Switch statement
- [x] While statement
- [x] Do statement
- [x] For statement
- [x] Goto statement
- [x] Continue statement
- [x] Break statement
- [x] Return statement

## External definitions
1. Function definitions

2. External object definitions

#GNU C extensions
- [x] Statements and Declarations in Expressions
- [x] Conditionals with Omitted Operands 
- [x] Case Ranges

#References
[N1570](https://www.sigbus.info/n1570)
[cppreference](https://en.cppreference.com/w/c)
[GUN C extensions](https://gcc.gnu.org/onlinedocs/gcc/index.html#toc-Extensions-to-the-C-Language-Family)
[chibicc](https://github.com/rui314/chibicc)
[TinyCC](https://repo.or.cz/tinycc.git)

#Test case
## chibicc
- [x] alloca.c
- [x] pointer.c
- [x] variable.c
- [] vla.c