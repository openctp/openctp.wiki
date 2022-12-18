[vn.py](https://zhuanlan.zhihu.com/p/400831574)、[MT5CTP](https://www.zhihu.com/people/mt5ctp)、[TextTrader](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/TextTrader)、[WonderTrader](https://link.zhihu.com/?target=https%3A//github.com/wondertrader/wondertrader)、[QUANTAXIS](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/openctp)（对接中）、[快期](https://zhuanlan.zhihu.com/p/376482285)、[交易开拓者](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s/2zZXMzmsxYxbqYqf-DeUQQ)、[鑫程序化交易系统](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s/PSdeCl-4gvnAnmcW2b6NVA)、[CTPCOM](https://link.zhihu.com/?target=https%3A//gitee.com/topview999/TopViewQHTCtpCom)等交易终端及许多开发者自研的交易客户端都已经顺利接入到了openctp平台，[CTP开放平台](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/tradenow)的相关技术也通过了实践的演练，得到了众多投资者的认可，为了让大家更好地了解CTP开放平台，也为了让其他CTP开发者们少走些弯路，决定写一篇较为详细的干货《CTP接口开发葵花宝典》，通讲CTP交易及行情接口开发的各项常用技术以及[openctp](https://zhuanlan.zhihu.com/p/572330748)相关开发技术。

本篇不叙述CTP柜台的产品介绍，将直接讲解CTP接口开发的技术细节，适合的人群包含CTP开发者、具备一定开发能力的从业者，初、中级开发者可以从中学习一些知识，少走些弯路，高级开发者可以将此作为参考资料，在需要的时候翻阅，本篇内容将不断修正与补充，建议收藏。

CTP开发接口的大多数介绍都是针对某些函数接口逐一讲解，这个编排显得比较单调乏味，这里换个调调，以具体应用、开发目的、特性为主线，结合不同产品讲解各种应用场景下需要注意的一些开发事项，力求讲的有意思一点。

# 客户端/服务端

从部署的角度考虑，CTP程序可以分为传统客户端、量化客户端、机构交易系统、量化服务程序等。

传统客户端、量化客户端等基本都不带数据持久化功能（交易数据），资金、持仓等信息需要在每次启动程序时进行查询，而带数据库的机构交易系统等服务端程序则基本不需要查询资金、持仓等信息，只需要接收完整的订单、成交数据就可以自己计算出资金、持仓。

在CTP的流订阅方面（SubscribePrivateTopic/SubscribePublicTopic）对于绝大部分客户端都不会用到THOST_TERT_RESUME（断点续传）模式，因为你客户端重启后交易数据也就没了，怎么断点？所以要么用RESTART（从起始点开始重发），要么用QUICK（从登录时点开始发）。RESTART模式下你可能没法知道什么时候已经算收完了之前的单子，而QUICK模式下，你需要查询之前的订单，而查询结束是有标志告诉你的，所以这里也是需要根据不同的场景作选择的。RESTART模式下你是不需要判断重复的成交单的，因为这个流水账不会发重复的成交单给你，但是如果你用QUICK，则可能需要去作去重判断。另外不管你用什么模式，这个选项仅作用于第一次登录，后面如果网络中断又恢复了，在CTP的自动重连模式下完成新的登录后，也会自动帮你进行断点续传。

# 开发难度
从开发级别上考虑，CTP程序可以分为初级、中级、高级，初、中级的考量是有没有采用推送机制，初级主要使用轮询来获取资金、持仓等信息，中级则使用推送的订单、成交信息自己实时计算资金、持仓等信息，TextTrader属于中级应用，快期属于高级应用，连持仓明细都是自己按交易所先开先平等规则处理，所以持仓均价等与柜台都是完全一致的。

# 基本功能
交易软件最基本的功能包含账号管理（登录、修改密码、登出）、交易（下单、撤单、资金计算、持仓计算、订单管理等）、资金管理（出金、入金）。

# 费用计算
对于绝大多数投资者而言，交易的目的就是赚钱，就是高抛低吸赚差价，对于产业客户来说保值可能是其初忠，无论目的是什么，如何计算投入、收益都是最基本的需求，CTP提供了各种费用计算相关接口，如查询保证金率、查询手续费率等。

# 仓位计算
仓位计算很简单，开仓仓量增加，平仓仓量减少，对于上期所及能源中心有今仓的就操作对应的今仓，未成交的平仓单要冻结相应的持仓，撤单要释放相应的冻结仓位。

# 资金计算
资金计算也不难，期货的资金计算相比股票要简单很多，股票有分红、增发等功能，资金计算相对较为复杂，期货最简单的一点是每天都是一个全新的开始，持仓盈亏每天都从0起步，即相对上日结算价计算，这就是期货的每日无负债结算制度，每天为以结算价将你的持仓盈亏汇同平仓盈亏一次性划转到可用资金上，如果你赚了很多钱，结算前这部分盈利没有体现在可用资金上，而是体现在浮动盈亏上，浮动利润是不允许用来开新仓的，可能在国外这方面的规则会有不一样，但是国内就是这么规定的，你可以认为是国内的风险控制体系不够灵活。但是结算后在下一个交易日，这部分浮盈会结算到你的可用资金上，所以下一交易日开始就可以用它来开新仓了。

股票为全额交易，买了多少股就要按成交价全额支付款项，也就是没有杠杆，但是股票也有融资融券，既可以做空也可以加杠杆做多，只是杠杆不高，大概1:1吧，但是期货可以1:10～1:100，10倍左右杠杆是大多数期货品种的规格，国债期货则有100倍杠杆，也是因为它波动极小，国债利率极小可能会一天波动超1%，所以收1%的保证金基本也够应对可能的风险了。

# 平今平昨
期货实行T+0保证金交易结算机制，保证金交易很容易爆仓，房贷就是保证金交易，首付三成，假如房价跌三成，那么这笔投资就亏得一干二净了，假如跌四成，那么房子即便被银行收回还要倒欠房价的10%，所以保证金交易对于经纪商来说最重要的是投资者的风险防范，期货的每日无负债结算就是每天大家把账目算算清，亏了不剩几个钱的要补钱，就是追加保证金，否则可能被经纪商强制平仓。

CTP在平仓这块有个巨大的坑，极其不严谨，作为一个大额交易平台，不应该的。国内几家交易所的交易指令除了平今就全部是平仓，根本不存在“平昨”指令，也只有上期所及其旗下的能源中心有平今指令，但是CTP似乎对上期所之外的交易所也能用平今，不管哪个交易所，你用“平昨”它也能下单成功，比如对于大连的仓量，你只有今天新开的仓，但是你发个平昨单，也能成功，我操，这是个什么鬼，你说你能自动转换，谁要你转换，你应该完全遵循客户的指令去按照交易所规则去处理。这种混乱的平仓规则对自动开平也是个麻烦的地方，自动开平需要精准的开平行为，混乱的行为还怎么自动？一团浆糊。

# 故障恢复机制
作为一个网络应用，比较典型的场景是断线重连，CTP的接口自带断线重连机制，只需要继承回调类CThostFtdcTraderSpi，并重载OnFrontConnected()及OnFrontDisconnected()函数，即可得知网络断线与恢复信息。

# 坑
只能说坑很多，网上也有很多各种踩坑的贴子，但是也跟每个人的相关业务与技术掌握程度有关，幸福的家庭大多相似，不幸福的家庭各有各的不幸，如果有什么问题可以关注我们[openctp](https://zhuanlan.zhihu.com/p/572330748)公众号，我们也有相应的技术交流群，如果想更快解决问题，我们还提供技术咨询与培训服务。

对于[openctp](https://zhuanlan.zhihu.com/p/572330748)的支撑系统TTS来说，最大坑是持仓、持仓明细相关的处理，我们原先的表没有对多空方向分记录处理，每个合约只有一条记录，多仓、空仓相关信息都记在一条记录里，只是用不同的字段而已，如果不是要提供CTPAPI兼容的接口，这样做也没有问题，CTP定义了非常多的可能对一般开发者没什么用的字段，比如持仓中有开仓冻结（开仓冻个锤子？），我们只需要平仓时冻结一下，以免后面的平仓超出了持仓总量，然后它的字段命名又让人很困惑，多头冻结，空头冻结，不多说，我想应该都懂的。这方面的细节可以参考景色、秋水大佬们的文章。然后持仓明细的数量在结算后只剩下未平量，持仓明细里其实是少了一个原开仓量字段，否则你可能还以为这笔持仓明细原先就开了那么几手呢，TTS里是记录了原开仓量、累计平仓量，所以在这一块也是一个坑，CTP持仓明细里的CloseVolume也只是当天Close的量，不是累计量。

# openctp的技术
[openctp](https://zhuanlan.zhihu.com/p/572330748)的模拟交易环境使用的是自研的TTS交易系统，该系统提供了一套与CTPAPI完全兼容的接口，用户只需要下载相应版本（6.3.15~6.6.7）覆盖掉自己CTP程序目录下的ctp动态库即可连接[openctp](https://zhuanlan.zhihu.com/p/572330748)的TTS系统。[openctp](https://zhuanlan.zhihu.com/p/572330748)的模拟账号申请也极其简单，只要关注openctp公众号就会立即为你创建一个7x24模拟账号和一个仿真账号，与simnow的部署目的基本相同，但是openctp的7x24与仿真环境完全独立，并且都是7x24可连，其中7x24环境会不停重放某个交易日的行情以便用户调试和学习。

openctp除了自身的模拟环境提供了CTPAPI兼容接口，对华鑫证券奇点柜台、中泰证券XTP柜台、东方财富EMT柜台、腾讯行情、新浪行情等各大主流开放式接口的柜台都提供了CTPAPI兼容接口，你的CTP程序不用修改代码即可以用于连接各大股票柜台进行股票交易。

很多年前写的一款采用VI编辑器命令习惯的命令行交易客户端[TextTrader](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/TextTrader)现在也开源了，想验证openctp的CTPAPI兼容接口的，可以使用这款程序去玩一下，已经测试了华鑫证券奇点柜台、中泰证券XTP柜台、东方财富EMT柜台、腾讯行情、新浪行情等各个通道的CTPAPI兼容接口。

关于CTPAPI接口详细用法，特别推荐景色、秋水大佬们的文章，链接在下面的资料列表中有列，写得非常详细非常专业，我也常常拜读。

# openctp运行环境监控系统
我们提供一个实时监控各大柜台运行状态的网站，哪套柜台环境开着哪套关了，一目了然，各项都可以点击进去查看各柜台的相关介绍，地址是：[CTP开放平台运行环境监控](https://link.zhihu.com/?target=http%3A//121.37.80.177%3A50080/detail.html)。


# CTP接口开发相关参考资料
- [景色大佬的CTP接口开发技术讲解](https://www.zhihu.com/column/QuantRoad2019)
- [秋水大佬的CTP接口开发技术讲解](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/mp/appmsgalbum%3F__biz%3DMzAxOTQ2ODA3OA%3D%3D%26action%3Dgetalbum%26album_id%3D1501810151681523713%26scene%3D173%26from_msgid%3D2247483738%26from_itemidx%3D1%26count%3D3%26nolastread%3D1%23wechat_redirect)
- [krenx的CTP柜台系统相关技术讲解](https://www.zhihu.com/column/c_1356686503654109184)
[vn.py的CTP接口论坛](https://link.zhihu.com/?target=https%3A//www.vnpy.com/forum/forum/5-ctp)
- [公众号“CTP开放平台”](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzk0ODI0NDE2Ng%3D%3D%26mid%3D2247483659%26idx%3D1%26sn%3D20d85106f06531bc2246241467c7d71b%26chksm%3Dc36bdaa2f41c53b4402e0e2fa4e4a12c38f977196f787914ddbf234444cf0d3056f984df688f%26token%3D201078644%26lang%3Dzh_CN%23rd)
- [CTP开放平台github](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/openctp)
- [CTP开源交易客户端TextTrader](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/TextTrader)
- [开放新浪行情CTPAPI接口源码](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzk0ODI0NDE2Ng%3D%3D%26mid%3D2247484626%26idx%3D1%26sn%3D45445211a13e2b9cc7303a105165964f%26chksm%3Dc36bdf7bf41c566dcdc1f46259e2aee8158b05e148e7ec5e5818e808af9aa927bd969c696c4c%26scene%3D21%23wechat_redirect)
- [开放腾讯行情CTPAPI接口源码](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzk0ODI0NDE2Ng%3D%3D%26mid%3D2247484606%26idx%3D1%26sn%3D270ba6034d9e45334642236dc315b16e%26chksm%3Dc36bdf17f41c56011a5a3bf974022c13f53b21b0cad35d43ea85130748152b4f0739e02f7a0e%26scene%3D21%23wechat_redirect)
- [开放华鑫证券奇点柜台CTPAPI源码](https://zhuanlan.zhihu.com/p/588496661)
- [CTPAPI哪些字段可以用来标识订单？](https://zhuanlan.zhihu.com/p/461809304)
- [CTP接口开发文档](https://link.zhihu.com/?target=https%3A//github.com/krenx1983/openctp/tree/master/docs)
- [如何使用CTP开放平台提供的各项能力](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzk0ODI0NDE2Ng%3D%3D%26mid%3D2247484094%26idx%3D1%26sn%3D97bd791622333886260bf767bea40db1%26chksm%3Dc36bd917f41c50016b676b5f5b11f899aea889cd9b10e6724c7fee0ad443f31351f87ff5a4d2%26token%3D1790747698%26lang%3Dzh_CN%23rd)
- [连接openctp报错4097的解决方法](https://zhuanlan.zhihu.com/p/453332727)
- [发布一批CTP链路检测工具](https://link.zhihu.com/?target=https%3A//mp.weixin.qq.com/s%3F__biz%3DMzk0ODI0NDE2Ng%3D%3D%26mid%3D2247484049%26idx%3D1%26sn%3Dae3b799bc8097750b9bb50f4e1461c07%26chksm%3Dc36bd938f41c502e194d7135844db328694c9f791797de5dfc72f5290924359309114d4881e2%26token%3D1790747698%26lang%3Dzh_CN%23rd)
- [CTP开放平台运行环境监控](https://link.zhihu.com/?target=http%3A//121.37.80.177%3A50080/detail.html)