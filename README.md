# Get Next Line - 42 School Project

## Overview

**Get Next Line** is a fundamental project from the 42 School curriculum (1337 campus) that teaches file I/O, dynamic memory allocation, and static variables in C. This project requires you to read files line by line, a common operation in programming that presents interesting challenges for beginners.

## Project Objective

The goal is to implement a function `get_next_line()` that reads a file descriptor line by line. This function must:

- Read from any valid file descriptor (files, stdin, pipes, etc.)
- Return one complete line at a time, including the newline character (`\n`)
- Handle multiple file descriptors simultaneously (bonus part)
- Manage memory efficiently
- Use a static variable to maintain state between function calls

## Features

### Core Features (Mandatory Part)

✅ **Single File Descriptor Management**
- Reads files line by line using `read()`
- Handles files of any size
- Configurable buffer size via `BUFFER_SIZE` macro (default: 42 bytes)

✅ **Memory Management**
- Dynamic allocation using custom `ft_calloc()`
- Proper cleanup and freeing of allocated memory
- No memory leaks (validated by Norm)

✅ **Helper Functions**
- `ft_strlen()` - Calculate string length
- `ft_strchr()` - Search for newline character
- `ft_strjoin()` - Concatenate strings
- `ft_strtrim()` - Remove processed line from buffer
- `ft_calloc()` - Allocate and initialize memory

### Bonus Features

🎁 **Multiple File Descriptors Support**
- Handle up to 1024 different file descriptors simultaneously
- Use array of static variables instead of single static variable
- Read from multiple files in parallel without losing context

## Project Structure

```
├── get_next_line.c              # Main function (mandatory)
├── get_next_line.h              # Header file (mandatory)
├── get_next_line_utils.c        # Utility functions (mandatory)
├── get_next_line_bonus.c        # Main function (bonus)
├── get_next_line_bonus.h        # Header file (bonus)
├── get_next_line_utils_bonus.c  # Utility functions (bonus)
└── README.md                     # This file
```

## Key Implementation Details

### Static Variable Strategy

The core of this project relies on using a static variable to persist data between function calls:

```c
static char *store;  // Keeps unread data after returning a line
```

**Bonus Version:**
```c
static char *store[1024];  // Array for multiple file descriptors
```

### Algorithm Flow

1. **Read from File**: Use `read()` to fill a buffer of size `BUFFER_SIZE`
2. **Accumulate**: Join the buffer with stored data using `ft_strjoin()`
3. **Extract Line**: Find the newline character and extract the complete line
4. **Store Remainder**: Save unread data in the static variable for the next call
5. **Return**: Return the complete line with newline character

### Buffer Size Configuration

The `BUFFER_SIZE` is customizable at compile time:

```bash
gcc -D BUFFER_SIZE=1024 -c get_next_line.c
```

This allows optimization for different use cases:
- Small buffers (1-10): Test memory management
- Default buffer (42): Standard case
- Large buffers (4096+): Performance optimization

## Function Prototypes

### Mandatory Part

```c
char    *get_next_line(int fd);
```

**Parameters:**
- `fd`: File descriptor to read from

**Return Value:**
- Complete line with `\n` (or without if EOF reached)
- `NULL` on error or end of file

### Utility Functions

```c
char    *ft_strjoin(char *s1, char *s2);      // String concatenation
char    *ft_strtrim(char *store);             // Remove processed line
int     ft_strlen(char *str);                 // String length
int     ft_strchr(char *str);                 // Find newline
void    *ft_calloc(size_t nb, size_t size);   // Allocate & clear memory
```

## Code Quality Standards

✔️ **42 Norm Compliance**
- Maximum 80 characters per line
- Maximum 5 parameters per function
- Proper indentation and formatting
- No forbidden functions outside allowed list

✔️ **Memory Safety**
- No memory leaks
- Proper error handling
- Safe pointer management
- Validates all allocations

## Compilation

### Basic Compilation
```bash
gcc -Wall -Wextra -Werror get_next_line.c get_next_line_utils.c
```

### With Custom Buffer Size
```bash
gcc -Wall -Wextra -Werror -D BUFFER_SIZE=1024 get_next_line.c get_next_line_utils.c
```

### Bonus Version
```bash
gcc -Wall -Wextra -Werror get_next_line_bonus.c get_next_line_utils_bonus.c
```

## Usage Example

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("test.txt", O_RDONLY);
    if (fd < 0)
        return (1);
    
    while ((line = get_next_line(fd)) != NULL)
    {
        printf("%s", line);
        free(line);
    }
    close(fd);
    return (0);
}
```

## Author Information

- **Developer**: nel-adao
- **Institution**: 42 School, 1337 Campus (Morocco)
- **Created**: November 2025
- **Language**: C

## Key Learning Outcomes

After completing this project, you will understand:

1. **File I/O Operations** - How to read files using low-level `read()` function
2. **Memory Management** - Dynamic allocation and deallocation of memory
3. **Static Variables** - Using static variables to maintain state between function calls
4. **String Manipulation** - Working with strings in C without library functions
5. **Buffer Management** - Handling fixed-size buffers and accumulating data
6. **Edge Cases** - Dealing with EOF, errors, and boundary conditions
7. **Coding Standards** - Following strict coding conventions (42 Norm)

## Challenges

This project is challenging because it requires:

- Understanding how static variables work across function calls
- Efficient memory management with dynamic allocation
- Proper handling of multiple EOF conditions
- Managing partial reads and buffer boundaries
- Debugging without standard library functions

## 42 School Context

The **get_next_line** project is part of the 42 School curriculum, specifically introduced in the inner circle. It teaches fundamental concepts needed for more advanced projects like parsing, minishell, and other system-level programming tasks.

**1337 Campus** (42 School Morocco) is located in Khouribga and Benguerir, following the 42 pedagogy of peer-learning and project-based education.

---

**Last Updated**: February 2026  
**Status**: Complete with Bonus Features ✅
