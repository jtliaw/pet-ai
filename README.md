# 四灵对阵 · Four Spirits Showdown

四只会走会跳会说话的小动物，分别代表四个 AI，同时帮你核对考卷或某段说法，按“几只一致”显示结果。支持中文和 English（菜单 ⋮ 里切换）。

Four cute animals stand for four AIs. They check an exam paper or a claim at the same time and show how many agree. Chinese and English are both supported (switch in the ⋮ menu).

## 一、放到 GitHub / Put it on GitHub
1. 在 GitHub 新建一个仓库（Repository）。
2. 把这个文件夹里的所有文件（包含 `.github` 和 `android-res` 文件夹）上传到仓库。
3. **不要把 API key 写进任何文件。** key 在软件里的菜单（⋮ → 设置）填写，只保存在你自己的手机里。
   Never put API keys in any file. Enter them in the app menu; they stay on your own phone.

## 二、网页版（最快，可以安装到手机桌面）/ Web app
1. 仓库 Settings → Pages → Source 选 “Deploy from a branch”，分支选 `main`，文件夹选 `/ (root)`，保存。
2. 等一两分钟，用**手机 Chrome** 打开它给你的网址（不要在其他软件内置的窗口里打开，朗读和麦克风会不能用）。
3. Chrome 右上角 ⋮ → “安装应用”或“添加到主屏幕”。

## 三、安卓 APK（GitHub 自动打包）/ Android APK
1. 仓库顶部点 Actions → 左边选 “Build Android APK” → Run workflow。
2. 等十几分钟，完成后点进这次运行，最下面 Artifacts 里下载 `siling-duizhen-apk`，解压得到 `app-debug.apk`。
3. 发到手机安装（需要允许“安装未知来源应用”）。

打包失败时，把 Actions 里红色那一步的日志发给协助你的人，通常是软件版本问题，改一两行就能解决。

## 四、免费 API key / Free API keys
- 小猫 Kitty = Google Gemini（也负责读照片 / also reads photos）
- 小狗 Puppy = Groq
- 小机器人 Robot = Mistral
- 熊猫 Panda = OpenRouter（选带 :free 的模型 / pick a :free model）

各家的免费额度和模型名称会变，请到官网确认。没填 key 时软件是演示模式，用的是假数据。
Free quotas and model names change; check each provider. Without keys the app runs in demo mode with fake data.
