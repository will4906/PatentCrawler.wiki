# 配置
在config/BaseConfig中，可以进行一些属性的相关配置。

* 在CRAWLER_SPEED控制单页爬取速度(0:89]，默认80
* 在LOG_FILE_NAME配置输出log的名称，可以直接默认
* 在FILE_NAME配置输出excel的名称
* 在CHECK_INVENTOR配置是否开启发明者人称检查
（e.g.目标：张旭；查询结果：张旭东；则舍弃该结果；
      若只想查询申请人，请关闭该检查）
* 在CHECK_PROPOSER配置是否开启申请人称检查（若想只查询发明人，请关闭该检查）


* 更多配置欢迎提供意见