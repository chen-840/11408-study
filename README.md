# 11408 学习舱 · 考研作战室

面向计算机考研 **11408（数一 / 英一 / 政治 / 408）** 的单文件学习站：真题研读、斩词背单词、目标校情报、AI 助教与多端同步，全部装进一个 `index.html`。

## 在线访问

| 端 | 地址 | 说明 |
| --- | --- | --- |
| doubao 托管 | <https://4mkv0xr9t8kxy.doubao.link/app/app_17jvx3sg08c> | 主公网入口 |
| GitHub Pages | <https://chen-840.github.io/11408-study/> | 公开镜像（本仓库） |
| Gitee 私有仓 | <https://gitee.com/chen-jiayao2060/11408xuecang> | 主仓（私有，含后端） |

## 功能

- **首页 3D 玻璃立方体**：Three.js 双 pass 折射玻璃（内联 GLB，离线/公网均不降级），折射首页科目大字，圆润棱边 + 色散泛光。
- **真题研读**：408 / 数一 / 英一 / 政治历年原题与解析，纸感阅读层、考点荧光标注、全屏精读。
- **斩词**：百词斩式答题交互（选错停留本页、红×绿✓、句词点击查词、例句听力、错题复习）。
- **目标校**：西电（冲刺）/ 云大（保底）复试与机试情报、倒计时作战面板。
- **AI 助教**：DeepSeek 接入（Key 仅存浏览器 localStorage，不入库）。
- **专注模式**：三套星空/动漫背景 veil、单屏适配手机与桌面。
- **多端同步**：零依赖 Node 后端（`server/server.js`，端口 8787），本机与同 Wi‑Fi 设备实时同步学习状态。

## 本地运行

```bash
# 方式一：直接双击 index.html（纯前端，数据存浏览器）
# 方式二：带同步后端
node server/server.js      # http://127.0.0.1:8787 同源托管整站 + API
```

## 技术说明

- 单文件交付：CSS / JS / 背景图 / GLB 模型全部内联，无外部资源依赖（three.js 走 jsDelivr CDN）。
- 玻璃渲染：`toNonIndexed() + computeVertexNormals()` 逐面平面法线，保证折射清晰不模糊；`RoundedBoxGeometry` 作为模型兜底。
- 同步协议：`/api/state?key=…` 增量 rev 合并；公网端无法触达内网后端时自动仅存本地。
- 数据隐私：API Key、同步密钥只存浏览器 localStorage 与本地 `server/data/db.json`，不进入任何公开仓库。

## 仓库结构

```
index.html        单文件整站（含内联资源）
README.md         本说明
```

> 后端与私有数据保存在 Gitee 主仓，本公开镜像仅含前端单文件。