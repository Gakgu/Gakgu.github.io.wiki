# 개요
텍스트에디터의 한 종류이다.


### 개인 설정

    $ pacman -S git vim-molokai
    $ vim ~/.vimrc
    $ git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim

[여기(.vimrc)](https://gist.github.com/Gakgu/5f73c30b8a2cccaeb5f7517f68fd8a76)에 있는 내용을 추가하고 저장한다.
# plugin
## 플러그인 찾기

    :PluginSearch plugin_name

## 플러그인 추가
1. ~/.vimrc에 다음과 같이 적는다.

        Plugin 'plugin_name'

2. 설치한다.

        :PluginInstall

        or

        $ vim +PluginInstall +qall


# Vundle 윈도우에서 설치하기

    $ git clone https://github.com/VundleVim/Vundle.vim.git C:\Users\아이디\.vim\bundle\Vundle.vim

## ETC
- vim-markdown-preview 적용 방법

        sudo pacman -S npm curl xdg-utils nodejs
        sudo npm -g install instant-markdown-d

