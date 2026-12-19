# Android 网络编程面试题集（guoxiaoxing/android-interview）精读总结

## 一、材料速览

- **来源**：GitHub 开源项目 `guoxiaoxing/android-interview` 的 `doc/Android网络编程面试题集.md`，作者 guoxiaoxing，PDF 打印于 2018/4/11。原文 155 行 / 101 sloc / 10.9 KB。
- **篇幅**：PDF 共 4 页，提取纯文本约 4.9 千字符（含大量重复页眉页脚与 URL，**有效正文约 3 千字符**）。
- **性质**：**计算机网络基础问答清单**（不是 Android 专属，是通用网络知识），共 7 题，其中 2 题**只有题目没有答案**。
- **一句话价值判断**：这是三份面试题集里**通用性最强但也最基础**的一份——TCP/UDP、三次握手、HTTP 缓存这些是「计算机基础八股」，任何后端/前端/移动端面试都会考，答案到今天依然**大部分正确**（网络协议比 Android API 稳定得多）。但它只覆盖了最浅的一层：**没有 HTTPS 握手细节、没有 TLS 版本演进、没有 HTTP/2、没有 QUIC**，而这些恰恰是 2026 年的高频考点。
- **本文约定**：`【原文】` 为 PDF 原始答案；`【2026 修正/补充】` 为我补充或更正的内容，属于**扩展**。

## 二、核心内容（逐题整理）

### Q1 TCP 与 UDP 有什么区别？

**【原文】** 六点：

1. TCP **面向连接**（如打电话要先拨号建立连接）；UDP **无连接**，发送数据前不需要建立连接。
2. TCP 提供**可靠**服务：无差错、不丢失、不重复、按序到达；UDP **尽最大努力交付，不保证可靠交付**。
3. TCP **面向字节流**（把数据看成一连串无结构的字节流）；UDP **面向报文**，UDP 没有拥塞控制，因此网络拥塞不会使源主机发送速率降低（对实时应用很有用，如 IP 电话、实时视频会议）。
4. 每条 TCP 连接**只能是点到点**；UDP 支持**一对一、一对多、多对一、多对多**的交互通信。
5. TCP 首部开销 **20 字节**；UDP 首部开销 **8 字节**。
6. TCP 的逻辑通信信道是**全双工的可靠信道**；UDP 是**不可靠信道**。

**【2026 修正】** 六条全部正确，是标准答案。补充高频追问：

- **UDP 首部 8 字节**：源端口(2) + 目的端口(2) + 长度(2) + 校验和(2)。TCP 首部**最小 20 字节**（含选项最长 60 字节）。
- **TCP 面向字节流 vs UDP 面向报文**：UDP 应用层交给 UDP 多长的报文，UDP 就原样发送（不合并、不拆分，一次发一个完整报文），因此**应用层必须控制报文大小**（超过 MTU 会在 IP 层分片，丢片即整包丢）；TCP 会根据 MSS 拆分/合并，应用层看到的是无边界的字节流，因此会有**粘包/拆包**问题，需要应用层自己定边界（定长、分隔符、长度字段）。
- **UDP 的校验和在 IPv4 中可选，在 IPv6 中必须开启**。
- 现代补充：**QUIC（HTTP/3）就是"在 UDP 之上重新实现了一套可靠传输"**（自带拥塞控制、重传、多路复用、0-RTT），所以「UDP = 不可靠」这句话在今天要加一句"但可以在应用层/传输层之上实现可靠"。
- 还有 **TCP 与 UDP 的端口是独立的**（同一端口可同时被 TCP 和 UDP 绑定）。

### Q2 简单介绍 TCP 三次握手与四次分手过程？

**【原文】**

**三次握手**：
1. 第一次：客户端发送连接请求报文段，将 **SYN 置 1**，Sequence Number = x；客户端进入 `SYN_SEND` 状态，等待服务器确认。
2. 第二次：服务器收到 SYN 报文段，需要对该 SYN 进行确认，Acknowledgment Number = x+1；同时自己也发送 SYN 请求信息，SYN = 1，Sequence Number = y；服务器把上述信息放到一个报文段（**SYN+ACK 报文段**）中一并发送，服务器进入 `SYN_RECV` 状态。
3. 第三次：客户端收到 SYN+ACK 报文段，将 Acknowledgment Number 设置为 y+1，发送报文段；发送完毕后客户端和服务端都进入 `ESTABLISHED` 状态，完成三次握手，开始传送数据。

原文还用了生活化例子（妈妈喊回家吃饭）：妈妈喊"小新，回家吃饭了" → 你回应"知道了，一会就回去" → 妈妈回应"饭要凉了"。

