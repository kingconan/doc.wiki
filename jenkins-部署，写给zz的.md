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

1. 先将jenkins job builder安装成功

2. 配置jenkins_jobs.ini，指定jenkins所在服务器的地址及用户名密码

3. 编写yaml或者json配置文件，建议把打包和部署分开。

* 其中打包主要是git源码，需要向开发要到代码地址，并且指定maven为打包工具
* 部署部分，主要是一些sh命令，将生成的war文件拷贝到测试服务器，并运行启动服务器等等

4. 部署到jenkins所在机器
运行部署脚本updatebeta.cmd文件，cmd文件和bat文件没有区别，里面都是可被运行的命令行命令，其中rem是注释用的

`
rem 我是一个注释
shell cmd here
`

        


#附录
1. Jenkins wiki： https://zh.wikipedia.org/wiki/Jenkins_(%E8%BD%AF%E4%BB%B6)
2. Jenkins 官方： https://jenkins.io/
3. Jenkins job builder 文档：  http://docs.openstack.org/infra/jenkins-job-builder/