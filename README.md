# 基于SpringBoot+Vue的体检报告解读与健康风险预警系统

**项目编号** `NEW-006`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-006，基于SpringBoot+Vue的体检报告解读与健康风险预警系统」。具体材料以回复为准。

## 项目简介

把体检报告结构化：上传后自动解析指标，按参考区间标注异常等级，生成通俗解读与复查建议，对高危指标触发预警并安排随访，形成历年指标对比曲线。

体检报告是一叠 PDF，指标箭头密密麻麻，普通人看不懂哪些要复查、哪些可以观察。机构发完报告就结束，异常指标没人跟进，客户第二年是否复查也无从得知。

#### 适用角色

- **受检人**　查看报告、指标解读、历年对比、复查提醒。
- **解读医生**　审核自动解读结果、补充结论与建议。
- **健康管理师**　跟进异常指标、安排复查与随访。
- **机构管理员**　报告批量导入、指标规则维护、统计。

#### 核心功能

**报告导入与解析**

- **批量导入**　支持 Excel 结构化导入与 PDF 解析，失败行可下载。
- **指标匹配**　按 item_code 匹配规则，匹配不上进入待维护列表。
- **异常标注**　自动标注偏高、偏低、危急三级。
- **医生复核**　解读医生可修改单项解读与总检结论。

**受检人查看**

- 把专业指标翻译成能看懂的话。
- **报告总览**　风险等级、异常项数量、建议复查项目。
- **指标明细**　每项显示检测值、参考区间、箭头与通俗解读。
- **历年对比**　同一指标跨年度的折线图。
- **复查提醒**　按建议日期推送复查提醒。

**风险跟进**

- 从发现问题到真正就医的闭环。
- **预警队列**　按等级排序，危急项 24 小时内必须联系。
- **电话随访**　记录联系结果与建议。
- **转诊建议**　按指标推荐对应科室。
- **结案**　确认已就诊或客户拒绝后关闭。

**统计**

- **异常率**　按指标统计异常占比，识别高发项。
- **团检报告**　按单位汇总，输出整体健康画像。
- **随访完成率**　预警工单的处理时效。

#### 业务流程与规则

**核心业务流程**

体检机构完成检查，批量导入报告（PDF 或结构化数据）。系统解析指标值，与参考区间比对，标注偏高/偏低/危急。自动生成通俗解读与复查建议，医生复核后发布。受检人收到推送，在小程序查看报告与解读。高危指标自动进入随访队列，健康管理师电话跟进。历年报告按指标归并，形成趋势曲线。

**关键业务规则**

报告未发布前，受检人不可见任何指标内容。指标解读需医生复核后才可推送，自动解读仅作为初稿。历年对比只展示同 item_code 的指标，跨套餐也可比对。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **受检人**　相关记录包括关联账号、姓名、身份证号、手机号、1 男 2 女、出生日期、所属单位。
- **体检报告**　相关记录包括报告编号、受检人、体检日期、体检套餐、总检结论、正常、关注、高危、解读医生。
- **体检指标**　相关记录包括所属报告、指标编码、指标名称、检测值、单位、参考区间、正常、偏高、偏低、危急。
- **指标规则**　相关记录包括指标编码、名称、0 通用 1 男 2 女、适用年龄下限、适用年龄上限、参考下限、参考上限。
- **风险预警**　相关记录包括受检人、报告、触发指标、关注、高危、危急、预警内容、处理人、待处理、已联系、已就诊、已关闭。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-006/10.jpg)

### 功能要点

- 报告导入与解析

- 受检人查看

- 风险跟进

- 统计

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-006」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