**四次分手**：
1. 第一次：主机 1（可以是客户端也可以是服务端）设置 Sequence Number 和 Acknowledgment Number，向主机 2 发送一个 **FIN 报文段**；主机 1 进入 `FIN_WAIT_1`，表示主机 1 没有数据要发送给主机 2 了。
2. 第二次：主机 2 收到 FIN，向主机 1 回一个 **ACK** 报文段，Acknowledgment Number 加 1；主机 1 进入 `FIN_WAIT_2`；主机 2 告诉主机 1"我同意你的关闭请求"。
3. 第三次：主机 2 向主机 1 发送 **FIN** 报文段，请求关闭连接，主机 2 进入 `LAST_ACK` 状态。
4. 第四次：主机 1 收到主机 2 的 FIN，向主机 2 发送 **ACK**，然后主机 1 进入 `TIME_WAIT**；主机 2 收到 ACK 后关闭连接；**主机 1 等待 2MSL 后依然没有收到回复**，则证明 Server 端已正常关闭，主机 1 也可以关闭连接。

原文说明：三次握手的目的是**防止已失效的连接请求报文段突然又传送到服务端，因而产生错误**；四次分手的目的是因为 **TCP 是全双工模式**，需要可靠地关闭（双向各关一次）。

原文也用了偶像剧分手的例子（女主要分手 → 男主同意 → 男主也说分手 → 女主同意）。

**【2026 修正】** 过程描述全部正确，是标准答案。必须补充的高频追问：

- **为什么是三次而不是两次？** 两次握手下，一个**失效的重传 SYN**（网络延迟滞留后到达）会让服务端直接建立连接并等待数据，白白浪费资源；三次握手中客户端要对服务端的 SYN+ACK 再确认一次，**服务端的连接建立必须以收到客户端的第三次确认为准**，从而避免历史连接的误建。更本质的说法：**三次握手是为了在双方都确认「对方的初始序列号 ISN 已经被对方收到」**——seq 的同步是双向的，最少需要三次。
- **`TIME_WAIT` 为什么是 2MSL？** MSL（Maximum Segment Lifetime，报文最大生存时间，常取 30s/60s，Linux 默认 60s）。两个原因：(1) **可靠地终止全双工连接**——保证最后一个 ACK 能到达对端，如果对端没收到会重发 FIN，本端在 `TIME_WAIT` 内还能再发一次 ACK；(2) **让本次连接的所有残留报文在网络中消散**，避免与新连接（相同四元组）的报文混淆。等待 2MSL = 一个 ACK 的最长传输时间（1 MSL）+ 对端重发 FIN 的最长时间（1 MSL）。
- **`TIME_WAIT` 过多怎么办？** 服务器大量 `TIME_WAIT` 会占用端口与内存。缓解：`SO_REUSEADDR`（允许复用处于 `TIME_WAIT` 的地址，Linux 上 `net.ipv4.tcp_tw_reuse`）、长连接、让客户端主动关闭（把 `TIME_WAIT` 留给客户端）、负载均衡。
- **`CLOSE_WAIT` 过多是 bug 信号**：说明被动关闭方**应用没有调用 `close()`**（如 Android 上 socket 没关、HttpClient 连接未释放）。
- **三次握手可以携带数据吗？** 第一次、第二次不可以（SYN 报文不携带数据，防止攻击）；**第三次可以**携带数据（此时客户端已进入 `ESTABLISHED`）。
- **SYN Flood 攻击与 `SYN Cookie`**：服务端在 `SYN_RECV` 时若被伪造 SYN 灌满半连接队列会拒绝服务，Linux 用 `SYN Cookie`（不分配资源，用哈希编码 ISN）防御。

### Q3 TCP 如何保证数据传输的可靠性？

**【原文】** 五点：

1. **确认和重传**：接收方收到报文后就会进行确认，发送方一段时间没有收到确认就会重传。
2. **数据校验**（校验和）。
3. **数据合理分片与排序**：TCP 会对数据进行分片，接收方会缓存为按序到达的数据，重新排序后再交付。
4. **流程控制（流量控制）**：当接收方来不及接收发送的数据时，会提示发送方降低发送速度，防止包丢失。
5. **拥塞控制**：当网络发生拥塞时，减少数据的发送。

**【2026 修正】** 五点正确。按现代面试的深度，应展开为：

- **校验和**：16 位，覆盖首部与数据（发送时计算、接收时校验，错则丢弃不确认）。
- **序列号与确认应答**：TCP 给每个字节编号（`seq`），接收方回 `ack = 已收到的最后一个字节序号 + 1`（累积确认）；现代还用 **SACK（Selective ACK）** 精确告知哪一段缺失，避免不必要的重传。
- **超时重传**：`RTO`（Retransmission Timeout）基于 **RTT 的动态估计**（Jacobson/Karn 算法）。此外还有 **快速重传**（收到 3 个重复 ACK 就立即重传，不等超时）与 **快速恢复**。
- **滑动窗口 + 流量控制**：接收方通过 **窗口字段（rwnd）** 告知自己的接收能力，发送方按窗口发送（**滑动窗口**），避免淹没接收方；窗口为 0 时用**零窗口探测**。
- **拥塞控制**（四大算法）：**慢启动**（cwnd 从 1 MSS 指数增长）→ **拥塞避免**（cwnd 线性增长，每 RTT +1）→ **快重传** → **快恢复**。现代 Linux 默认用 **CUBIC**（BBR 是 Google 提出的基于带宽时延积的拥塞控制，已在很多服务端启用）。
- **连接管理**：三次握手建立、四次挥手关闭（见 Q2）。
- **其它**：**Nagle 算法**（小包合并，配合 `TCP_NODELAY` 关闭）、**延迟确认**、**Keepalive**。

### Q4 HTTP 与 HTTPS 有什么区别？

**【原文】**
- HTTPS 是一种通过计算机网络进行**安全通信**的传输协议；HTTPS 经由 HTTP 进行通信，但利用 **SSL/TLS** 建立全信道、加密数据包。
- HTTPS 开发的主要目的：提供对网站服务器的**身份认证**，保护交换数据的**隐私与完整性**。
- **注：TLS 是 SSL 的升级替代版。**
- 写法上的区别：URL 前缀不同，客户端处理方式也不同——
  - 若 URL 协议是 HTTP，客户端打开一条到服务端**端口 80**（默认）的连接，并向其发送老的 HTTP 请求。
  - 若 URL 协议是 HTTPS，客户端打开一条到服务端**端口 443**（默认）的连接，然后与服务端握手，以 SSL 安全参数交换，附上加密的 HTTP 请求。
- **HTTPS 比 HTTP 多了一层与 SSL 的连接，这就是 SSL 握手过程**，主要做四件事：**交换协议版本号；选择一个两端都了解的密码；对两端的身份进行认证；生成临时的会话密钥，以便加密信道。**
- SSL/TSL 的常见开源实现是 **OpenSSL**。

**【2026 修正】** 主干正确，需要更新的术语与补充：

- **SSL 已完全废弃**：SSL 1.0/2.0/3.0 全部有严重漏洞（POODLE 等），**TLS 1.0/1.1 也已于 2021 年被主流浏览器与支付行业（PCI DSS）禁用**。今天实际在用的是 **TLS 1.2** 和 **TLS 1.3**（TLS 1.3 于 2018 年定稿，已成为主流，握手从 2-RTT 降到 **1-RTT**，并支持 **0-RTT** 会话恢复）。
- 层次：HTTP 在应用层，**TLS 在传输层与应用层之间**（准确说是会话层/表示层），TCP 在传输层。常表述为 `HTTP over TLS over TCP`。
- **端口**：HTTP 默认 80，HTTPS 默认 443（正确）。
- **OpenSSL** 仍是最主流实现，但现代还有 **BoringSSL**（Google 的分支，Android/Chrome 在用）、**LibreSSL**、以及 Rust 的 **rustls**。Android 的 `SSLSocket` 底层用的是 **Conscrypt**（基于 BoringSSL）。
- **Android 侧实操考点**（这才是移动端面试真正会追的）：`network-security-config`（Android 7+）、证书锁定 `CertificatePinner`、Android 9+ 默认禁止明文流量（`android:usesCleartextTraffic`）、Android 7+ 默认不信任用户安装的 CA。

### Q5 谈一谈对 HTTP 缓存的理解？

**【原文】** HTTP 缓存机制依赖请求和响应 header 里的参数实现。分为两种：

**强制缓存**：需要服务端参与判断是否继续使用缓存；客户端第一次请求数据时，服务端返回了 **Cache-Control（与 Expires）**，没有过期就可以继续使用缓存，否则则不适用，**无需再向服务端询问**。

**对比缓存（协商缓存）**：需要服务端参与判断是否继续使用缓存；第一次请求时服务端会将缓存标识（`Last-Modified`/`If-Modified-Since` 与 `Etag`/`If-None-Match`）与数据一起返回；再次请求时客户端将上次备份的缓存标识发送给服务端，服务端判断：如果返回 200 表示需要重新请求，否则返回 **304** 表示资源没变，客户端可继续使用缓存。

**强制缓存优先于对比缓存。**

**强制缓存的两个标识**：
- **`Expires`**：值为服务端返回的到期时间，即下一次请求时请求时间小于该到期时间就直接用缓存数据。缺点是**到期时间由服务端生成，客户端和服务端的时间可能有误差**。
- **`Cache-Control`**：HTTP 1.1 采用 `Cache-Control` 替代 `Expires`（因为 Expires 有时间校验问题）。取值：
  - `private`：客户端可以缓存。
  - `public`：客户端和代理服务器都可缓存。
  - `max-age=xxx`：缓存的内容将在 xxx 秒后失效。
  - `no-cache`：**需要使用对比缓存来验证缓存数据**（并非"不缓存"）。
  - `no-store`：**所有内容都不会缓存**，强制缓存与对比缓存都不会触发。

**对比缓存的两个标识**：
- **`Last-Modified` / `If-Modified-Since`**：`Last-Modified` 表示资源上次修改时间（如 `Last-Modified: Tue, 12 Jan 2016 09:31:27 GMT`）；再次请求时客户端在 header 里携带 `If-Modified-Since: <上次的时间>`；服务端比较，若资源更新过则返回 **200**，否则返回 **304**。
- **`ETag` / `If-None-Match`**：`ETag` 是资源文件的标识码（如 `ETag: "5694c7ef-24dc"`）；再次请求携带 `If-None-Match: "<上次的 ETag>"`；服务端比较，不同则返回 **200**，相同则返回 **304**。**`ETag` 优先级高于 `Last-Modified`。**

**【2026 修正】** 这一题是**本份材料中质量最高、今天完全正确**的一题。补充：

- 原文「强制缓存需要服务端参与判断」这句表述有误——准确说法是**强制缓存由客户端（缓存）自行判断是否过期，不发请求**；判断是否需要询问服务端的动作发生在客户端。真正的流程是：
  1. 有 `Cache-Control: max-age` 且未过期 → **直接用缓存，不发请求**（浏览器里表现为 `200 (from disk cache)`）；
  2. 已过期或 `no-cache` → 发**条件请求**（带 `If-None-Match`/`If-Modified-Since`）；
  3. 服务端返回 **304 Not Modified**（无响应体，只有头），客户端用缓存；
  4. 服务端返回 **200**，重新下载并更新缓存。
- **优先级**：`Cache-Control` > `Expires`；`ETag` > `Last-Modified`（因为 `Last-Modified` 只能精确到秒，且无法区分"内容未变但时间戳变了"的情况）。
- **启发式缓存**：若响应既无 `Cache-Control` 也无 `Expires`，浏览器/HTTP 客户端会用启发式算法（如 `(now - Last-Modified) * 0.1`）猜测一个有效期——**这就是 OkHttp 配了 Cache 却有时缓存、有时不缓存的原因之一**。要可靠缓存，服务端必须显式给 `Cache-Control`。
- 补充指令：`must-revalidate`（过期必须验证）、`immutable`（永不过期，不重新验证）、`s-maxage`（共享缓存/CDN 的有效期）、`stale-while-revalidate`。
- **移动端落地**：OkHttp 的 `Cache` + 服务端 `Cache-Control`；或用网络拦截器给无头响应**补上** `Cache-Control`（常见的工程手段）。

### Q6 HTTPS 是如何保证安全的，证书如何校验？

**【原文】** **只有题目，没有答案。**

**【2026 修正】** 补充完整（这一题是移动端面试的重点）：

**HTTPS 靠三件事保证安全**：
1. **机密性（加密）**：握手后用**对称加密**（AES-GCM / ChaCha20-Poly1305）加密应用数据，密钥是握手协商出的会话密钥，一次一密。
2. **完整性（防篡改）**：用 **AEAD**（如 AES-GCM，同时加密与认证）或 `HMAC` 生成 MAC，接收方校验，篡改即被发现。
3. **身份认证（防中间人）**：用 **数字证书 + CA 签名**证明「服务端就是它声称的那个域名」。

**为什么混合用非对称与对称加密**：非对称（RSA/ECDHE）慢但能安全协商密钥；对称快适合大量数据。所以握手阶段用非对称交换密钥，之后用对称加密传输。

**证书校验的四步（Android/浏览器通用）**：
1. **签名链校验**：用证书里的「颁发者」找到上级 CA 证书，用 CA 的**公钥**验证证书上的**数字签名**，逐级回溯到**根证书**（预置在操作系统/浏览器的信任库里，Android 在 `/system/etc/security/cacerts`）。任一级验签失败即不信任。
2. **有效期校验**：检查 `notBefore`/`notAfter`，过期或尚未生效则失败。
3. **域名校验（Hostname Verification）**：检查证书里的 **CN / SAN（Subject Alternative Name，现代必须看 SAN）** 是否与访问的 hostname 匹配；通配符 `*.example.com` 只匹配一级。
4. **吊销状态校验**：CRL（证书吊销列表）或 **OCSP**（在线查询），现代浏览器多用 **OCSP Stapling**（服务端在握手时直接带上 OCSP 响应）。此外还有 **CT（Certificate Transparency）日志** 与 **HPKP/Expect-CT**（HPKP 已废弃）。
5. Android 特有：Android 7.0（API 24）起**默认不信任用户安装的 CA**，需通过 `network-security-config` 的 `<certificates src="user" />` 显式开启（抓包调试场景）；可用 `<pin-set>` 配置**证书锁定**；Android 10+ 对 `SHA-1` 签名证书不再信任。

**TLS 1.2 与 TLS 1.3 的关键差异**（2026 必答）：
- TLS 1.2 完整握手 **2-RTT**；TLS 1.3 **1-RTT**，会话恢复 **0-RTT**（有重放风险，非幂等请求慎用）。
- TLS 1.3 **移除了 RSA 密钥交换、静态 DH、RC4、SHA-1、压缩**等不安全特性，**只保留 (EC)DHE**，从而天然具备**前向安全（PFS）**。
- TLS 1.3 **加密了更多握手内容**（ServerHello 之后全部加密，SNI 除外——有 ECH 扩展解决）。

### Q7 HTTP 如何实现长连接？

**【原文】** **只有题目，没有答案。**

**【2026 修正】** 补充完整：

**HTTP/1.1 的持久连接（Persistent Connection）**：
- 靠请求/响应头 **`Connection: keep-alive`**（HTTP/1.1 默认开启，HTTP/1.0 需要显式加 `Connection: Keep-Alive`）。
- 含义：**一个 TCP 连接上可以顺序发送多个 HTTP 请求/响应，用完不立即关闭**，从而省去重复的 TCP 握手与 TLS 握手开销。
- 关闭条件：任一方发 `Connection: close`；或服务端/客户端的空闲超时（如 Nginx 的 `keepalive_timeout`）；或达到最大请求数（如 `keepalive_requests`）。
- **队头阻塞（Head-of-Line Blocking）**：HTTP/1.1 的 keep-alive 是**串行**的，前一个响应没回来，后一个请求就得等。工程上用「并发多个连接」（浏览器同域 6 个）或 **Pipelining**（已被废弃）缓解。

**WebSocket**（真正的双向长连接）：
- 通过 `Upgrade: websocket` + `Connection: Upgrade` + `Sec-WebSocket-Key` 从 HTTP 握手**升级协议**，之后在同一 TCP 连接上做**全双工帧通信**（服务器可主动推送）。用于 IM、实时行情、协同编辑。Android 端常用 **OkHttp 的 `WebSocket`** 或 `socket.io`。

**HTTP/2 的长连接（现代主流）**：
- **单连接 + 多路复用**：一个 TCP 连接上并发多个 **Stream**，每个 stream 有独立 ID，帧交错传输，**彻底解决 HTTP/1.1 的应用层队头阻塞**。
- 还有 **HPACK 头部压缩**、**二进制分帧**、**服务端推送（Server Push，实践中已基本弃用）**。

**HTTP/3（QUIC）**：
- 基于 **UDP** 重新实现可靠传输 + TLS 1.3，把传输层与加密握手合并，**连接迁移**（切换 WiFi/4G 不用重连，用 Connection ID），**彻底解决 TCP 层队头阻塞**。OkHttp 5.x 支持。

**移动端保活相关的"长连接"**（容易混淆的概念，注意区分）：
- 上面讲的是**协议层的连接复用**；而 App 的「长连接保活」（IM 心跳）属于**应用层心跳 + 系统后台限制**的问题，涉及心跳间隔（常见 3-5 分钟对齐）、`WorkManager` 重连、厂商推送兜底，参见同目录 `Android面试题集.md` 的 Q30（现代 Android 下「进程保活」已不可行）。

## 三、精华提炼

1. **TCP 与 UDP 的六点对比**（连接/可靠/字节流 vs 报文/点对点 vs 多播/20B vs 8B）是必背八股，原文表述完全正确。
2. **三次握手的本质是双向同步 ISN（初始序列号）**，也顺带避免了失效连接请求导致的资源浪费。
3. **四次挥手是因为 TCP 全双工**，每个方向都要单独关闭一次 FIN+ACK。
4. **`TIME_WAIT` 等 2MSL**：一是保证最后的 ACK 能到达对端（否则对端重发 FIN），二是让本次连接的残留报文在网络中消散。
5. **`CLOSE_WAIT` 多 = 应用没 `close()`**，这是线上排查的经典信号。
6. **TCP 可靠性 = 校验和 + 序列号/确认 + 超时重传 + 滑动窗口（流量控制）+ 拥塞控制（慢启动/拥塞避免/快重传/快恢复）**。
7. **HTTP 80 / HTTPS 443**；**SSL 已废弃，现在只有 TLS（1.2/1.3）**。
8. **强制缓存（`Cache-Control`/`Expires`）优先于协商缓存（`ETag`/`Last-Modified`）**，且 `Cache-Control` 优先于 `Expires`、`ETag` 优先于 `Last-Modified`。
9. **`no-cache` ≠ 不缓存**，它的意思是"每次都要向服务端验证"；**`no-store` 才是真正不缓存**。
10. **HTTPS = 对称加密（机密性）+ MAC/AEAD（完整性）+ 证书链（身份认证）**，证书校验要过「签名链 + 有效期 + 域名(SAN) + 吊销」四关。

## 四、知识点扩展（超出原文）

> 以下全部是**我的扩展**，原文未涉及。

### 4.1 过时点与表述偏差总表

| 原文内容 | 问题 | 2026 正确表述 |
| --- | --- | --- |
| 通篇讲 SSL | **SSL 3.0 已废弃（POODLE），TLS 1.0/1.1 已于 2021 年全面禁用** | 现在只有 **TLS 1.2 / TLS 1.3** |
| 「交换协议版本号、选择密码、身份认证、生成会话密钥」 | 描述的是 TLS 1.2 之前的握手 | TLS 1.3 为 **1-RTT**，密钥交换只用 (EC)DHE，天然前向安全 |
| "强制缓存需要服务端参与判断" | 表述错误 | **强制缓存由客户端自行判断**，过期不发请求；只有协商缓存才问服务端 |
| 未提 HTTP/2 | 缺失 | HTTP/2 多路复用、HPACK、二进制分帧已是主流 |
| 未提 QUIC / HTTP/3 | 缺失 | OkHttp 5 已支持 HTTP/3 |
| 未提 Android 侧落地 | 缺失 | `network-security-config`、Android 9+ 禁明文、Android 7+ 不信任用户 CA |

### 4.2 TLS 1.3 握手流程（2026 高频）

```
Client                                          Server
  |--- ClientHello (支持的套件、key_share、SNI) -->|
  |<-- ServerHello (选中套件、key_share) ---------|
  |<-- {EncryptedExtensions} (之后全部加密) -------|
  |<-- {Certificate} {CertificateVerify} {Finished}
  |--- {Finished} -------------------------------->|
  |============== 应用数据 (1-RTT) ================|
