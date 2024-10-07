<div>
<p>使用 Cloudflare 中转 V2Ray 流量可以避免 IP 被墙，也可以拯救被封的 IP。</p>
<div class="markdown-heading"><h2 id="user-content-前言" class="heading-element">前言</h2><a id="user-content-前言" class="anchor" aria-label="Permalink: 前言" href="#前言"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>一般而言，除非真的有需求，要不然不建议套 CF，因为套 CF 中转速度太慢了</p>
<p>使用 Cloudflare 中转的速度相对来说是比较慢的，这个是因为线路的问题，无解。</p>
<p>但是使用移动网络的话，可能会使用 Cloudflare 香港节点，理论上会有不错的速度</p>
<p>只有担心 IP 被墙或者 IP 已经被封了，才建议套 CF 中转流量。</p>
<div class="markdown-heading"><h2 id="user-content-安装脚本" class="heading-element">安装脚本</h2><a id="user-content-安装脚本" class="anchor" aria-label="Permalink: 安装脚本" href="#安装脚本"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>如果已安装，跳过此部分</p>
<p>登录你的 VPS；执行下面的命令：</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>bash &lt;(wget -qO- -o- https://git.io/v2ray.sh)</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="bash <(wget -qO- -o- https://git.io/v2ray.sh)" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>如果安装成功，继续</p>
<div class="markdown-heading"><h2 id="user-content-准备" class="heading-element">准备</h2><a id="user-content-准备" class="anchor" aria-label="Permalink: 准备" href="#准备"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>必须拥有一个域名。</p>
<p>打开：<a href="https://dash.cloudflare.com/sign-up" rel="nofollow">https://dash.cloudflare.com/sign-up</a></p>
<p>注册一个 Cloudflare 账号，有账号的话你就登录啊</p>
<div class="markdown-heading"><h2 id="user-content-添加域名" class="heading-element">添加域名</h2><a id="user-content-添加域名" class="anchor" aria-label="Permalink: 添加域名" href="#添加域名"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>注册成功后，登录</p>
<p>为方便理解，可以在 Cloudflare 后台将语言切换成简体中文；并点击添加站点</p>
<img src="https://camo.githubusercontent.com/178f2709a7711f8726f7ef3678cee9e65fb0ebea9164fcd372aed48c48b8998f/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f79513357636e56374866584e31754c2e706e67" alt="切换中文" data-canonical-src="https://vip2.loli.io/2023/05/25/yQ3WcnV7HfXN1uL.png">
<p>然后，输入你的域名，添加站点</p>
<img src="https://camo.githubusercontent.com/9a98990a3f54256565693160630df73ba6662697e8c25c036e1b329f5d67fc90/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f666542456b7873434e52476d3353712e706e67" alt="添加站点" data-canonical-src="https://vip2.loli.io/2023/05/25/feBEkxsCNRGm3Sq.png">
<p>选择 Free 计划，继续</p>
<img src="https://camo.githubusercontent.com/756cff6b79fad750ab191c4bf1b53620d0ea2ed014b2409ef8c0edb37fce5560/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f4c53574131696c44686a42793563652e706e67" alt="Free 计划" data-canonical-src="https://vip2.loli.io/2023/05/25/LSWA1ilDhjBy5ce.png">
<p>我们现在就添加一个 DNS 记录，名称：<code>ai</code>，IPv4 地址：<code>写你的 VPS IP</code>，代理状态必须关闭，云朵图标为灰色。</p>
<p>提示：你可以使用 <code>v2ray ip</code> 查看你的 VPS IP。</p>
<img src="https://camo.githubusercontent.com/a42298962f038941eb495bd3030808ec78b46a0cebf53fc00aab1d6d664f10ed/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f4f635a346156664c746b43384b48312e706e67" alt="添加 DNS 记录" data-canonical-src="https://vip2.loli.io/2023/05/25/OcZ4aVfLtkC8KH1.png">
<p>Cloudflare 会自动扫描域名的 DNS，此处可能会不同的显示，反正确保刚才添加的记录，代理状态为关闭即可，继续</p>
<img src="https://camo.githubusercontent.com/08c49841c51dc1c1c650ecc829bad3676587cd7cd98f21cf430b1506dd352c77/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f417148526b66426c376749437a5a312e706e67" alt="查看 DNS 记录" data-canonical-src="https://vip2.loli.io/2023/05/25/AqHRkfBl7gICzZ1.png">
<p>更改域名的 Name Servers 服务器为 Cloudflare 给出两组服务器，不同的域名服务商的操作会有一些不同，此处自己弄</p>
<img src="https://camo.githubusercontent.com/c9d64318810ca1d5a2ecdfbb2237c097ff8905ad9f85da35e4b384d5d21861b7/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f424b4d78594f676b75377632504c562e706e67" alt="更改 Name Servers" data-canonical-src="https://vip2.loli.io/2023/05/25/BKMxYOgku7v2PLV.png">
<p>改完域名的 Name Servers 就点击，<code>完成，检查名称服务器</code></p>
<div class="markdown-heading"><h2 id="user-content-等待生效" class="heading-element">等待生效</h2><a id="user-content-等待生效" class="anchor" aria-label="Permalink: 等待生效" href="#等待生效"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>更改域名的 Name Servers 服务器生效的时间会有延迟的，耐心等待即可</p>
<img src="https://camo.githubusercontent.com/15dde9d5b662c6b4d96a4914d9c59041fac7700a451cf0b42a753001d2d3be39/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f5475615149344c6e6c464f334447422e706e67" alt="等待域名生效" data-canonical-src="https://vip2.loli.io/2023/05/25/TuaQI4LnlFO3DGB.png">
<p>在 Cloudflare 后台主页，如果能看到域名下面显示有 <code>有效</code>，那就是生效了</p>
<p>域名生效了，那就是域名正式托管在 Cloudflare 管理。</p>
<div class="markdown-heading"><h2 id="user-content-添加中转配置" class="heading-element">添加中转配置</h2><a id="user-content-添加中转配置" class="anchor" aria-label="Permalink: 添加中转配置" href="#添加中转配置"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>登录你的 VPS</p>
<p>使用 <code>v2ray add ws ai.233boy.com</code> 添加一个 vmess-ws-tls 配置；记得把 <code>ai.233boy.com</code> 改成你的域名</p>
<p>就是刚才添加记录的那个域名，假设你的域名是 233boy.com ，添加的名称是 ai，域名就是 ai.233boy.com</p>
<img src="https://camo.githubusercontent.com/8063a430c24aa8df498a270c8426017cc8aaa7d25c3b67b5721927d80eeab55f/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f646865467a516d6f665377376931412e706e67" alt="添加中转配置" data-canonical-src="https://vip2.loli.io/2023/05/25/dheFzQmofSw7i1A.png">
<p>添加成功的话，会显示类似图片的配置</p>
<div class="markdown-heading"><h2 id="user-content-开启中转" class="heading-element">开启中转</h2><a id="user-content-开启中转" class="anchor" aria-label="Permalink: 开启中转" href="#开启中转"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>在 Cloudflare 后台主页，点击你的域名进去，在左侧选项菜单选择 <code>SSL/TLS</code></p>
<img src="https://camo.githubusercontent.com/fb803bedb00f00c12fb04676c0b619bd66119a2b6be5c7f17c86205880db9342/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f74737877364870443272375a5231632e706e67" alt="设置SSL/TLS：完全" data-canonical-src="https://vip2.loli.io/2023/05/25/tsxw6HpD2r7ZR1c.png">
<p>将 SSL/TLS 加密模式更改为 <code>完全</code></p>
<p>然后在左侧选项菜单选择 <code>DNS</code></p>
<img src="https://camo.githubusercontent.com/9d2e0b8e147e8e18486482d9dfc602f73039147234e7eee2fce0e044e1c77c80/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f415a383966334259644b4d4a3275582e706e67" alt="打开代理状态" data-canonical-src="https://vip2.loli.io/2023/05/25/AZ89f3BYdKMJ2uX.png">
<p>编辑添加的那个记录，把代理状态打开，即是 <code>已代理</code>，云朵图标为点亮状态，然后保存</p>
<img src="https://camo.githubusercontent.com/0a5379df76aa89bd88da9f90dfbd57515fb1540d629269587e22f6f8ea0fb009/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f57314d6d56743639735a76517a41752e706e67" alt="代理状态已打开" data-canonical-src="https://vip2.loli.io/2023/05/25/W1MmVt69sZvQzAu.png">
<p>这是更改后的样子，代理状态，已代理，云朵图标点亮。</p>
<div class="markdown-heading"><h2 id="user-content-好了" class="heading-element">好了</h2><a id="user-content-好了" class="anchor" aria-label="Permalink: 好了" href="#好了"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>把云朵点亮之后，流量就是走的 Cloudflare 中转了。</p>
<p>提醒，把云朵点亮就是流量通过  Cloudflare 中转，点灰云朵图标就是直连，不走  Cloudflare 中转。</p>
<div class="markdown-heading"><h2 id="user-content-获取真实客户端ip" class="heading-element">获取真实客户端IP</h2><a id="user-content-获取真实客户端ip" class="anchor" aria-label="Permalink: 获取真实客户端IP" href="#获取真实客户端ip"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>考虑到有些人会有某些特殊需求，因为套 CF 了默认情况在查看日志的时候会显示客户端 IP 是 CF 的。</p>
<p>如果你需要获取真实的客户端IP，得更改一下 Caddy 的配置</p>
<p>在 /etc/caddy/233boy/xxx.conf 找到你的 caddy 配置文件，（xxx 指的是你的域名）</p>
<p>默认配置类似如下：</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>xxx:443 {
reverse_proxy /56f7be67-809f-4f47-8cae-9bffa908adf5 127.0.0.1:2333
import /etc/caddy/233boy/xxx.conf.add
}</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="xxx:443 {
reverse_proxy /56f7be67-809f-4f47-8cae-9bffa908adf5 127.0.0.1:2333
import /etc/caddy/233boy/xxx.conf.add
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>最终更改的配置如下：</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>xxx:443 {
reverse_proxy /56f7be67-809f-4f47-8cae-9bffa908adf5 127.0.0.1:2333 {
header_up X-Real-IP {header.CF-Connecting-IP}
header_up X-Forwarded-For {header.CF-Connecting-IP}
}
import /etc/caddy/233boy/xxx.conf.add
}</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0" data-copy-feedback="Copied!" data-tooltip-direction="w" value="xxx:443 {
reverse_proxy /56f7be67-809f-4f47-8cae-9bffa908adf5 127.0.0.1:2333 {
header_up X-Real-IP {header.CF-Connecting-IP}
header_up X-Forwarded-For {header.CF-Connecting-IP}
}
import /etc/caddy/233boy/xxx.conf.add
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>原则上，你仅需要更改增加一下 header_up 选项指定 IP 为 CF 转发就好了，</p>
<p>记得不要瞎改别的啊！</p>
<p>改好了要重启一下 Caddy：<code>v2ray restart caddy</code></p>
<div class="markdown-heading"><h2 id="user-content-测速" class="heading-element">测速</h2><a id="user-content-测速" class="anchor" aria-label="Permalink: 测速" href="#测速"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>你看这速度还行吧</p>
<img src="https://camo.githubusercontent.com/63f3805e09bc204f3c0f98ab61c1f5a2892d7839230bdb8617662955280a2db2/68747470733a2f2f766970322e6c6f6c692e696f2f323032332f30352f32352f355147524a3471506d4f6b396e73452e6a7067" alt="测试中转速度" data-canonical-src="https://vip2.loli.io/2023/05/25/5QGRJ4qPmOk9nsE.jpg">
<p>不可能，绝对不可能（假的</p>
<div class="markdown-heading"><h2 id="user-content-备注" class="heading-element">备注</h2><a id="user-content-备注" class="anchor" aria-label="Permalink: 备注" href="#备注"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>如果你的 VPS 位置是在美国西海岸的话，速度应该还算可以吧，如果不是在美国西海岸，那么也许速度会很慢</p>
<p>不过好在能防止 IP 被墙，或者让 IP 起死回生，也挺好的，难道不是么？</p>
<p>如果你使用移动网络的话，那么 Cloudflare 的中转节点可能会在香港，速度也许会不错 (不完全保证)。</p>
<div class="markdown-heading"><h2 id="user-content-其他" class="heading-element">其他</h2><a id="user-content-其他" class="anchor" aria-label="Permalink: 其他" href="#其他"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>添加 DNS 记录的时候，那个名称你可以随便起的，只要解析到你的 VPS IP，添加中转配置时写上你的域名即可</p>
<p>我们只是用了 ai 名称做为示例</p>
<div class="markdown-heading"><h2 id="user-content-懂的都懂" class="heading-element">懂的都懂</h2><a id="user-content-懂的都懂" class="anchor" aria-label="Permalink: 懂的都懂" href="#懂的都懂"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>文章只是示例了使用 vmess-ws-tls 中转，其他 *TLS 协议也可以中转的，但是我不想写了，拜托兄弟你头脑灵光一点！星不星呀</p>
<p>提示：记得要在左侧选项菜单 <code>网络</code> 里面把所有的选项都打开，比如说 <code>gRPC</code></p>
<p>你也可以换成 vless-ws-tls 协议，可能速度会快一亿亿点哦！</p>
<p>不懂就算了！真是的</p>
<div class="markdown-heading"><h2 id="user-content-优化速度" class="heading-element">优化速度</h2><a id="user-content-优化速度" class="anchor" aria-label="Permalink: 优化速度" href="#优化速度"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>你可以弄优选 Cloudflare IP 啊，我没弄过，也不需要弄，毕竟你看我测速也还行，够用了。</p>
<div class="markdown-heading"><h2 id="user-content-v2ray-脚本说明" class="heading-element">V2Ray 脚本说明</h2><a id="user-content-v2ray-脚本说明" class="anchor" aria-label="Permalink: V2Ray 脚本说明" href="#v2ray-脚本说明"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>请看：<a href="https://github.com/233boy/v2ray/wiki/V2Ray%E4%B8%80%E9%94%AE%E5%AE%89%E8%A3%85%E8%84%9A%E6%9C%AC">V2Ray一键安装脚本</a></p>
<p>哎呀，虽然脚本很好用，但是为了你能更加了解掌握各种使用技巧，还是建议看一虾吧！</p>
<div class="markdown-heading"><h2 id="user-content-结束" class="heading-element">结束</h2><a id="user-content-结束" class="anchor" aria-label="Permalink: 结束" href="#结束"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<p>明明这么简单的东西，看不懂的建议把电脑砸了，然后去报读幼儿园。</p>
<p>复制粘贴我文章的抄袭狗没鸡鸡！</p>
</div>