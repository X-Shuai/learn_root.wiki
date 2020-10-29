# Flowable

工作流是最近公司使用的一个工作流组件,之前学习active 也没学多少,现在重头来

编辑器:
```shell
docker run -p 8080:8080 flowable/all-in-one:6.5.0
// http://localhost:8080/flowable-modeler即可，默认的用户名是：admin，密码：test
```

## BPMN 2.0

活动:为每一个活动都有一个id,提供xml的表示符,*活动*之间通过**顺序流(sequence flow)**连接，在流程图中是一个有向箭头。在执行流程实例时，执行(execution)会从*启动事件*沿着*顺序流*流向下一个*活动*。

