---
title: Cloud Manager 2026.12.0发行说明
description: 了解Adobe Managed Services中的Cloud Manager 2026.12.0版本。
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Adobe Managed Services中的Cloud Manager 2026.12.0发行说明 {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

了解Adobe Managed Services中的[!UICONTROL Cloud Manager] 2026.12.0版本。

另请参阅 [Adobe Experience Manager as a Cloud Service 的当前发行说明](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/release-notes/home)。

## 发行日期 {#release-date}

[!UICONTROL Cloud Manager] 2026.12.0的发布日期是2026年12月3日星期四。
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

下一个计划发布于2027年1月21日星期四。

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## 新增功能 {#new-features}

本月的Cloud Manager版本中没有新增功能。


## Beta 计划 {#beta-program}

目前没有可用的测试版计划机会。

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## 错误修复 {#bug-fixes}

* 停止计划生产部署返回错误。 在计划步骤取消生产部署失败，出现HTTP 500错误，因为取消命令在内部被错误解释。 现在，停止计划生产部署可正常进行。 (CMGR-82228)
* 管道执行详细信息在结果第一页之外打开。 为不在当前页面上的管道打开执行详细信息时，重定向不正确，无法加载。 现在将加载选定的管道，并且执行详细信息会可靠地打开，无论项目有多少管道。 (CMGR-82574)
* Git通过Git代理推送大于1 MB的数据失败。 包大约超过1 MB的Git推送失败，因为HTTP标头在上游转发不正确。 现在，通过Cloud Manager Git代理成功完成了大型推送。 (CMGR-82704)
* 创建或重命名令牌时未显示访问令牌名称错误。 创建或重命名存储库访问令牌时，UI中未显示诸如已使用名称或保留名称等错误，导致用户没有反馈。 这些验证消息现在可正确显示。 (CMGR-81582)


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


