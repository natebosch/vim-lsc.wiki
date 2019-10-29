# Dart - Dart Analysis Server

The Dart and Flutter SDK ships with an analysis server with a `--lsp` flag. Install the [`vim-lsc-dart` plugin](https://github.com/natebosch/vim-lsc-dart) to configure this client automatically.

# C/C++ - using Clang
- bash setup
```bash
 git clone https://github.com/cquery-project/cquery.git --recursive
 cd cquery && mkdir build && cd build
 cmake .. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=~/.local \
          -DCMAKE_EXPORT_COMPILE_COMMANDS=YES
 make -j8 && make install
```
- vimrc
```viml
let g:lsc_server_commands = {
  \ 'c': 'cquery --init="{\"cacheDirectory\": \"/tmp/cquery_cache\"}"',
  \ 'cpp': 'cquery --init="{\"cacheDirectory\": \"/tmp/cquery_cache\"}"',
  \ }
```

# Python
- bash setup
```bash
pip install 'python-language-server[all]'
```
- vimrc
```viml
let g:lsc_server_commands = { 'python' : 'pyls'}
```

# Elixir - JakeBecker/ElixirLS

First, clone ElixirLS into a directory of your choosing:

`git clone https://github.com/JakeBecker/elixir-ls.git`

Then run:

```
mix compile; mix elixir_ls.release -o <output_directory>
```

Make sure `<output_directory>/language_server.sh` is executable.

Add the following to your `.bash_profile`:

- bash_profile
```
function elixir-language-server() {
  (<output_directory>/language_server.sh $*)
}
```
- vimrc
```viml
let g:lsc_server_commands = {
  \ 'elixir': 'elixir-language-server'
  \ }
```

# Scala

Scala metals provides install instructions [explicitly for vim-lsc](https://scalameta.org/metals/docs/editors/vim.html)