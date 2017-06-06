# Dotfiles

## Emacs

_Configurações foram testadas usando Spacemacs, podem ser bem diferentes com Emacs padrão._

Assumindo que esse repositório foi clonado em **GN_DOTFILES_DIR**

### .rubocop.yml

Configurar Flycheck para usar o _.rubocop.yml_ global:

`M-x -> customize-group -> flycheck-config-files`

e apontar a variável _Flycheck Rubocoprc_ para **GN_DOTFILES_DIR/.rubocop.yml**