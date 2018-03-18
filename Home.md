```
set nocompatible              " be iMproved, required
filetype off                  " required

" set the runtime path to include Vundle and initialize
set rtp+=~/.vim/bundle/Vundle.vim
call vundle#begin()
" alternatively, pass a path where Vundle should install plugins
"call vundle#begin('~/some/path/here')

" let Vundle manage Vundle, required
Plugin 'gmarik/Vundle.vim'
Plugin 'flazz/vim-colorschemes'

" plugin on GitHub repo
Plugin 'tpope/vim-fugitive'

Plugin 'davidhalter/jedi'
Plugin 'scrooloose/syntastic'
let g:syntastic_ignore_files=['.*\.py$']

Plugin 'hdima/python-syntax'
let python_highlight_all=1

Plugin 'Valloric/YouCompleteMe'
let g:ycm_global_ycm_extra_conf=
            \'~/.vim/bundle/YouCompleteMe/third_party/ycmd/cpp/ycm/.ycm_extra_conf.py'

Plugin 'octol/vim-cpp-enhanced-highlight'

Plugin 'Shougo/vimproc'
Plugin 'Shougo/unite.vim'

Plugin 'vim-scripts/taglist.vim'
let Tlist_Ctags_Cmd='/usr/bin/ctags'
let Tlist_Auto_Open=1
let Tlist_Show_One_File=1
let Tlist_Exit_OnlyWindow=1
let Tlist_Use_Right_Window=1
map <silent> <F8> :TlistToggle<CR>

Plugin 'vim-scripts/c.vim'
Plugin 'vim-scripts/php.vim'
Plugin 'vim-scripts/AutoComplPop'

" VCS[Info|Diff|Status|Update|*]
Plugin 'vim-scripts/vcscommand.vim'

Plugin 'powerline/fonts'
Plugin 'vim-airline'
set t_Co=256
set laststatus=2
let g:airline_powerline_fonts=1
let g:airline_theme='molokai'

" All of your Plugins must be added before the following line
call vundle#end()            " required
filetype plugin indent on    " required
" To ignore plugin indent changes, instead use:
"filetype plugin on
"
" Brief help
" :PluginList       - lists configured plugins
" :PluginInstall    - installs plugins; append `!` to update or just :PluginUpdate
" :PluginSearch foo - searches for foo; append `!` to refresh local cache
" :PluginClean      - confirms removal of unused plugins; append `!` to auto-approve removal
"
" see :h vundle for more details or wiki for FAQ
" Put your non-Plugin stuff after this line

syntax on
set nu

set expandtab
set tabstop=4
set softtabstop=4
set shiftwidth=4
set backspace=2

if has("autocmd")
    filetype plugin indent on
    au BufReadPost * if line("'\"") > 1 && line("'\"") <= line("$") | exe "normal! g`\"" | endif
    au FileType python set omnifunc=pythoncomplete#Complete
endif " has("autocmd")

set autoindent
set smartindent
set cindent
set cino=g0

set hlsearch

if exists('+colorcolumn')
    set colorcolumn=100
endif

let &termencoding=&encoding
set fileencodings=utf-8,gbk,utf-16,big5
```