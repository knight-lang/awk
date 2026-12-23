# awk
[Knight 3.2.0](https://github.com/knight-lang/knight-lang) in AWK!

## Usage
Unfortunately `knight.awk` can't be run directly, as awk parses command-line flags (and knight expects `-e` and `-f`). So, the wrapper `knight` is supplied:

```sh
knight -e 'OUTPUT "Hello, world!"'
```

## MacOS Segfault
There's unfortunately a bug in MacOS's AWK which causes segfaults occasionally with `PROMPT`. If you use [gawk](https://www.gnu.org/software/gawk/) there won't be an issue.

