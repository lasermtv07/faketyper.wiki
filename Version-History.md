# Version history
## Format
Version number has two (or three) digits; the first one says if the version is beta or not (0 is beta, 1 not), the second is major version number (major 1,
2,3..) and the third is minor release number.
## Versions
### Beta 0.1
* Initial upload, basic functionality
<br/>**Link:** *[Download](https://github.com/lasermtv07/faketyper/releases/tag/beta)*
#### Beta 0.1.1
* Fixed a major bug (typer.py was struggling writing capital letters - changed function from *keyboard* library)
* Added `changelog` command
<br/>**Link:** *[Download](https://github.com/lasermtv07/faketyper/releases/tag/beta_new)*
### Beta 0.2
* Updated the CLI
* Added switches support
* Removed voluntary arguments' support
* Removed the `changelog` command, replacing it with `version /c`
<br/>**Link:** *[Download](https://github.com/lasermtv07/faketyper/releases/tag/beta_v0_2)*
### Beta 0.3
* Readded voluntary arguments
* Allowed linux-style switches writing
* Added aliases
* Added the `tip` command
* Migrated from *keyboard* to *pynput* library (linux compatibility issues)
* First stable linux build
<br/>**Link:** *[Download](https://github.com/lasermtv07/faketyper/releases/tag/beta_v0_3)*
#### Beta 0.3.1 (Current)
* Fixed bad `help`
* `tip` now gets called automatically when u use `version`
<br/>**Link:** *[Download](https://github.com/lasermtv07/faketyper/releases/tag/beta_v0_3_1)*