# Live555源码调试笔记3——RTSP核心架构探索

#### 动态创建Source和Sink

在上一个Demo中，手动手动`new`了一个`BasicUDPSource`，又手动`new`了一个`DummySink`，然后把它们连起来，有一个明显的缺陷，这是一对一的死连接，服务器启动时就必须存在，没客户端看也在跑。

`testOnDemandRTSPServer`这个源码中原有的Demo就是解决了上述这个问题，它的核心是**按需创建**，只有当客户端连接上来，发送了`SETUP`命令时，服务器才会**现场**创建一个Source和一个Sink来服务这个特定的客户端。以下调试用VLC作为客户端然后进行调试。

#### 运行与调试

![image-20260129102733298](https://gitee.com/ruoying0119/picture/raw/master/images/20260129102733346.png)

打开现有的Demo，然后编译后打上如上图的四个断点，开始gdb运行。

##### 调试1：服务器启动

当程序刚开始运行，客户端VLC还没运行，此时断点就疯狂触发，上图是第一次触发。看这个Demo的源码就能看到，因为这是main函数在注册所有的流。它调用调用`addServerMediaSession`。`addServerMediaSession`为了防止名字冲突，先调用`lookupServerMediaSession`看看“这个名字是不是已经被人用了？”这就是为什么这么多 lookup，而且 `memberFunc` 是 `removeServerMediaSession`（如果找到了就移除旧的）。

此时内存里已经有了 `ServerMediaSession` 对象（菜单印好了），但还没有 `Source/Sink`（菜还没做）。

##### 调试2：初次接触(DESCRIBE-只是看看)

当服务器等待VLC连接时，此时打开VLC的网络串流，然后运行到第二个断点如下，此时VLC只是问问文件信息，服务器就要创建一个Source。

![image-20260129110822510](https://gitee.com/ruoying0119/picture/raw/master/images/20260129110822566.png)

###### 堆栈分析

- `#0 createNewStreamSource` 这是断点触发的地方。`H264VideoFileServerMediaSubsession` 正在创建一个 `ByteStreamFileSource`（读取磁盘文件）。

- `#1 OnDemandServerMediaSubsession::sdpLines` (关键推手) 这是调用者。这个函数的名字暴露了它的目的：**生成 SDP (Session Description Protocol) 文本行**。 SDP 就像是商品的“规格说明书”，它告诉 VLC：这个视频是H.264编码的；它的 SPS是什么（包含分辨率、帧率等）；

  它的PPS是什么。

- `#2 ServerMediaSession::generateSDPDescription` 这是总指挥。它负责收集该 Session 下所有 Subsession（视频轨、音频轨）的 SDP 信息，拼成一个完整的 SDP 回复给客户端。

- `#6 handleCmd_DESCRIBE` 这是源头。服务器收到了VLC发来的 `DESCRIBE` 命令。

###### 为什么需要“临时 Source”？

在H.264文件的头部（或者某些流的关键帧位置），存储着至关重要的SPS和PPS信息。如果没有这些信息，VLC根本无法初始化解码器，也就无法播放。

为了获取这些信息，服务器必须：

1. **打开文件**：创建一个 Source。
2. **读一点点数据**：解析出 SPS/PPS。
3. **把信息写进SDP**：转换成 Base64 编码放在SDP 的`sprop-parameter-sets`字段里。
4. **关闭文件**：销毁这个 Source。

继续运行，可以看到在创建source之后，又创建了一个sink

![image-20260129140031091](https://gitee.com/ruoying0119/picture/raw/master/images/20260129140031154.png)

###### 为什么生成SDP时需要一个sink

Source 负责读文件，我创建一个 Source 把文件头读出来，拿到 SPS/PPS 不就行了吗？为什么要多此一举创建一个 Sink？，其实这涉及到Live555的封装原则：

* **Source 的职责**：只管**搬运数据**。`ByteStreamFileSource`只知道怎么从磁盘读字节，它甚至不知道这些字节代表什么（它不知道这是 H.264 还是 MP3）。
* **Sink 的职责**：负责**数据打包和协议描述**。`H264VideoRTPSink` 才是那个“懂行”的人。它知道 H.264 的数据结构，知道什么是 SPS，什么是 PPS，也知道按照 RTSP 标准，SPS/PPS 应该如何转换成 Base64 编码并写在 SDP 的`sprop-parameter-sets`字段里。

所以对于这个服务端在`DESCRIBE`阶段的流程应该是这样的：

1. **创建临时 Source**：负责提供原始数据。
2. **创建临时 Sink**：负责解析数据。
3. **让它们“虚晃一枪”**： `OnDemandServerMediaSubsession::sdpLines()` 函数会调用 `dummySink->auxSDPLine()`。 这个函数会在内部启动一个微型的、临时的接收过程。

- Sink 问 Source 要第一个数据包。
- Source 读文件头。
- Sink 拿到数据，分析出 SPS/PPS。
- Sink 生成字符串返回给 Server。

4. **过河拆桥**： 字符串拿到了，这两个对象就没有利用价值了。Server 会立即执行 `delete sink` 和 `delete source`。

可以查看源码`live/liveMedia/OnDemandServerMediaSubsession.cpp` 中的 `sdpLines()` 函数如下，会看到非常直观的代码逻辑。

```c++
char const* OnDemandServerMediaSubsession::sdpLines(int addressFamily) {
  if (fLastStreamToken != NULL && fReuseFirstSource) {
    // We're reusing an existing stream.
    // Hack: Check whether the SRTP ROC has changed.
    // If so, we need to regenerate the SDP description.
    RTPSink* rtpSink = ((StreamState*)fLastStreamToken)->rtpSink();
    if (rtpSink != NULL && rtpSink->srtpROC() != fSRTP_ROC) {
      fSRTP_ROC = rtpSink->srtpROC();
      rtpSink->setupForSRTP(fParentSession->streamingIsEncrypted, fSRTP_ROC);
      setSDPLinesFromRTPSink(rtpSink, getStreamSource(fLastStreamToken), rtpSink->estimatedBitrate());

      RTCPInstance* rtcp = ((StreamState*)fLastStreamToken)->rtcpInstance();
      if (rtcp != NULL) rtcp->setupForSRTCP();
    }
  }
  //第一次走请求SDP时才走这个流程
  if (fSDPLines == NULL) {
    // We need to construct a set of SDP lines that describe this
    // subsession (as a unicast stream).  To do so, we first create
    // dummy (unused) source and "RTPSink" objects,
    // whose parameters we use for the SDP lines:
    unsigned estBitrate;
    FramedSource* inputSource = createNewStreamSource(0, estBitrate);//传入的 clientSessionId 是 0。，告诉子类“我现在只是想读文件头，不是真要传数据”。
    if (inputSource == NULL) return NULL; // file not found

    Groupsock* dummyGroupsock = createGroupsock(nullAddress(addressFamily), 0);//这不仅是个临时的 Socket，甚至是个哑巴 Socket。它根本发不出数据，它的存在纯粹是因为 RTPSink 的构造函数需要一个 Groupsock 参数而已
    unsigned char rtpPayloadType = 96 + trackNumber()-1; // if dynamic
    RTPSink* dummyRTPSink = createNewRTPSink(dummyGroupsock, rtpPayloadType, inputSource);//创建 RTPSink，把刚才那个“假 Socket”和“真 Source”传给它。
    if (dummyRTPSink != NULL) {
      if (fParentSession->streamingUsesSRTP) {
	if (fMIKEYStateMessage != NULL) {
	  // Use the existing stream's MIKEY info to generate the SDP:
	  dummyRTPSink->setupForSRTP(fMIKEYStateMessage, fMIKEYStateMessageSize, fSRTP_ROC);
	} else {
	  // Create new MIKEY info for this stream:
	  fMIKEYStateMessage
	    = dummyRTPSink->setupForSRTP(fParentSession->streamingIsEncrypted, fSRTP_ROC,
					 fMIKEYStateMessageSize);
	}
      }

      if (dummyRTPSink->estimatedBitrate() > 0) estBitrate = dummyRTPSink->estimatedBitrate();
      setSDPLinesFromRTPSink(dummyRTPSink, inputSource, estBitrate);//会调用 dummyRTPSink->auxSDPLine()。一直调用直至从文件读取数据保存在fSDPLines。
      Medium::close(dummyRTPSink);  //销毁sink
    }
    delete dummyGroupsock;  //销毁socket
    closeStreamSource(inputSource); //销毁source
  }

  return fSDPLines;
}
```

##### 调试3：建立连接——处理SETUP

VLC拿到SDP，觉得可以播放，于是发送SETUP命令，正式请求建立传输通道。

###### 重建Source

1. **`#6 handleCmd_SETUP` (起因)**： 客户端决定建立连接，准备播放。
2. **`#1 getStreamParameters` (任务)**： 服务器开始为这个特定的客户端（Client Session）分配资源。
3. **`#0 createNewStreamSource` (动作)**： 服务器**第二次**创建了 `ByteStreamFileSource`。

- **关键细节 `estBitrate=32767`**：这次不再是 0 了！这代表系统根据文件大小估算出了比特率。
- **意义**：这个 Source 对象是 **“正式员工”**。它会被保存起来，一直活到播放结束。
- **为什么不复用刚才那个？** 因为 Live555 的设计是无状态的，刚才那个已经销毁了。而且，如果有 10 个客户端同时播放，就需要 10 个不同的 Source 对象（因为每个人的读取文件指针位置不同），所以必须在 `SETUP` 阶段针对每个 Session 独立创建。

![image-20260129153115096](https://gitee.com/ruoying0119/picture/raw/master/images/20260129153115156.png)



###### 创建Sink

**`createNewRTPSink` (动作)**： 紧接着Source，服务器创建了 `H264VideoRTPSink`。

- 它内部创建了UDP Socket (`Groupsock`)。
- 它绑定了服务器的端口。
- **核心关联**：在 `getStreamParameters` 函数内部，代码会将这个 `Sink` 和刚才创建的 `Source` 放在一起，打包成一个 `StreamToken` 保存起来。此时，它们俩只是“认识了”，但还没开始传输数据。

![image-20260129153221597](https://gitee.com/ruoying0119/picture/raw/master/images/20260129153221655.png)

##### 调试4：开始传输——处理PLAY

通道建立完毕，VLC发送PLAY命令

![image-20260129154610445](https://gitee.com/ruoying0119/picture/raw/master/images/20260129154610508.png)

###### 堆栈分析

**`#1 handleCmd_PLAY` (起因)**： 客户端按下播放键。

**`#0 startStream` (动作)**： 这是最后的“发令枪”。 在这个函数内部，它拿出了上一阶段保存的 `Sink` 和 `Source`。

**未显示的内部逻辑**： 虽然 GDB 停在函数入口，但如果单步执行进去，会看到那行熟悉的代码：

```c++
sink->startPlaying(*source, ...);
```

- 还记得在上个Demo中 `testBasicNet` 里调试的那个 `DummySink` 吗？
- 这里是一样的原理。`H264VideoRTPSink` 开始调用 `Source::getNextFrame`。
- **控制权移交**：从此刻起，RTSP 任务完成，**TaskScheduler (事件循环)** 接管一切。它负责在文件可读时读数据，在 Socket 可写时发数据。