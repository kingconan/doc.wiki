#基本概念
##Jenkins

> Jenkins是一个用Java编写的开源的持续集成工具。在与Oracle发生争执后，项目从Hudson项目复刻。

> Jenkins提供了软件开发的持续集成服务。它运行在Servlet容器中（例如Apache Tomcat）。它支持软件配置管理（SCM）工具（包括AccuRev SCM、CVS、Subversion、Git、Perforce、Clearcase和和RTC），可以执行基于Apache Ant和Apache Maven的项目，以及任意的Shell脚本和 Windows批处理命令。Jenkins的主要开发者是川口耕介。[2]Jenkins是在MIT许可证下发布的自由软件。[3]

> 可以通过各种手段触发构建。例如提交给版本控制系统时被触发，也可以通过类似Cron的机制调度，也可以在其他的构建已经完成时，还可以通过一个特定的URL进行请求。

##Jenkins job builder

> 是一个便利的Jenkins任务配置工具，简单明了，支持yaml和json格式

> Jenkins Job Builder takes simple descriptions of Jenkins jobs in YAML or JSON format and uses them to configure Jenkins. You can keep your job descriptions in human readable text format in a version control system to make changes and auditing easier. It also has a flexible template system, so creating many similarly configured jobs is easy.

#如何工作

自动部署的好处就是，一次编写部署脚本，可以通过jenkins（还有web界面）反复执行，而且是谁都可以通过简单的点击进行部署。
自动部署的整个流程简述为

1. 【Jenkins Job Builder所在机器】编写jenkins任务脚本，包括打包和部署任务，然后将该yaml或者json任务文件，部署到Jenkins所在机器

2. 【Jenkins所在机器】，访问Jenkins，找到任务文件，执行

3. 访问测试服务器，看是否部署成功

下面来说细节

## Jenkins Job Builder所在机器需要的工作
------

####1. 先将jenkins job builder安装成功

####2. 配置jenkins_jobs.ini，指定jenkins所在服务器的地址及用户名密码

   > ini文件说明： http://docs.openstack.org/infra/jenkins-job-builder/execution.html

####3. 编写yaml或者json配置文件，建议把打包和部署分开。

   > 配置文件说明： http://docs.openstack.org/infra/jenkins-job-builder/definition.html#modules


   * 其中打包主要是git源码，需要向开发要到代码地址，并且指定maven为打包工具，样例如下：
    
  ```
- job:
    name: beta_ocean-framework
    project-type: freestyle
    scm:
     - git:
        url: git@192.168.199.199:ocean/ocean-framework.git
        credentials-id: 938e365f-4d71-429f-b48a-070da13625ce
        branches:
          - develop
        skip-tag: true
        wipe-workspace: false
    builders:
      - maven-target:
          maven-version: maven
          pom: pom.xml
          goals: clean install
          properties:
            - maven.test.skip=true
            
 ```
    
    
  * 部署部分，主要是一些sh命令，将生成的war文件拷贝到测试服务器，并运行启动服务器等等
    
   ```
- job:
    name: beta_deploy
    project-type: freestyle
    builders:
      - shell: /home/jenkins_shell/beta/beta_deploy.sh #这个文件位置是jenkins服务器上的目录
```  
 



####4. 部署到jenkins所在机器
运行部署脚本updatebeta.cmd文件，cmd文件和bat文件没有区别，里面都是可被运行的命令行命令，其中rem是注释用的

> 运行命令： http://docs.openstack.org/infra/jenkins-job-builder/execution.html#test-mode


```
rem 我是一个注
shell cmd here
```



## Jenkins服务器
-----------
之前的jenkins job bulider将job配置文件部署到了Jenkins上，但是其中的部署脚本sh文件，需要自己手动部署到Jenkins，可以ssh到Jenkins服务器上，然后在指定的目录下编写对应的部署脚本

注意，其中的ssh命令需要提前把公钥放到测试服务器，这样就可以不用密码直接访问测试服务器了。

```
#!/bin/sh
dir_path=/home/deploy/beta

ssh ymmapp@192.168.199.129 "kill -9 $(netstat -tlnp | grep 8080 | awk '{print $7}' | awk -F '/' '{print $1}')"
ssh ymmapp@192.168.199.129 "rm -rf /data/tomcat/tomcat8080/webapps/*"

scp $dir_path/pay-webapp*.war  ymmapp@192.168.199.129:/data/tomcat/tomcat8080/webapps/
ssh ymmapp@192.168.199.129 "/data/tomcat/tomcat8080/bin/startup.sh"
```

#####编写shell脚本
ssh到Jenkins服务器后，进入到指定的目录后，输入 `vim filename`，写起来，然后保存退出。vim简单使用

1. `esc` 键，清除模式
2. `esc` 清除模式，然后按字母 `i` ，进入insert模式，可以进行输入
3. `esc` 清除模式，按 `:` ，再按 `wq` 则保存退出，`!q` 是不保存退出。


######如何将公钥放到测试服务器，参考邮件？

1. 先ssh到jenkins服务器，因为是jenkins服务器访问测试服务器
2. 生成rsa秘钥
3. 拷贝公钥到测试服务器(追加到authorized_keys文件末尾即可)，设置权限，需要测试服务器账号和密码，通过scp拷贝，然后ssh到测试服务器设置目录权限
4. 注意事项可参考 http://blog.csdn.net/kongqz/article/details/6338690

#####访问jenkins web界面，找到之前的配置任务，运行
运行顺利就好，不行就根据错误测试查之


## 测试服务器
--------
可以通过ssh命令来检测测试服务器的一些服务状态，确保web服务器及其他一些服务启动了。然后访问测试的服务（通过app或者后台），看看部署成功没有，成功了就可以进行测试了。


 
     
-------------
#附录
1. Jenkins wiki： https://zh.wikipedia.org/wiki/Jenkins_(%E8%BD%AF%E4%BB%B6)
2. Jenkins 官方： https://jenkins.io/
3. Jenkins job builder 文档：  http://docs.openstack.org/infra/jenkins-job-builder/