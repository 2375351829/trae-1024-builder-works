# 1024 Builder 作品集

TRAE 社区 1024 狂欢周「作品秀」参赛作品，包含两件零依赖的单文件 HTML 应用，打开 [index.html](./index.html) 即可浏览。

## 作品

| 作品 | 入口 | 说明 |
| --- | --- | --- |
| 1024 位运算 · Bit Lab | [bit-lab/index.html](./bit-lab/index.html) | 把 2048 棋盘换成 1024 位寄存器（16 格 × 64 位），合并即按位或运算，单格可读成 uint64 / IPv6 / HEX+ASCII / 纳秒时间戳 |
| 1024 楼层实况墙 · Floor Wall | [floor-wall/index.html](./floor-wall/index.html) | 1024 盖楼活动数据墙：楼层时间轴、里程碑归属判定、社区 ID 定位楼层、1024 楼达成时刻预测 |

## 特点

- 单文件 HTML，零依赖、零外部请求（无 CDN、无外链字体、无统计脚本）
- 双击 `index.html` 即可离线运行
- 支持导出成就卡 / 预测卡 PNG

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 作品集首页 |
| `bit-lab/` | 作品一：1024 位运算 |
| `floor-wall/` | 作品二：1024 楼层实况墙 |
| `data/` | 作品数据 |
| `tools/` | 辅助脚本 |
| `.github/` | GitHub 配置 |
