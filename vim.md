### vim이란?
텍스트에디터의 한 종류이다.

### 설치
```
$ pacman -S vim
```

### 개인 설정
```
$ pacman -S git vim-molokai
$ vim ~/.vimrc
$ git clone https://github.com/VundleVim/Vundle.vim.git ~/.vim/bundle/Vundle.vim
```
[여기(.vimrc)](https://gist.github.com/Gakgu/5f73c30b8a2cccaeb5f7517f68fd8a76)에 있는 내용을 추가하고 저장한다.
##### 적용방법 1
vim 내에서 다음과 같은 명령을 입력한다
```
:PluginInstall
```
##### 적용방법 2
터미널에서 다음과 같은 명력을 입력한다.
```
$ vim +PluginInstall +qall
```

#### Vundle 윈도우에서 설치하기
```
> git clone https://github.com/VundleVim/Vundle.vim.git C:\Users\아이디\.vim\bundle\Vundle.vim
```

#### ETC
- vim-markdown-preview 적용 방법
```
sudo pacman -S npm curl xdg-utils nodejs
sudo npm -g install instant-markdown-d
```