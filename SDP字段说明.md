# 一、WebRTC中SDP信息类视图

![WebRTC中SDP信息类视图](https://github.com/chensongpoixs/cwebrtc/blob/chensong/img/webrtc_sdp_info.png?raw=true)

# 二、WebRTC中SDP字段解析

## 1、bundle-only属性

```
a=bundle-only
```

​a=bundle-only和group属性结合使用。表示不同的media使用同一个port

```
// Zero or more media descriptions
// RFC 4566
// m=<media> <port> <proto> <fmt>
bool port_rejected = false;
// RFC 3264
// To reject an offered stream, the port number in the corresponding stream
// in the answer MUST be set to zero.
if (fields[1] == kMediaPortRejected) {
port_rejected = true;
}

....

// A port of 0 is not interpreted as a rejected m= section when it's
// used along with a=bundle-only.
if (bundle_only) 
{
if (!port_rejected) 
{
// Usage of bundle-only with a nonzero port is unspecified. So just
// ignore bundle-only if we see this.
bundle_only = false;
RTC_LOG(LS_WARNING)
	<< "a=bundle-only attribute observed with a nonzero "
	   "port; this usage is unspecified so the attribute is being "
	   "ignored.";
}
} else {
// If not using bundle-only, interpret port 0 in the normal way; the m=
// section is being rejected.
content_rejected = port_rejected;
}
```