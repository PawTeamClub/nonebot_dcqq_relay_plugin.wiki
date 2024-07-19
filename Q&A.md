# Q1: 遇到"unable to verify the first certificate"报错 (通常是因为使用了类似于steamcommunity 302反代工具和NapCatQQ框架的下载文件强制使用可信证书导致)

1. 强制修改Onebot框架源码

2. 使用代理工具全局代理，不要使用反代工具

# Q2: 撤回无法使用

看[已知BUG列表第一条](https://github.com/PawTeamClub/nonebot_dcqq_relay_plugin/wiki/Bug%E5%88%97%E8%A1%A8-%E2%80%90-Bug-list#1-discord%E6%92%A4%E5%9B%9Eonebot%E6%B6%88%E6%81%AF%E5%BC%82%E5%B8%B8-lagrangeonebotlagrangecore%E7%9A%84bug)

# Q3: 为何不做多QQ群多频道转发

技术力不够 ~~因为懒~~

# Q4: 为什么图片资源都是通过下载后发送

对于QQ: 
- 因为NTQQ的图片url会有过期机制，好像一个号会有一个rkey，当rkey过期后你就不能下载图片，就很怪，旧版QQ不会有这个影响
- 除了下载以外我也不知道怎么办了

对于Discord:
- 第一是为了转格式，因为贴纸有四种类型，其中有APNG和JSON动画，需要进行额外处理
- 第二是解析嵌入式的url，因为discord用的Tenor图床，当发送之后自动转成嵌入式
- 第三是用户自己的url，理由同上
基本上来说就是适配Discord的图片发送所致

# Q5: 为什么用了插件后提示API请求过多

我不到啊，按照我们群为例子，有的时候不发送东西都会提示请求过多，我也不知道为什么

求大佬帮忙看看

# Q6: 有的时候传输信息不同步 (极少数情况顺序不对)

如果你是NapCatQQ或者LLOneBot用户: 

可以查看这篇issues: [[BUG] NapCat卡顿（线程？）造成收发消息延迟，导致bot端一直发送超时 #130](https://github.com/NapNeko/NapCatQQ/issues/130)

如果你是其他用户:

那我也不清楚怎么回事，在我为期一个星期的Lagrange.Core框架使用中没有出现这种情况

# Q7: (NapCatQQ) 提示rkey获取失败

**以Clash Verge为例子**

代理规则将`multimedia.nt.qq.com.cn`设置为直连(DIRECT)

规则类型请按照你的需求在"DOMAIN"和"DOMAIN-SUFFIX"中选择

再不行你把NapCatQQ的签名服务器也给改成直连了(
