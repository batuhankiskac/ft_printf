# ft_printf

A from-scratch re-implementation of the C `printf` function.

![Language: C](https://img.shields.io/badge/language-C-00599C) ![License: MIT](https://img.shields.io/badge/license-MIT-green) ![42 School](https://img.shields.io/badge/42-school%20project-000000)

## What it is

ft_printf is a [42 school](https://42.fr) project. The subject asks for a function with the prototype
`int ft_printf(const char *format, ...)`, built on variadic arguments (`va_list`) and `write`, packaged as the static library `libftprintf.a`.

## Supported conversions

| Specifier | Output |
| --- | --- |
| `%c` | a single character |
| `%s` | a string |
| `%p` | a pointer in hexadecimal |
| `%d`, `%i` | signed decimal integer |
| `%u` | unsigned decimal integer |
| `%x`, `%X` | hexadecimal, lowercase / uppercase |
| `%%` | a literal percent sign |

Number printing is done recursively (`ft_putnbr`, `ft_putunbr`, `ft_puthex`, `ft_puthexp`).

## Tech stack

C, built with `cc -Wall -Wextra -Werror`, GNU Make and `ar`. Written to follow the 42 Norm.

## Build and use

From the `ft_printf/` directory:

```bash
make            # builds libftprintf.a
make clean      # remove object files
make fclean     # remove the library
make re         # rebuild
```

Link it into your own program:

```bash
cc -Wall -Wextra -Werror main.c -L. -lftprintf
```

```c
#include "ft_printf.h"

int main(void)
{
    ft_printf("Char: %c, String: %s, Decimal: %d\n", 'A', "Hello", 42);
    ft_printf("Hex: %x / %X, Pointer: %p\n", 255, 255, &main);
    return (0);
}
```

## Project structure

```
ft_printf/
  Makefile
  ft_printf.c        format-string parsing and ft_printf
  ft_printf_func.c   helpers for each conversion
  ft_printf.h
```

## License

Released under the [MIT License](LICENSE). Copyright (c) 2024-2026 Batuhan Kıskaç.
