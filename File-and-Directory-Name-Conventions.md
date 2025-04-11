On this page you find a list of conventions that the files and directories in the Naproche repository are expected to follow.
In particular, these conventions guarantee that the file and directory names in the Naproche repository are both POSIX and Microsoft Windows compatible.


# Preliminary Definitions

In the following we assume that strings consist only of ASCII characters.

We say that two strings *s* and *t* are **equal modulo case-insensitivity** if we can obtain *t* by replacing zero or more letters in *s* with their upper- or lower-case counterparts.
If *s* and *t* are equal modulo case-insensitivity, we call *s* and *t* **case-insensitive equivalents** of each other.


# Conventions

* No two files/directories whose names are equal modulo case-insensitivity must occur in the same directory (including the root directory of the Naproche repository):

* A file/directory name may only consist of the following ASCII characters:
  
  - Lower-case letters (`a` - `z`)
  - Upper-case letters (`A` - `Z`)
  - Digits (`0` - `9`)
  - Period (`.`)
  - Underscore (`_`)
  - Hyphen (`-`)

* A file/directory name must not be any of the following strings or their case-insensitive equivalents:

  - `CON`
  - `PRN`
  - `AUX`
  - `COM0`, `COM1`, `COM2`, `COM3`, `COM4`, `COM5`, `COM6`, `COM7`, `COM8`, `COM9`
  - `LPT0`, `LPT1`, `LPT2`, `LPT3`, `LPT4`, `LPT5`, `LPT6`, `LPT7`, `LPT8`, `LPT9`

  Moreover, a file/directory name must not be of the form `<reserved string>.<arbitrary string>`, where `<reserved string>` is any of the above strings (or their case-insensitive equivalents) and `<arbitrary string>` is an arbitrary string.

* A file/directory name must not be the empty string.

* A file/directory must not be named `.` or `..`.

* A file/directory name must not end with the character `.`.

* A file/directory name must not start with the character `-`.


# Further Reading

* File, path and namespace conventions on Microsoft Windows:
  <https://learn.microsoft.com/en-us/windows/win32/fileio/naming-a-file>

* Common problems with unrestricted file names on Unix/Linus/POSIX systems:
  <https://dwheeler.com/essays/fixing-unix-linux-filenames.html>
