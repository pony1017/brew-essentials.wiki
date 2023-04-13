# How to switch the Node version in your PATH on the macOS?

If you need to have a specific Node version first in your PATH, run:
```shell
echo 'export PATH="/usr/local/opt/node@{version_number}/bin:$PATH"' >> ~/.zshrc
```

For compilers to find a specific Node version, you may need to set:
```shell
export LDFLAGS="-L/usr/local/opt/node@{version_number}/lib"
export CPPFLAGS="-I/usr/local/opt/node@{version_number}/include"
```
