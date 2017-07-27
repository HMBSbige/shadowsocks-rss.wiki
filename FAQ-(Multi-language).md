
<li>
<p>SSR全称是什么？<br>
正确为<code>ShadowsocksR</code>，有人称之为Shadowsocks-rss是错误的，rss是Really Simple Syndication的缩写</p>
</li>
<li>
<p>服务端混淆参数需要和客户端一样吗？<br>
不需要，服务端的参数含义完全不一样，建议详细阅读说明，且在多用户模式下，其参数不应由用户自定义，应该由管理员预设好</p>
</li>
<li>
<p>客户端任务栏图标有什么快捷操作？<br>
左键点击弹出服务器编辑窗口，中键点击或ctrl+左键弹出服务器统计窗口，右键弹出菜单，shift+左键弹出选项设置窗口</p>
</li>
<li>
<p>客户端任务栏图标颜色有什么含义？<br>
关闭系统代理时为蓝色，PAC模式时绿色，全局时青色，开启负载均衡时在前面的颜色里加上红色</p>
</li>
<li>
<p>怎么配置最快？为什么有时混淆还不如原版？<br>
根据你所在的地区及ISP的策略，分几种情况：</p>
<ol>
<li>如果没有防火墙，不加密直连最快</li>
<li>如果有墙，但没有不明流量干扰也没有QoS，原版最快</li>
<li>如果有特征识别限速但没有Qos，仅设置协议不开启混淆的SSR最快</li>
<li>如果有QoS，设置混淆后的SSR最快</li>
</ol>
</li>
<li>
<p>怎么配置安全性最高？<br>
设置协议为<code>auth_aes128_md5</code>或<code>auth_aes128_sha1</code>，服务端至少设置一个redirect目标。而混淆不管哪种均可，不影响安全性</p>
</li>
<li>
<p>What does SSR stand for?</p>
<p>SSR is ShadowSocksR, some people call it Shadowsocks-rss which is wrong. RSS
stands for Really Simple Syndication.</p>
</li>
<li>
<p>Do server side obfuscation parameters need to be the same as the client side
configuration?</p>
<p>No. Server side parameters mean differently than client side parameters. Please
read our documentation carefully. Under multi-user environment, parameters
values should be defined by server administrator, not by the client user.</p>
</li>
<li>
<p>Shortcut operations on the tray icon?</p>
<ul>
<li>Left click to edit server list.</li>
<li>Middle click / ctrl + left click shows the usage statistics.</li>
<li>Right click for menu</li>
<li>Shift + right click to bring up settings window.</li>
</ul>
</li>
<li>
<p>In the tray, what does the colour of the icon mean?</p>
<ul>
<li>Blue: Proxy turned off</li>
<li>Green: PAC proxy</li>
<li>Cyan: System-wide proxy</li>
<li>Red mixed with any of the above: load balancing.</li>
</ul>
</li>
<li>
<p>What is the quickest way to browse internet with ShadowSocks?</p>
<p>Depend on your ISP and your location, there are several situations.</p>
<ul>
<li>If no firewall is present, direct connection seems fastest.</li>
<li>If the GFW is in place but without any interference on encrypted traffic,
<code>origin</code> and <code>plain</code> is the fastest.</li>
<li>If GFW with characteristic recognision, but no QoS, set protocol but obfuscation in SSR.</li>
<li>If GFW with characteristic recognision + QoS, also set obfuscation.</li>
</ul>
</li>
<li>
<p>How to setup the most secure configuration?</p>
<p>Protocol set to <code>auth_aes128_md5</code> or <code>auth_aes128_sha1</code>, set at least 1 redirect target in server
parameter. Obfuscation can be anything you like, it does not affect the
security level.</p>
</li>
