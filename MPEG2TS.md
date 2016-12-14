
## Namespace

MPEG2TS.js is located in global.WebModule.MPEG2TS.
To invoke more easily, [it can also be placed in global.MPEG2TS](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global).

> MPEG2TS.js の名前空間は global.WebModule.MPEG2TS です。
> より手軽に呼び出せるように、[global.MPEG2TS に配置することも可能です](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)。

## API

- [MPEG2TS.parse()](#mpeg2tsparse)
- [MPEG2TS.convertTSPacketToPESPacket()](#mpeg2tsconverttspackettopespacket)
- [MPEG2TS.convertPESPacketToByteStream()](#mpeg2tsconvertpespackettobytestream)

## MPEG2TS.parse

MPEG2TS.parse(**source**:Uint8Array, **cursor**:UINT32 = 0):MPEG2TSPacketObject は、MPEG-2 TS バイナリデータを demux したオブジェクトを返します。

返すオブジェクトには以下のプロパティが含まれます。

| properties                            |                       |
|---------------------------------------|-----------------------|
| **PAT.NET_PID**:UINT16Array = []      | Network PID の値です  |
| **PAT.PMT_PID**:UINT16Array = []      | PMT PID の値です      |
| **PMT.VIDEO_STREAM_PID**:UINT16 = 0   | VideoStream PID の値です |
| **PMT.AUDIO_STREAM_PID**:UINT16 = 0   | AudioStream PID の値です |
| **PMT.META_STREAM_PID**:UINT16 = 0    | MetaStream PID の値です |
| **PMT.VIDEO_CODEC**:String = ""       | VideoCodec を示す文字列です |
| **PMT.AUDIO_CODEC**:String = ""       | AudioCodec を示す文字列です |
| **PMT.DESCRIPTOR**:StringArray = []   | 各種 Descriptor の値です |
| **VIDEO_TS_PACKET**:Uint8ArrayArray = [] | TSPacket 化された VideoStream です |
| **AUDIO_TS_PACKET**:Uint8ArrayArray = [] | TSPacket 化された AudioStream です |
| **VIDEO_COUNTER**:Uint4Array = []     | Videoの巡回カウンターの値(0〜15)です |
| **AUDIO_COUNTER**:Uint4Array = []     | Audioの巡回カウンターの値(0〜15)です |
| **VIDEO_PCR**:NumberArray = []        | payload_unit_start_indicator = 1 のパケットの PCR の配列です |


```js
var u8a                 = new Uint8Array(arrayBuffer);
var mpeg2ts             = MPEG2TS.parse(u8a); // { VIDEO_TS_PACKET, AUDIO_TS_PACKET, ... }
var videoPESPacket      = MPEG2TS.convertTSPacketToPESPacket(mpeg2ts["VIDEO_TS_PACKET"]);
var videoByteStream     = MPEG2TS.convertPESPacketToByteStream(videoPESPacket);
```


## MPEG2TS.convertTSPacketToPESPacket

MPEG2TS.convertTSPacketToPESPacket(**packet**:MPEG2TSPacketUint8ArrayArray):MPEG2TSPESPacketObjectArray は、TS Packet を PES Packet に変換します。

## MPEG2TS.convertPESPacketToByteStream

MPEG2TS.convertPESPacketToByteStream(**packet**:MPEG2PESPacketObjectArray):ByteStreamUint8Array は、PES Packet を ByteStream に変換します。


