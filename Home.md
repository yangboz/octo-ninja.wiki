面向云的视频分析平台演示系统开发计划
[Draft,2014/11/7]
[Draft,2015/03/25]

 
1	演示系统功能概要
面向云的视频分析分析平台的愿景是将最先进的视频分析技术以云计算平台所能提供的并行大规模计算能力实现，并提供灵活的视频接入方式和视频分析数据在不同终端上的及时回馈。

面向云的视频分析分析平台演示系统计划实现以下功能：

•	支持服务器端的面向人的视频分析技术，包括人脸检测，人脸识别，人的属性（性别，年龄，种族）估计。演示系统分析技术的实现不强调性能优化。

•	支持服务器端的面向人的视频分析数据的存储，查找，[JasperReport](https://github.com/yangboz/bearded-shame)和推送。

•	支持视频文件和摄像头两种视频接入方式

•	支持视频分析数据的移动终端访问

2	演示系统软件开发工具平台

服务器应用: Spring4 (Java)

网页及移动终端数据报表：Ionic(HTML5+AngularJS+D3JS)

移动信息推送： ActiveMQ

3	讨论点

3.1	与现有系统的整合

Q:face++ 提供人脸检测的离线SDK（支持Java等语言，但不包括c++）和在线的属性估计。在这种情况下，如何支持摄像头接入和实时视频流的分析？例如:Realtime interactive demo(Face++): http://www.faceplusplus.com/demo-son/

A:通过C++时时把视频中包含人脸的图片摘取出来存为图片序列，作为Face++ API的图片输入.参考实现:http://docs.opencv.org/modules/highgui/doc/reading_and_writing_images_and_video.html

Q:如何实现视频分析和服务器应用的接口？

A:通过基于Spring-Boot的Maven工程，添加Face++的Jar依赖，包装为服务器应用并提供Restful API,实现代码：https://github.com/yangboz/octo-ninja/tree/master/spring-boot/rest-octo-ninja



4	当前工作 

4.1	Face++ API封装(Spring-Boot)

对face++在人脸检测和属性估计的性能在我们收集到的实地视频上评估 (Spring-XD)
