11 月初，我位于东京的 VPS 即将期满一年，于是再次使用腾讯云的优惠活动，以 99 RMB 的价格拿下新一台为期一年的 VPS，这次没用东京地区的选项了，最终选择了 CJK 里的 K - 韩国首尔。

既然是新的服务器，自然就涉及到初始配置和服务迁移的事情。正好最近半年我才开始用 AI agent 比较多，于是尝试用 agent 辅助完成了绝大部分的运维工作。从最开始的摸索如何让 agent 参与，到现在自认为已经有一套比较完善的流程和结构了，特此记录分享。

关于最初始的配置，包括创建用户等等，我感觉还是比较 case by case 的，不太好用一整个 bootstrap 脚本来完成。好多命令我可能一年也就敲一次，根本记不住。因此初始配置我就用最简单的网页 AI chat 的方式搞定，VPS 安装好系统之后本身就比较完整了，一般就需要创建一下自己的 non-root user，安装 chezmoi 和 AI agent 即可，后续就可以开始交给 agent 了。

早期我还不太信任 agent 的能力和操作边界，所以很长一段时间都是通过容器的方式用 agent，例如之前之前分享过的 [Qwen Code](https://blog.quitw.org/post/63.html) / [qwen(script)](https://github.com/purple4pur/dotfiles/blob/master/scripts/executable_qwen) 。但是随着在公司用 agent 越来越多，我对 agent 也越来越信任了，结合我的赛博洁癖和 TUI 偏好，选用了 OpenCode 安装在主机上。

经过一些尝试结合我在公司使用 agent 的经验，我觉得用 agent 最重要的方向就是要给它提供充分、完整的上下文。我现在需要 agent 帮我完成运维，那么我就给它一个固定的路径，里面记录着所有运维需要的背景信息，以及它操作过的动作。然后对每个运维动作，都要求 agent 先读这一整套专为本机运维特化的文档，agent 操作之后要求及时更新文档信息。就这么简单的指令，足以让 agent 非常好还高效地完成运维工作。

这套运维小方法论我整理成了一个非常便捷的 [devops skill](https://github.com/purple4pur/dotfiles/tree/master/dot_skills/devops) ，在任意路径下调用这个 skill 都能把运维需要的上下文和流程提供给 agent。

devops skill 把运维背景信息的路径固定到 `~/devops`，先查再工作，最后更新信息留给以后用。目前我已经在两台 Debian host 和一台 Windows host 上实操过了，效果非常不错。