# REQ-05 hibernate-validator 组件升级需求文档

| 文档属性 | 内容 |
|:--------|:-----|
| 需求名称 | hibernate-validator 组件升级（6.2.6.Final） |
| 所属版本 | 1.26.0（BDP_DSS，版本计划 181933） |
| 需求编号 | REQ-05 |
| DPMS Story | 563782（【低风险】【系统优化】【DSS】【安全漏洞】【后端需求】hibernate-validator组件升级） |
| 文档版本 | v1.0 |
| 创建日期 | 2026-11-25 |
| 功能属性 | OPTIMIZE / 安全漏洞修复 / 后端 / P1 |
| 设计文档 | docs/1.26.0/design/依赖包升级_netty-all_c3p0_jackson-databind_设计.md（§7 收口开发记录继承口径） |
| 关联工单 | 安全漏洞批量升级工单（与 REQ-01 c3p0 0.14.0 / REQ-01 netty 4.2.13.Final / REQ-03 jackson 2.18.12 同批） |

## 一、需求背景

DSS 1.26.0 现网依赖中 hibernate-validator 存在多版本碎片化引入，低版本（6.0.x 线）存在已披露安全漏洞：

- **CVE-2020-10693**：Hibernate Validator 中 `ParameterMessageInterpolator` 相关的输入校验绕过问题（6.0.20.Final 之前版本受影响）。
- **CVE-2023-1932**：Hibernate Validator 存在深层嵌套对象校验时的 StackOverflow 拒绝服务风险（6.2.4.Final 之前版本受影响）。

升级前全仓库依赖解析（`mvn dependency:tree -Dincludes=org.hibernate.validator:*`）实测共有 **5 个解析点**，版本碎片化分布：

| 模块 | 升级前版本 | 引入路径 |
|:-----|:----------|:---------|
| plugins/linkis/dss-gateway-support | 6.2.5.Final | 直接声明 |
| dss-framework/dss-framework-project-server | 6.0.17.Final | jersey-bean-validation 2.30.1 传递 |
| dss-apps/dss-apiservice-server | 6.0.17.Final | jersey-bean-validation 2.30.1 传递 |
| dss-apps/dss-apiservice-server-webank | 6.0.17.Final | jersey-bean-validation 2.30.1 传递 |
| dss-apps/dss-scriptis-server | 6.0.21.Final | jersey-bean-validation 2.30.1 传递 |

另外在 7 个模块 POM 中存在 hibernate-validator 的 `<exclusion>` 声明（assembly/dss-package、dss-appconn/linkis-appconn-engineplugin、dss-apiservice-server、dss-apiservice-server-webank、dss-scriptis-server、dss-framework-project-server-webank、dss-framework-release-server-webank），用于排除其旧传递依赖，与本升级正交，不改动。

## 二、需求描述

在**根 POM** `pom.xml` 中通过 property + dependencyManagement 统一仲裁 hibernate-validator 版本至 **6.2.6.Final**（6.x 维护线末版，javax.validation 2.0 API，Java 8 兼容，与现有运行时约束一致），覆盖：

1. dss-gateway-support 直接声明的 6.2.5.Final（小版本提升，API 完全兼容）；
2. jersey-bean-validation 2.30.1 传递引入的 6.0.17.Final / 6.0.21.Final（javax.validation 2.0 线内升级，二进制兼容）。

与 REQ-02 c3p0 / REQ-01 netty / REQ-03 jackson 升级采用同一套"根 POM dependencyManagement 仲裁"模式，**零业务代码改动**，不改动任何模块 POM 中的 exclusion 声明。

### 具体变更

根 `pom.xml`（唯一改动文件）：

```xml
<properties>
    <!-- REQ-05安全工单升级(563782, 1.26.0): hibernate-validator统一仲裁6.2.6.Final（6.x末版，
         修复CVE-2020-10693/CVE-2023-1932等，javax.validation 2.0线，Java 8兼容）；
         覆盖gateway-support 6.2.5.Final与jersey-bean-validation传递的6.0.17.Final -->
    <hibernate-validator.version>6.2.6.Final</hibernate-validator.version>
</properties>

<dependencyManagement>
    <dependencies>
        <!-- 563782 hibernate-validator 组件升级：dependencyManagement 统一仲裁 6.2.6.Final -->
        <dependency>
            <groupId>org.hibernate.validator</groupId>
            <artifactId>hibernate-validator</artifactId>
            <version>${hibernate-validator.version}</version>
        </dependency>
    </dependencies>
</dependencyManagement>
```

