# Environment Errors
## `_pg import * Error` When Using `pgdb`

### Windows
Uninstall PostgreSQL, and reinstall it straight to the C drive `C:\PostgreSQL\<VER>`

Add the following to the system's environment variables
`C:\PostgreSQL\<VER>`
`C:\PostgreSQL\<VER>\bin`

These instructions were provided a la [this Stack Overflow comment](https://stackoverflow.com/a/28631274)

I didn't have to re-install Python, but some in the above thread said they had to. If you do, please let me know (@djseth-81)

### Linux
Install `postgresql-devel`

### macOS
¯\\\_(ツ)\_/¯