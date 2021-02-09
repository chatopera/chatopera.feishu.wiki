Help

## 帮助
### 命令

* 项目列表和项目地址
```
list projects
```

* 创建不同类型的 Issue
```
create [issue|bug|task|story] 项目 标题
```
使用 `bug`, `task`, `story` 时，自动关联标签；使用 `issue` 时，不添加标签。


* 关闭 Issue

```
close issue 项目 #序号
```

* 重新打开 Issue

```
reopen issue 项目 #序号
```

* 生成序列的随机

```
shuf value1 value2 [...]
```




### 示例
```
   list projects
   create issue cskefu 优化春松客服 ME 渠道管理创建表单
   create story cskefu 优化春松客服 ME 渠道管理创建表单
   create bug cskefu 优化春松客服 ME 渠道管理创建表单
   close issue cskefu #1120
   reopen issue cskefu #1120
   shuf 张三 李四 王五
```