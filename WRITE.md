The `WRITE` command lets you create and edit files.

> [!WARNING]
> This command is deprecated. Use [[CREATE]] and [[EDIT]] instead.
> Since version 1.5.6.2 command parameters are seperated by spaces. That means it isn‘t possible to write more than one word using `WRITE`.

Usage:
`WRITE A filename text` or `WRITE W filename text`

The `A` options adds `text` to `filename`. The `W` option overrides existing content.
If a file is specified which doesn‘t exist, the `WRITE` command will create it.