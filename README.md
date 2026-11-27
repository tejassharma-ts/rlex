# rcat

A tiny lexer written in C. `rcat` reads a source file line by line, breaks it into tokens (identifiers, integers, operators like `=` and `+`, and delimiters like `,` `;` `(` `)` `{` `}`) and prints each one with its type.

It's the first step of an interpreter: turning raw text into something a parser can understand.

```
$ cat file
int main = 3 + 3

$ ./bin/rcat file
type: IDENT, literal int
type: IDENT, literal main
type: ASSIGN, literal =
type: INT, literal 3
type: PLUS, literal +
type: INT, literal 3
```

## Run locally

You need `gcc` and `make`.

```bash
git clone https://github.com/tejassharma-ts/rcat.git
cd rcat
make
./bin/rcat file
```

`make clean` removes the build output. Build an optimised binary with `make debug=0`.
