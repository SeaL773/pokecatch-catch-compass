<div align="center">

<img src="https://pokecatch-online.app/assets/items/poke-ball.png" width="72" alt="精灵球">

# PokeCatch 工具箱

**[Poke'Catch](https://pokecatch-online.app/) 的工具箱面板：自动重玩帮你抓，提前看到下一只野生异色和游戏城的结果，为地下通道配队，每场对战前算好胜率。**

[English](README.md) · **简体中文**

<br>

[![安装 PokeCatch 工具箱](https://img.shields.io/badge/%E5%AE%89%E8%A3%85-PokeCatch%20%E5%B7%A5%E5%85%B7%E7%AE%B1-f4c430?style=for-the-badge&logo=tampermonkey&logoColor=f4c430&labelColor=1c2030)](https://raw.githubusercontent.com/SeaL773/pokecatch-tools/main/pokecatch-catch-compass.user.js)

![Tampermonkey](https://img.shields.io/badge/Tampermonkey-%E6%94%AF%E6%8C%81-45c4d9?style=flat-square)
![Violentmonkey](https://img.shields.io/badge/Violentmonkey-%E6%94%AF%E6%8C%81-45c4d9?style=flat-square)
![自动操作需手动开启](https://img.shields.io/badge/%E8%87%AA%E5%8A%A8%E6%93%8D%E4%BD%9C-%E9%9C%80%E6%89%8B%E5%8A%A8%E5%BC%80%E5%90%AF-8b7be8?style=flat-square)
[![版本](https://img.shields.io/github/v/release/SeaL773/pokecatch-tools?style=flat-square&color=4cc96a&label=%E7%89%88%E6%9C%AC)](https://github.com/SeaL773/pokecatch-tools/releases)
[![Stars](https://img.shields.io/github/stars/SeaL773/pokecatch-tools?style=flat-square&logo=github&color=f4c430)](https://github.com/SeaL773/pokecatch-tools/stargazers)
[![License](https://img.shields.io/github/license/SeaL773/pokecatch-tools?style=flat-square&color=6b7594)](LICENSE)

觉得好用的话，请到 [GitHub 点个 Star](https://github.com/SeaL773/pokecatch-tools)，让更多玩家找到它。

</div>

> [!WARNING]
> **按游戏规则，本工具属于作弊工具。** 从 Poke'Catch v0.6.0 起，替你玩的工具、提前读取抽取结果的工具都算作弊，本工具两样都有：自动模式替你玩，各种预测提前读取抽取结果。一旦确认作弊，存档清零（账号保留）；再犯，或清零的存档又回来，永久封号。作弊得来的宝可梦不能再交换出去，拿去交换也算作弊。使用风险自负，另见[须知](#须知)。

## 功能一览

<table>
<tr>
<td width="33%" valign="top">
<img src="docs/chapter-zh.png" width="100%" alt="本章页：灰色徽章的路线上标出走路草和皮卡丘可能出现的步，下面本章宝可梦里这两只设为目标">
<p><b>本章</b><br>本章现在会刷出什么，路线上标出目标所在的步。设好目标，它会一直重玩到目标出现。还能预览后面三章的新宝可梦、礼物、交换、道具和道馆等级上限。</p>
</td>
<td width="33%" valign="top">
<img src="docs/queue-zh.png" width="100%" alt="追捕页：本轮路线标出皮卡丘所在的步，队列里有皮卡丘、小拳石和蚊香蝌蚪，各自写着在哪一章抓">
<p><b>追捕</b><br>捕捉队列：自动去最适合的章节，反复重玩到抓到为止。也列出游荡神兽。「超级石」页追你加入的超级石，普通或异色：章节超级团体战出现时先去打，没有就去掉落的地方刷，并显示每块还要赢几场。</p>
</td>
<td width="33%" valign="top">
<img src="docs/dex-zh.png" width="100%" alt="图鉴页筛选龙属性：已收录 40/721，已拥有 30，共 38 种；迷你龙和哈克龙曾有现缺，各有加入按钮，快龙已拥有，刺龙王有加低阶按钮">
<p><b>图鉴</b><br>完整图鉴，计数和游戏一致：已收录，以及现在拥有。列出每种宝可梦的所有获取途径，一键把它或它的低阶加入队列。</p>
</td>
</tr>
<tr>
<td valign="top">
<img src="docs/stones-zh.png" width="100%" alt="超级石视图：搜索框下是地区、状态和途径三个筛选，途径选了野生掉落，共 16 块；妙蛙花进化石已获得，喷火龙进化石 X 已加入队列，其余可加入">
<p><b>超级石</b><br>全部 42 块超级石，可切换看普通或异色，标出已获得的，并列出每块的获取途径：野生掉落、物品点、剧情赠送、地下通道、对战塔、培育屋、团体战和推币机。还没拿到的，显示团体战和野生掉落各还要赢几场；胜场记在存档里，团体战这次打不完，下次出现接着算。和宝可梦一样可以搜索，并按地区、状态和途径筛选。野生掉落或章节超级团体战给的，可以加入追捕页的超级石列表；卡洛斯联盟前加入的，打完联盟才开始。</p>
</td>
<td valign="top">
<img src="docs/shiny-zh.png" width="100%" alt="异色页：第 2603 场异色能抓到哪些，上面可以切换后面几场异色，走路草、小拳石、鲤鱼王和蚊香蝌蚪各有一个选定按钮">
<p><b>异色</b><br>下一只野生异色，以及它能是哪些宝可梦，包括吃了包里的樱子果、墨莓果、蕉香果或谜芝果后能遇到的。选定一只，<b>异色定位</b> 会让异色落在它身上，需要的果子也会到时吃。已有它的异色，或已有同一进化链里能进化或孵出它的异色，会标出「已有」。</p>
</td>
<td valign="top">
<img src="docs/casino-zh.png" width="100%" alt="游戏城页的老虎机：每个倍率一张卡片，写着每转的花费、距下一个 777、BAR 和小奖还有几转，以及钱够转几次">
<p><b>游戏城</b><br>每个倍率接下来的老虎机结果，以及弹珠台中间的洞接下来给什么。</p>
</td>
</tr>
<tr>
<td valign="top">
<img src="docs/pusher-zh.png" width="100%" alt="推币机视图：最佳位置离左边 49%，每枚平均返还 2.7 代币，各位置的平均返还，下面是按建议投一枚、自动投币和保留代币 5000">
<p><b>推币机</b><br>打败卡洛斯联盟后开放。在台面的副本上算出往哪儿投最好。它也能在合适的时机替你投：按一下投一枚，或打开「自动投币」，投到代币剩下你保留的数为止。</p>
</td>
<td valign="top">
<img src="docs/mining-zh.png" width="100%" alt="地下页：今天的栏位，下面是派遣建议：1 号栏位现在派去坑道，三只宝可梦的队伍、约 103 层和平均晶洞数">
<p><b>地下</b><br>出发前为每个栏位的下一条通道推荐队伍，层数和奖励只是估算。出发后可看服务器已定的奖励；挖矿记录按游戏日翻页，每次写着实际到达的层数和带回的晶洞。</p>
</td>
<td valign="top">
<img src="docs/battles-zh.png" width="100%" alt="对战页的开荒：闪焰队这一关等级上限 62。现在的等级下，当前队伍胜率 0%；练到 62 级后，当前队伍 25%，最佳队伍 37%，头像上标着还要练几级，旁边有应用按钮。">
<p><b>对战</b><br>传说区域、精英、联盟、活动和超级团体战的胜率，以及 PC 里最好的队伍，一键应用。<b>开荒</b> 规划剧情里接下来的三关（道馆、联盟成员，以及没有道馆的章节的首领）；打到联盟后，固定规划联盟的全部关卡，直到打通联盟。按整章算，路上的野生宝可梦和训练家都算在内。会显示当前队伍现在和练到等级上限后的胜率、练到上限后的最佳队伍，以及最值得抓的宝可梦和礼物该选哪只。</p>
</td>
</tr>
</table>

异色页里还有 **孵蛋**：孵化器里的蛋和培育屋接下来生的蛋，以及下一颗喂了靛莓果才异色的蛋和什么时候喂。每个区块的 **?** 都有说明。

## 安装

1. 先装一个油猴管理器：[Tampermonkey](https://www.tampermonkey.net/) 或 [Violentmonkey](https://violentmonkey.github.io/)。手机上要用能装它的浏览器，比如安卓上的 Firefox。
2. 点击 **[安装 PokeCatch 工具箱](https://raw.githubusercontent.com/SeaL773/pokecatch-tools/main/pokecatch-catch-compass.user.js)**，在管理器弹出的页面里确认。
3. 打开或刷新 [Poke'Catch](https://pokecatch-online.app/)，点右下角的红色工具箱按钮。按钮和面板（按住标题栏）都能拖动。

> [!TIP]
> Chrome 或 Edge 装完没反应的话，打开扩展的详情页，开启 **允许用户脚本**（Allow User Scripts）。

之后由管理器自动更新。**设置**（滑块按钮）里能看到当前版本，点 **检查更新** 马上检查。每个版本改了什么，见 [Releases](https://github.com/SeaL773/pokecatch-tools/releases) 页面。

## 自动操作

没确认当前规则时，自动操作会暂停，包括旧版已经打开的开关。点面板里的 **我知道了** 后，只有已开启的模式或开关才会运行。设置里的 **风险说明** 可以随时重读。

| 模式 | 作用 |
| --- | --- |
| **关** | 不自动重玩或追队列；异色页的开关和「追捕超级石」独立。 |
| **目标** | 本轮走过最后一个目标所在的步就重玩本章，直到抓到目标。 |
| **道具** | 走过本章最后一个道具点后重玩。 |
| **第 N 步** | 走过第 N 步后重玩本章。联盟里按整个联盟数步，从第一个房间重来。 |
| **队列** | 去最适合抓队列里第一只能抓的宝可梦的章节，反复重玩到抓到，再换下一只。 |

**异色** 页里：**异色定位** 帮你换章、重开，让下一只野生异色落在目标或你选定的那只上；**自动选定** 在你没选时替你选一只；**自动使用星桃果** 为只有果子生效才是异色的战斗按时吃一颗星桃果。

**追捕** 页的「超级石」里：**追捕超级石** 在列表里有超级石能拿时接管模式去拿，拿到了或暂时拿不到，就回去接着做原来的事。章节超级团体战优先：出现时先模拟，换上最好的队伍；这支队伍的胜率低于那里设的最低胜率（默认 30%），或连输太多场，这一小时就不打了。没有团体战时，去掉落的地方刷。

每次操作前随机等 1.5–4 秒，用的都是游戏自己的按钮。吃果子就是点游戏「消耗品」里的那颗果子。

## 须知

- **自动操作会留下记录。** 游戏同步的存档里记着每一轮、每件道具和每只捕获，捕获连同它的战斗编号。
- **可能显眼。** 重玩频率远高于手动时看得出来，随机等待也掩盖不了自动操作。异色定位会在同一场战斗附近反复重开章节。
- **看得到。** 脚本的钩子、面板和存储键，页面上的任何代码都看得到。
- **不作保证。** 服务器检查什么，在客户端看不到。这里的任何内容都不保证不会被检测或处罚。
- **服务器警告。** 服务器可能就某个工具警告账号，游戏随即显示带封号倒计时的红色横幅。脚本不会因此自行停用，是否继续使用由你决定。

## 隐私

- **不自己改存档。** 变化都走游戏自己的功能（换章节、进传说区域、章节循环、点果子、点推币机台面），以及 **应用** 按钮（或追捕超级石打团体战前）：像游戏的选队界面一样设好队伍。
- **只给建议的地方只给建议。** 老虎机和弹珠台从不转动或发射，推币机只在你要求或打开「自动投币」时才投币；地下从不派遣、召回或领取；对战在游戏沙盒里的存档副本上计算，副本不存档也不上传。
- **只用自己的键。** 设置和队列存在 `cc-*` 下，另有几个和孵蛋观星共用的键。
- **网络。** 只访问游戏自己的文件，外加最多每 6 小时向 GitHub 查一次新版本（可在设置里关掉）。没有统计；`@grant none`。
- **只在核验过的构建上运行。** 游戏更新后会保持停用，直到发布适配的版本。

## 常见问题

- **游戏更新后按钮不见了：** 在管理器里检查更新，再刷新游戏。浏览器控制台会写明停用原因。
- **游戏开着时才装的：** 刷新一下，让脚本先于游戏启动。
- **原来装的是按图索骥：** 不用做任何事，更新时会自动改名，设置、目标和队列都保留。
- **原来装的是孵蛋观星：** 请卸载它，它的孵蛋记录会沿用到 **孵蛋**。
- 还有别的问题？请[提 issue](https://github.com/SeaL773/pokecatch-tools/issues)。

## 许可证

[MIT](LICENSE) © 2026 [SeaL773](https://github.com/SeaL773)

可以使用、修改、转发或出售本脚本。任何副本和改版都必须保留版权和许可证声明，也请注明原作者并附上本仓库链接。觉得好用的话，请到 GitHub 点个 Star。

---

<div align="center">
<sub>作者 <a href="https://github.com/SeaL773">SeaL773</a>。与 Poke'Catch、任天堂、Game Freak 及 The Pokémon Company 无关。</sub>
</div>
