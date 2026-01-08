# 出题-普法

## 生成动态附件
```shell
pip install -r requirements.txt
python main.py
```
在logs输出日志

## 文件结构说明
* logs是日志文件，记入生成出来的动态附件和密码
* output是生成动态附件

## WriteUp
用word打开docx文件，查找flag头

![word内容](./.png/1.png)

用7-ZIP打开，解压，发现flag2.zip

![解压](./.png/img2.png)

打开发现需要密码，用Advanced Archive Password Recovery经行爆破
，先猜测纯数字，长度1-8

![爆破](./.png/4.png)

打开，发现有字体重复，使用txt零宽高隐写解密`https://yuanfux.github.io/zero-width-web/`

![隐写](./.png/img.png)

连在一起就是flag
>NYSEC{Cybersecurity_Law_of_the_People's_Republic_of_China_01910d577fdbb2ba7e8ce7b902b86be5}