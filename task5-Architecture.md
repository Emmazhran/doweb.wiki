#架构设计

##项目规划

##应用架构     

##详细设计       
   

##简单交互流程图     
![流程图](https://github.com/Emmazhran/doweb/blob/master/liuchengtu.png)        
如图，用户在页面的相应操作，会以action的形式被struts 2.x拦截，并通过Service以及相应的DAOImpl调用持久化的entity，从而获取到相应的数据。最后将数据返回到JSP页面，即View层进行展示。    

##总结     