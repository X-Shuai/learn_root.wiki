# quartz

Quartz是⼀个任务调度框架。⽐如你遇到这样的问题

使用

```

public class HelloQuartz implements Job {
//执⾏
public void execute(JobExecutionContext context) throws JobExecutionException {
        JobDetail jobDetail=context.getJobDetail();
        //获取⼯作的名称
        String name = jobDetail.getKey().getName();//任务名
        String group = jobDetail.getKey().getGroup();//任务group
        String job=jobDetail.getJobDataMap().getString("data04");//任务中的数据
        System.out.println("job执⾏，job名："+name+" group:"+group+" data:"+job+new Date());
}
}

```
API

```

public static void main(String[] args) {
    try{
        //创建scheduler，调度器
        Scheduler scheduler = StdSchedulerFactory.getDefaultScheduler();
        //定义⼀个Trigger,触发条件类
        TriggerBuilder triggerBuilder = TriggerBuilder.newTrigger();
        triggerBuilder.withIdentity("trigger1", "group1") //定义name/group
        .startNow()//⼀旦加⼊scheduler，⽴即⽣效，即开始时间
        .withSchedule(SimpleScheduleBuilder.simpleSchedule()
        .withIntervalInSeconds(1) //每隔⼀秒执⾏⼀次
        .repeatForever()) //⼀直执⾏，直到结束时间
        //可以设置结束时间,如果不设置，则⼀直执⾏
        .endAt(new GregorianCalendar(2019,7,15,16,7,0).getTime());
        Trigger trigger =triggerBuilder.build();
        //定义⼀个JobDetail
        //定义Job类为HelloQuartz类，这是真正的执⾏逻辑所在
        JobDetail job = JobBuilder.newJob(HelloQuartz.class)
        .withIdentity("测试任务1","test") //定义name/group
        .usingJobData("data04","jobData_zhj") //定义属性，存储数据
        .build();
        //调度器 中加⼊ 任务和触发器
        scheduler.scheduleJob(job, trigger);
        //启动任务调度
        scheduler.start();
        }catch (Exception ex){
        ex.printStackTrace();
	}
}

# 名为：quartz.properties，放置在classpath下，如果没有此配置则按默认配置启动
# 指定调度器名称，⾮实现类
org.quartz.scheduler.instanceName = DefaultQuartzScheduler04
# 指定线程池实现类
org.quartz.threadPool.class = org.quartz.simpl.SimpleThreadPool
# 线程池线程数量
org.quartz.threadPool.threadCount = 10
# 优先级，默认5
org.quartz.threadPool.threadPriority = 5
# ⾮持久化job
org.quartz.jobStore.class = org.quartz.simpl.RAMJobStore

```

## 触发器
**Trigger**
```
SimpleScheduleBuilder.simpleSchedule().
        withIntervalInSeconds(10).//每隔10秒执⾏⼀次
        repeatForever().//永远执⾏
        build();
SimpleScheduleBuilder.simpleSchedule().
        withIntervalInMinutes(3).//每隔3分钟执⾏⼀次
        withRepeatCount(3).//执⾏3次
        build(); 
```
**CalendarIntervalTrigger**
```
DailyTimeIntervalScheduleBuilder.dailyTimeIntervalSchedule()
    .startingDailyAt(TimeOfDay.hourAndMinuteOfDay(9, 0)) //每天9：00开始
    .endingDailyAt(TimeOfDay.hourAndMinuteOfDay(18, 0)) //18：00 结束
    .onDaysOfTheWeek(MONDAY,TUESDAY,WEDNESDAY,THURSDAY,FRIDAY) //周⼀⾄周五执⾏
    .withIntervalInHours(1) //每间隔1⼩时执⾏⼀次
    .withRepeatCount(100) //最多重复100次（实际执⾏100+1次）
	.build();

DailyTimeIntervalScheduleBuilder.dailyTimeIntervalSchedule()
    .startingDailyAt(TimeOfDay.hourAndMinuteOfDay(10, 0)) //每天10：00开始
    .endingDailyAfterCount(10) //每天执⾏10次，这个⽅法实际上根据 startTimeOfDay+interval*count
    算出 endTimeOfDay
    .onDaysOfTheWeek(MONDAY,TUESDAY,WEDNESDAY,THURSDAY,FRIDAY) //周⼀⾄周五执⾏
    .withIntervalInHours(1) //每间隔1⼩时执⾏⼀次
	.build();
```
**CronTrigger**
```
CronScheduleBuilder.cronSchedule("0 0/2 10-12 * * ?") // 每天10:00-12:00，每隔2分钟执⾏⼀次
.build();

cronSchedule("0 30 9 ? * MON") // 每周⼀，9:30执⾏⼀次
.build();

CronScheduleBuilder.weeklyOnDayAndHourAndMinute(MONDAY,9, 30) //等同于 0 30 9 ? * MON
.build();
```
**Job并发**
```
@DisallowConcurrentExecution
public class DoNothingJob implements Job {
    public void execute(JobExecutionContext context) throws JobExecutionException {
    System.out.println("操作");
    }
}
注意，@DisallowConcurrentExecution是对JobDetail实例⽣效，也就是如果你定义两个JobDetail，引⽤同⼀个Job类，是可以并发执
⾏的
@DisallowConcurrentExecution //会不允许并发执⾏，（如果每1s触发⼀次，但每个job要执⾏3秒）
public class MyJob implements Job{
    @Override
    public void execute(JobExecutionContext context) throws JobExecutionException {
        try {
        Thread.sleep(3000);
        } catch (InterruptedException e) {
        e.printStackTrace();
        }
        System.out.println("任务调度：组："+group+",⼯作名："+name+" "+data+new Date());
        }
}

```
