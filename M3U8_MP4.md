## m3u8 を mp4 に録画し、mp4 から m3u8 を生成する方法について

Mac で ffmpeg を使い HLS のストリーム(playlist.m3u8)を MP4 に保存し、逆に MP4 から m3u8 を生成する方法について説明します。

### ffmpeg で aac を使えるようにインストールする

ffmpeg で aac が利用できるように以下のオプションを付けてインストールしてください。既にインストール済みの場合は `brew uninstall ffmpeg` の後に再インストールします。

```sh
$ brew install ffmpeg --with-fdk-aac --with-libvo-aacenc
```

### ファイルの情報を見る

ffprobe コマンドでファイルの情報を見ることができます。

```sh
$ ffprobe media.mp4

> Input #0, mov,mp4,m4a,3gp,3g2,mj2, from 'media.mp4':
>   Metadata:
>     major_brand     : isom
>     minor_version   : 512
>     compatible_brands: isomiso2avc1mp41
>     encoder         : Lavf56.40.101
>   Duration: 00:02:02.81, start: 0.000000, bitrate: 591 kb/s
>     Stream #0:0(und): Video: h264 (Baseline) (avc1 / 0x31637661), yuv420p, 432x768, 519 kb/s, 26.89 fps, 90k tbr, 90k tbn, 180k tbc (default)
>     Metadata:
>       handler_name    : VideoHandler
>     Stream #0:1(und): Audio: aac (LC) (mp4a / 0x6134706D), 44100 Hz, mono, fltp, 63 kb/s (default)
>     Metadata:
>       handler_name    : SoundHandler
```

以下のオプションも利用できます。

- `-show_format` Show information about the container format of the input multimedia stream.
- `-show_packets` Show information about each packet contained in the input multimedia stream.
- `-show_frames` Show information about each frame and subtitle contained in the input multimedia stream.
- `-show_streams` Show information about each media stream contained in the input multimedia stream.
- `-show_programs` Show information about programs and their streams contained in the input multimedia stream.
- `-count_frames` Count the number of frames per stream and report it in the corresponding stream section.
- `-count_packets` Count the number of packets per stream and report it in the corresponding stream section.
- `-of json` output to JSON format.

例:
```sh
$ ffprobe -of json -show_format  media.mp4  >  a.format.json    # format 情報を取得
$ ffprobe -of json -show_packets media.mp4  >  a.packet.json    # パケット情報を取得
$ ffprobe -of json -show_streams media.mp4  >  a.stream.json    # 映像と音声ストリームの情報を取得
```

