Welcome to the workwiki wiki!


***


Shell

1. 删除文件中“名称”只出现一次的行
* id name memo
* 1 char_def abc
* **2 string_def abc**
* 3 int_def abc
* 4 float_def abc
* **5 string_def abc**
* **f1 hehe string_def**
* **f2 hehe string_def**

`cat atp_md.xml| grep _def|sed 's/.* "\(.*_def\)" .*/\1/' \  # 找出名称字段`

`|sort \ # 排序`

`| uniq -u \ # 查找只出现过一次的名称`

`|while read line ;do; sed -i .bak "/$line/d" file.txt ; done # 删除文件中名称只出现一次的行`

* **2 string_def abc**
* **5 string_def abc**
* **f1 hehe string_def**
* **f2 hehe string_def**
***
