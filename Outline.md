## 动态数据交换技术要求
百度开放云作为微关注的战略合作伙伴，我们选用物联网接入服务（IoT HUB）作为微关注与合作伙伴进行数据交换的主要枢纽。
* 通讯协议：MQTT，WebSocket
* 百度云服务接入端口：MQTT－1883，WebSocket－8884
* 交换模式：采用消息队列中的主题（TOPIC）方式：上行－发布（Publish），下行－订阅（Subscribe）
* 消息交换模式：异步方式，支持订阅者暂时离线，离线消息在云上最长保存24小时
* 消息格式：消息内容采用Json格式传输
* 字节编码：UTF-8
* 开发语言：MQTT和WebSocket均为公开协议，各种流行语言都有免费开源库可以直接使用，推荐使用Java
* 消息服务质量：目前支持两种，0－最多一次（不支持离线消息），1-至少一次（支持离线消息）
* 消息结构：见具体应用

### 参考链接
* [百度开放云－物接入简介](https://bce.baidu.com/doc/IOT/ProductDescription.html#.E4.BB.8B.E7.BB.8D)
* [MQTT协议](http://mqtt.org/)
* [各种语言MQTT协议开源客户端下载](http://www.eclipse.org/paho/downloads.php)
* [Java示例代码](https://github.com/wgzoom/mqtt-test/blob/master/demo/src/main/java/com/wgzoom/mqtt/MqttDemo.java)