## 三、验收标准

- **AC-1**：全仓库依赖解析后，所有 `org.hibernate.validator:hibernate-validator` 解析点版本统一为 6.2.6.Final（`mvn dependency:tree -Dincludes=org.hibernate.validator:*` 验证，5 个解析点全部命中）。
- **AC-2**：dss-gateway-support 及其上游模块链（`mvn compile -pl plugins/linkis/dss-gateway-support -am -DskipTests`）编译 BUILD SUCCESS。
- **AC-3**：业务代码零改动（git diff 仅含根 pom.xml 与文档文件）。
- **AC-4**：既有 exclusion 声明不被改动（7 个模块 POM 的 hibernate-validator exclusion 保持原样）。
- **AC-5**：不受本次变更影响的存量模块编译行为不变（selenium 相关的 dss-framework-orchestrator-server 编译错误经 A/B 基线对比确认为**预先存在**，与本变更无关——无 POM 变更的基线编译同样报错）。
- **AC-6**：Linux 构建环境（流水线）全量构建通过（本地 Windows 环境已验证受影响链路；全量构建以流水线为准，待测试环境部署时收口）。

## 四、范围外

- 不升级 javax.validation API 版本（保持 javax.validation:validation-api 2.0，不切 jakarta.validation）。
- 不改动 jersey-bean-validation、selenium 等其他依赖的版本。
- 不改动 7 个模块 POM 中的 hibernate-validator exclusion 声明。
- 不涉及前端组件与部署配置。

## 五、风险与回滚

| 风险 | 等级 | 缓解 |
|:-----|:-----|:-----|
| 6.0.x → 6.2.6 API 行为差异导致运行时校验异常 | 低 | 6.x 线内维护版本升级，javax.validation 2.0 API 不变；受影响模块（gateway-support/project-server/apiservice/scriptis）SIT 回归登录与参数校验主链路 |
| dependencyManagement 仲裁影响未预期模块 | 低 | 变更仅声明 `org.hibernate.validator:hibernate-validator` 单一 GAV，全仓库 tree 扫描确认仅 5 个解析点受影响 |

**回滚方案**：还原根 pom.xml 的 property 与 dependencyManagement 两处变更（单文件 revert），重新构建即可回到升级前状态；无数据/配置迁移，无不可逆操作。

## 六、测试关注点

1. **登录与鉴权链路**：dss-gateway-support 承载网关鉴权（hibernate-validator 用于请求参数校验），重点回归 DSS 登录、Token 校验、接口参数非法值拦截。
2. **工程与服务管理**：project-server / apiservice-server / scriptis-server 的表单提交、参数校验（@Valid/@NotNull 等注解触发路径）。
3. **依赖完整性**：SIT 部署后确认 lib 目录中仅存在 hibernate-validator-6.2.6.Final.jar，无多版本共存。

## 七、收口开发记录

### 7.1 变更清单

| 文件 | 变更类型 | 内容 |
|:-----|:---------|:-----|
| pom.xml（根） | 修改 | 新增 property `hibernate-validator.version=6.2.6.Final`；dependencyManagement 新增 hibernate-validator 仲裁条目 |

### 7.2 验证结果

| 验证项 | 命令/方法 | 结果 |
|:-------|:----------|:-----|
| 依赖仲裁（5 解析点） | `mvn -fae dependency:tree -Dincludes=org.hibernate.validator:*` | 5 个解析点全部 6.2.6.Final，BUILD SUCCESS |
| 受影响链路编译 | `mvn compile -pl plugins/linkis/dss-gateway-support -am -DskipTests` | BUILD SUCCESS（38 模块链） |
| 零业务代码改动 | `git diff --stat` | 仅根 pom.xml（文档另计） |
| A/B 基线对比 | stash POM 变更后同命令编译对比 | dss-framework-orchestrator-server 的 selenium（org.openqa.selenium）编译错误在无变更基线同样出现（8 行），确认为预先存在的本地环境问题，与本变更无关 |
| Linux 流水线构建 | 待 SIT 部署时收口 | 待验证 |

### 7.3 工单验证口径继承

沿用 REQ-02/03（c3p0 0.14.0 / netty 4.2.13.Final）工单验证口径：本地 Windows 编译验证 + 依赖树仲裁验证通过即视为开发自测通过；Linux 全量构建与 SIT 部署回归由测试环境部署环节统一收口（与 commit 1bd2b86cd 收口模式一致）。
