# Live555源码调试笔记4——RTP over TCP

在网络环境差的时候，用UDP传输RTP可能无法通讯，这时候复用RTSP的TCP连接传输RTP数据流就成了救命稻草。

#### UDP传输RTP数据

用`testRTSPClient.cpp`这个现成的例子作为客户端，上一个调试中作为服务端，先还是让它用UDP传输RTP数据，运行结果如下：

![image-20260202154027462](https://gitee.com/ruoying0119/picture/raw/master/images/20260202154027576.png)



`RTP/AVP`：这里没有/TCP后缀，默认表示UDP传输。

`client_port=46648-46649`: 客户端告诉服务器：“请把视频数据发到我的 UDP 端口 46648，控制信令发到 UDP 端口 46649”。

`server_port=6970-6971`: 服务器回应：“好的，我会用我的 UDP 端口 6970 给你发数据”。

#### TCP传输RTP数据

在原代码下改如下宏定义，重新编译运行

```c++
#define REQUEST_STREAMING_OVER_TCP True
```

![image-20260202160748215](https://gitee.com/ruoying0119/picture/raw/master/images/20260202160748262.png)

可以看到在`SETUP`中`Transport`有明显的不同，这次多了`Transport: RTP/AVP/TCP;unicast;interleaved=0-1`

客户端的含义是：不要开新端口了，请直接把RTP数据混在当前的TCP连接里发给我。通道0放视频数据，通道1放控制数据。

服务端的含义是：好的，确认走TCP，通道号0和1。注意：这里不再返回`server_port`，因为不需要建立新的UDP连接了。



#### Live555实现RTP over TCP源码剖析

##### 核心原理：RFC 2326 Interleaved Frames

在标准的 RTSP 协议（RFC 2326 第 10.12 节）中，定义了如何在 TCP 连接中区分 "RTSP 信令" 和 "RTP 数据"。

- **RTSP 信令**：文本格式，以 ASCII 字符开头（如 "RTSP/1.0 200 OK"）。
- **RTP 数据**：二进制格式，以 **`$`(0x24)** 符号开头。

数据包结构如下（4字节头部 + 负载）：

```
| $ (1 byte) | Channel ID (1 byte) | Length (2 bytes) | RTP/RTCP Payload |
```

##### 握手阶段：客户端发起请求 (`RTSPClient`)

一切始于客户端发送 `SETUP` 命令时的协商。

在`live/liveMedia/RTSPClient.cpp` 的 `setRequestFields` 函数中，Live555会根据用户是否请求 TCP (`streamUsingTCP`) 来构造不同的 `Transport`头。核心代码逻辑如下：

```c++
// RTSPClient.cpp
if (streamUsingTCP) {
  transportTypeStr = "/TCP;unicast";
  portTypeStr = ";interleaved";
  rtpNumber = fTCPStreamIdCount++;  // 分配通道 0
  rtcpNumber = fTCPStreamIdCount++; // 分配通道 1
}
```

##### 发送端实现 (RTSPServer & RTPInterface)

服务器收到SETUP请求后，会解析interleaved字段。如果确认是TCP传输，它不会创建新的`UDP Socket`，而是复用当前的`RTSP Client Socket`。

##### 封装与发送

发送数据的核心逻辑在`RTPInterface.cpp`的`sendPacket`函数中。RTPSink在发送数据时，最终都会调用到这里。它会检查当前是否有TCP流 (`fTCPStreams`)，如果有，就加头发送。核心代码逻辑如下：

```c++
Boolean RTPInterface::sendPacket(unsigned char* packet, unsigned packetSize) {
  // 1. 尝试发送 UDP (如果配置了)
  // ...

  // 2. 遍历所有 TCP 客户端发送
  for (tcpStreamRecord* stream = fTCPStreams; stream != NULL; stream = stream->fNext) {
    // 构造 4字节 头部
    u_int8_t framingHeader[4];
    framingHeader[0] = '$';                        // 魔数 0x24
    framingHeader[1] = stream->fStreamChannelId;   // 通道 ID (如 0 或 1)
    framingHeader[2] = (u_int8_t) ((packetSize&0xFF00)>>8); // 长度高8位
    framingHeader[3] = (u_int8_t) (packetSize&0xFF);        // 长度低8位

    // 发送头部
    sendDataOverTCP(stream->fStreamSocketNum, framingHeader, 4, ...);
    // 发送 RTP 负载
    sendDataOverTCP(stream->fStreamSocketNum, packet, packetSize, ...);
  }
}
```

##### 接收端实现 (RTSPClient & RTPInterface)

客户端复用连接接收数据的逻辑比较复杂，因为它需要在一个Socket上同时处理RTSP响应（如200 OK）和RTP数据流。

###### 数据分流 (RTSPClient)

RTSPClient注册了socke 的读取事件。当数据到达时，它会先看第一个字节：
• 如果是`$`：交给 RTPInterface 处理数据。
• 如果是其他（文本）：当做 RTSP 响应解析。

###### 状态机解析 (SocketDescriptor)

在RTPInterface.cpp中，Live555使用了一个内部类`SocketDescriptor`来维护TCP读取状态机，防止TCP粘包或拆包导致的数据错乱。

```c++
enum {
  AWAITING_DOLLAR,             // 等待 '$'
  AWAITING_STREAM_CHANNEL_ID,  // 等待 通道ID
  AWAITING_SIZE1,              // 等待 长度高8位
  AWAITING_SIZE2,              // 等待 长度低8位
  AWAITING_PACKET_DATA         // 等待 实际数据
} fTCPReadingState;
```

每读到一个完整状态，就会进入下一个状态。一旦读完 Length 指定的字节数，它就认为收到了一帧完整的RTP包，然后回调给上层的RTPSource进行解包处理。