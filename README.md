# Skin Tone Advisor 🎨

肤色推荐 — AI 色彩顾问。拍照即知肤色，一键获取穿搭/妆容/发色建议。

## 功能

- 📸 摄像头实时拍照 / 相册上传 / 拖拽图片
- 🎯 点击图片选取肤色区域（15×15 像素平均取色）
- 🔬 Fitzpatrick I-VI 型肤色分类
- 🌡️ 冷暖色调 / 明度 / 饱和度分析
- 🌸 四季色彩诊断（春/夏/秋/冬）
- 🎨 10 色推荐色板 + 6 色避免色板
- 👗 穿搭 / 💄 妆容 / 💇 发色 / 💎 配饰 四维建议

## 使用

纯前端应用，无需后端，直接打开 `index.html` 即可使用。

也可部署到 GitHub Pages：Settings → Pages → Source 选 main 分支。

## 技术实现

- HTML5 Canvas 图片取色
- RGB → Lab 色彩空间转换
- ITA 角度近似算法
- Fitzpatrick 分类 + 冷暖色调判断
- 四季色彩理论 (12-tone color analysis)

## License

MIT
