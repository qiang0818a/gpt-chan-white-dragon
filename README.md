# 白紫龙娘 · GPT 娘 Q 版手办

**[CC BY-NC-SA 4.0](LICENSE) · 署名、非商业性使用、相同方式共享**　[中文摘要](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) · [授权范围与署名示例](RIGHTS.md)

我想把这只白眼、挂着两滴口水的小白龙摆在桌上，也想让同样喜欢她的人能自己打印一只。**所有文件免费下载，分享没有任何盈利目的。**

> 角色原设致谢 B 站 UP 主 [ZipZipPipe（胖次狐）](https://space.bilibili.com/4168597)。我不是角色创作者，不拥有角色或原画的任何版权。上述许可仅覆盖本项目有权授权的部分。
>
> 本款 [Q 版三视图](https://xn--pssy23gqgbz2d718b.com/works/gpt202610310001.html)的原作者与授权尚未确认。请尊重原作者的权利，仅作个人非商业交流，保留署名与来源。详见[角色署名与版权说明](RIGHTS.md)。

<p align="center"><img src="gallery/hero.png" width="540" alt="白紫龙娘手办上色效果，白发、浅紫龙角、两滴口水与鳞片龙尾"></p>

## 下载

选一个包即可。**模型和打印工程在 [Releases](https://github.com/qiang0818a/gpt-chan-white-dragon/releases/latest) 里**，每个包都附有中文打印与装配指南。

| 下载 | 适合谁 | 包含内容 |
| --- | --- | --- |
| [Bambu Lab P1S](https://github.com/qiang0818a/gpt-chan-white-dragon/releases/latest/download/WhiteDragon-200mm-P1S.zip) | 使用 P1S | 试配件、五盘正式工程、两盘省时替换版 |
| [Bambu Lab X1 Carbon](https://github.com/qiang0818a/gpt-chan-white-dragon/releases/latest/download/WhiteDragon-200mm-X1C.zip) | 使用 X1 Carbon | 对应机型的同一套 3MF 工程 |
| [通用 STL](https://github.com/qiang0818a/gpt-chan-white-dragon/releases/latest/download/WhiteDragon-200mm-STL.zip) | 其他机型或自行切片 | 毫米制分件、试配环和销钉 |
| [完整模型包](https://github.com/qiang0818a/gpt-chan-white-dragon/releases/latest/download/WhiteDragon-200mm-Full.zip) | 编辑造型、查看装配或手工上色 | Blender 双场景、两套 3MF、STL、离线 3D 预览、高清渲染与检查记录 |

## 打印前先试配

成品含底座约 **152.4 × 123.2 × 200 mm**。四个主体件用五根销钉连接。预设为 0.4 mm 喷嘴、纹理 PEI 板、单色 Generic PLA。彩图供手工上色参考。

1. 解压后，在 Bambu Studio 中将 `00_Fit_first.3mf` 打开为项目。核对喷嘴、耗材和打印板，保留摆放方向与 100% 比例，重新切片。先打印圆环和一根销试试松紧。
2. 正式打印 01 至 05，各一盘。05 已摆好五根销。使用 STL 时，`05_Pin_x5.stl` 只有一根，需要共打五根。
3. 先用三根销合拢头部，再用两根固定双脚。最后把头垂直装到 D 形颈柱上，平面朝后。先试装，确认合适再上色和固定。

| 方案 | P1S | X1 Carbon |
| --- | --- | --- |
| 0.12 mm 标准版 | 约 29 小时 23 分，344 g | 约 29 小时 35 分，345 g |
| 省时版，仅替换 02 和 03 | 约 21 小时 09 分，341 g | 约 21 小时 19 分，343 g |

以上为 Bambu Studio 逐盘切片估算，包含支撑，不含 00 试配件。**目前已检查网格、数字装配和切片，尚未实体试打。** 实际配合松紧、耗材和机时请以所用设备为准。

## 细节与装配

| 暖色脸颊与白眼 | 单层耳廓和侧发 |
| :---: | :---: |
| ![正面特写](gallery/face.png) | ![耳廓特写](gallery/earcheck.png) |
| 打印白模 | 四个主体件与五根销钉 |
| ![白模](gallery/clayprint.png) | ![装配分解](gallery/explode.png) |

完整包中的 `White_Dragon.blend` 用于修改上色雕塑，`White_Dragon_Assembly.blend` 用于查看实际打印分件。直接打印请选 3MF 或 STL。离线预览可在支持 WebGL 2 的浏览器中打开。

参考了 [lmy414 / ai-chan-sheets](https://github.com/lmy414/ai-chan-sheets) 的第 13 项设定图。若有署名更正、权利异议、移除请求，或想分享试打结果，欢迎[提交 Issue](https://github.com/qiang0818a/gpt-chan-white-dragon/issues)。
