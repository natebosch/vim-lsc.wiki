# Dart - dart_language_server

Install with `pub global activate dart_language_server`. See https://github.com/natebosch/dart_language_server

```viml
let g:lsc_server_commands = {'dart': 'dart_language_server'}
```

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