```
关键点：`key_share` 在第一个 RTT 就把 (EC)DHE 公钥发出去了，所以 **1-RTT 完成密钥协商**；证书与 Finished 都在加密通道内传输。

### 4.3 移动端网络面试的现代考点清单（原文完全没有）

- **DNS**：DNS over HTTPS（DoH）/ DNS over TLS（DoT）、HTTPDNS（绕过运营商劫持，阿里/腾讯有服务）、OkHttp 的 `Dns` 接口自定义。
- **弱网优化**：连接复用、QUIC、协议缓冲（protobuf）、数据压缩、分片上传/断点续传、请求优先级、预连接。
- **证书锁定（Certificate Pinning）**：OkHttp `CertificatePinner`、Android `network-security-config` 的 `<pin-set>`，以及它的运维代价（证书轮换会锁死旧版本 App）。
- **抓包与安全**：Charles/mitmproxy 需要在 Android 7+ 装用户 CA 并配置 `network-security-config`；Android 9+ 默认禁明文。`android:debuggable` 与 `<debug-overrides>`。
- **网络安全合规**：Android 的 `usesCleartextTraffic`、Google Play 对不安全 `WebView` 的处理（`onReceivedSslError` 必须处理）。
- **状态码与语义**：301/302/307/308 的区别（是否允许改方法）、304、401 vs 403、429、5xx。
- **幂等与重试**：GET/HEAD/PUT/DELETE 幂等，POST 不幂等；重试要防重复提交（幂等键）。

### 4.4 从浏览器地址栏输入 URL 到页面展示（综合题，原文未涉及）

1. **URL 解析** → 2. **DNS 解析**（浏览器缓存 → 系统缓存 → hosts → DNS 服务器，可能 HTTPDNS）→ 3. **TCP 三次握手** → 4. **TLS 握手**（HTTPS）→ 5. **发送 HTTP 请求** → 6. **服务端处理并返回响应** → 7. **缓存处理**（按 `Cache-Control`）→ 8. **解析渲染**（HTML → DOM，CSS → CSSOM，合成 Render Tree → Layout → Paint → Composite）→ 9. **连接复用或关闭**。
移动端面试的 Android 版本还会追问 WebView 的初始化、拦截、JSBridge（见同目录 `Android JSBridge的原理与实现.md`）。

## 五、关键代码速查

### 5.1 OkHttp 配置磁盘缓存与缓存头改写（HTTP 缓存落地）

```kotlin
// 1) 配置缓存目录与大小
val cache = Cache(File(context.cacheDir, "http_cache"), 50L * 1024 * 1024) // 50MB
val client = OkHttpClient.Builder().cache(cache).build()

