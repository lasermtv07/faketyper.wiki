# Version history
## Format
Version number has two (or three) digits; the first one says if the version is beta or not (0 is beta, 1 not), the second is major version number (major 1,
2,3..) and the third is minor release number.
## Versions
### Beta 0.1
* Initial upload, basic functionality
#### Beta 0.1.1
* Fixed a major bug
* Added `changelog` command
### Beta 0.2
* Updated the CLI
* Added switches support
* Removed voluntary arguments' support
* Removed the `changelog` command, replacing it with `version /c`
### Beta 0.3
* Readded voluntary arguments
* Allowed linux-style switches writing
* Added aliases
* Added the `tip` command
* First stable linux build
#### Beta 0.3.1
* Fixed bad `help`
* `tip` now gets called automatically when u use `version`