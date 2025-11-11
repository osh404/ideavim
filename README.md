下载配置到ideavim指定的目录
或者使用链接到指定目录：ln -s ~/.config/ideavim/.ideavimrc ~/.ideavimrc

action动作的使用：
1. 查找action动作名称的：
    方法1： :actionlist 或者 :actionlist [要找的动作] 
            执行动作：:action [找到的动作]
    方法2：使用idea自带的Action查找，help -> Find Action
    方法3： （1）启用 IdeaVim: Track Action Ids。
                * 打开idea的Actions，输入：Track Action Ids，选择IdeaVim Actions, 点                  击ON开关
            （2）用鼠标点击菜单执行您想要的注释动作。
            （3）获取正确的 Action ID。
    注意：以能在actionlist上找到的为准，有时候方法2和方法1找的名称不一样（坑--!）
2. 绑定到vim
   注意：大小写敏感，驼峰命名法。Action的名称要找对
    例如：nmap K <Action>(QuickJavaDoc)<CR>