// 2) 服务端没给 Cache-Control 时，用网络拦截器补上（工程常见手段）
class CacheHeaderInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val resp = chain.proceed(chain.request())
        return if (resp.header("Cache-Control").isNullOrBlank() && resp.isSuccessful) {
            resp.newBuilder()
                .removeHeader("Pragma")
                .header("Cache-Control", "public, max-age=60") // 缓存 60 秒
                .build()
        } else resp
    }
}
// 注意：必须用 addNetworkInterceptor，应用拦截器拿不到网络响应细节的改写时机
val client2 = OkHttpClient.Builder()
    .cache(cache)
    .addNetworkInterceptor(CacheHeaderInterceptor())
    .build()

// 3) 强制走网络 / 强制走缓存
val forceNetwork = Request.Builder().url(url).cacheControl(CacheControl.FORCE_NETWORK).build()
val forceCache   = Request.Builder().url(url).cacheControl(CacheControl.FORCE_CACHE).build()

// 4) 判断响应来源
val fromCache = response.cacheResponse != null && response.networkResponse == null // 100% 命中缓存
val fromNet   = response.networkResponse != null
```

### 5.2 Android 网络安全配置（`network-security-config`，Android 7+）

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <!-- 生产环境：只信任系统 CA，并对主域名做证书锁定 -->
    <domain-config cleartextTrafficPermitted="false">
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2027-01-01">
            <!-- 用 openssl x509 -pubkey | openssl pkey -pubin -outform der | openssl dgst -sha256 -binary | openssl enc -base64 生成 -->
            <pin digest="SHA-256">AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=</pin>
            <pin digest="SHA-256">BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=</pin> <!-- 备份 pin -->
        </pin-set>
    </domain-config>

    <!-- 仅 debug 包生效：允许用户 CA（抓包用） -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

```xml
<!-- AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:usesCleartextTraffic="false">   <!-- Android 9+ 默认已是 false，禁止明文 HTTP -->
</application>
```

### 5.3 OkHttp 证书锁定（CertificatePinner）

```kotlin
val pinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
    .add("api.example.com", "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=") // 备份
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(pinner)
    .build()
