# .rubocop.yml

Normalmente, pra highlight e execução de linters usamos o [Syntastic](https://github.com/vim-syntastic/syntastic). Ele já possui uma syntaxe dentro dos seus `syntax_checkers`.

Pra instalação do plugin veja mais aqui na seção [Installation](https://github.com/vim-syntastic/syntastic#installation).

# .eslintrc

Pra que o eslint se comunique com o [Syntastic](https://github.com/vim-syntastic/syntastic) dentro do Vim, é preciso instalar a config do eslint do GetNinjas, e as instruções [estão aqui](https://github.com/getninjas/eslint-config-getninjas).

Dentro do `.vimrc`, se você trabalha com o `jshint` também, precisa mudar a configuração do `syntastic_checker` pro JavaScript, pra poder contemplar os dois linters, da seguinte forma:

```Vim
autocmd FileType javascript let b:syntastic_checkers = findfile('.eslintrc', '.;') != '' ? ['eslint'] : ['jshint']
```

Feito isso, basta utilizar o editor, e as mensagens de erro irão aparecer com um signal em cada linha ou na loc list.

Caso os erros não estejam sendo enviados para os signals do Vim, vale checar [esse blog post](https://medium.com/@hpux/vim-and-eslint-16fa08cc580f) pra entender os possíveis problemas.

Se você não quer instalar globalmente o eslint e suas dependências, existe um outro plugin que faz o uso das dependências locais do eslint: https://github.com/mtscout6/syntastic-local-eslint.vim.

Exemplo de como as mensagens de erro são visualizadas:

![](https://s3.amazonaws.com/gn-github-files/vim-syntastic-eslint-01.png)
![](https://s3.amazonaws.com/gn-github-files/vim-syntastic-eslint-02.png)