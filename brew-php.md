#mac下安装php#
* brew tap homebrew/versions
* brew tap homebrew/homebrew-php
* brew tap homebrew/php
* 使用brew安装php
* brew options php
* brew install php55 （如果遇到 多标签错误请使用 brew untap josegonzalez/homebrew-php）
* 由于是重装php，之前系统预装的php还没卸载，因此在终端调用php时，还是以之前系统的php版本做解析，所以这里需要修改path，指定 php 的解析路径。在~/.bashrc（没有则创建）最后加入一行 export PATH="$(brew --prefix php55)/bin:$PATH"