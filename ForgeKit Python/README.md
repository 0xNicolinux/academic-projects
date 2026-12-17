# ForgeKit

**Generate your project. Start building.**

ForgeKit is a Python command-line utility that creates a starter directory structure for small programming projects. It guides the user through a project name and language selection, then generates an initial source file and a README from the project's templates.

## Supported languages

- C
- C++
- Python
- Java

## Features

- Creates the project directory.
- Generates a `src/` directory and a language-specific starter source file.
- Adds an `include/` directory for C and C++ projects.
- Copies a README template into the generated project.
- Can optionally initialize a Git repository using `git init`.

ForgeKit creates a starting structure; it does not generate a complete application, build system, or language toolchain configuration.

## Requirements

- Python 3
- Git, only when choosing the Git initialization option.

## Run ForgeKit

Clone the repository and execute the entry point:

~~~bash
git clone https://github.com/0xNicolinux/academic-projects.git
cd "academic-projects/ForgeKit Python"
python src/main.py
~~~

Follow the interactive prompts:

~~~text
Project name: my-project

1 - C
2 - C++
3 - Python
4 - Java

Enter the number of the desired option:
Initialize Git repository? (y/n):
~~~

## Generated structure

A Python project, for example, starts with:

~~~text
my-project/
├── src/
│   └── main.py
└── README.md
~~~

C and C++ projects also include an `include/` directory:

~~~text
my-project/
├── include/
├── src/
│   └── main.c
└── README.md
~~~

The generated source filename depends on the selected language.

## Project structure

~~~text
ForgeKit/
├── src/
│   ├── main.py
│   └── templates/
│       ├── main.c
│       ├── main.cpp
│       ├── main.py
│       ├── main.java
│       └── README.md
├── README.md
└── LICENSE
~~~

## License

ForgeKit is licensed under the [MIT License](./LICENSE).