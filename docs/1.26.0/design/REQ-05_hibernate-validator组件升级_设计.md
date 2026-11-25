# REQ-05 hibernate-validator 组件升级设计文档

| 文档属性 | 内容 |
|:--------|:-----|
| 需求名称 | hibernate-validator 组件升级（6.2.6.Final） |
| 所属版本 | 1.26.0（BDP_DSS，版本计划 181933） |
| 需求编号 | REQ-05 |
| DPMS Story | 563782 |
| 文档版本 | v1.0 |
| 创建日期 | 2026-11-25 |
| 关联需求文档 | docs/1.26.0/requirements/REQ-05_hibernate-validator组件升级_需求.md |
| 参考设计 | docs/1.26.0/design/依赖包升级_netty-all_c3p0_jackson-databind_设计.md（§7 收口开发记录，同一仲裁模式） |

## 1. 设计目标

将全仓库 hibernate-validator 从碎片化多版本（6.0.17.Final / 6.0.21.Final / 6.2.5.Final）统一仲裁至 **6.2.6.Final**，消除 CVE-2020-10693、CVE-2023-1932 暴露面，且不改动任何业务代码与模块 POM。

## 2. 方案选型

| 候选方案 | 结论 |
|:---------|:-----|
| 根 POM property + dependencyManagement 仲裁（**采纳**） | 单文件变更，覆盖直接声明与传递依赖；与 c3p0（559049）/ netty-bom（559050）/ jackson 2.18.12 已验证模式一致，仲裁语义由 Maven dependencyManagement 最近声明优先保证 |
| 逐模块改 POM 版本号 | 需改 5+ 模块，且 jersey-bean-validation 传递引入无法用直接声明覆盖，排除 |
| 升级 jersey-bean-validation | 波及 JAX-RS 全链，影响面远超本工单范围，排除 |

版本选择 6.2.6.Final 依据：6.x 维护线末版；javax.validation 2.0（非 jakarta），与现有 `jdk.compile.version=1.8` 与 linkis 1.18.3-wds 运行时兼容；包含 CVE-2020-10693（6.0.20 前受影响）与 CVE-2023-1932（6.2.4 前受影响）修复。

## 3. 变更设计

根 `pom.xml`（唯一代码改动）：

1. `<properties>` 新增 `hibernate-validator.version=6.2.6.Final`，注释标注 REQ-05/563782 与 CVE 修复说明；
2. `<dependencyManagement>` 新增 `org.hibernate.validator:hibernate-validator` 条目，`${hibernate-validator.version}` 引用。

仲裁生效路径：
- dss-gateway-support 直接声明 6.2.5.Final → 被 dependencyManagement 覆盖为 6.2.6.Final；
- jersey-bean-validation 2.30.1 传递的 6.0.17.Final / 6.0.21.Final → 传递版本被根 dependencyManagement 仲裁。

保持不变：
- 7 个模块 POM 的 hibernate-validator `<exclusion>`（assembly/dss-package、linkis-appconn-engineplugin、apiservice-server、apiservice-server-webank、scriptis-server、project-server-webank、release-server-webank）——排除的是其旧传递依赖，与仲裁正交；
- javax.validation:validation-api 版本（保持 2.0）。

## 4. 兼容性分析

| 维度 | 分析 |
|:-----|:-----|
| API 兼容 | 6.0.x/6.2.x 同为 javax.validation 2.0 SPI 实现，Bean Validation 注解（@NotNull/@Valid 等）使用方零感知 |
| 二进制兼容 | 6.x 线内补丁/小版本演进，无删除 API；6.2.6 为纯维护版本 |
| Java 版本 | 6.2.x 要求 Java 8+，与工程 1.8 编译目标一致 |
| 下游运行时 | linkis 1.18.3-wds 不强制仲裁 hibernate-validator 版本，无冲突来源 |

## 5. 验证设计（收口已执行）

| 验证项 | 结果 |
|:-------|:-----|
| `mvn -fae dependency:tree -Dincludes=org.hibernate.validator:*` | 5 个解析点全部 6.2.6.Final，BUILD SUCCESS |
| `mvn compile -pl plugins/linkis/dss-gateway-support -am -DskipTests`（38 模块链） | BUILD SUCCESS |
| A/B 基线（stash POM 变更后同命令） | dss-framework-orchestrator-server selenium 编译错误在基线同样出现（8 行）→ 预先存在本地环境问题，与本变更无关 |
| git diff | 仅根 pom.xml（+10 行）与文档 |

## 6. 回滚设计

单文件 revert 根 pom.xml 两处变更（property + dependencyManagement 条目），重新构建即回到升级前状态；无配置/数据迁移，无不可逆操作。
