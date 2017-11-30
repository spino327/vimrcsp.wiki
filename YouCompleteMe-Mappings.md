# YouCompleteMe Mappings

## For C-based languages

* nnoremap `<C-c>g` :YcmCompleter GoTo`<CR>`
* nnoremap `<C-c>gd` :YcmCompleter GoToDeclaration`<CR>`
* nnoremap `<C-c>t` :YcmCompleter GetType`<CR>`
* nnoremap `<C-c>d` :YcmCompleter GetDoc`<CR>`
* nnoremap `<C-c>fi` :YcmCompleter FixIt`<CR>`
* nnoremap `<F5>` :YcmForceCompileAndDiagnostics`<CR>`

## For Eclim integration

create a new Eclipse project within your application by typing `:ProjectCreate <path-to-your-project> -n ruby (or -n java)` inside vim

* nnoremap `<C-c>i` :JavaImport`<CR>`
* nnoremap `<C-c>g` :JavaSearchContext`<CR>`
* nnoremap `<C-c>gd` :JavaSearch -x declarations`<CR>`
* nnoremap `<C-c>t` :JavaSearch -x declarations`<CR>`
* nnoremap `<C-c>fi` :JavaCorrect`<CR>`
* nnoremap `<C-c>d` :JavaDocSearch -x declarations`<CR>`
* nnoremap `<C-c>h` :JavaHierarchy`<CR>`
* nnoremap `<C-c>ch` :JavaCallHierarchy`<CR>`