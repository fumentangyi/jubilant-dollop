# 微信小程序语音/视频转文字 MVP

这是一个“微信小程序前端 + 独立后端服务”的语音/视频转文字基础项目。

## 目录

- 根目录：微信小程序端，负责选择音频/视频、上传、轮询任务、展示结果和历史记录。
- `backend/`：后端服务，负责接收文件、视频抽音频、调用转写引擎、保存任务状态。

## 后端启动

```powershell
cd backend
python app.py
```

默认监听：

```text
http://127.0.0.1:8000
```

健康检查：

```text
GET /health
```

## 接入真实开源转写程序

后端默认处于演示模式：会完成上传、任务状态、历史记录等流程，但不会真正识别语音内容。

要接入 GitHub 上的开源转写项目，例如 OpenAI Whisper、faster-whisper 或 whisper.cpp，请把它们安装到本机后，配置环境变量 `TRANSCRIBE_COMMAND`。

命令支持两个占位符：

- `{input}`：后端准备好的音频文件路径
- `{output}`：期望写入转写文本的输出文件路径

示例：

```powershell
$env:TRANSCRIBE_COMMAND='whisper "{input}" --language Chinese --model small --output_format txt --output_dir "{output_dir}"'
python app.py
```

更推荐的命令格式是直接把文本写到 `{output}`：

```powershell
$env:TRANSCRIBE_COMMAND='python transcribe.py --input "{input}" --output "{output}"'
python app.py
```

视频转文字需要本机安装 `ffmpeg`，后端会自动从视频中抽取单声道 16kHz wav 音频。

## 小程序配置

1. 用微信开发者工具导入本项目根目录。
2. 在 `utils/config.js` 中修改 `API_BASE_URL`。
3. 开发阶段可使用 `http://127.0.0.1:8000`；真机调试需要换成局域网 IP 或 HTTPS 域名。

## API

- `POST /api/transcriptions`
  - 表单字段：`type=audio|video`
  - 文件字段：`file`
- `GET /api/transcriptions/:id`
- `GET /api/transcriptions`
