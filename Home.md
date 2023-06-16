# WIKI da minha configuração do neovim!

### Instalação de LSPs

Para instalar o LSP da sua linguagem, você pode usar o comando:  
`:LspInstall <nome do LSP>`  

Se não sabe o nome do LSP para a sua linguagem, use o comando:  
`:LspInfo`  
Esse comando pode ser usado para ver os LSPs instalados no seu sistema.  

Inclusive, esse comando tem suporte a auto completação, então, usando a tecla TAB, deve aparecer opções de linguagens para ser instaladas.

**Exemplo:**  
`:LspInstall solargraph` OBS. Note que o nome do LSP, não condiz exatamente ao nome da Linguagem, faça uma pesquisa para saber qual você deve instalar.  

<hr>

### Instalação do TreeSitter para as linguagens

O TreeSitter deve instalar a sua versão para cada linguagem automaticamente assim que você abrir um arquivo.
Mas caso isso não funcione, use:  
`:TSInstall <linguagem>`  

<hr>

### Instalação de Plugins

Plugins personalizados pode ser instalados dentro da pasta `lua/custom/plugins`, onde você deve criar um novo arquivo com um nome qualquer com a extensão .lua, onde você pode usar a syntax do Lazy.nvim para fazer a instalação.

**Exemplo:**  

   ```lua
    1   │ return {  
    2   │ "windwp/nvim-autopairs",  
    3   │   -- Optional dependency  
    4   │   dependencies = { 'hrsh7th/nvim-cmp' },  
    5   │   config = function()  
    6   │     require("nvim-autopairs").setup {}  
    7   │       -- If you want to automatically add ( after selecting a function or method  
    8   │       local cmp_autopairs = require('nvim-autopairs.completion.cmp')  
    9   │       local cmp = require('cmp')  
  10   │        cmp.event:on(  
  11   │          'confirm_done',  
  12   │           cmp_autopairs.on_confirm_done()  
  13   │        )  
  14   │   end,  
  15   │ }
```  

