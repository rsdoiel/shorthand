
# Action Items

## Bugs

## Next

## Someday maybe

## Think about ideas

+ [ ] Adding S-expression support
+ [ ] Adding multi line assigments to a label
+ [ ] Defining based on prefix/suffixes matching and allow space inside the label text.

## Completed

+ [x] Need to switch notation from infix to prefix for assignment ops
+ [x] Added EvalSymbol which lets you construct your own Symbol and send it to the VM (like Eval without the parse step)
+ [x] need an EvalString function that takes a function table, symbol table and input string and either writes a string to stdout, make a new assignment or emits an error message with line number
+ [x] need a RegisterOp function that takes a string and a function and stores the result in a function table
+ [x] make a decision about labels being immutable or not.
    + pros is it simplifies handling significantly, also makes playback easier (makes things functional)
    + cons if you're typing in the repl you're going to want to replace a label's content periodically as you explore and make mistakes
+ [x] add line number ranges when including include files.


## Modernization (2026-11-16)

To match the workspace standard (knowledge and opml are the models; Go 1.27.3 across repositories). Do one repository at a time; run the tests and `make -n release` after each step.

- [x] Go 1.27.3: change `go 1.26.4` in go.mod, the `Go >=` lines in codemeta.json, README.md and INSTALL.md; run `go mod tidy`, `go vet ./...` and the tests.
- [x] Makefile: add `check-go-version` (go.mod, codemeta.json and the Go in use agree); `check-release` calls it.
- [x] Drop the armv7l target and 32-bit Pi wording (dropped 2026-10-27).
- [ ] release.ps1: take knowledge's (existing-draft check, checksums).
