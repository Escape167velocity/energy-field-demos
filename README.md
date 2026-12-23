# 电力现场 · 两项交互演示

[进入演示首页](https://escape167velocity.github.io/energy-field-demos/)　｜　[大坝换证清单](https://escape167velocity.github.io/energy-field-demos/dam.html)　｜　[风电场模型](https://escape167velocity.github.io/energy-field-demos/wind.html)

网页只使用虚构的业务数据和自建示意模型。材料名称、岗位、几何、数量、价格及运行数据均用于演示。请勿录入真实资料。本演示不能用于实际验收、评分、施工、调度、操作或结算。

## 两条体验路线

1. **大坝安全注册换证**　打开[填好的练习样例](https://escape167velocity.github.io/energy-field-demos/dam.html#sample)，点“汛中检查记录与报告”，看缺项、核对要点及条款。到全表筛选“需补”，用“收发与打印”导出 CSV。若要试验回收功能，请先退出填好的样例，在空白练习中登记并导出。关闭前可将进度保存为明文 JSON，重新打开后用“读入进度”继续。
2. **风电场构件与设备查询**　选[开关柜 K-02](https://escape167velocity.github.io/energy-field-demos/wind.html#K-02)，从关联信息找到风机基础。在[环向钢筋](https://escape167velocity.github.io/energy-field-demos/wind.html#F-04)中试着独显一圈，查半径、数量、试算金额和记录。还可进入[单机分析](https://escape167velocity.github.io/energy-field-demos/wind.html#analysis)，切换时段，练习核对差异原因。

## 使用方式

- 用手机或电脑浏览器直接打开首页。网页无需登录，无后台填报接口。复制链接只分享入口或对象编号，不包含编辑记录。
- 离线使用时先完整解压，再用浏览器打开 `index.html`。请保留同目录下的两个演示页、`three.min.js` 和 `THREE-LICENSE.txt`。无法使用 WebGL 时，风电场页面提供可选取的简图。
- 按需点击“查看官方来源”才会离开大坝演示页访问公开文件，离线时需联网查看原文。

## 公开参考与软件

大坝清单中的查阅提示参考国家发展改革委[《水电站大坝运行安全监督管理规定》（第47号令）](https://www.ndrc.gov.cn/xxgk/zcfb/fzggwl/202609/P020260928535981255396.pdf)。具体适用范围、材料要求和办理期限请查正式文件。本站不代表监管部门或任何实际工程。

风电场演示随附 [Three.js 0.160.1](https://www.npmjs.com/package/three/v/0.160.1) 浏览器构建文件，版权和许可见 [THREE-LICENSE.txt](THREE-LICENSE.txt)。