ffprobe の他に [mediainfo](https://itunes.apple.com/app/mediainfo/id510620098) コマンドでも情報をみることができます。

```sh
$ mediainfo media.mp4

> General
> Complete name                            : media.mp4
> Format                                   : MPEG-4
> Format profile                           : Base Media
> Codec ID                                 : isom
> File size                                : 8.66 MiB
> Duration                                 : 2mn 2s
> Overall bit rate mode                    : Variable
> Overall bit rate                         : 591 Kbps
> Encoded date                             : UTC 1904-01-01 00:00:00
> Tagged date                              : UTC 1904-01-01 00:00:00
> Writing application                      : Lavf56.40.101
>
> Video
> ID                                       : 1
> Format                                   : AVC
> Format/Info                              : Advanced Video Codec
> Format profile                           : Baseline@L3
> Format settings, CABAC                   : No
> Format settings, ReFrames                : 1 frame
> Format settings, GOP                     : M=1, N=30
> Codec ID                                 : avc1
> Codec ID/Info                            : Advanced Video Coding
> Duration                                 : 2mn 2s
> Bit rate                                 : 519 Kbps
> Width                                    : 432 pixels
> Height                                   : 768 pixels
> Display aspect ratio                     : 0.562
> Frame rate mode                          : Variable
> Frame rate                               : 26.889 fps
> Minimum frame rate                       : 0.850 fps
> Maximum frame rate                       : 90 000.000 fps
> Color space                              : YUV
> Chroma subsampling                       : 4:2:0
> Bit depth                                : 8 bits
> Scan type                                : Progressive
> Bits/(Pixel*Frame)                       : 0.058
> Stream size                              : 7.60 MiB (88%)
> Encoded date                             : UTC 1904-01-01 00:00:00
> Tagged date                              : UTC 1904-01-01 00:00:00
>
> Audio
> ID                                       : 2
> Format                                   : AAC
> Format/Info                              : Advanced Audio Codec
> Format profile                           : LC
> Codec ID                                 : 40
> Duration                                 : 2mn 2s
> Bit rate mode                            : Variable
> Bit rate                                 : 63.4 Kbps
> Maximum bit rate                         : 65.1 Kbps
> Channel(s)                               : 2 channels
> Channel(s)_Original                      : 1 channel
> Channel positions                        : Front: C
> Sampling rate                            : 44.1 KHz
> Compression mode                         : Lossy
> Stream size                              : 950 KiB (11%)
> Encoded date                             : UTC 1904-01-01 00:00:00
> Tagged date                              : UTC 1904-01-01 00:00:00
```


### ffmpeg options

今回利用する ffmpeg の主要なオプションは以下の通りです。

- MAIN OPTIONS
    - -i 入力ファイル名の指定。ローカルのファイル以外にもURLを指定可能です(`-i http://domain:port/path/file.ext`)
    - -f 出力フォーマットの指定です
    - -y 出力ファイル名と同名のファイルがある場合に上書します
    - -fs 出力ファイル名の最大サイズを指定します。単位はbyteです
    - 出力ファイル名。printf に似た書式で連番のファイル名を指定する事も可能です (例: media%03d.ts)

- VIDEO OPTIONS
    - -b 動画部分のビットレートを指定します。初期設定は 200kbps です
    - -r フレームレートを指定します。初期設定は25です
    - -s 動画のサイズを `幅x高さ`で指定します。(例: 800x600)
    - -aspect アスペクト比を指定します
    - -vn ビデオをカットします。音声だけを取り出します
    - -vcodec ビデオコーデックを指定します。指定しない場合は入力ファイルと同じコーデックになります
    - -movflags faststart 録画終了後にメタデータをmp4ファイルの先頭部分に移動します。再生開始までの時間が短縮されます

- AUDIO OPTIONS
    - -ar サンプリング周波数を指定します
    - -ac 音声のチャンネル数を指定します
    - -an オーディオをカットします。映像だけを取り出します
    - -acodec 音声コーデックを指定します。指定しない場合は入力ファイルと同じコーデックになります

### ffmpeg がサポートしている format と codec を確認する

`$ ffmpeg -formats` や `$ ffmpeg -codecs` で利用可能なフォーマットとコーデックを確認できます。

```
ffmpeg version 2.8.1 Copyright (c) 2000-2015 the FFmpeg developers
  built with Apple LLVM version 6.0 (clang-600.0.57) (based on LLVM 3.5svn)
  configuration: --prefix=/usr/local/Cellar/ffmpeg/2.8.1 --enable-shared --enable-pthreads --enable-gpl --enable-version3 --enable-hardcoded-tables --enable-avresample --cc=clang --host-cflags= --host-ldflags= --enable-opencl --enable-libx264 --enable-libmp3lame --enable-libvo-aacenc --enable-libxvid --enable-libtheora --enable-libvorbis --enable-libvpx --enable-libopencore-amrnb --enable-libopencore-amrwb --enable-libfdk-aac --enable-libopenjpeg --disable-decoder=jpeg2000 --extra-cflags='-I/usr/local/Cellar/openjpeg/1.5.2_1/include/openjpeg-1.5 ' --enable-nonfree --enable-vda
  libavutil      54. 31.100 / 54. 31.100
  libavcodec     56. 60.100 / 56. 60.100
  libavformat    56. 40.101 / 56. 40.101
  libavdevice    56.  4.100 / 56.  4.100
  libavfilter     5. 40.101 /  5. 40.101
  libavresample   2.  1.  0 /  2.  1.  0
  libswscale      3.  1.101 /  3.  1.101
  libswresample   1.  2.101 /  1.  2.101
  libpostproc    53.  3.100 / 53.  3.100
File formats:
 D. = Demuxing supported
 .E = Muxing supported
 --
 D  aac             raw ADTS AAC (Advanced Audio Coding)
 DE h264            raw H.264 video
  E mp4             MP4 (MPEG-4 Part 14)
 DE mpegts          MPEG-TS (MPEG-2 Transport Stream)
```

```
ffmpeg version 2.8.1 Copyright (c) 2000-2015 the FFmpeg developers
  built with Apple LLVM version 6.0 (clang-600.0.57) (based on LLVM 3.5svn)
  configuration: --prefix=/usr/local/Cellar/ffmpeg/2.8.1 --enable-shared --enable-pthreads --enable-gpl --enable-version3 --enable-hardcoded-tables --enable-avresample --cc=clang --host-cflags= --host-ldflags= --enable-opencl --enable-libx264 --enable-libmp3lame --enable-libvo-aacenc --enable-libxvid --enable-vda
  libavutil      54. 31.100 / 54. 31.100
  libavcodec     56. 60.100 / 56. 60.100
  libavformat    56. 40.101 / 56. 40.101
  libavdevice    56.  4.100 / 56.  4.100
  libavfilter     5. 40.101 /  5. 40.101
  libavresample   2.  1.  0 /  2.  1.  0
  libswscale      3.  1.101 /  3.  1.101
  libswresample   1.  2.101 /  1.  2.101
  libpostproc    53.  3.100 / 53.  3.100
Codecs:
 D..... = Decoding supported
 .E.... = Encoding supported
 ..V... = Video codec
 ..A... = Audio codec
 ..S... = Subtitle codec
 ...I.. = Intra frame-only codec
 ....L. = Lossy compression
 .....S = Lossless compression
 -------
 DEV.LS h264                 H.264 / AVC / MPEG-4 AVC / MPEG-4 part 10 (decoders: h264 h264_vda ) (encoders: libx264 libx264rgb )
 DEA.L. aac                  AAC (Advanced Audio Coding) (decoders: aac aac_fixed ) (encoders: aac libvo_aacenc )
```

mpegts, h264 と aac が利用可能な事を確認します。これらが利用できないと m3u8 ⇔ mp4 は失敗します。


### HLSのストリーム を mp4 に保存する

以下のコマンドで、HLS のストリームを mp4 に直接録画できます。

`ffmpeg -i https://example.com/.../playlist.m3u8 -movflags faststart -c copy -bsf:a aac_adtstoasc rec.mp4`


以下は、Mirrativ の HLS ストリームを mp4 に録画する例です。URL は適時変更してください

```sh
$ ffmpeg -i https://wowza-edge0004.mirrativ.com:443/liveedge/3a3187a9d2cbf0ce5d8dfe555a6d1bfb9de06cfbfff6034643e3b1655af0a7d1/playlist.m3u8 -movflags faststart -c copy -bsf:a aac_adtstoasc rec.mp4
```

### 映像と音声を分離する

以下のコマンドを使い、rec.mp4 の映像と音声を別々のファイル(audio.m4a, video.mp4)に分離します。

```sh
ffmpeg -i rec.mp4 -bsf:a aac_adtstoasc -vn -acodec copy audio.m4a
```

```sh
ffmpeg -i rec.mp4 -bsf:a aac_adtstoasc -vcodec copy -an video.mp4
```

各種情報を取り出す

```
mediainfo media.mp4 > media.info
```





### HLS のストリーミングを試す

1. mediastreamsegmenter が無い場合は以下からダウンロードする
    - https://developer.apple.com/streaming/ の Downloads から(要Apple Developer ID)


```sh

mediafilesegmenter -b http://localhost:8080/Mirrativ.com/newWebPlayer/stream -f ./stream media.mp4


```


### HLS のストリーミングを試す

```
ffmpeg -i media.mp4 -vcodec libx264
 -b:v 519k -s 768x432 -acodec libfaac
 -b:a 63.4k -ar 44100 -flags +loop-global_heade
 -map 0 -bsf h264_mp4toannexb -f segment
 -segment_format mpegts -segment_time 5
 -segment_list index.m3u8 test%03d.ts
```

```
//ffmpeg -i media.video.only.mp4 -vcodec libx264 -b:v 519k -s 432x768 -acodec libfdk_aac -b:a 63.4k -ar 44100 -flags +loop-global_header -map 0 -bsf h264_mp4toannexb -f segment -segment_format mpegts -segment_time 5 -segment_list stream/playlist.m3u8 stream/a%03d.ts
ffmpeg -i media.mp4 -vcodec libx264 -g 150 -b:v 519k -acodec libfdk_aac -b:a 63.4k -ar 44100 -flags +loop-global_header -map 0 -bsf h264_mp4toannexb -f segment -segment_format mpegts -segment_time 5 -segment_list stream/playlist.m3u8 stream/a%03d.ts
```


