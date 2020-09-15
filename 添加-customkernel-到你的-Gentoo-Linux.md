首先在这个目录下创建一个源

`/etc/portage/repos.conf/customkernel.conf`

将下面的内容复制粘贴到 customkernel 中

`[customkernel]`

`location = /var/db/repos/customkernel`

`sync-type = git`

`sync-uri = https://github.com/HougeLangley/customkernel.git`