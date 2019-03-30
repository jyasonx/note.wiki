
### 搜狗输入法安装

#### 安装fcitx

```shell
sudo apt install fcitx fcitx-table
```
#### 切换输入法到fcitx

打开Input Method应用,选择'OK', 'Yes', 'fcitx', 'OK'

#### 卸载ibus

```shell
sudo apt autoremove ibus*
```

#### 安装搜狗输入法

下载搜狗输入法linux版,并双击deb下载文件,点击install

重启系统

#### 添加搜狗输入法

打开Fcitx Config Tool,取消'Only Show Current Language'复选框,搜索'Sogou Pinyin',并添加到列表里.

> 这里可选择列表中输入法,点击最下方列表中最右侧的按钮,可打开'Default Keyboard layout' 选项框,选择'Default',点击'OK',这样可选择打开应用后默认的输入法

重启系统

完成