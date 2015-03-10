*(Adapted from [Authentic Gameplay Modifications' Coding Guidelines](https://github.com/KoffeinFlummi/AGM/wiki/Coding-Guidelines))*

To make USEC's code nice and uniform, the following standards are to be applied to all USEC projects made for video game **Arma 3** by ***Bohemia Interactive***.  

---
### Indentation

2 spaces for indentation.

```c++
class Something: Or {
..class Other {
....foo = "bar";
..};
};
```

#### Reasoning

Tabs can be tricky sometimes, especially when it comes to sharing code with others. Additionally, a lot of people tend to forget they're using tabs when they're aligning things after the first character, which causes things to fall apart when viewing the code at different tab lengths. Only 2 spaces because class structures can get quite deep, and 4 spaces would cause the code to take the entirety of your monitor.

#### Setup

**Notepad++**  
Navigate to `Settings -> Preferences... -> Tab Settings` and change the settings accordingly.
```
Tab size: 2
[x] Replace by space
```
You may also use automatic TAB to Space function for formatting when the document has already been written using TABs, it will convert all leading TABs to Spaces as specified in the above settings.
`Edit -> Blank Operations -> TAB to Space`

---
### Newlines

Newlines at the end of files.

```c++
31: <some code>
32: };
33: <empty line>
```

#### Reasoning

Git merge doesn't function properly when merging an update on a file without newline at the end, as it will always replace the last line. Make sure there is a newline at the end of your files to prevent this and ensure good merges and nice commits.

---
### Braces

- Opening bracket on the same line as keyword
- Closing bracket in own line, same level of indentation as keyword

**Yes:**
```c++
class Something: Or {
  class Other {
    foo = "bar";
  };
};
```

**No:**
```c++
class Something : Or
{
  class Other
  {
    foo = "bar";
  };
};
```

**No:**
```c++
class Something : Or {
  class Other {
    foo = "bar";
    };
  };
```

When using `if`/`else`, it is encouraged to put `else` on the same line as the closing bracket to save space:

```c++
if (alive player) then {
  player setDamage 1;
} else {
  hint ":(";
};
```

In cases where you , e.g, have a lot of one-liner classes, you can use something like this to save space:

```c++
class One {foo = 1;};
class Two {foo = 2;};
class Three {foo = 3;};
```

#### Reasoning

Putting the opening bracket in it's own line wastes a lot of space, and keeping the closing bracket on the same level as the keyword makes it easier to recognize what exactly the bracket closes.

---
### Global Variables

Everything that might occur in a global context (be it variables or functions) should be prefixed with a tag (eg. `USEC_`) and, if necessary, the containing PBO (eg. `USEC_HelicopterEvents_xxx`).  
*This includes stringtable entries!*

Local variables should be "privatized" in most cases, to avoid unwanted namespace issues.

---
### Functions

Whenever possible, use BIS' function system instead of manually compiling script files. This makes it easier to debug things in-game.

All functions should include a comment at the top stating:

- Author
- Description
- Arguments with description and type
- Return Value

If you have a very specific function you need for something like recursion, it is fine to use a local function.

**Example:**  
`USEC_HelicopterEvents_fnc_setLock`
```
/*
 * Author: D.Andersen, Jonpas
 *
 * Locks or unlocks the helicopter.
 *
 * Arguments:
 * 0: Helicopter (Object)
 * 1: New Lock Status (String)
 *
 * Return Value:
 * None
 */
```
