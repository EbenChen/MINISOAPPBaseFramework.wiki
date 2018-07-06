1、自定义Tabbar
	1.1、实现Tabbar的每个Item项的model

		@property (nonatomic, copy) NSString *itemName;

		@property (nonatomic, strong) UIImageView *itemIcon;

		@property (nonatomic, strong) UIImageView *itemSelectedIcon;

	1.2、item点击动画，选中状态

	1.3、item右上角的红点数据或者标识

	1.4、item的上突实现【未实现】
	
2、网络库二次封装AFNetworking
	2.1、定义模块model

	2.2、实现网络请求通用方法

	2.3、请求参数加密

	2.4、请求结果回调处理

	2.5、图片上传

	2.6、图片批量上传

	2.7、资源下载

	2.8、文件资料压缩包上传

3、模块的model和json转换处理

	3.1、使用MJExtensions实现

4、封装baseTableview

	4.1、对外只需要提供datasource和delegates[未完善]

	4.2、通过block回传交互信息

5、APP的配置封装
	5.1、颜色

	5.2、尺寸

	5.3、NSUserDefault

	5.4、默认图片

	5.5、日志打印输出