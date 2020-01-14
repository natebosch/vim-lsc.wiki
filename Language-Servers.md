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

You can find instructions on how to bootstrap Metals for `vim-lsc` [here on the Metals website](https://scalameta.org/metals/docs/editors/vim.html#using-an-alternative-lsp-client)

You'll want to make sure that you correctly have the `--java-opt -Dmetals.client=vim-lsc` set correctly to `vim-lsc`. Then you you can include the following in your `.vimrc`.

```viml
let g:lsc_server_commands = {
  \ 'scala': 'metals-vim'
  \ }
```

# JavaScript

```sh
npm install -g typescript typescript-language-server
```
- vimrc
```viml
let g:lsc_server_commands = {
  \ 'javascript': 'typescript-language-server --stdio'
  \ }
```

# PHP

```sh
npm install -g intelephense
```

- vimrc
```viml
let g:lsc_server_commands = {
  \ 'php': {
  \    'command': 'intelephense --stdio',
  \    'message_hooks': {
  \        'initialize': {
  \            'initializationOptions': {'storagePath': '/tmp/intelephense'},
  \        },
  \    },
  \  },
  \}
```

# HTML

```sh
npm install -g vscode-html-languageserver-bin
```

- vimrc
```viml
let g:lsc_server_commands = {
  \ 'html': 'html-languageserver --stdio'
  \ }
```

# CSS

```sh
npm install -g vscode-css-languageserver-bin
```

- vimrc
```viml
let g:lsc_server_commands = {
  \ 'css': 'css-languageserver --stdio'
  \ }
```