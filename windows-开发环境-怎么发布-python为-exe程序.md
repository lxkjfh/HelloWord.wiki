Welcome to the HelloWord wiki!
1，安装 python ，成功 后 可 在 cmd命令行 通过 python --version 查看 
2. 安装 python 的 pip包 ，pyinstaller ，如果联网 直接 命令行 下 pip install pyinstaller,
   或者 不联网情况你能弄到 pyinstaller的安装发布包,.tar.gz结尾的文件,首先 cmd命令行进到该发布包的目录，
   然后 pip install  ***.tar.gz  即可完成非在线 安装。安装后可 pyinstaller --version 即可 
3. pip install pywin32,一般安装过的会提示已经安装。有的安装python时候已经装过了。

至此，准备 工作已经完毕。写一个 hello.py，里面只做一个print('hello')，保存到pyinstaller的文件夹下面 
cmd 到pyinstaller文件夹下，执行命令 python pyinstaller.py -F hello.py 
等待一会儿 你就会发现目录下多个 hello文件夹，打开文件夹下的dist文件夹 ，即可 发现hello.exe
,好了 到此 程序已经成功发布。