// 校验失败会抛 SSLPeerUnverifiedException；务必配备份 pin，否则换证书会让老版本 App 全部失效
```

### 5.4 自定义 DNS（接 HTTPDNS，防运营商劫持）

```kotlin
class HttpDns : Dns {
    override fun lookup(hostname: String): List<InetAddress> {
        val ip = HttpDnsClient.resolve(hostname)   // 走 HTTP 接口拿 IP
        if (!ip.isNullOrBlank()) {
            return InetAddress.getAllByName(ip).toList()
        }
        return Dns.SYSTEM.lookup(hostname)         // 兜底走系统 DNS
    }
}
val client = OkHttpClient.Builder().dns(HttpDns()).build()
```

### 5.5 WebSocket 长连接（OkHttp）

```kotlin
val request = Request.Builder().url("wss://example.com/im").build()
val listener = object : WebSocketListener() {
    override fun onOpen(ws: WebSocket, response: Response) { ws.send("hello") }
    override fun onMessage(ws: WebSocket, text: String) { /* 收到文本帧 */ }
    override fun onClosing(ws: WebSocket, code: Int, reason: String) { ws.close(1000, null) }
    override fun onFailure(ws: WebSocket, t: Throwable, response: Response?) {
        // 断线重连：指数退避 + WorkManager 兜底
    }
}
val ws = OkHttpClient.Builder()
    .pingInterval(30, TimeUnit.SECONDS)     // 心跳保活（OkHttp 自动发 Ping 帧）
    .build()
    .newWebSocket(request, listener)
