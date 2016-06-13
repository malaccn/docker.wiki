接口说明：
======
http接口
------
##### get或者post数据：
  fn=CMSMail<br>
  args.ars=liyi@ifeng.com,zhouxc3@ifeng.com<br>
  args.txt=testtest你好测试<br>
  args.sub=ceshi测试ok

#### url地址：
  http://rtd.ifeng.com/rotdam

json接口
------
  http头设置为：content-type application/json<br>
  url地址：http://rtd.ifeng.com/rotdam/mail/v0.0.1/send<br>
  正文内容为json串： {'ars':'liyi@ifeng.com,zhouxc3@ifeng.com','txt':'testtest','sub':'ceshi',
  'user':'liyi@ifeng.com'}

msgpack接口
-----
 http头设置为：content-type application/x-msgpack<br>
 url地址：http://rtd.ifeng.com/rotdam/mail/v0.0.1/send<br>
 以msgpack数据结构map的形式设置post正文{'ars':'liyi@ifeng.com,zhouxc3@ifeng.com','txt':'testtest','sub':'ceshi'}


开通邮箱代理发送模式服务
======
优点：
-----
1. 用自己的帐号名义发送邮件
2. 后续将对每封邮件发送情况做监控，能反馈失败邮件，对发送情况做数据分析报表推送给大家

需要做的操作：
-----
申请邮箱通过rotdam地址代理发送的权限， 发给部门总监 抄送给张猛和王晨、魏川
 
接口调用的调整：
-----
增加args.user=<<发送人>> 