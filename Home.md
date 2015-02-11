# muggles项目文档
muggles-client 项目由yeoman + flight generator 插件生成。

muggles-server 是copy之前的letusgo-server。

## 技术栈
最后最后决定的技术栈为mongoDB + Express + (Jquery + JStempleate) + flight。

在前端用什么技术做这块变化的比较多，刚开始就否定了Angular，有一部分原因是我们要尝试并学新的技术，这样大家收获才大一点。
之后考虑的React，又因为它要把HTML写在js文件中，再三考虑后决定放弃。

之后的jsTemplate+jquery的组合，还有flightJS。仝老师讲这两个不冲突，而且前者用不了多长时间就要引入后者，所以最后flight也要学习。

测试用Mocha + Sinon。

- [mongoDB相关](https://github.com/ThoughtWorksAcademy/muggles/wiki/mongoDB)
- [express相关](https://github.com/ThoughtWorksAcademy/muggles/wiki/Express)
- [flight相关](https://github.com/ThoughtWorksAcademy/muggles/wiki/flight)
- [flight 模板规则](http://mustache.github.io/mustache.5.html)
- [mocha测试相关](https://github.com/ThoughtWorksAcademy/muggles/wiki/mocha)
- [muggles-server生成资料](https://github.com/ThoughtWorksAcademy/muggles/wiki/mugglesServerCreat)
- [Git使用](https://github.com/ThoughtWorksAcademy/muggles/wiki/gitUse)
- [登录使用passport（server端）]（http://passportjs.org/guide/）
- [passport toturail](http://code.tutsplus.com/tutorials/authenticating-nodejs-applications-with-passport--cms-21619)

## 项目习惯
1. 每次编写新的模块/功能 要新建一个分支。
2. RESTful API 标准实例（以user为例，参看rails的风格）

HTTP | 请求URL | 动作 |	目的
-----|----|------|-------|-------
GET|	/users|	index|	显示所用用户的页面
GET|	/users/1|	show|	显示 ID 为 1 的用户页面
GET|	/users/new|	new|	创建新用户的页面
POST|	/users|	create|	创建新用户
GET|	/users/1/edit| edit| 显示编辑 ID 为 1 的用户页面
PATCH|	/users/1|	update| 更新 ID 为 1 的用户
DELETE|	/users/1|	destroy|	删除 ID 为 1 的用户