```

### 5.6 Socket 的 `TIME_WAIT` / `CLOSE_WAIT` 排查命令（服务端视角）

```bash
netstat -an | awk '/tcp/ {print $6}' | sort | uniq -c   # 统计各状态连接数
ss -antp | grep CLOSE-WAIT                              # CLOSE_WAIT 多 => 应用没 close()
cat /proc/sys/net/ipv4/tcp_tw_reuse                     # 是否允许复用 TIME_WAIT 端口
cat /proc/sys/net/ipv4/ip_local_port_range              # 可用端口范围，TIME_WAIT 打满会无法建连
```

## 六、面试宝典（12 问，含原文空白题的补全）

**Q1：TCP 三次握手，为什么不是两次？**

两次握手下，服务端收到 SYN 后就会立即建立连接并分配资源；如果这是一个**因网络滞留而迟到失效的旧 SYN**，服务端建立的是一条永远不会传输数据的空连接，客户端也不会认账，白白浪费资源。三次握手中，客户端必须再对服务端的 SYN+ACK 确认一次，服务端只在收到第三次确认后才进入 `ESTABLISHED`，从而**让客户端有机会用 RST 拒绝历史连接**。更本质的表述：**seq（初始序列号 ISN）的同步是双向的**，双方都要确认「对方收到了自己的 ISN」，最少需要三次。

**Q2：为什么关闭连接需要四次挥手，而建立只要三次？**

因为 TCP 是**全双工**，两个方向的关闭是独立的。被动关闭方收到 FIN 时，只是说明对方不再发数据了，但**自己可能还有数据要发**，所以不能把 ACK 和自己的 FIN 合并（只有当被动方也没有数据要发时，才会出现 ACK 与 FIN 合并、变成"三次挥手"的情况，即延迟确认机制生效时）。因此需要「先回 ACK 确认收到对方的 FIN」，等自己数据发完，再单独发一个 FIN，共四次。

**Q3：`TIME_WAIT` 有什么用？为什么要等 2MSL？**

两个作用：(1) **保证最后的 ACK 能到达对端**——如果这个 ACK 丢了，对端会重发 FIN，本端处于 `TIME_WAIT` 还能再回一个 ACK，否则对端会一直停在 `LAST_ACK`；(2) **让本次连接的所有残留报文在网络中消散**，避免它们与新连接（相同四元组：源IP/源端口/目的IP/目的端口）的报文混淆导致数据错乱。等 **2MSL** = ACK 最长存活 1 MSL + 对端重发 FIN 最长 1 MSL，正好覆盖一个来回。

**Q4：`CLOSE_WAIT` 大量堆积说明什么？怎么排查？**

`CLOSE_WAIT` 是**被动关闭方收到对端 FIN 并发出 ACK 之后、自己调用 `close()` 之前**的状态。大量堆积说明**应用程序没有正确关闭 socket**（连接泄漏）。排查：`ss -antp | grep CLOSE-WAIT` 找出持有连接的进程，然后看代码里的 IO 流/`Socket`/`HttpClient` 响应是否 `close()`（Android 侧常见于 `response.body` 没关、忘记 `response.close()`、连接池配置不当）。修复：用 `try-with-resources` / Kotlin 的 `use {}` 确保关闭。

**Q5：TCP 的拥塞控制有哪些算法？**

四阶段：**慢启动**（cwnd 从 1 MSS 开始，每收到一个 ACK 就 +1，指数增长）→ **拥塞避免**（cwnd 达到 ssthresh 后，每 RTT 只 +1，线性增长）→ 发生丢包（超时或 3 个重复 ACK）→ **快重传**（不等 RTO，收到 3 个 dup ACK 立即重传丢失段）+ **快恢复**（ssthresh 减半、cwnd 设为新 ssthresh，直接进入拥塞避免，而不是回到慢启动）。现代默认算法是 **CUBIC**（Linux）或 **BBR**（Google，基于带宽时延积 BDP 建模，在高丢包长肥管道上吞吐更好）。

**Q6：HTTPS 中对称加密和非对称加密分别用在哪？为什么不全用非对称？**

**握手阶段用非对称**（RSA 或更推荐的 ECDHE）来**安全协商出会话密钥**，并用于**证书签名验证**（身份认证）；**数据传输阶段用对称**（AES-GCM / ChaCha20-Poly1305）加密应用数据。不全用非对称的原因：非对称运算（大数模幂/椭圆曲线标量乘）**比对称慢 2~3 个数量级**，且密文更长，不适合大数据量传输。另外现代 TLS 只用 (EC)DHE 做密钥交换，从而具备**前向安全（PFS）**：即使服务器私钥日后泄露，历史会话也无法被解密。

**Q7：HTTPS 证书是怎么校验的？中间人攻击如何防御？**

校验四关：(1) **签名链**：用上级 CA 公钥验证证书的数字签名，逐级回溯到操作系统/浏览器预置的**根证书**（Android 在 `/system/etc/security/cacerts`），任何一级验签失败即不受信；(2) **有效期**：`notBefore`/`notAfter`；(3) **域名**：检查 **SAN（Subject Alternative Name）** 是否匹配 hostname（不看 CN）；(4) **吊销**：CRL/OCSP（现代用 OCSP Stapling）。
防中间人：核心是**信任根**——攻击者伪造的证书没有可信 CA 签名，验签就失败。进一步增强：
- **证书锁定（Certificate Pinning）**：App 内置服务端证书/公钥指纹，只信任这一个（OkHttp `CertificatePinner` 或 `network-security-config` 的 `<pin-set>`）。副作用是证书轮换时老版本 App 会失联，需配**备份 pin** 并提前灰度。
- Android 7+ **默认不信任用户安装的 CA**（防抓包型攻击）；`WebView` 的 `onReceivedSslError` 必须正确处置，不能无脑 `proceed()`。

**Q8：`Cache-Control: no-cache` 和 `no-store` 的区别？**

- **`no-cache`**：**可以缓存**，但**每次使用前必须向服务端验证**（发条件请求，服务端返回 304 就用缓存）。它不是"不缓存"，而是"缓存但要重新验证"。
- **`no-store`**：**完全不缓存**，既不写磁盘也不写内存，每次都完整下载。用于敏感数据。
- 另外 `max-age=0` 等价于 `no-cache`（都要验证）；`must-revalidate` 表示一旦过期必须验证成功才能用，不允许用过期副本。

**Q9：`ETag` 和 `Last-Modified` 有什么区别，为什么 `ETag` 优先级更高？**

`Last-Modified` 是**时间戳**，精度只到秒，且无法区分「内容未变但修改时间变了」（如 touch 一下文件），也无法处理「一秒内多次修改」。`ETag` 是**资源内容的唯一标识**（通常是内容 hash 或 inode+mtime+size 的组合），能精确判断内容是否变化，所以**优先级更高**。代价是服务端要计算 hash（有 CPU 开销）。二者可以共存，服务端先看 `If-None-Match`（ETag），再看 `If-Modified-Since`。

**Q10：HTTP/1.1、HTTP/2、HTTP/3 的核心区别是什么？**

- **HTTP/1.1**：文本协议，`keep-alive` 持久连接但**请求串行**，存在**应用层队头阻塞**；实践中用「同域并发 6 个 TCP 连接」缓解。
- **HTTP/2**：**二进制分帧 + 多路复用**（一个 TCP 连接上并发多个 Stream，帧交错传输）+ **HPACK 头部压缩** + 服务端推送（已弃用）。解决了应用层队头阻塞，但**TCP 层的队头阻塞**（丢包导致所有 stream 等待重传）依然存在。
- **HTTP/3（QUIC）**：**基于 UDP** 重实现可靠传输与拥塞控制，**内置 TLS 1.3**（握手合并到传输握手，1-RTT/0-RTT），**每个 Stream 独立重传**，彻底解决 TCP 队头阻塞；支持**连接迁移**（切网络不断连，靠 Connection ID）。OkHttp 5.x 支持，Chrome/主流 CDN 已广泛启用。

**Q11：HTTP 的长连接是怎么实现的？心跳有什么用？**

分三层看：
- **HTTP/1.1**：`Connection: keep-alive`（1.1 默认开启），一个 TCP 连接顺序处理多个请求，省去重复握手；空闲超时或 `Connection: close` 时关闭。
- **HTTP/2**：单连接多路复用，天然长连接。
- **WebSocket**：通过 `Upgrade: websocket` 从 HTTP 升级，之后全双工帧通信，服务端可主动推送。
**心跳**（Ping/Pong 帧或应用层心跳包）的作用：① 保活 NAT/防火墙的会话表（很多 NAT 会在几十秒到几分钟无流量后回收映射）；② 及时发现**半开连接**（对端已断但本端不知），避免"假在线"；③ 探测链路质量（RTT）。移动端心跳间隔通常 3~5 分钟（对齐系统闹钟），并配合指数退避重连与厂商推送兜底。

**Q12：URL 从输入到页面展示发生了什么（移动端版）？**

URL 解析 → DNS（含 HTTPDNS）→ TCP 三次握手 → TLS 握手（HTTPS）→ 发送 HTTP 请求 → 服务端处理返回 → **按 `Cache-Control` 决定是否写缓存/命中缓存** → 客户端解析渲染（WebView 场景：HTML → DOM/CSSOM → Render Tree → Layout → Paint → Composite，Android 5+ 走 RenderThread）。Android 侧还会追问：WebView 初始化耗时（预创建缓存池）、`shouldInterceptRequest` 做资源拦截与离线包、`WebViewClient`/`WebChromeClient` 回调、JSBridge 通道（见同目录 `Android JSBridge的原理与实现.md`）。

## 七、篇幅评估与去留建议

- **原文篇幅**：PDF 4 页；提取纯文本约 4.9 千字符，其中 GitHub 页眉页脚与 URL 重复约占 1/3，**有效正文约 3 千字符**（GitHub 原文件标注 10.9 KB / 155 行）。7 题中 **2 题（HTTPS 安全与证书校验、HTTP 长连接）完全空白**。
- **内容密度**：**中低**。已回答的 5 题质量不错（尤其 HTTP 缓存那题相当完整），但整体深度只到「计算机基础八股」的最外层，缺少 TLS 1.3、HTTP/2、QUIC 以及 Android 侧落地。
- **信息是否已被本 md 完整覆盖**：**是**。原文每条要点逐字收录，另外补全了 2 道空白题、修正了 6 处过时/错误表述（SSL、"强制缓存需要服务端参与"等），并把现代网络考点、Android 安全配置代码全部补齐。
- **结论**：**建议删除原 PDF（`Android网络编程面试题集.md.pdf`，1.09 MB），保留本 md 即可。**
- **理由**：
  1. **有效内容少**：去噪后约 3000 字符，是 7 份材料里倒数第二少；
  2. **原 PDF 是网页打印版，流程图全部丢失**（原文有 2 处「点击图片查看大图」占位），而握手/缓存这类题**恰恰最依赖图**，纯文本反而不如本 md 里的表格清晰；
  3. **答案正确但浅**：网络八股本身价值稳定，但本 md 已把它加深到 2026 年面试所需深度（TLS 1.3、HTTP/2/3、Android 安全配置），原文件相对本 md 是**严格子集**；
  4. **两份空白题反而是负担**：打开原文件看到「只有题目没有答案」没有任何收益；
  5. **来源可回溯**：内容来自 GitHub 开源仓库 `guoxiaoxing/android-interview`，需要查阅时直接访问仓库即可。
- **补充**：如果用户对「网络八股」特别看重，建议保留的是**本 md 第六节的 12 问**（已覆盖 TCP/UDP、握手挥手、拥塞控制、HTTPS 证书、HTTP 缓存、HTTP/1.1-2-3、长连接），而不是原 PDF。

---

## 面试追问补充：网络编程

> 本节为增量补充，保留原文内容；建议结合源码、实验和线上指标回答。

### 多轮问答

**问 1：网络编程 的核心抽象是什么，边界在哪里？**  
**答：** 先给出职责与数据/线程边界，再说明它与相邻层的契约；工程上关注版本差异、失败模式和可观测性，避免只背 API。

**问 2：如果出现性能或稳定性问题，如何定位？**  
**答：** 建立“现象→指标→调用链→最小复现→修复→回归”闭环，优先用 Perfetto、日志、trace、heap dump 或网络抓包确认证据，并区分平均值与 P95/P99 长尾。

**问 3：有哪些容易被忽略的边界条件？**  
**答：** 重点检查生命周期重建、进程被杀、并发取消、异常传播、低内存/弱网、厂商差异和 API level 兼容；任何缓存、重试或异步回调都必须有上限和清理策略。

**问 4：方案如何做取舍和灰度？**  
**答：** 比较复杂度、包体/功耗、可回滚性、维护成本和安全面；通过 feature flag、分阶段发布、崩溃/ANR/耗时监控验证，异常时能快速关闭或回退。

**问 5：面试官继续追问实现细节时怎么答？**  
**答：** 沿“入口 API→关键数据结构→线程模型→系统调用→失败处理”展开，明确哪些是源码事实、哪些是项目经验，并给出一个可执行的验证实验。

### 针对本章的深入方向
- 结合本章已有内容补充：连接复用、TLS、HTTP/2、重试、弱网与监控。
- 至少准备一个源码阅读点、一个 benchmark/trace 实验和一个线上故障复盘；回答时说明结论的适用版本与前提。

