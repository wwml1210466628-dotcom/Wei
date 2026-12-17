---
name: xianyu-offline-order
description: 闲鱼订单全流程，读取Google表格、查重、合单、录入Gundamit ERP、回填G列、按可核实的范围推仓、处理回执异常及跨批次续办，并按实际发货渠道回填F列（易仓YT单号或迈客丰实际运单号）。适用于闲鱼录单、录入闲鱼订单、闲鱼发货、推送闲鱼订单等请求。
---

# 闲鱼录单与发货规则（2026-12-17）

## 正式 API 与定时任务

- 每天北京时间 02:00、13:00 查新单、录单、发货；12:00、18:00 回填物流 F 列。表格「闲鱼发货订单」[入口](https://docs.google.com/spreadsheets/d/1mUFJ-hKUnAWrioK-fs4BBweKcaf36kTZsai4WpPM8zY/edit?gid=1248954016)。
- ERP 使用正式 Agent API，基址 `https://cm.myddexpress.com/admin/api/agent/`，从部署时配置的本机私有文件读取 ERP 管理员为本运行环境分配的 Agent API 密钥，以 HTTPS `Authorization: Bearer` 和 `X-Agent-Site: gundamit` 请求。密钥不输出、不写日志。每次查 `ping.json` 和 `docs.json`，以最新正式文档为准；用获授权的已知订单验证 `gundamit_unline` 可见。查重、建单和回读使用正式 API；发货采用下述用户已授权的正常 ERP 网页流程，禁止调用未公开的旧接口。
- 正式接口已于 2026-12-09 实测开放：
  - GET `order/offline/search.json`：按 `payNo` 精确查重（含合单任一流水）；按日期分页确认当天已占用编号。
  - GET `order/offline/get.json`：按 `orderDetailId` 或 `orderId` 读取明细、地址、商品、收款、实际仓库渠道、物流、推仓状态与历史包裹。
  - POST `order/write/offline/create.json`：创建线下单。
  - POST `order/write/offline/shipping-method/update.json`：仅对允许修改的待发单设定备用渠道。
  - POST `order/write/offline/push-warehouse/confirm.json`：PREPARE 预检及 CONFIRM 人工确认。

## 录单与查重

1. A=SKU、B=收件人/电话/原始地址、C=备注（如有）、D=金额、E=支付宝流水、F=物流结果、G=录单状态、H=日期。检查备注及 F/G 列状态文字，跳过退款、取消、不用录、不要了、已拦截及历史排除行603、604、922–924；已录单不重复创建。G 已录单但属于本自动化已创建且未推仓的订单应继续核对回执与待推状态，不遗漏跨批次续办。
2. 核对相邻合单、SKU及数量、金额、备注、流水。按每笔 E 查重；已存在且字段一致仅补 G，冲突停止并报告。合单用 `payNos`（单笔 `payNo`），多商品用 `products`，同SKU合计数量。订单号北京时间 `GDYYYYMMDD` 加未占用两位序号。
3. 建单 JSON：`orderId`、`currency:CNY`、`purposeId:59`、`receiptAccountId:57`、`payNo` 或 `payNos`、`orderAmount`、`payAmount`、`signUpAddress:123456@showz.com`、`products:[{skuCode,productCount}]`、`address:{country:CN,state,city,district,street,name,phone,phoneNumber:86,address1,address2,zip:0000}`。地址1保留买家完整原文、收件人编码与手机号后缀；区县可留空时留空，网页必填时选可用的「市辖区」，详细地址保留真实区县原文。默认1件，合单或多件按实际。默认仓库一起传 `platform:eccang,warehouseCode:"10",shippingMethod:SYKD`。
4. 每次写入使用唯一 Idempotency-Key，结果未知先查单，同一请求重试沿用原键。独立 GET 回读平台、订单号、支付流水、金额、币种、SKU/数量、地址/邮箱、收款用途及账户、仓库渠道，核实成功后重读来源行，核对 SKU、地址、备注、金额、流水和 G，再回填所有对应行 G=已录单并回读。G 写入失败时保留待补记的续办记录。

## 跨批次续办

- 手动与定时任务共用本机私有续办记录，默认路径为 ~/.local/state/xianyu-offline-order/pending.json。每次先读记录再查新单。对同一生产表与 ERP 站点串行写入，避免手动与定时任务并发。
- 建单前记录站点、工作表、来源行、拟用 ERP 订单号、建单幂等键和待执行动作。独立回读后记录 ERP 明细 ID、实际渠道、逐包参考号和回执状态、最近核实时间及下一步。发仓提交前记录目标明细和尝试渠道，提交后按独立回读更新。采用原子写入，只保留续办需要的字段，避免保存密钥、完整支付流水及客户联系方式。
- 续办先按 E 列查重并按订单号或明细 ID 回读 ERP，重新核对当前来源行。订单已建但 G 未更新时，只补 G 并回读。已录待发单须核对 ERP 当前操作权限和逐包状态后续办。旧批次缺少记录时，从既往操作结果或有效已录单行按 E 查找唯一匹配订单，核对后恢复记录。
- G 列表示录单结果。已发货且有仓库接单回执的单记为完成；回执待核对的单保留供下次只读复查。

## 推仓与异常

- 默认易仓金义仓 eccang/10/SYKD，备用迈客丰 showz 仓 kingtrans/showz/HKDHL0328。优先使用已授权的 [ERP 网页线下订单入口](https://cm.myddexpress.com/admin/other/platform/order/index.htm?shopPlatform=gundamit_unline)。通过正式推仓 API 操作时，PREPARE 后核对预览的明细 ID、地址、货品、渠道及逐包参考号。CONFIRM_WRITE 按接口当次返回的问题和选项取得真实人工确认。
- **批量推仓的实际提交范围必须与本批授权范围完全一致。** 先独立 GET 核实待发状态并记录目标 ERP 订单及明细 ID。在提交前逐笔核对网页实际待提交清单或明确列出对象的确认预览。主列表筛选、弹窗勾选和数量只能辅助核对。曾有未勾选订单进入批量处理，即使后端曾跳过也不能依赖它拦截。
- 更新渠道和发货分别核对实际操作范围。看到额外订单、确认框未列出具体目标且其他界面也无法证明实际范围时，停止批量操作，改用已验证只作用于指定明细 ID 的单笔入口。入口不可用时记录阻塞交 ERP 同事处理。网页登录失效时保存续办记录，恢复后先回读 ERP。
- 按正常页面权限提交后，通过正式 GET 检查 orderStatus、dispatchState、dispatch.packages、sendPackages、trackingNo、blockReasons 和 nextAction。成功以 ERP 已发货且逐包回执已接单为准；页面「已处理」只表示流程已结束。
- **仅明确失败并获 ERP 允许时切仓。** 正式 API 失败须回读 FAILED_DEFINITE 且 canSwitchWarehouse=true。网页流程须有对应订单或包裹的明确失败结果，正式回读须显示 canSwitchWarehouse=true，且无已接单、推送中、回执待核对或本地待收尾的包裹。网页明确失败时 dispatchState 可能为空，空值本身不能作为失败依据。库存读取报错、预检失败和网页库存数量都须结合实际推送结果与回执判断。提示「可调拨」仍须核对以上条件，无需创建调拨单。满足条件只切迈客丰并尝试一次，第二次失败停止。
- **回执不明时只核对。** 遇到 UNCERTAIN_TIMEOUT、LOCAL_FINALIZE_PENDING、包裹 SENDING 或回执与包裹不符，用原包裹参考号核对易仓或相应仓库接单记录，同时复查 ERP 是否解除限制。缺运单、搜索无结果和超时都不能证明未接单。只有核实未接单且 ERP 允许换仓后，才能继续发货操作。保留各包裹状态与下一步，新阻塞报告一次，之后状态未变时保持安静。

## 物流 F 列回填

- 从第 1010 行起处理有效已录单行，按 E 查单并独立核实 SKU、数量、合单、金额、地址、最终渠道和发货状态。只改 F，写前重读 E/F/G 与合单关系，写后回读。合单来源行同步填写，冲突先核对。
- **迈客丰 HKDHL0328**直接填写 ERP 返回的完整真实运单号。运单未同步时，新单 F 保持空白，已有「MKF发货」原样保留。取得真实单号后补空白或替换历史占位；已有正确运单号保留。迈客丰直接以 ERP 为准。
- **易仓 SYKD**取得 ERP 实际 MCYC 单号后，在钉钉群「★义乌市弛弥电子商务商行」查询完整 MCYC。只有群消息明确给出唯一对应的 YT 运单号才回填。无 MCYC、无反馈或匹配冲突时保持原值。已有正确 YT 保留，查询期间不向钉钉发送消息。
- 分别报告录单、推仓、G/F 回填及新出现的阻塞。定时复查状态未变时保持安静。
