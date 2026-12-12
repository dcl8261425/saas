> **[2026 Historical Archive / 十二年架构演进归档说明]**
> This 2014 first-generation startup repo (Java + CRM + Inventory + H5 Mini-Games + Dual Android Apps) is preserved unaltered as a historical archive. Twelve years later, its core ideas evolved into a newly engineered production system: **[CraftAStore (craftastore.com)](https://craftastore.com/)** — a self-hosted 8-language collectibles storefront, tiered crowdfunding & 3D Ichiban Kuji / Oripa engine. See our **[2026 Architecture & SQL Concurrency Benchmark](https://github.com/craftastore/collector-kuji-commerce-architecture)**.
>
> *本仓库为 2014 年初次创业编写的第一代商户系统（含双 Android 端与 H5 小游戏模块）历史原貌留存。十二年后已全面重构演进为新一代私有化 8 语种手办众筹与 3D 明箱一番赏独立站引擎 —— **[CraftAStore 中文官网](https://craftastore.com/zh/)**.*

# saas
微信，库存管理，微wifi,团队管理，crm，整合的创业项目，后来失败了2014年初创建开始写的项目，自己搞了不到一年，后来开公司和同学加入，有android 端 vipandroid端，现在不用了发出来，可以直接部署，maven仓库可以找我要

结构：
com.dcl.blog.controller 初始化权限表信息，图形验证码，上传图片视频文件，下载图片视频文件，index页面controller---------------<br/>
com.dcl.blog.controller.crm 客户关系管理相关的controller----------------------<br/>
com.dcl.blog.controller.filemanager 商户上传的文件管理，查询文件，删除文件等。。----------------------------<br/>
com.dcl.blog.controller.goods 进销存管理-------------------<br/>
com.dcl.blog.controller.hr 绩效管理--------------------<br/>
com.dcl.blog.controller.itempage 功能项管理----------------<br/>
com.dcl.blog.controller.message 短信管理------------------<br/>
com.dcl.blog.controller.mode 文件上传状态dto-----------------<br/>
com.dcl.blog.controller.system 布局管理，组管理，注册controller-------------------<br/>
com.dcl.blog.controller.vip wifi首页的视频展示，h5小游戏展示，图片展示，留言，赞。。。------------------<br/>
com.dcl.blog.controller.weiwifi wifi的------------------<br/>
com.dcl.blog.controller.weixin 微信的自动回复定义等等。。。----------------------<br/>
com.dcl.blog.filter 非法字符检测，权限检测，验证码检测过滤器-------------------<br/>
com.dcl.blog.model 实体类--------------------<br/>
com.dcl.blog.model.chars 图标数据查询，销售额，利润率等等--------------------<br/>
com.dcl.blog.model.dto dto用于整合查询的数据向前端展示-----------------------<br/>
com.dcl.blog.model.json 流程指导的信息-------------------------<br/>
com.dcl.blog.model.weixin.auto 微信自动回复定义 位转换成xml---------------------------<br/>
com.dcl.blog.model.weixin.receive 微信接收信息的定义 位转换成xml----------------------------<br/>
com.dcl.blog.model.wiexin.menu 微信菜单的定义 位转换成xml--------------------------<br/>
com.dcl.blog.util.email 邮件发送-------------------------------<br/>
com.dcl.blog.util.text json 的转换包---------------------------<br/>

