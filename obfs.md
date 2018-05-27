<h1>
<a id="user-content-协议和混淆插件说明" class="anchor" href="#%E5%8D%8F%E8%AE%AE%E5%92%8C%E6%B7%B7%E6%B7%86%E6%8F%92%E4%BB%B6%E8%AF%B4%E6%98%8E" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>协议和混淆插件说明</h1>
<p>具体说明参阅<a href="https://github.com/zijingteng/shadowsocks-rss/blob/master/ssr.md">https://github.com/zijingteng/shadowsocks-rss/blob/master/ssr.md</a>，这里提供一个给新人简易的指导（如文档有变动以以上这个链接的文档为准）</p>
<h2>
<a id="user-content-工作原理" class="anchor" href="#%E5%B7%A5%E4%BD%9C%E5%8E%9F%E7%90%86" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>工作原理</h2>
<p>C-&gt;S方向<br>
浏览器请求（socks5协议） -&gt; ssr客户端 -&gt; 协议插件（转为指定协议） -&gt; 加密 -&gt; 混淆插件（转为表面上看起来像http/tls） -&gt; ssr服务端 -&gt; 混淆插件（分离出加密数据） -&gt; 解密 -&gt; 协议插件（转为原协议） -&gt; 转发目标服务器</p>
<p>其中，协议插件主要用于增加数据完整性校验，增强安全性，包长度混淆等，混淆插件主要用于伪装为其它协议</p>
<h2>
<a id="user-content-客户端" class="anchor" href="#%E5%AE%A2%E6%88%B7%E7%AB%AF" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>客户端</h2>
<p>客户端的协议插件暂无配置参数，混淆插件有配置参数，混淆插件列表如下：</p>
<p><code>plain</code>：不混淆，无参数</p>
<p><code>http_simple</code>：简易伪装为http get请求，参数为要伪装的域名，如<code>cloudfront.com</code>。客户端上支持用逗号分隔多个域名如<code>a.com,b.net,c.org</code>，连接时会随机使用其中之一。不填写参数时，会使用此节点配置的服务器地址作为参数。</p>
<p><code>http_post</code>：与<code>http_simple</code>绝大部分相同，区别是使用POST方式发送数据，欺骗性更好，但只有POST请求这种行为容易被统计分析出异常。参数配置与<code>http_simple</code>一样</p>
<p><code>tls1.2_ticket_auth</code>：伪装为tls请求。参数配置与<code>http_simple</code>一样</p>
<p>其它插件不推荐使用，在这里忽略</p>
<p>客户端的协议插件，仅建议使用<code>origin</code>,<code>auth_sha1_v4</code>,<code>auth_aes128_md5</code>,<code>auth_aes128_sha1</code>,<code>auth_chain_a</code>，解释如下：<br>
<code>origin</code>：原版协议，为了兼容<br>
<code>auth_sha1_v4</code>：较高安全性，有宽松的时间校对要求，混淆强度大<br>
<code>auth_aes128_md5</code>或<code>auth_aes128_sha1</code>：高安全性，有宽松的时间校对要求，计算量相对高一些，混淆强度较大<br>
<code>auth_chain_a</code>:高安全性，有宽松的时间校对要求，计算量相对高一些，混淆强度较大</p>
<p>如不考虑兼容，可无视第一个，其它基本均已否决。</p>
<h2>
<a id="user-content-服务端" class="anchor" href="#%E6%9C%8D%E5%8A%A1%E7%AB%AF" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>服务端</h2>
<p>大部分插件都可以通过添加<code>_compatible</code>后缀以表示兼容原版，例如默认的<code>http_simple_compatible</code>或<code>auth_sha1_v4_compatible</code>这样</p>
<p>服务端的协议插件，仅<code>auth_*</code>系列有协议参数，其值为整数。表示允许的同时在线客户端数量，建议最小值为2。默认值64。但<code>auth_chain_a</code>协议例外，此协议的在线数量是实时的，精确的，参数可以最小设置为1。</p>
<p>服务端的混淆插件，<code>http_simple</code>或<code>http_post</code>有混淆参数，用逗号分开若干个host，表示客户端仅能使用以上任一个host连接，而留空表示客户端可以使用任意host。<code>tls1.2_ticket_auth</code>有混淆参数，其值为整数，表示与客户端之间允许的UTC时间差，单位为秒，为0或不填写（默认）表示无视时间差</p>
<p>其它说明参见客户端部分</p>
<h2>
<a id="user-content-总结" class="anchor" href="#%E6%80%BB%E7%BB%93" aria-hidden="true"><svg aria-hidden="true" class="octicon octicon-link" height="16" version="1.1" viewbox="0 0 16 16" width="16"><path fill-rule="evenodd" d="M4 9h1v1H4c-1.5 0-3-1.69-3-3.5S2.55 3 4 3h4c1.45 0 3 1.69 3 3.5 0 1.41-.91 2.72-2 3.25V8.59c.58-.45 1-1.27 1-2.09C10 5.22 8.98 4 8 4H4c-.98 0-2 1.22-2 2.5S3 9 4 9zm9-3h-1v1h1c1 0 2 1.22 2 2.5S13.98 12 13 12H9c-.98 0-2-1.22-2-2.5 0-.83.42-1.64 1-2.09V6.25c-1.09.53-2 1.84-2 3.25C6 11.31 7.55 13 9 13h4c1.45 0 3-1.69 3-3.5S14.5 6 13 6z"></path></svg></a>总结</h2>
<p>如不考虑原版的情况下，推荐使用的协议，只有<code>auth_sha1_v4</code>和<code>auth_aes128_md5</code>和<code>auth_aes128_sha1</code>和<code>auth_chain_a</code>，推荐使用的混淆只有<code>plain</code>,<code>http_simple</code>,<code>http_post</code>,<code>tls1.2_ticket_auth</code></p>
<p>不要奇怪为什么推荐<code>plain</code>，因为<strong>混淆不总是有效果</strong>，要看各地区的策略的，有时候不混淆让其看起来像随机数据更好</p>
