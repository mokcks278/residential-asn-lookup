# 家宽 ASN 查询怎么做：ASN 类型是 ISP 就一定是家宽吗？双 ISP 为什么还会翻车？（附美国住宅 ASN 速查表与 5 步自查法）

拿到一个 IP，想知道它是不是家宽，看三件事基本能定性：ASN 所有者的组织类型是不是 ISP、运营公司类型是不是 ISP、这个 ASN 的运营主体在目标国家是否真的经营家庭固定宽带。前两项在查询站上一眼可见，第三项要靠你自己判断，而它恰恰是“全绿标”翻车的地方。GTT、Cogent 这类骨干与机房网络在不少数据库里长期挂着 ISP 标签，Fourplex 这种商宽机房也能拿到一排绿色。

这篇讲四件事：家宽 ASN 查询具体看哪些字段、用什么工具交叉验证、美国主流住宅 ASN 的速查清单，以及下单买“住宅 IP”之前必须问清楚的几条限制。

## 选购速览：SixtyNet 的住宅 IP VPS 是什么货、多少钱

> SixtyNet 官网在售的住宅 IP 产品是洛杉矶机房的 KVM VPS，分三条线：Residential 系列（2 核 2G 起，年缴 US$260）、IRVINE-PRO 系列（带 AS9929 中国优化，年缴 US$350 起）、LAX 系列（带 DDoS 防护，年缴 US$200 起，页面未标 Residential IP）。单人单账号用途，Residential-STARTER 的 2 核 2G / 5TB 就够；要同时跑多个浏览器环境或做数据采集，4 核 4G 的 MICRO 起步更稳。官网明确写了住宅 IP 产品**不开放 80 和 443 端口**，建站用途直接排除。
>
> 👉 [查看 SixtyNet 住宅 IP VPS 当前价格与库存](https://sixtynet.net/aff.php?aff=39)

## 全部套餐与官网价格

下面这张表按 SixtyNet 官网 vps-hosting 页面当前展示的套餐整理，价格是页面标注的美元标价与年缴价，折扣幅度 13% 到 17% 不等。官网以年缴为结算口径，页面上没有单独列月付价。

| 套餐 | CPU / 内存 / 硬盘 | 流量 | 标价 → 年缴 | 购买 |
| --- | --- | --- | --- | --- |
| Residential-STARTER | 2 核 / 2G / 40G NVMe | 5TB | US$300 → US$260 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 核 / 4G / 80G NVMe | 10TB | US$540 → US$460 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 核 / 8G / 160G NVMe | 20TB | US$1,020 → US$860 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 核 / 16G / 320G NVMe | 40TB | US$1,980 → US$1,660 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-STARTER | 2 核 / 2G / 40G NVMe | 5TB | US$420 → US$350 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-MICRO | 4 核 / 4G / 80G NVMe | 10TB | US$660 → US$550 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-STARTER | 2 核 / 2G / 40G NVMe | 5TB | US$240 → US$200 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 核 / 4G / 80G NVMe | 10TB | US$480 → US$400 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 核 / 8G / 160G NVMe | 20TB | US$960 → US$800 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 核 / 16G / 320G NVMe | 40TB | US$1,920 → US$1,600 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | 100M 基础网络，页面未列 CPU/内存 | 未标 | US$3,000 → US$2,500 | [选此套餐](https://sixtynet.net/aff.php?aff=39) |

表里三组套餐的差别不只在配置。Residential 系列标注 Residential IP，主打住宅出口；IRVINE-PRO 在同一基础上加了 AS9929 中国优化，并写明“拒绝所有外部探测与扫描，未配置前外部无法访问，只有白名单或端口转发设备能连”，且**该产品退款只退到网站余额**；LAX 系列带 DDoS 防护，页面没有标注 Residential IP，买之前最好先跟客服确认出口属性。China Unicom-Premium 是 AS9929 的 BGP 线路产品，与家宽完全是两回事，放在这里只是补齐官网在售清单。

另外页面还有大硬盘的存储型配置，一档是 4 核 / 4G / 300G + 200G RAID10 赠送空间 / 10TB 流量，一档标为 LAX-Storage-1TB，8 核 / 8G / 700G + 300G RAID10 赠送空间 / 15TB 流量，标价 US$840、年缴 US$700。这两档同样没有标注住宅 IP。

价格会和旧测评对不上。2024 年 8 月的一篇第三方测评里，同规格的住宅 VPS 标的是 US$20、40、80、160 每月；2025 年 10 月的另一篇测评给出单 ISP 版 US$15 起、Cox 住宅 IP 每月加 US$5。官网现在的口径是年缴套餐价，跟当年的月付报价不是一套算法，下单以官网页面为准。

## 家宽 ASN 查询看哪几栏

先说结论：一个 IP 要过四道关才算家宽。

**第一道，ASN 所有者类型是 ISP。** IPinfo 给每个 ASN 标了“拥有该 ASN 的组织类型”，取值只有五个：isp、hosting、business、education、government。isp 对应互联网服务商，hosting 对应托管机房。

**第二道，运营公司类型也是 ISP。** 这一栏在多数查询站上和第一栏并排显示，两栏都绿，才有“双 ISP”这个说法。

**第三道，这两个主体必须是当地运营商。** 美国 IP 的 ASN 所有者和运营公司得是美国本土的接入运营商，比如 Comcast、Charter、AT&T、Verizon、Cox，而不能是某个在别处注册、把这段地址广播过来的转售商。广播 IP 在这一关就会被刷掉。

**第四道，也是最容易被跳过的一道：这个 ASN 的运营主体在目标市场真的经营面向家庭用户的固定宽带业务。** 这一条不是某家查询站能给出的标签，得回到运营商的实体信息上去判断。

第四道关为什么必要，看 AT&T 的两个法人就明白：

|  | AT&T Mobility LLC | AT&T Services, Inc. |
| --- | --- | --- |
| 业务领域 | 无线通信（移动电话、数据服务） | 企业服务、互联网骨干、网络基础设施 |
| 主要客户 | 普通消费者与企业用户 | 企业与机构客户 |
| 网络类型 | 5G、LTE 等无线网络 | 固网与骨干（光纤、Tier-1） |
| 定位 | 移动通信市场 | 企业级服务与网络基础设施 |

一个 IP 挂在 AT&T Mobility 名下，两栏可能都是 ISP，也是美国本土运营商，但它来自移动网络而不是拉进家里的固定宽带。挂在 AT&T Services 名下、企业类型显示 Enterprises 的，是公司拉的那根电信宽带，也就是商宽。两种情况在查询站的绿标上和真家宽长得一模一样。

还有一层现实，做家宽辨别教程的作者自己也承认：市面上能买到的所谓家宽，绝大多数在机房里，真正拉进住户家中的线路要么得托当地朋友办，要么找代办入户的商家，价格不便宜。

## 5 步查完一个 IP

**第 1 步，从目标出口去查。** 用你要检验的那条代理或 VPS 的出口访问 IPinfo 的 JSON 接口，而不是在本机浏览器里查。这一步错了，后面全白做。

**第 2 步，读 org 字段。** 它由 ASN 编号加网络名称组成。名称是面向个人用户的运营商，说明是家宽类网络；名称是云服务或托管公司，说明是机房。

**第 3 步，读 ASN type。** 就是上面那五个取值。这里有个必须记住的限制：**这个类型描述的是拥有 ASN 的组织，不是对每一个 IP 的保证**。同一个 ASN 底下可以既有家庭用户地址，也有企业专线和机房段，标签只说明“谁拥有这个 ASN”，不说明“这个地址分给了谁”。

**第 4 步，回查运营主体业务。** ASN 名称对应的公司，在当地有没有面向家庭用户的固定宽带、家庭互联网业务。有，才过第四关。

**第 5 步，用 PTR 和路由做第三层验证。** 这是社区里流传的土办法，但有效。美国住宅宽带的 PTR 常见 `comcast.net`、`hsd1.<州名>.comcast.net`、`rr.com`、`spectrum.com`、`att.net`、`verizon.net`、`cox.net`、`frontiernet.net` 这类域名。做路由追踪时，家宽节点路径里常出现 `hsd1`、`subnet`、`dynamic`、`pool` 这类关键词，暗示这是家庭动态分配段。机房 IP 的 PTR 通常指向云厂商的规划域名，路径干净得像一条直线。

多源比对能省不少事。deerstack 这类工具会把十几家数据库的“使用类型”和“公司类型”列成一张表，判断不一致时能直接看到分歧在哪一家；它还会给出该 ASN 下家宽、机房、商业 IP 各占多少比例，以及这个 ASN 的流量里真人和机器各占几成，这比单看一个绿标有用得多。IPLense 的专业模式把包括 IPinfo、IPLocate、IPAPI 在内的 6 家数据库结果并列展示，同样是为了让你看见分歧而不是看见结论。

分享截图时注意打码。deerstack 的 IP 旁边有眼睛按钮，点一次保留前两段做半打码，再点一次连 IP 段、反向解析、坐标一起换成星号，打码状态下导出的图片也是打码的。IPLense 的结果页有“隐藏 IP”和“下载 PNG”，发公开渠道前先隐藏。

这些标签只是用来筛第一层。SixtyNet 这类产品的真实出口属性，还得你自己按上面 5 步走一遍，别只看商家页面上写的“Residential”。👉 [按年缴价开通 SixtyNet 住宅 IP VPS 后自行验证出口](https://sixtynet.net/aff.php?aff=39)

## 假家宽图鉴：那些全绿的 IP

**Fourplex。** 论坛帖直接点名，是商宽机房，但很多测试站显示为家宽。

**GTT、Cogent。** 两家都是骨干网与机房业务出身，却喜欢被各家数据库标成绿色家宽。另一份 2026 年 9 月的服务商文档也承认，GTT 和 NTT 的 IP 在大部分主流数据库中仍然显示为 ISP。两家独立来源指向同一个结论：ASN type 显示 ISP，离“这是家宽”还有距离。

**Ping0 的双向误判。** 做家宽教程的作者对它评价很直接：家宽显示仅供参考，实际上不值得参考，很多家宽显示机房、机房显示家宽，不如其他数据库准确。他举的反例是 HiNet：Ping0 显示 IDC，但那个 IP 是双 ISP，HiNet 又确实是台湾当地的中华电信，按他的标准算家宽。所以这类标签既会漏判也会误判，方向还不固定。

**双 AT&T 也不保险。** 同一个论坛帖里提到，即便显示双 AT&T 也未必是家宽，具体还要看价格和路由。

这几条放在一起，指向的操作原则只有一句：任何单一数据库的“家宽”标签都只能当第一层筛，要过四道关、要多源比对、要看 PTR 和路由。

## 美国主流家宽 ASN 速查表

下面这份清单来自社区整理，不是官方注册数据，命中的只能说明“大概率是住宅宽带运营商”，具体 IP 仍要按 5 步走一遍。

| 运营商 | ASN | PTR 特征 |
| --- | --- | --- |
| Comcast Xfinity | AS7922 | `comcast.net` / `hsd1.<state>.comcast.net` |
| Charter Spectrum | AS33363、AS20115 | `rr.com` / `spectrum.com` |
| AT&T Internet | AS7018 | `att.net` / `lightspeed.sntcca.sbcglobal.net` |
| Verizon Fios/DSL | AS701、AS702、AS19262 | `verizon.net` |
| Cox Communications | AS22773 | `cox.net` |
| RCN / Astound | AS6079 | `rcn.com` |
| Frontier | AS5650、AS22677 | `frontiernet.net` |
| Mediacom | AS30036 | `mediacomcable.com` |
| WOW! | AS12083 | `wowway.com` |
| Suddenlink / Optimum | AS19108 | `suddenlink.net` / `optimum.net` |
| Optimum / Altice USA | AS6128、AS11804 | `optimum.net` |
| T-Mobile Home Internet | AS21928 | `tmobile.net` |
| Starlink | AS14593 | `starlinkisp.net` |
| HughesNet | AS6629 | `hughes.net` |
| Viasat | AS30060 | `viasat.com` |

注意表里出现了 T-Mobile Home Internet 和 Starlink 这类固定无线接入，它们把家庭宽带做成了无线形态，和 AT&T Mobility 的移动数据不是一回事。同样是无线出身，业务性质差很远，这也是第四关必须回查运营主体业务的原因。

## SixtyNet 的“双 ISP”该怎么看

关于 SixtyNet，公开可查的讨论不多。2025 年 8 月的一个论坛帖在列举伪家宽时提了一句：即便显示双 AT&T 也未必就是家宽，“像 sixtynet 那种就是这种情况”，并建议看价格和路由。这条发言没有附测试截图和具体数据，属于个人经验判断，不能当成定论。

但它指到的技术点是真实存在的。2024 年 8 月的一篇第三方测评显示，当时那个“AT&T Mobility ISP Residential VPS”系列用的就是 AT&T Mobility 的 AS，IPinfo 显示为双 ISP，归属洛杉矶。按上面第四关的标准，AT&T Mobility 是无线通信主体，它名下的地址要通过“是否经营家庭固定宽带”这一关，需要额外的证据，光看双 ISP 绿标不够。

产品线后来有变化。2025 年 10 月的另一篇第三方测评测的是 Cox Communications 住宅 IP，同样显示双 ISP，Cox 是正经的固网家宽运营商，这一条比 AT&T Mobility 站得住。测评同时提到官方屏蔽 PING、屏蔽 80 和 443 端口，多个数据库判定为原生美国 IP、家宽属性。

所以判断 SixtyNet 具体某个套餐值不值，取决于它给你的那段 IP 挂在谁名下。拿到 IP 之后按 5 步走一遍，比看商品页上的“Residential”四个字母靠谱。

## 下单前必须问清楚的五件事

**一、端口限制。** SixtyNet 官网写明住宅 IP 产品不开放 80 和 443。要用域名对外提供网站服务的，这条直接否决。

**二、退款形式。** IRVINE-PRO 系列的退款只退到网站余额，不是原路退回。介意这点的先看清楚再付。

**三、IP 是否独享、租期内是否固定。** 市面上的静态住宅 ISP 有明确的行规可参照：某服务商的规则是租 30 天及以上独享，整个租期内只属于你、不轮换；30 天以内只承诺“IP 是固定的”，不承诺独享。买之前问清楚自己这一单落在哪一档。

**四、判定口径以首次交付为准。** 另一家服务商在 2026 年 9 月更新的标准里写得很清楚：产品是否符合交付标准，按首次交付时的查询结果、系统记录和可验证资料判断，交付后某家数据库更新或重新分类，不会反向改变首次交付结果。这条对买家的意义是，收货当天就要把查询结果截图存好，后面扯皮时这是唯一凭据。

**五、价格参照。** 静态住宅 ISP 的市面参考价大致是每 IP 每天 US$0.50、30 天 US$7.99、90 天 US$23.97，按 IP 租用，最小 1 个 IP 1 天。拿这个尺子去量任何一家的报价，贵出几倍的要能说出贵在哪。

## 谁其实不需要家宽

做家宽教程的作者有个说法值得转述：从需求出发，大部分人不需要家宽，就像家里买车不会去买辆大巴。真正需要住宅 IP 的场景很窄，平台风控把机房段整段拉黑的账号运营、需要住宅出口的流媒体与电商环境、少数做地域化数据采集的活。只是搭网站、跑 API、做中转，机房 IP 又快又便宜，硬上住宅 IP 是花钱买限制。

确定自己要买，选择规则可以简化成三条：

- 单人单账号、预算优先：Residential-STARTER，2 核 2G / 5TB，年缴 US$260。
- 多环境并行、要国内访问质量：IRVINE-PRO-STARTER，多花 US$90 换 AS9929 优化，年缴 US$350，代价是退款只退余额。
- 要 DDoS 防护且能接受出口属性待确认：LAX 系列年缴 US$200 起，但页面没标 Residential IP，下单前先问。

最后提醒一句，付款前把收货 IP 的 ASN 所有者、运营公司、ASN type 三栏截图存好，这是你日后唯一能拿出来的证据。👉 [前往 SixtyNet 选择住宅 IP 套餐](https://sixtynet.net/aff.php?aff=39)
