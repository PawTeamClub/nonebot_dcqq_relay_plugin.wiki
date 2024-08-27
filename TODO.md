**我知道WIKI不存这玩意，但我懒得放Issues那边了**

1. Discord删除后群文件撤回
   - 暂时不做，`del_group_file`在部分的Onebot适配器未实现
2. 对LLOneBot进行适配
   - 具体为: 因为数据库搜索不到id导致的系列问题 (我也不知道为什么)
3. 寻找除了`get_group_file_url`以外其他的转发群文件方法
4. 针对discord表情有的时候会直接变成链接的问题
   - 执行在CreateMessagesEvent的图片在UpdateMessagesEvent才会真正获取直链
5. 针对Discord重新编辑消息的时候撤回并重新发送修改的消息