# Node-Media-Server v4
[![npm](https://img.shields.io/node/v/node-media-server.svg)](https://nodejs.org/en/)
[![npm](https://img.shields.io/npm/v/node-media-server.svg)](https://npmjs.org/package/node-media-server)
[![npm](https://img.shields.io/npm/dm/node-media-server.svg)](https://npmjs.org/package/node-media-server)
[![npm](https://img.shields.io/npm/l/node-media-server.svg)](LICENSE) 

## Introduction
Node-Media-Server is a high-performance/low-latency/open-source Live Streaming Server developed based on Nodejs.  
v4 is design to implement enhanced RTMP FLV v1 support for native HEVC, VP9, AV1.  
v4 is no longer compatible with the cn_cdn extension id flv_265 standard.  
v4 is no longer compatible with flashplayer's rtmp protocol.  
v4 is incompatible with v2. Do not upgrade across major versions.

## Installation
```
npm install node-media-server -g
```

or run directly

```
npx node-media-server
```

## Features
* HTTP/HTTP2-flv Push/Play
* RTMP/RTMPS Push/Play
* GOP cache

## Roadmap
* HTTP-API
* Authentication
* Notification
* Record and Playback
* Rtmp Proxy

## Supported clients
|Client   | H.264  | HEVC | VP9 | AV1|
| ------------ | ------------ |------------ |------------ |------------ |
|  OBS_29.1+|  ✅   | ✅ |  ❌|  ✅ |
|  FFmpeg/FFplay_6.1+ |   ✅  |  ✅ |  ✅ |  ✅ |
|  NodePlayer.js_1.0+ |   ✅  |  ✅ |  ❌ |  ❌ |
|  NodeMediaClient_3.0+ |   ✅  |  ✅ |  ❌ |  ❌ |

## Usage
* obs_29.1 or above is required
* ffmpeg_6.1 or above is required

### Hosting Server Configuration

NodeMediaServer can be configured programmatically or via a `config.json` file.

#### Configuration Options

| Protocol | Property | Type | Description |
| --- | --- | --- | --- |
| `rtmp` | `bind` | String | IP address to bind RTMP server (e.g. `"0.0.0.0"`) |
| `rtmp` | `port` | Number | Port number for RTMP server (default: `1935`) |
| `rtmps` | `bind` | String | IP address to bind RTMPS server (e.g. `"0.0.0.0"`) |
| `rtmps` | `port` | Number | Port number for RTMPS server (default: `1936`) |
| `rtmps` | `key` | String | Path to SSL private key file |
| `rtmps` | `cert` | String | Path to SSL certificate file |
| `http` | `bind` | String | IP address to bind HTTP server (e.g. `"0.0.0.0"`) |
| `http` | `port` | Number | Port number for HTTP server (default: `8000`) |
| `https` | `bind` | String | IP address to bind HTTPS server (e.g. `"0.0.0.0"`) |
| `https` | `port` | Number | Port number for HTTPS server (default: `8443`) |
| `https` | `key` | String | Path to SSL private key file |
| `https` | `cert` | String | Path to SSL certificate file |

#### Example `config.json`

```json
{
  "rtmp": {
    "bind": "0.0.0.0",
    "port": 1935
  },
  "rtmps": {
    "bind": "0.0.0.0",
    "port": 1936,
    "key": "./key.pem",
    "cert": "./cert.pem"
  },
  "http": {
    "bind": "0.0.0.0",
    "port": 8000
  },
  "https": {
    "bind": "0.0.0.0",
    "port": 8443,
    "key": "./key.pem",
    "cert": "./cert.pem"
  }
}
```

#### Programmatic Usage

```js
const NodeMediaServer = require('node-media-server');

const config = {
  rtmp: {
    bind: '0.0.0.0',
    port: 1935
  },
  http: {
    bind: '0.0.0.0',
    port: 8000
  }
};

const nms = new NodeMediaServer(config);
nms.run();
```

### Push Streaming

```
ffmpeg -re -i test_265.mp4 -c copy -f flv rtmp://localhost/live/test_265
```

```
ffmpeg -re -i test_av1.mp4 -c copy -f flv http://localhost:8000/live/test_av1.flv
```

### Play Streaming
```
ffplay http://localhost:8000/live/test_265.flv
```

## License
Apache 2.0
