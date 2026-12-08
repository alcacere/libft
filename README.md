*This project has been created as part of the 42 curriculum by alcacere.*

<div align="center">

# libft

**My own C standard library: the foundation every later 42 project is built on.**

![42 Madrid](https://img.shields.io/badge/42-Madrid-000000?style=flat-square&logo=42&logoColor=white)
![Language](https://img.shields.io/badge/C-00599C?style=flat-square&logo=c&logoColor=white)
![Norminette](https://img.shields.io/badge/norminette-passing-2ea44f?style=flat-square)

</div>

---

## Description

`libft` is a static library (`libft.a`) that re-implements a large part of the C standard library, plus extra helpers that are not in libc. 42 forbids most standard functions, so this library is reused in almost every project that follows.

It has grown beyond the original subject: [`ft_printf`](https://github.com/alcacere/ft_printf) and [`get_next_line`](https://github.com/alcacere/get_next_line) are merged in, and the sources are split into modules by purpose.

| Module | Functions |
| :--- | :--- |
| `ctype/` | `ft_isalpha` `ft_isdigit` `ft_isalnum` `ft_isascii` `ft_isprint` `ft_toupper` `ft_tolower` |
| `string/` | `ft_strlen` `ft_strlcpy` `ft_strlcat` `ft_strchr` `ft_strrchr` `ft_strncmp` `ft_strcmp` `ft_strnstr` `ft_strdup` `ft_substr` `ft_strjoin` `ft_strtrim` `ft_split` `ft_split_charset` `ft_strmapi` `ft_striteri` |
| `memory/` | `ft_memset` `ft_bzero` `ft_memcpy` `ft_memmove` `ft_memchr` `ft_memcmp` `ft_calloc` `ft_free_arr` |
| `convert/` | `ft_atoi` `ft_itoa` |
| `io/` | `ft_putchar_fd` `ft_putstr_fd` `ft_putendl_fd` `ft_putnbr_fd` `ft_printf` `get_next_line` |
| `list/` | `ft_lstnew` `ft_lstadd_front` `ft_lstadd_back` `ft_lstsize` `ft_lstlast` `ft_lstdelone` `ft_lstclear` `ft_lstiter` `ft_lstmap` |

## Instructions

```bash
git clone https://github.com/alcacere/libft.git
cd libft
make          # builds libft.a
make clean    # removes object files
make fclean   # removes object files and libft.a
make re       # full rebuild
```

Use it in another project:

```c
#include "libft.h"

int main(void)
{
    char **words = ft_split("hello 42 madrid", ' ');

    ft_printf("%s has %d chars\n", words[2], (int)ft_strlen(words[2]));
    ft_free_arr(words);
    return (0);
}
```

```bash
cc -Wall -Wextra -Werror main.c -I libft/include -L libft -lft
```

## Project structure

```text
libft/
├── Makefile
├── include/
│   └── libft.h
└── src/
    ├── convert/   ├── ctype/   ├── io/
    ├── list/      ├── memory/  └── string/
```

## Resources

- `man 3` pages for each libc function (`man 3 strlcpy`, `man 3 memmove`, …)
- [The C Programming Language — Kernighan & Ritchie](https://en.wikipedia.org/wiki/The_C_Programming_Language)

**Use of AI:** this README was drafted with AI assistance from the repository's code and reviewed by the author. All library code was written by the author.
