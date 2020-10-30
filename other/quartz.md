# quartz

Quartz是⼀个任务调度框架。⽐如你遇到这样的问题

使用

```java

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

```java

public static void main(String[] args) {

        try {

            //调度器
            Scheduler defaultScheduler = StdSchedulerFactory.getDefaultScheduler();

            SimpleScheduleBuilder simpleScheduleBuilder = SimpleScheduleBuilder.simpleSchedule()
                    .withIntervalInSeconds(2).repeatForever();
            //触发器   名称 组   开始时间 结束时间  执行周期 执行规则
            TriggerBuilder<Trigger> triggerTriggerBuilder = TriggerBuilder.newTrigger();
            SimpleTrigger simpleTrigger = triggerTriggerBuilder
                    .withIdentity("name", "group")
                    .startNow()
                    //配置触发器类型
                    .withSchedule(simpleScheduleBuilder).build();

            //任务  名称 组  方法对应的的位置,需要的参数,
            JobDetail job = JobBuilder.newJob(MyJob.class)
                    .withIdentity("jobName", "JobDetail")
                    //参数
                    .usingJobData("data", "jobData")
                    .usingJobData("number",10)
                    .build();

            //注册 把任务和 触发绑定在一起
            defaultScheduler.scheduleJob(job,  simpleTrigger);

            //开始执行
            defaultScheduler.start();

            //结束

        } catch (Exception e) {
            e.printStackTrace();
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
```java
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
```java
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
```java
CronScheduleBuilder.cronSchedule("0 0/2 10-12 * * ?") // 每天10:00-12:00，每隔2分钟执⾏⼀次
.build();

cronSchedule("0 30 9 ? * MON") // 每周⼀，9:30执⾏⼀次
.build();

CronScheduleBuilder.weeklyOnDayAndHourAndMinute(MONDAY,9, 30) //等同于 0 30 9 ? * MON
.build();
```
**Job并发**
```java
@DisallowConcurrentExecution
public class DoNothingJob implements Job {
    public void execute(JobExecutionContext context) throws JobExecutionException {
    System.out.println("操作");
    }
}
//注意，@DisallowConcurrentExecution是对JobDetail实例⽣效，也就是如果你定义两个JobDetail，引⽤同⼀个Job类，是可以并发执⾏的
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
## quartz与spring boot的整合

基础对象
```java 
public class JobInfo implements Serializable {
    private static final long serialVersionUID = 8026140551673459050L;
    private int id;
    private String jobName;
    private String jobGroup;
    private String jobClassName;
    private String triggerName;
    private String triggerGroup;
    private String cronExpression;
    private String description;
    private String preFireTime;
    private String nextFireTime;
    private String state;
}

//自定义job
public class MyJob extends QuartzJobBean {

    @Override
    protected void executeInternal(JobExecutionContext jobExecutionContext) throws JobExecutionException {
        SimpleDateFormat sdf=new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        System.out.println("任务执行----" + sdf.format(new Date()));
    }
}
```
**配置**
```yaml
spring:
  datasource:
    driver-class-name: com.mysql.jdbc.Driver
    url: jdbc:mysql://localhost:3306/quartz?useUnicode=true&characterEncoding=utf-8&useSSL=false
    username: root
    password: root
    type: com.alibaba.druid.pool.DruidDataSource
  quartz:
    #相关属性配置
    properties:
      org:
        quartz:
          scheduler:
            instanceName: clusteredScheduler
            instanceId: AUTO
          jobStore:
            class: org.quartz.impl.jdbcjobstore.JobStoreTX
            driverDelegateClass: org.quartz.impl.jdbcjobstore.StdJDBCDelegate
            tablePrefix: QRTZ_
            isClustered: true
            clusterCheckinInterval: 10000
            useProperties: false
          threadPool:
            class: org.quartz.simpl.SimpleThreadPool
            threadCount: 10
            threadPriority: 5
            threadsInheritContextClassLoaderOfInitializingThread: true
    #数据库方式
    job-store-type: jdbc
```
数据库
略,查看文

**service**
```java
package com.xs.service;

import com.xs.entity.JobInfo;
import org.quartz.JobKey;

import java.util.List;

/**
 * @program: learn_root
 * @description:
 * @author: xs-shuai.com
 * @create: 2020-10-30 15:27
 **/
public interface IJobService {
    /**查询所有任务
     * 
     * @return
     */
      List<JobInfo> getAllJobs();

    /**恢复任务
     * 
     * @param jobName
     * @param jobGroup
     * @return
     */
      boolean resumeJob(String jobName,String jobGroup);

    /**停止任务
     * 
     * @param jobName
     * @param jobGroup
     * @return
     */
      boolean pauseJob(String jobName,String jobGroup);

    /**修改任务执行周期表达式
     * 
     * @param jobName
     * @param jobGroup
     * @param cronExpression
     * @return
     */
      boolean reScheduleJob(String jobName,String jobGroup,String cronExpression);
    /**删除任务
     */
      boolean deleteJob(String jobName,String jobGroup);

    /**新增任务
     * 
     * @param jobInfo
     * @return
     */
      int addJob(JobInfo jobInfo);

    /**判断任务是否存在
     * 
     * @param jobKey
     * @return
     */
      int isJobExist(JobKey jobKey);

}

/*****************************实现**********************/
package com.xs.service.impl;

import com.xs.entity.JobInfo;
import com.xs.service.IJobService;
import lombok.extern.slf4j.Slf4j;
import org.quartz.*;
import org.quartz.impl.matchers.GroupMatcher;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.scheduling.quartz.QuartzJobBean;
import org.springframework.stereotype.Service;
import org.springframework.util.StringUtils;

import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

/**
 * @program: learn_root
 * @description:
 * @author: xs-shuai.com
 * @create: 2020-10-30 15:29
 **/
@Service
@Slf4j
public class JobServiceImp implements IJobService {
    @Autowired
    private Scheduler scheduler;


    private SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");

    @Override
    public int isJobExist(JobKey jobKey) {
        int result = 1;
        try {
            JobDetail jobDetail = scheduler.getJobDetail(jobKey);
            List<? extends Trigger> triggers = scheduler.getTriggersOfJob(jobKey);
            if (jobDetail != null && triggers.size() > 0) {
                result = 1;
            } else if (jobDetail != null && triggers.size() == 0) {
                result = 0;
            } else {
                result = -1;
            }
        } catch (SchedulerException e) {
            result = -1;
            log.info("任务不存在！");
        }
        return result;
    }

    @Override
    public List<JobInfo> getAllJobs() {
        List<JobInfo> jobInfos = new ArrayList<JobInfo>();
        try {
            List<String> groups = scheduler.getJobGroupNames();
            int i = 0;
            for(String group :groups) {
                GroupMatcher<JobKey> groupMatcher = GroupMatcher.groupEquals(group);
                Set<JobKey> jobKeys = scheduler.getJobKeys(groupMatcher);
                for(JobKey jobKey:jobKeys) {
                    JobInfo jobInfo = new JobInfo();
                    JobDetail jobDetail = scheduler.getJobDetail(jobKey);
                    jobInfo.setJobName(jobKey.getName());
                    jobInfo.setJobGroup(jobKey.getGroup());
                    jobInfo.setJobClassName(jobDetail.getJobClass().getName());
                    Trigger jobTrigger = scheduler.getTrigger(TriggerKey.triggerKey(jobKey.getName(),jobKey.getGroup()));
                    if (jobTrigger != null) {
                        Trigger.TriggerState tState = scheduler.getTriggerState(TriggerKey.triggerKey(jobKey.getName(),jobKey.getGroup()));
                        jobInfo.setTriggerName(jobKey.getName());
                        jobInfo.setTriggerGroup(jobKey.getGroup());
                        try {
                            CronTrigger cronTrigger = (CronTrigger)jobTrigger;
                            jobInfo.setCronExpression(cronTrigger.getCronExpression());
                        }catch (Exception e) {
                            log.info("不是CronTrigger");
                        }
                        if (jobTrigger.getNextFireTime() != null) {
                            jobInfo.setNextFireTime(new SimpleDateFormat("yyyy-MM-dd HH:mm:ss").format(jobTrigger.getNextFireTime()));
                        }
                        jobInfo.setDescription(jobDetail.getDescription());
                        jobInfo.setState(tState.name());
                        jobInfo.setId(i);
                        jobInfos.add(jobInfo);
                        i += 1;
                    } else {
                        jobInfo.setState("OVER");
                        jobInfo.setId(i);
                        jobInfos.add(jobInfo);
                        i += 1;
                    }
                }
            }
        } catch (SchedulerException e) {
            log.error(e.getMessage());
        }
        return jobInfos;
    }

    @Override
    public boolean resumeJob(String jobName, String jobGroup) {
        boolean result = true;
        try {
            scheduler.resumeJob(JobKey.jobKey(jobName,jobGroup));
        } catch (SchedulerException e) {
            result = false;
            log.error(e.getMessage());
        }
        return result;
    }

    @Override
    public boolean pauseJob(String jobName, String jobGroup) {
        boolean result = true;
        try {
            scheduler.pauseJob(JobKey.jobKey(jobName,jobGroup));
        } catch (SchedulerException e) {
            result = false;
            log.error(e.getMessage());
        }
        return result;
    }

    @Override
    public boolean reScheduleJob(String jobName, String jobGroup, String cronExpression) {
        //判断当前状态
        boolean result = true;
        try {
            Trigger.TriggerState triggerState = scheduler.getTriggerState(TriggerKey.triggerKey(jobName,jobGroup));
            CronTrigger cronTriggerOld = (CronTrigger)scheduler.getTrigger(TriggerKey.triggerKey(jobName,jobGroup));
            if (!cronTriggerOld.getCronExpression().equals(cronExpression)){
                CronTrigger cronTriggerNew = TriggerBuilder.newTrigger().withIdentity(jobName,jobGroup)
                        .withSchedule(CronScheduleBuilder.cronSchedule(cronExpression))
                        .build();
                scheduler.rescheduleJob(TriggerKey.triggerKey(jobName,jobGroup),cronTriggerNew);
                if (triggerState.name().equals("PAUSED")) {
                    this.pauseJob(jobName,jobGroup);
                }
            }

        } catch (SchedulerException e) {
            result = false;
            log.error(e.getMessage());
        }
        return result;
    }

    @Override
    public boolean deleteJob(String jobName, String jobGroup) {
        boolean result = true;
        try {
            List<? extends Trigger> triggers = scheduler.getTriggersOfJob(JobKey.jobKey(jobName,jobGroup));
            if (triggers.size() > 0) {
                if (!"PAUSED".equals(scheduler.getTriggerState(TriggerKey.triggerKey(jobName,jobGroup)).name())) {
                    scheduler.pauseTrigger(TriggerKey.triggerKey(jobName,jobGroup));
                }
                scheduler.unscheduleJob(TriggerKey.triggerKey(jobName,jobGroup));
            }
            scheduler.deleteJob(JobKey.jobKey(jobName,jobGroup));
        } catch (SchedulerException e) {
            result = false;
            log.error(e.getMessage());
        }
        return result;
    }
    @Override
    public int addJob(JobInfo jobInfo) {
        int result = 0;
        int isJobExist = this.isJobExist(JobKey.jobKey(jobInfo.getJobName(),jobInfo.getJobGroup()));
        if (isJobExist == 1) {
            result = -1;
            log.info("任务已经存在！");
        } else {
            try {
                JobDetail jobDetail = null;
                if (isJobExist == 0) {
                    jobDetail = scheduler.getJobDetail(JobKey.jobKey(jobInfo.getJobName(),jobInfo.getJobGroup()));
                }else if (isJobExist == -1) {
                    jobDetail = JobBuilder.newJob(
                            (Class<? extends QuartzJobBean>)Class.forName(jobInfo.getJobClassName()))
                            .withIdentity(jobInfo.getJobName(),jobInfo.getJobGroup())
                            .withDescription(jobInfo.getDescription())
                            .storeDurably().build();
                }
                //如果jobInfo的cron表达式为空，则创建常规任务，反之创建周期任务
                if (!StringUtils.isEmpty(jobInfo.getCronExpression())) {
                    CronTrigger cronTrigger = TriggerBuilder.newTrigger()
                            .withIdentity(jobInfo.getTriggerName(),jobInfo.getTriggerGroup())
                            .withSchedule(CronScheduleBuilder.cronSchedule(jobInfo.getCronExpression()))
                            .build();
                    scheduler.scheduleJob(jobDetail,cronTrigger);
                } else {
                    Trigger trigger = TriggerBuilder.newTrigger()
                            .withIdentity(jobInfo.getJobName(),jobInfo.getJobGroup())
                            .startAt(sdf.parse(jobInfo.getNextFireTime()))
                            .withSchedule(SimpleScheduleBuilder.simpleSchedule().
                                    withRepeatCount(0))
                            .build();
                    scheduler.scheduleJob(jobDetail,trigger);
                }

            }catch (ClassNotFoundException e) {
                result = 1;
                log.error("任务对应的Class类不存在");
            } catch (SchedulerException e) {
                result = 2;
                log.error("任务调度失败");
            } catch (ParseException e) {
                result = 3;
                log.error("时间转换出错");
            }
        }
        return result;
    }
}

```
**接口**
```java

package com.xs.controller;

import com.xs.bean.R;
import com.xs.entity.JobInfo;
import com.xs.service.IJobService;
import lombok.extern.slf4j.Slf4j;
import org.apache.catalina.connector.Response;
import org.quartz.CronExpression;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.*;

import java.util.List;

/**
 * @program: learn_root
 * @description:
 * @author: xs-shuai.com
 * @create: 2020-10-30 15:35
 **/
@Controller
@RequestMapping(value = "/task")
@Slf4j
public class JobController {

    @Autowired
    private IJobService jobService;

    @GetMapping(value = "/ok")
    @ResponseBody
    public String sendok() {
        return "ok";
    }

    /***
     * 添加
     * @param jobInfo
     * @return
     */
    @PostMapping(value = "/add")
    @ResponseBody
    public R addJob(@RequestBody JobInfo jobInfo) {
        R response = null;
        switch (jobService.addJob(jobInfo)) {
            case -1:
                response = R.buildFail("任务已存在！");
                break;
            case 0:
                response = R.buildOk("success");
                break;
            case 1:
                response = R.buildFail("没有该任务对应的 Java Class 类！");
                break;
            case 2:
                response = R.buildFail("添加任务失败！");
                break;
            case 3:
                response = R.buildFail("时间格式错误！");
                break;
            default:
                response = R.buildFail("其他错误");
                break;
        }
        return response;
    }

    /***
     * 查看所有任务
     * @return
     */
    @GetMapping(value = "/jobs")
    @ResponseBody
    public R getAllJobs() {
        List<JobInfo> jobInfos = jobService.getAllJobs();
        return jobInfos.size() > 0 ?
                R.buildOkData(jobInfos, "success")
                : R.buildFail("errror！");
    }

    /**
     * 停止任务
     * @param name
     * @param group
     * @return
     */
    @PostMapping(value = "/pause")
    @ResponseBody
    public R pauseJob(String name, String group) {
        return jobService.pauseJob(name, group) ?
                R.buildOk("success")
                : R.buildFail("errror！");
    }

    /***
     * 恢复任务
     * @param name
     * @param group
     * @return
     */
    @PostMapping(value = "/resume")
    @ResponseBody
    public R resumeJob(String name, String group) {
        return jobService.resumeJob(name, group) ? R.buildOk("success")
                : R.buildFail("errror！");
    }

    /***
     * 修改任务执行周期表达式
     * @param name
     * @param group
     * @param cron
     * @return
     */
    @PostMapping(value = "/reschedule")
    @ResponseBody
    public R reScheduleJob(String name, String group, String cron) {
        return jobService.reScheduleJob(name, group, cron) ? R.buildOk("success")
                : R.buildFail("errror！");
    }

    /**
     * 删除任务
     * @param name
     * @param group
     * @return
     */
    @PostMapping(value = "/delete")
    @ResponseBody
    public R deleteJob(String name, String group) {
        return jobService.deleteJob(name, group) ? R.buildOk("success")
                : R.buildFail("cron表达式格式错误！");
    }

    /**校验是否是合法cron表达式
     *
     * @param cron
     * @return
     */
    @PostMapping(value = "/cron-check")
    @ResponseBody
    public R checkCron(String cron) {
        boolean valide = false;
        try {
            valide = CronExpression.isValidExpression(cron);
        } catch (Exception e) {
            log.error(e.getMessage());
        }
        return valide ? R.buildOk("success")
                : R.buildFail("cron表达式格式错误！");
    }
}
```



