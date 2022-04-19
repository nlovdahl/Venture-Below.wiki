Because assembly is a low-level language, the language itself provides very little protection against making mistakes. Likewise, the language provides almost no abstraction - it is harder to write and understand code or to conceptualize what is being done at a high level. This makes it important to have an explicit list of assumptions made when programming, as well as a set of conventions as to what code should look like or do. This page provides a list of the assumptions that may be assumed (and must be maintained) as well as the conventions that should be observed with this project.

# Table of Contents
1. [Assumptions](#assumptions)
2. [Conventions](#conventions)
	1. [Programming Conventions](#programming-conventions)
		1. [Calling Procedures](#calling-procedures)
		2. [Passing and Receiving Values](#passing-and-receiving-values)
	2. [Stylistic Conventions](#stylistic-conventions)
		1. [Naming Things](#naming-things)
		2. [File Headers](#file-headers)
		3. [Header Guards](#header-guards)
		4. [Ordering](#ordering)
		5. [Comments](#comments)
		6. [Formatting](#formatting)

# Assumptions
The following is assumed to be true for this project; changes or additions to this project should maintain these assumptions.

* It is assumed that, apart from the initial stage of the reset interrupt handler, the CPU is running in native mode.
* It is assumed that the project is being compiled in "smart mode". That is, the compiler will take notice of changes to the size of the accumulator or index registers and will change whether 8-bit or 16-bit instructions are used automatically. Note that the compiler still must be informed as to the size of the accumulator and index registers at the start of the file.
* It is assumed that the A and X registers are 8 and 16-bits wide, respectively. This assumption may be broken when control passes from a global procedure to a local (helper procedure) or between local procedures, but it is expected that the CPU will be running in native mode both when calling and returning from global procedures.
* It is assumed that all code, with the exception of code for the interrupt handlers, is located in the same bank.

# Conventions
The following is a list of conventions used for this project; changes or additions to this project should maintain these conventions. Conventions are further grouped into programming conventions and stylistic conventions.

## Programming Conventions
The following is a list of the conventions related to programming. That is, how the code should work. These conventions are important because they reduce the complexity of planning, writing, and modifying code.

### Calling Procedures
When a procedure is called, it is the caller's responsibility to save any values or settings it may need to save. The caller is also responsible for restoring these values or settings after the called procedure is returned from. As a corollary, the procedure being called should be free to clobber any values or settings without worry.

For local procedures being called from global procedures, the caller may be able to ignore saving some values or settings if the procedure being called will not alter them. However, procedures which are global must save whatever they need since determining which values or settings can or can't be altered could involve analysis across multiple files (and a potentially complicated program flow).

### Passing and Receiving Values
Sometimes, when a procedure is called it needs to be passed some parameters by the caller. The first byte or word-sized parameter(s) can be passed using the A and X registers, respectively. Additional parameters should be passed by pushing them to the stack. The calling procedure is responsible for popping these parameters from the stack once control returns to it.

In the case that the CPU will be operating with the A and X registers of the same size, the first two bytes or words (whichever is appropriate for the case) may be stored in the A and X registers - the A register should hold the first parameter and the X register should hold the second. All other parameters should be passed normally.

## Stylistic Conventions
The following is a list of conventions related to style. While these do not have a direct impact on what code does / should do, they are important to observe as they make the code easier to read and to work with. Some of these conventions may also apply to things other than code, such as data.

### Naming Things
* **For files**, the file name should be all lower-case. If the file name is composed of multiple words, then the words should be separated by underscores. For example, `name` and `name_with_many_words` are valid names, but `Name` and `name with many words` are not.
* **For procedures**, their names can be composed of multiple words. These words should be combined without any characters in the middle like underscores. The first character in the name (the first word if the name has multiple words) should be lower-case. If the name is composed of multiple words, then the words after the first word should start with an upper-case letter. For example, `name` and `nameWithManyWords` are valid names, but `Name` and `NameWithManyWords` are not.
* **For global memory registers** (if they are exposed in an include file), their names should use all lower-case letters (numbers are fine, too). If the name is composed of multiple words, then they should be separated with underscores. For example, `name` and `name2` and `name_with_many_words` are valid names, but `Name` and `NameWithManyWords` are not.
* **For local memory registers** (if it is declared in a source file but not exposed in an include file), their names should be composed with all lower-case letters (numbers are fine, too) and end with an underscore. If the name is composed of multiple words, then they should be separated with underscores. For example, `name_` and `name2` and `name_with_many_words_` are valid names, but `name` and `Name_` and `nameWithManyWords_` are not.
* **For labels** (like those used for branching, aliases, or marking data), their names can be composed of multiple words like procedures. However, the names for labels should start with a capital letter and, if the name is composed of multiple words, the words should be separated with underscores. For example, `Name` and `Name_With_Many_Words` are valid names, but `name` and `NameWithManyWords` are not.
* **For macros**, their names can be composed of multiple words like procedures and labels. However, the names for macros should use all upper-case letters (numbers are fine, too). If the name is composed of multiple words, then the words should be separated with underscores. For example, `NAME` and `NAME_WITH_MANY_WORDS` are valid names, but `Name` and `NAMEWITHMANYWORDS` are not.

### File Headers
All text files should begin with a file header. The file header should have the name of the project and a brief description of it, a copyright declaration with the year, and information about how the project is licensed.

An example file header for an assembly file is shown below:

```
; ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
; This file is a part of Venture Below, a game for the SNES.
; Copyright (C) 2022 Nicholas Lovdahl

; Venture Below is free software: you can redistribute it and/or modify it
; under the terms of the GNU General Public License as published by the Free
; Software Foundation, either version 3 of the License, or (at your option) any
; later version.

; Venture Below is distributed in the hope that it will be useful, but WITHOUT
; ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS
; FOR A PARTICULAR PURPOSE. See the GNU General Public License for more
; details.

; You should have received a copy of the GNU General Public License along with
; Venture Below. If not, see <https://www.gnu.org/licenses/>.
; ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
```

### Header Guards
All include files should have header guards. These header guards help to protect against multiple inclusions during compilation. The start of the header guard should be declared towards the start of the include file, just after the file header; the end of the header guard is at the end of the file. The name used for the header guard should be the name of the file in upper-case letters with `_INCLUDED_` appended to the end of it. The end of the header guard should have a comment on the same line - this comment should be the name used for the header guard.

An example of a header guard is shown below:

```
; file header here...

.ifndef FILE_NAME_INCLUDED_
FILE_NAME_INCLUDED_ = 1

; the contents of the include file here...

.endif ; FILE_NAME_INCLUDED_
```

### Ordering
The contents of files with or related to code should be ordered in a certain way. This order is as follows:

1. The file header.
2. The start of the header guard (if an include file).
3. The appropriate include file for a source file (if a source file).
4. Other include statements.
5. Code that is global (exposed in an include file).
6. Code that is local (not exposed in an include file).
7. Memory registers that are global (exposed in an include file).
8. Memory registers that are local.
9. The end of the header guard (if an include file).

### Comments
* Try to keep comments short and descriptive. Balance these requirements as best you can.
* Avoid making superfluous or obvious comments. For example, a comment explaining a single load instruction isn't very helpful and shouldn't be used. This involves some judgement; apply common-sense where possible. When in doubt, however, make a comment.
* Complicated or non-obvious procedures or macros should have comments explaining what they do. These comments should also detail what parameters are expected, what values (if any) are returned, and where these are expected to take place.
* Memory registers used to hold data (acting like variable, perhaps) should have a comment used to explain what they are used for. If the its purpose is obvious from just its name, however, no comments is needed.
* Procedures should have a header comment which explains what the procedure does, what its parameters are, if those parameters are inputs and / or outputs and their size, and what the procedure returns (if anything). An example of a header comment is shown below:

```
; ~~~~~~~~~~~~~~~~
; NAME: procedureName
; DESCRIPTION: A description of what the procedure is expected to do.
; PARAMETERS:
;     param1 (IO, word) - What this parameter is for.
;     param2 (I, byte) - What this parameter is for.
; RETURNS: Whatever the parameter returns.
; ~~~~~~~~~~~~~~~~
.proc procedureName
; Code and stuff...
.endproc
```

### Formatting
* Instructions should be written using all lower-case characters.
* Code should be indented using a tab character, not spaces.
* If there is a comment after an instruction, leave a single space between the instruction and the start of the comment.
* Try to limit the length of lines to 80 characters.