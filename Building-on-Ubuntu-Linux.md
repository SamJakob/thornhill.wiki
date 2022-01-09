Before setting up your toolchain, you'll need to decide upon an installation prefix.  
If you're running as a privileged user, you can leave the prefix as the default for your platform.

If, however, you are not running as a privileged user - e.g., on a shared system - you should
install the toolchain in your home directory, **however if you do this, make sure you use `$HOME`
instead of `~` as some shells will not properly expand the prefix**.

Suggested prefixes:
- `/usr/local/gcc`
- `$HOME/gcc` (`mkdir -p $HOME/gcc`)

You may decide to set a variable for your prefix, so that you don't have to specify it in full
for each command:
```bash
# For example...
export PREFIX="$HOME/gcc"
# Then $PREFIX can be used for your prefix in each command.
```

## Building the build chain
Download or clone the latest version of [gnu-binutils](https://ftp.gnu.org/gnu/binutils/).
Note that we need to add `--enable-targets=all` to get EFI app support.
Run the following commands to configure and build gnu-binutils:
```bash
# Make sure to specify $PREFIX!!!!
./configure --enable-targets=all --target="x86_64-elf" --disable-nls --prefix="$PREFIX"
make
make install
```