#架构设计
    
##项目简介
“足印”作为一个标记旅行地点的web应用，主要支持页面标记和笔记管理等功能。本款web应用主要采用ssh框架，即经典的MVC模式，来实现具体的界面，业务处理逻辑以及各模块间的交互。   
##应用架构     
![应用架构](https://github.com/Emmazhran/doweb/blob/master/%E5%BA%94%E7%94%A8%E6%9E%B6%E6%9E%84.PNG)   
整个web应用的应用架构就如图所示，服务层和数据层之间是Service，而底层就是DB，中间也有一些中间件和catch，service。
##详细设计       
[详细设计](https://github.com/Emmazhran/doweb/blob/master/详细设计文档.wps)

##简单交互流程图     
![流程图](https://github.com/Emmazhran/doweb/blob/master/liuchengtu.png)        
如图，用户在页面的相应操作，会以action的形式，经过相应的逻辑处理，从而获取到相应的数据。最后将数据返回到JSP页面进行展示。    

##总结     
本项目采用MVC架构，具体实现是struts 2.x，spring，hibernate。使用ssh框架显得项目架构比较清晰，但是由于本web 项目是轻量级的，所以感觉具体实现可以采用更轻量级的架构，或者自己封装简单的MVC框架亦是可行。

