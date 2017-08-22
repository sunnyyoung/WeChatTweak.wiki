## Download

There are two way to download this project：

1. Run command `git clone https://github.com/Sunnyyoung/WeChatTweak-macOS.git`：
    ![clone](https://i.loli.net/2017/09/02/59aa8db0704c9.png)
2. Download project `zip` file directly：
    ![download](https://i.loli.net/2017/09/02/59aa8dfce344b.png)

## Install

1. Using command `cd` to jump to the project's directory：
    ![cd](https://i.loli.net/2017/09/02/59aa92f2d70e7.png)
2. Run command `sudo make install`：
    ![install](https://i.loli.net/2017/09/02/59aa92f2e33c8.png)

Result `Install successfully!` which means install successfully！

## Uninstall

The same as the steps of installation，just replace `sudo make install` with `sudo make uninstall`.

## Chat history migration

The chat history migration is now deprecated, if you have migrated before, please run `cp -R ~/Library/Application\ Support/com.tencent.xinWeChat ~/Library/Containers/com.tencent.xinWeChat/Data/Library/Application\ Support/com.tencent.xinWeChat` to restore, and upgrade latest tweak.


