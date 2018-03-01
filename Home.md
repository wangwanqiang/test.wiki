= asciidoc使用指导
== AsciiDoc简介
 * AsciiDoc是轻型的标识语言，通过解释工具（编译）可以将文本转换成html文件
 * Wiki： http://en.wikipedia.org/wiki/AsciiDoc
 
== 步骤
 . 安装UltraEdit
 . 安装Python，假定为D:\Python2.7\
 . 解压缩asciidoc到指定目录下,注意目录不能包含空格 ，假定为D:\soft\asciidoc-8.6.0\
 . UltraEdit选择菜单高级->工具配置,插入一个新菜单（假定名为AsciiDoc）,“命令行”为D:\Python2.7\python.exe D:\soft\asciidoc-8.6.0\asciidoc-8.6.0\asciidoc.py -n -a toc "%f"
 . “工具目录”为%p
== 注意事项
 . 保存格式必须是UTF-8(菜单：“文件->转换->ASCII 到UTF-8(unicode编辑) ”)
 
== AsciiDoc语法
- AsciiDoc官方用户指南： asciidoc_user_guide_2011Feb.pdf
- AsciiDoc简明指南: userguide_cn_lite.html
- AsciiDoc语法示例：AsciiDoc_cheatsheet.pdf
== 使用方法
 . 按AsciiDoc语法编码文本文件；
 . 执行“菜单->高级->AsciiDoc”命令（ *快捷键* ：Ctrl+Shift+0）；
 . 查看html文件，名字与txt文件相关，后缀为html
 
== 示例文件
* 本文本（当前目录下：“asciidoc安装&使用说明.txt”）
