# 对话实时翻译 · LinguaMate

> 面对面说话，屏幕上逐句出译文，直接把手机递给对方看。

**▶ 在线使用：<https://aaawaguejitan-design.github.io/lingua-talk/>**

## 功能

- 双向：我说中文 → 英文 / I speak English → 中文，一点切换
- 文字输入或**浏览器语音输入**（按住说话），识别结果自动翻译
- 「给对方看」模式：大字号显示译文
- 一键复制译文、清空

## 关于 API Key

DeepSeek 的 Key 只存在**你自己浏览器的 localStorage**，不会上传到任何服务器；不填 Key 会自动走免费接口。

## 技术

- **单文件 HTML**；用 Web Speech API 做语音识别（Chrome / 部分安卓 WebView 支持，不支持时可退化为打字）
- 翻译引擎可切换：MyMemory 免费接口 / DeepSeek
- 移动端优先，输入框跟随键盘，适合一人一句的面对面场景

## 运行

```bash
python3 -m http.server 8080
# 打开 http://localhost:8080/
```

## 更多作品

[BOM Master](https://github.com/aaawaguejitan-design/bom-master) ·
[方块叠叠乐](https://github.com/aaawaguejitan-design/block-stack) ·
[货柜消除大师](https://github.com/aaawaguejitan-design/container-match) ·
[赛博角斗场](https://github.com/aaawaguejitan-design/cyber-arena) ·
[三十岁之前](https://github.com/aaawaguejitan-design/slg-before-thirty) ·
[焊王争霸](https://github.com/aaawaguejitan-design/pcb-solder-sim) ·
[文档双语工坊](https://github.com/aaawaguejitan-design/lingua-doc)
