**我知道WIKI不存这玩意，但我懒得放Issues那边了**

1. Discord删除后群文件撤回
   - NapNeko/LLOneBot: del_geoup_file
   - Lagrange: delete_group_file
2. 对LLOneBot进行适配
   - 具体为: 因为数据库搜索不到id导致的系列问题 (我也不知道为什么)
3. NapNeko制作了get_file接口，到时候补上
4. 针对discord表情有的时候会直接变成链接的问题
   - 执行在CreateMessagesEvent的图片在UpdateMessagesEvent才会真正获取直链
5. 针对Discord重新编辑消息的时候撤回并重新发送修改的消息