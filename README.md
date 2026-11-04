# get_next_line

**Reading a File Line by Line in C**

get_next_line is a third project developed as part of the 42 School curriculum.

The goal of this project is to implement a function that reads and returns a line from a file descriptor, one line at a time, until the end of the file is reached.

The project focuses on file handling, static variables, memory management, and buffer manipulation. It provides a deeper understanding of how data is read from file descriptors and how memory can be managed efficiently between successive function calls.

## Features

- Reads a file descriptor line by line.
- Returns one line per function call.
- Handles different buffer sizes through `BUFFER_SIZE`.
- Preserves unread data between successive calls using static storage.
- Handles end-of-file conditions.
- Includes a Bonus implementation supporting multiple file descriptors simultaneously.

## Project Structure

```text
get_next_line/
├── get_next_line.c
├── get_next_line.h
├── get_next_line_utils.c
│
├── get_next_line_bonus.c
├── get_next_line_bonus.h
└── get_next_line_utils_bonus.c
```

## Implementations

### Mandatory Part

The mandatory implementation uses a static variable to preserve the remaining data between function calls.

**Files:**
- `get_next_line.c`
- `get_next_line.h`
- `get_next_line_utils.c`

### Bonus Part

The Bonus implementation extends the functionality to support reading from multiple file descriptors simultaneously.

It uses a static array to maintain separate reading states for different file descriptors.

**Files:**
- `get_next_line_bonus.c`
- `get_next_line_bonus.h`
- `get_next_line_utils_bonus.c`

## Function Prototype

```c
char *get_next_line(int fd);
```

### Parameters

| Parameter | Description |
|---|---|
| `fd` | The file descriptor to read from |
| `-1` | Can be passed to trigger memory cleanup when an error occurs. |

### Return Value

- Returns the next line read from the file descriptor, including the newline character if present.
- Returns `NULL` when there is nothing left to read or when an error occurs.

## Buffer Size

The reading buffer size is controlled by the `BUFFER_SIZE` macro.

The default value is:

```c
#define BUFFER_SIZE 42
```

You can override it during compilation:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=100 get_next_line.c get_next_line_utils.c main.c -o program
```

## Usage

Include the appropriate header in your source file:

```c
#include "get_next_line.h"
```

Example:

```c
#include "get_next_line.h"
#include <fcntl.h>
#include <stdio.h>

int main(void)
{
    int     fd;
    char    *line;

    fd = open("file.txt", O_RDONLY);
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

## Compilation

Compile the Mandatory implementation:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line.c get_next_line_utils.c main.c -o program
```

Compile the Bonus implementation:

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line_bonus.c get_next_line_utils_bonus.c main.c -o program
```


*Built from scratch in C.*