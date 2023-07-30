# go-script
Scripts to shell execution write in go, using script.go adapter


**script.go** is a Go program that can run itself as a shell script, as well as help other Go scripts to run themselves.

To make your Go scripts work with this, use the following "shebang" headerat the top of your script:

```go
///bin/true && exec /usr/bin/env script.go "$0" "$@" && exit
// vim:set ft=go:
package main
...
```

The first line will cause your shell to run `script.go` passing the current filename and the rest of the command line arguments. The vim modeline comment may help your code editor to highlight the file as Go syntax.

Copied from: [kirsle/.dotfiles](https://github.com/kirsle/.dotfiles/)/home/bin/script.go
