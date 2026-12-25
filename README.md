# 三平台数据汇总 · WorkBuddy Skill 3.1.4

[下载 3.1.4 安装包](https://raw.githubusercontent.com/rejasbcediei-blip/three-platform-channels-roa/main/three-platform-channels-roa-3.1.4.zip) · [旧版 3.1.3](https://raw.githubusercontent.com/rejasbcediei-blip/three-platform-channels-roa/main/three-platform-channels-roa-3.1.3-GitHub.zip)

## 给 WorkBuddy 的安装测试指令

> 下载 https://raw.githubusercontent.com/rejasbcediei-blip/three-platform-channels-roa/main/three-platform-channels-roa-3.1.4.zip ，解压并核对 SKILL.md 版本。先备份同名技能，再将包含 SKILL.md 的文件夹安装到本机 WorkBuddy 技能目录。按包内 README.md 创建虚拟环境、安装依赖并执行 tests/smoke.py，报告两轮离线测试结果。不要启动定时任务。

## 真实采集

> 调用 three-platform-channels-roa 3.1.4。仅采集【作者完整名称】在【开始日期】至【结束日期】的数据，核对三平台筛选条件，下载、解析、匹配并在备份后回填【测试表路径】。保留其他作者和日期的数据，报告覆盖情况与异常。作者或日期缺失时先询问，只有明确指定“全部作者”才全选。禁止实际投流和定时任务。

离线测试使用合成数据。真实采集需要本机登录及目标表格。
