[GoLand](https://www.jetbrains.com/go/download/#section=linux) is the preferred editor for the factomd codebase.

Please follow these instructions to run goimports on file save:

Enable gofmt:

Go to Settings | Tools | File Watchers.
Click the + button and select go fmt.
The default values are good.
In Advance Options select:
Auto-save edited files to trigger the watcher
Trigger the watcher on external changes
Click ok!
Config

You can do the same for [goimports](https://godoc.org/golang.org/x/tools/cmd/goimports) and [gometalinter.](https://godoc.org/github.com/alecthomas/gometalinter)

Core developers all run goimport as part of goland and so when you check in files and we checkout there are files that instantly so as modified because you did not gofmt and goimports prior to committing.