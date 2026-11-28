# 单向素材线路演练

发送端、制作区和隔离验收窗口分别提供本机单向记录。样本块内是虚构字幕文本。

实验资料使用虚构设备、网络和业务对象。操作系统不需要修改网络设置。

`fixtures/sites.json` 保存现场的原始登记。`fixtures/timeline.json` 中保存各现场来源记录。原始字段与设备接口见 [本地资料约定](lab/contract.md)。

使用 Python 3.11。`python3 -m lab.feed` 在标准输出呈现各来源的逐条资料，`python3 -m unittest discover -s tests -v` 检查现有资料和读取端，`python3 -m compileall -q lab tests` 检查 Python 模块。
