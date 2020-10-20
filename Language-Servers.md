# Dart - Dart Analysis Server

The Dart and Flutter SDK ships with an analysis server with a `--lsp` flag. Install the [`vim-lsc-dart` plugin](https://github.com/natebosch/vim-lsc-dart) to configure this client automatically.

# C/C++

## Using cquery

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

You'll want to make sure that you correctly have the `--java-opt -Dmetals.client=vim-lsc` set correctly to `vim-lsc`. Then you can include the following in your `.vimrc`.

```viml
let g:lsc_server_commands = {
  \ 'scala': 'metals-vim'
  \ }
```

# JavaScript

## typescript-language-server

```sh
npm install -g typescript typescript-language-server
```
- vimrc
```viml
let g:lsc_server_commands = {
  \ 'javascript': 'typescript-language-server --stdio'
  \ }
```

## javascript-typescript-langserver

```sh
npm install -g javascript-typescript-langserver
```
- vimrc
```viml
let g:lsc_server_commands = {
  \ 'javascript': 'javascript-typescript-stdio'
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

# Golang - gopls

Set `$GOPATH` and ensure `$PATH` includes `$GOPATH/bin`

```sh
go get golang.org/x/tools/gopls@latest
```

Please use the official gopls settings found [here](https://github.com/golang/tools/blob/master/gopls/doc/vim.md)


# Vim

```sh
npm install -g vim-language-server
```

```viml
let g:lsc_server_commands = {
  \ 'vim' : {
  \   'name': 'vim-language-server',
  \   'command': 'vim-language-server --stdio',
  \      'message_hooks': {
  \          'initialize': {
  \              'initializationOptions': { 'vimruntime': $VIMRUNTIME, 'runtimepath': &rtp },
  \          },
  \      },
  \   },
  \}
```

# Other

If all you want is linting you can use [efm-languageserver](https://github.com/mattn/efm-langserver). efm-languageserver is a general purpose languageserver used like vim's `compiler plugins` and `errorformat` settings. For more information consult their documentation [here](https://github.com/mattn/efm-langserver)


Set `$GOPATH` and ensure `$PATH` includes `$GOPATH/bin`

```sh
go get github.com/mattn/efm-langserver
```

```viml
let g:lsc_server_commands = {
  \ 'mail' : {
  \   'name': 'efm-langserver',
  \   'command': 'efm-langserver -c=path/to/config.yaml',
  \   'suppress_stderr': v:true,
  \  },
  \}
```

# Bash/sh

```sh
npm install -g bash-language-server
```

- vimrc
```viml
let g:lsc_server_commands = {
  \ 'sh': 'bash-language-server start'
  \ }
```
