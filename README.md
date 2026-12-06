# Krea-2 零基础云端画画指南（图文保姆版）

> **一句话看懂这个项目是干嘛的**：  
> 如果你开通了 **Gemini 付费会员**（Google AI Pro / Ultra），其实 Google 每个月都会白送你一台**带高性能显卡的云端电脑**（叫 **Google Colab**）。  
> 你**不需要买几千块钱的电脑显卡**，也不用折腾任何本地安装，只要在浏览器里按图片点几下、复制 4 段代码，10 分钟就能在云端把 **Krea-2** 部署跑通、顺利出图！

### Krea-2 云端成品视觉参考（以下为 2K 进阶效果；教程带你先用官方流程在云端部署跑通）

| 暖阳胶片暗房 | 彩光午后女孩 | 雨夜电车少女 |
| :---: | :---: | :---: |
| ![暖阳胶片暗房](assets/showcase/showcase_01.jpg) | ![彩光午后女孩](assets/showcase/showcase_02.jpg) | ![雨夜电车少女](assets/showcase/showcase_03.jpg) |

---

## 一、动手前先搞懂 3 件小事（完全大白话版）

### 1. 我需要准备什么？
- **一个开通了 Gemini 付费会员的 Google 账号**（`Google AI Pro` 或 `Google AI Ultra`）。
- **能正常打开 Google 网页和 GitHub 的网络**（手机、电脑浏览器都行，推荐电脑 Chrome 或 Edge）。

### 2. 这相当于花多少钱？会员点数够用吗？
把会员自带的 **Colab 算力点** 想象成「网吧计时点卡」就行：
- **Google AI Pro 会员**：每个月送 **200 点**。
- **Google AI Ultra 会员**：每个月送 **2,000 点**。
- **玩多久扣多少点？**
  - 用最基础的 **T4 显卡**：玩 1 个小时大约扣 **`1.5` 点** → 200 点够你玩 **115 ~ 140 小时**！
  - 用更快的 **L4 显卡**：玩 1 个小时大约扣 **`2.5` 点** → 画图更快，看到列表里有也可以优先选。
- **第一次装环境贵吗？**
  - 第一次照本教程安装、下载模型大概花 10 分钟，**只扣大约 `0.3` 点**；后面按基础参数跑图算，**200 点一个月画两三千张完全够用！**

### 3. 看懂代码运行的 3 种图标（小白必看！）
等会儿你贴入代码后，每段代码左上角都会有一个「播放键 `▶`」，点它之后只有 3 种状态：
- 🔄 **图标一直在转圈**：云端电脑正在干活（尤其第 3 段下模型要等几分钟），**千万别关网页，耐心等！**
- ✅ **变成绿色小对勾**：这一段彻底跑完了！**看到绿勾再点下一段**。
- ❌ **变成红色感叹号**：说明某一步没对齐（比如忘选显卡、跳步了），拉到网页最底部看报错，或直接去最下面的[「报错排查表」](#-五遇到红字报错怎么办小白自查表)找答案。

---

## 二、手把手图文教程（小学生也能照着点通）

> 💡 **懒人小贴士**：下面所有截图里，我都帮你把**英文界面**和**中文界面**的按钮名字都写出来了，不管你浏览器显示中文还是英文都能一秒找到！

### 第 1 步：打开 Google Colab 并登录付费账号
1. 点这个网址打开云端电脑首页：**[https://colab.research.google.com/](https://colab.research.google.com/)**
2. 如果你还没登录，点右上角白色的 **`Sign in`（登录）** 按钮，登录你充了 **Gemini 付费会员**的那个 Google 账号。
   *(如果你本来就登着别的免费 Google 账号，点右上角头像切换成付费那个号。)*

![第1步：点击右上角登录](assets/guide/step1_login.jpg)

---

### 第 2 步：点击「新建笔记本」
登录进来后，点左上方那个浅蓝色的 **`+ New notebook`（+ 新建笔记本）** 按钮。  
*(小提示：如果一打开网页中间弹出了深色的「打开笔记本」列表框，直接点弹窗右下角的 **`取消 / Cancel`** 关掉它，就能看到左上角那颗浅蓝色 **`+ 新建笔记本`** 按钮。把「笔记本」理解成一块空白工作台，等会儿我们把 4 段代码贴进去跑。)*

![第2步：点击新建笔记本](assets/guide/step2_new_notebook.jpg)

*(极客快捷入口：如果你懒得手动建格子复制代码，也可以点这里直接打开现成 4 格版笔记本 [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zhenyuhan671-lab/krea2-colab-quickstart/blob/main/notebooks/Krea2_Colab_Quickstart.ipynb)，然后直接从第 3 步选显卡开始！)*

---

### 第 3 步：先选显卡（前置准备，忘选后面会报错！）
刚新建的笔记本默认只有 CPU（没有显卡跑不动画画模型），所以一定要先点上面菜单栏配好显卡：
1. 点顶部菜单 **`Runtime`（代码执行程序）** → 点下拉菜单里的 **`Change runtime type`（更改运行时类型）**；

![第3步：打开更改运行时类型菜单](assets/guide/step3_runtime_menu.jpg)

2. 在弹出来的窗口里，找到 **Hardware accelerator（硬件加速器）**，选中 **`T4 GPU`**（如果列表里能点 **`L4 GPU`** 也可以优先选 L4），然后点右下角蓝色 **`Save`（保存）**。

![第4步：选择T4显卡并保存](assets/guide/step4_select_gpu.jpg)

> 等一两秒，看到右上角从 `Connecting` 变成**绿色小对勾 + `RAM / Disk`（内存 / 磁盘）**，就说明你的云端显卡电脑已经开机连好啦！

---

### 第 4 步：添加 4 个代码格，按 `1 → 2 → 3 → 4` 挨个复制运行

回到笔记本页面：
- 点击左上角 **`+ Code`（+ 加代码）** 按钮，多点几下建出 **4 个代码框**；
- 把下面 **代码 1 ~ 代码 4** 分别点右上角「复制按钮」贴进对应的第 1~4 个代码框；
- **记住：必须从 1 到 4 挨个点左上角 `▶` 运行！上一格出现绿色对勾 ✅ 再点下一格！**

*(说明：这套 4 段代码结构很清晰，如果你以后想自己改下载源、换别的 ComfyUI 插件、底模或 LoRA，也可以直接照这个思路改写；不想折腾的话直接原封不动复制用就行。)*

![第5步：加格子并按1到4挨个运行](assets/guide/step5_paste_and_run.jpg)

---

#### ▶ 代码 1：检查显卡 + 连接你的 Google 云盘（把整个项目与模型永久存进云盘，下次免重下）
```python
# === 代码 1：检查 GPU 并连接 Google Drive（把整个项目与模型永久存到云盘，下次免重下）===
import os, shutil, torch
from google.colab import drive

if torch.cuda.is_available():
    print(f"🖥️ 已连接 GPU: {torch.cuda.get_device_name(0)} | 显存: {torch.cuda.get_device_properties(0).total_memory/(1024**3):.1f} GB")
else:
    raise RuntimeError("❌ 未检测到 GPU！请点击顶部【代码执行程序 -> 更改运行时类型】选择 T4 或 L4 GPU 后重试。")

drive.mount("/content/drive", force_remount=False)

COMFY_DIR = "/content/drive/MyDrive/Krea2_Colab/ComfyUI"
os.makedirs(COMFY_DIR, exist_ok=True)

drive_free_gb = shutil.disk_usage("/content/drive/MyDrive").free / (1024**3)
print(f"☁️ Google Drive 剩余空间: {drive_free_gb:.1f} GB")
if os.path.exists(f"{COMFY_DIR}/models/diffusion_models/krea2_turbo_fp8_scaled.safetensors"):
    print("🎉 检测到云盘里已存有 ComfyUI 项目与 Krea-2 模型，后续步骤会自动跳过下载，秒级启动！")
elif drive_free_gb < 22.0:
    print("⚠️ 提示：Google 云盘可用空间不足 22 GB，建议清理空间或换用已开通 Gemini Pro/Ultra（含 2TB+ 云盘）的账号，以免模型存不完整。")
else:
    print("✅ Drive 空间充足！整个项目、17.3GB 模型、工作流和出图都会永久保存在云盘，下次打开直接运行即可，不用重下。")
```
- 点第 1 格的 **`▶`** 后，屏幕中间会弹出一个询问框：**「Permit this notebook to access your Google Drive files?（允许此笔记本访问您的 Google 云端硬盘文件吗？）」**
- 点蓝色的 **`Connect to Google Drive`（连接到 Google 云端硬盘）**，在跳出来的授权窗口里选你的 Google 账号，一路点 **`继续 / 允许`** 即可。
- *为什么要连云盘？因为 Colab 的免费/临时电脑关机后本地盘会清空！连上你的 Google 云盘后，**整个 ComfyUI 软件、17.3GB 官方模型、工作流模板、常用 LoRA 以及画出来的每一张图，全部都会永久保存在你自己的 Google 云盘里（Pro 会员自带 2TB、Ultra 自带 30TB 空间）**。以后每次重开 Colab，不需要再重新克隆软件、也不需要再重新下载模型，十几秒检查跳过就能直接开画！*

![第6步：点蓝字允许连接Google云盘](assets/guide/step6_drive_allow.jpg)

---

#### ▶ 代码 2：安装画画软件 ComfyUI 到云盘 + 导入基础画画模板
等代码 1 出现绿色对勾后，点第 2 格的 **`▶`**。首次运行大概要等 1 分钟（下次打开因为云盘里已经存好了 ComfyUI，会自动跳过克隆，只需要几秒装好当前机器依赖），看到最后打印 **`✅ 代码 2 完成！请继续点击运行代码 3。`** 即可。
```python
# === 代码 2：安装画画软件 ComfyUI 到云盘，并写入基础模板（已有则自动跳过下载）===
import os, urllib.request

COMFY_DIR = "/content/drive/MyDrive/Krea2_Colab/ComfyUI"
if not os.path.exists("/content/drive/MyDrive"):
    raise RuntimeError("❌ 请先运行代码 1，连接好 Google 云盘！")

if not os.path.exists(f"{COMFY_DIR}/main.py"):
    print("🔄 首次部署：正在把画画软件 ComfyUI 下载到你的 Google 云盘...")
    !git clone -q https://github.com/comfyanonymous/ComfyUI.git "{COMFY_DIR}"
else:
    print("⏭️ 检测到云盘已保存 ComfyUI 主程序，跳过克隆下载！")

os.chdir(COMFY_DIR)
print("📦 正在为当前云端电脑装好运行依赖（约 30~60 秒，看到转圈不要关页面）...")
!pip install -q -r "{COMFY_DIR}/requirements.txt" huggingface_hub

for sub in ["user/default/workflows", "output", "input", "models/diffusion_models", "models/text_encoders", "models/vae", "models/loras"]:
    os.makedirs(os.path.join(COMFY_DIR, sub), exist_ok=True)

wf_target = os.path.join(COMFY_DIR, "user/default/workflows/krea2_turbo_basic.json")
if not os.path.exists(wf_target):
    wf_url = "https://raw.githubusercontent.com/zhenyuhan671-lab/krea2-colab-quickstart/main/workflows/krea2_turbo_basic.json"
    urllib.request.urlretrieve(wf_url, wf_target)
    print(f"📄 已保存基础画画模板到云盘: {wf_target}")
else:
    print("⏭️ 基础画画模板已在云盘就绪！")

print("\n✅ 代码 2 完成！请继续点击运行代码 3。")
```

---

#### ▶ 代码 3：下载 Krea-2 官方模型到云盘（共约 17.3 GB，下次自动跳过）
等代码 2 出现绿色对勾后，点第 3 格的 **`▶`**。  
首次运行需要把 3 个核心大模型直接下载并永久存到你的 Google 云盘（共约 17.3 GB，**首次大概等 3 ~ 6 分钟，耐心等它变成绿色对勾并打印 `✅ 代码 3 完成`；以后每次重新开 Colab 都会检测到云盘已有模型并直接跳过，1 秒完成！**）
```python
# === 代码 3：下载 Krea-2 官方模型三件套到云盘（共约 17.3 GB，下次自动跳过）===
import os, shutil
from huggingface_hub import hf_hub_download

COMFY_DIR = "/content/drive/MyDrive/Krea2_Colab/ComfyUI"
if not os.path.exists(f"{COMFY_DIR}/main.py"):
    raise RuntimeError("❌ 请先按顺序运行代码 1 和代码 2！")

BASE_MODELS = os.path.join(COMFY_DIR, "models")
targets = [
    ("diffusion_models/krea2_turbo_fp8_scaled.safetensors", 8000),
    ("text_encoders/qwen3vl_4b_fp8_scaled.safetensors", 3000),
    ("vae/qwen_image_vae.safetensors", 150),
]

for rfile, min_mb in targets:
    dst = os.path.join(BASE_MODELS, rfile)
    if os.path.isfile(dst) and os.path.getsize(dst) >= min_mb * 1024 * 1024:
        print(f"⏭️ 云盘已存在，跳过下载: {os.path.basename(dst)}")
        continue
    tmp = "/tmp/hf_dl"
    shutil.rmtree(tmp, ignore_errors=True)
    print(f"⬇️ 正在从 Hugging Face (Comfy-Org/Krea-2) 下载 {os.path.basename(dst)} 到云盘...")
    dl = hf_hub_download(repo_id="Comfy-Org/Krea-2", filename=rfile, local_dir=tmp)
    os.makedirs(os.path.dirname(dst), exist_ok=True)
    shutil.move(dl, dst)
    shutil.rmtree(tmp, ignore_errors=True)

shutil.rmtree(os.path.expanduser("~/.cache/huggingface/hub"), ignore_errors=True)
print("\n✅ 代码 3 完成：Krea-2 官方三件套已永久存入云盘！请继续运行代码 4 启动网页。")
```

---

#### ▶ 代码 4：从云盘启动 ComfyUI 网页并生成链接
等代码 3 出现绿色对勾后，点第 4 格的 **`▶`**。稍等半分钟，下面日志会开始滚动：
1. 看到输出里出现 **`To see the GUI go to: http://127.0.0.1:8188`**；
2. 往上看几行，你会看到一串蓝色的 **`https://xxxxxx.trycloudflare.com`** 链接；
3. **直接点击这个 `trycloudflare.com` 蓝色链接**，就会自动打开画画网页啦！

![第6步补充：只点蓝色 trycloudflare 链接](assets/guide/step6b_trycloudflare.jpg)

> ⚠️ **关键防坑提醒**：  
> 代码 4 跑起来之后**不要手动停止第 4 格**（让它一直转圈挂在后台提供网页服务，关了网页就断了！）。另外如果以后你在别处看到 `.colab.dev` 之类的地址千万别点，**只点 `trycloudflare.com` 这个链接**，不然左侧工作流会加载不出来。  
> 提示：因为模型直接保存在 Google 云盘，每次新开机后**第 1 次点生成时，把大模型从云盘载入显卡大约需要 1~2 分钟**，耐心等待加载完成即可（第二张起就会很快）。

```python
# === 代码 4：从云盘启动 ComfyUI 并生成本机可直接点击打开的公网链接 ===
import os, re, socket, subprocess, threading, time, torch

COMFY_DIR = "/content/drive/MyDrive/Krea2_Colab/ComfyUI"
if not os.path.exists(f"{COMFY_DIR}/main.py") or not os.path.exists(f"{COMFY_DIR}/models/diffusion_models/krea2_turbo_fp8_scaled.safetensors"):
    raise RuntimeError("❌ 请先按顺序运行代码 1、2、3！")

os.chdir(COMFY_DIR)
!pkill -f "cloudflared" 2>/dev/null || true
!pkill -f "python.*main.py" 2>/dev/null || true

if not os.path.exists("/usr/local/bin/cloudflared") and not os.path.exists("/usr/bin/cloudflared"):
    !wget -q https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64.deb
    !dpkg -i cloudflared-linux-amd64.deb > /dev/null

def start_cloudflared(port):
    while True:
        time.sleep(0.5)
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        if s.connect_ex(("127.0.0.1", port)) == 0:
            s.close()
            break
        s.close()
    for attempt in range(1, 6):
        p = subprocess.Popen(
            ["cloudflared", "tunnel", "--url", f"http://127.0.0.1:{port}"],
            stdout=subprocess.DEVNULL, stderr=subprocess.PIPE
        )
        printed = False
        for line in p.stderr:
            if not printed:
                m = re.search(r"https://[a-zA-Z0-9-]+\.trycloudflare\.com", line.decode(errors="ignore"))
                if m:
                    print(f"\n🌐 等下方出现 'To see the GUI' 后，点击此链接在本机浏览器打开 ComfyUI：\n{m.group(0)}\n", flush=True)
                    printed = True
        p.wait()
        if printed:
            break
        time.sleep(attempt * 4)

threading.Thread(target=start_cloudflared, daemon=True, args=(8188,)).start()
vram_gb = torch.cuda.get_device_properties(0).total_memory / (1024**3) if torch.cuda.is_available() else 0
print(f"⚙️ 检测到 GPU 显存: {vram_gb:.1f} GB，正在启动 ComfyUI...\n", flush=True)
!python main.py --enable-cors-header "*"
```

---

### 第 5 步：进入画画网页，改一句话直接出图！

点进蓝色 `trycloudflare.com` 链接后，对照下面这 4 个步骤点就行了：
1. **点 ①（最左边图标 `Workflows / 工作流`）**：在弹出的列表里点击打开提前给你备好的 **`krea2_turbo_basic`**；
2. **改 ②（`4. 正向提示词`）**：把框里的英文删掉，换成你想画的画面英文描述；
3. **检查 ③（采样参数千万别乱改）**：确认 `steps = 8`、`cfg = 1.0`、`sampler_name = euler`、`scheduler = simple`，**不要改成 20 步或提高 CFG，改高了反而会画糊！**
4. **点 ④（右上角蓝色 `Run / 运行`）**：点一下，首次从云盘载入模型到显卡约需 1~2 分钟，之后很快就能出图啦！

![第7步：在ComfyUI网页打开模板并点Run出图](assets/guide/step7_comfyui_run.jpg)

---

## 三、不会写英文提示词？画好的图怎么存？

### 1. 不会写英文提示词怎么办？
直接打开你平时聊天的 **Gemini**（或者任何翻译软件），对它说一句话：
> `帮我把下面这句话翻译成适合 AI 绘画的英文提示词，只给我英文：` + 你想画的中文画面

然后把英文复制粘进第 ② 个框 **`4. 正向提示词`** 就行！这里也送你 **3 组复制就能直接用来测试基础出图的英文提示词模板**：

- **暖阳胶片暗房（示例 1）**：
  ```text
  Anime illustration, a girl wearing an oversized cream knit sweater holding up 35mm film strips toward warm afternoon window sunlight, glowing dust motes, vivid shadows, nostalgic camera shop background, ultra-detailed.
  ```
- **彩光午后女孩（示例 2）**：
  ```text
  Anime portrait, a dark-haired girl resting her head gently on folded arms beside a window with rainbow prism sunlight refracting across her white jacket, soft warm highlights, expressive sparkling eyes, ultra-detailed.
  ```
- **雨夜电车少女（示例 3）**：
  ```text
  Anime style illustration of a short-haired girl in a sailor uniform sitting beside a rain-streaked train window at twilight, warm golden streetlights glowing through raindrops, cinematic lighting, melancholic cozy atmosphere, ultra-detailed.
  ```

### 2. 画好的图怎么下载到电脑？
- **最简单的方法**：图画完后，会直接出现在最右边 **`9. 保存到 Google Drive`** 框里。鼠标右键点击图片 → 点 **`Save Image`** 就能直接保存到你的电脑！
- **自动云端备份**：不用担心刷新网页图没了，每画完一张图都已经自动存进了你 **Google 云端硬盘 → `Krea2_Colab` → `ComfyUI` → `output`** 文件夹里。

### 3. 画完不玩了记得省点（好习惯）
画完收工不玩的时候，回到 Colab 网页，点击第 4 格左上角的停止键 **`■`**，再点右上角 `RAM / Disk` 旁边的 **`▼` 下拉箭头 → `Disconnect and delete runtime`（断开连接并删除运行时）**，这样就不会在后台继续扣你的算力点啦！

---

## 四、配套文件说明
- 完整 4 格笔记本文件（可直接打开或上传进 Colab）：[`notebooks/Krea2_Colab_Quickstart.ipynb`](notebooks/Krea2_Colab_Quickstart.ipynb)
- 纯原生基础工作流文件（仅 9 个 ComfyUI 官方内置节点，零第三方插件）：[`workflows/krea2_turbo_basic.json`](workflows/krea2_turbo_basic.json)
- 官方模型来源（Comfy-Org 免登录直下）：[`Comfy-Org/Krea-2`](https://huggingface.co/Comfy-Org/Krea-2)

---

## 五、遇到红字报错怎么办？（小白自查表）

| 遇到的现象 | 原因是什么 | 怎么解决 |
| :--- | :--- | :--- |
| 运行代码 1 报错 `❌ 未检测到 GPU` | 第 3 步忘选显卡了 | 点顶部 `Runtime（代码执行程序） -> Change runtime type（更改运行时类型）` 选中 `T4 GPU` 点 `Save`，再重新运行代码 1。 |
| 运行代码 2 / 3 / 4 报错 `❌ 请先运行代码 X` | 跳着点运行了，或者上一格还没跑完 | 严格按 `1 → 2 → 3 → 4` 顺序，等上一格左上角变成**绿色小对勾 ✅** 再点下一格。 |
| 第 1 格一直卡住没反应 | 弹出的 Google 云盘授权框被你关掉了或挡住了 | 重新点一次代码 1 的 `▶`，弹出小窗点 **`Connect to Google Drive`** 并选账号点 **`允许`**。 |
| 进了 ComfyUI 左侧工作流是空的 / 报错 | 点成了别的地址，或者代码 2 没跑完 | 回到 Colab 看代码 4 输出，**只点 `https://xxxx.trycloudflare.com` 这个链接**；或者把本仓库 `workflows/krea2_turbo_basic.json` 下载到电脑直接拖进 ComfyUI 网页空白处。 |
| 点运行后第一张图等了快 2 分钟 | 模型从云盘挂载目录首次读入显卡 | 正常现象！云盘读取大模型约需 1~2 分钟，请看后台日志耐心等加载完，第二张起会快很多。 |
| 画出来的图颜色怪、糊成一团 | 步数或 CFG 被调高了 | 点一下画布上第 7 格 `KSampler`，确认 `steps` 是 **`8`**、`cfg` 是 **`1.0`**、`sampler_name` 是 **`euler`**。 |
| 怎么调节图片横屏 / 竖屏大小？ | 想改分辨率 | 点画布第 6 格 `EmptyLatentImage`，横屏一般 `1280×720`，竖屏可以改 `720×1280` 或 `1024×1024`。 |

---

## 六、进阶扩展（按需自取）：白垩光项目 & Krea-2 常用 LoRA 下载代码

> **纯新手可以跳过这一节**！上面的 4 段代码已经足够画出非常清晰的图片了。  
> 如果你想尝试**不同画风**（写实质感、二次元插画、光影增强），或者想体验更进阶的「**白垩光**」工作流，可以按需要挑选下面对应的项目和下载代码：

### 1. 白垩光项目 GitHub 地址（进阶工作流与插件）
- **白垩光（Comfyui-K2-Editorial）原项目地址**：[https://github.com/lingdongbudong/Comfyui-K2-Editorial](https://github.com/lingdongbudong/Comfyui-K2-Editorial)
- **常见搭配开源插件与高清放大模型（按白垩光项目需要选装）**：
  - `XB_ToolBox` 工具节点：[https://github.com/wjluoxiao/XB_ToolBox](https://github.com/wjluoxiao/XB_ToolBox)
  - `ComfyUI_UltimateSDUpscale` 高清放大节点：[https://github.com/ssitu/ComfyUI_UltimateSDUpscale](https://github.com/ssitu/ComfyUI_UltimateSDUpscale)
  - `4x-UltraSharp` 放大模型（Hugging Face）：`Kim2091/UltraSharp`（`4x-UltraSharp.pth`，下载后放入 `Krea2_Colab/ComfyUI/models/upscale_models/`）

### 2. Krea-2 常用风格 LoRA 单点下载代码（想要哪个直接复制哪一段，不用改代码！）

> **怎么用？**  
> 在 Colab 里跑完**代码 2（或代码 3）**之后、点**代码 4**启动网页之前，点 **`+ 代码`** 多加一格，**你想要哪个画风，就直接点下面对应那一格右上角「复制」贴进去点 `▶` 运行即可（完全不用自己改任何代码！）**。所有模型都会永久存在你的 Google 云盘 `Krea2_Colab/ComfyUI/models/loras/` 里，下次打开 Colab 也不用重新下载！  
> 下载完运行代码 4 打开网页后，在 ComfyUI 画布空白处双击搜索 **`LoraLoader`** 节点，把下好的 LoRA 接进底模和采样器之间就能出图。*(如果已经运行了代码 4，只需点代码 4 左上角 `■` 停止，下完 LoRA 再点一次代码 4 `▶` 即可。)*

#### ① 写实质感增强 (`Krea_2_in_real_krea2.safetensors`)
```python
import os, subprocess
dst = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras/Krea_2_in_real_krea2.safetensors"
os.makedirs(os.path.dirname(dst), exist_ok=True)
if not os.path.exists(dst):
    subprocess.run(["curl", "-fL", "--retry", "3", "-A", "Mozilla/5.0", "-o", dst, "https://www.modelscope.cn/models/hdsmlz/Krea_2_in_real_krea2/resolve/master/Krea_2_in_real_krea2_3320272_epoch_20.safetensors"], check=True)
print("✅ 已保存到云盘:", dst)
```

#### ② Niji 二次元插画风 (`NIJISIS_krea2_V_2.safetensors`)
```python
import os, shutil
from huggingface_hub import hf_hub_download
dst = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras/NIJISIS_krea2_V_2.safetensors"
os.makedirs(os.path.dirname(dst), exist_ok=True)
if not os.path.exists(dst):
    p = hf_hub_download("lucaszhouch/comfy-cloud-krea2-repro-20261011", "NIJISIS_krea2_V_2.safetensors", local_dir="/tmp/lora_dl")
    shutil.move(p, dst); shutil.rmtree("/tmp/lora_dl", ignore_errors=True)
print("✅ 已保存到云盘:", dst)
```

#### ③ Kieed 清新插画风 (`kieed_style_krea2_v2.safetensors`)
```python
import os, shutil
from huggingface_hub import hf_hub_download
dst = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras/kieed_style_krea2_v2.safetensors"
os.makedirs(os.path.dirname(dst), exist_ok=True)
if not os.path.exists(dst):
    p = hf_hub_download("Avoiex/kieed_style_krea2_v2", "kieed_style_krea2_v2.safetensors", local_dir="/tmp/lora_dl")
    shutil.move(p, dst); shutil.rmtree("/tmp/lora_dl", ignore_errors=True)
print("✅ 已保存到云盘:", dst)
```

#### ④ 日系厚涂画风 (`kazutake-hazano_k2_v1.safetensors`)
```python
import os, shutil
from huggingface_hub import hf_hub_download
dst = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras/kazutake-hazano_k2_v1.safetensors"
os.makedirs(os.path.dirname(dst), exist_ok=True)
if not os.path.exists(dst):
    p = hf_hub_download("k2loras/krea2-lora-archive", "2026-07-19/Krea-2/2210902_Style---Kazutake-Hazano--Newbie---Anima---Krea2/3145974/kazutake-hazano_k2_v1.safetensors", local_dir="/tmp/lora_dl")
    shutil.move(p, dst); shutil.rmtree("/tmp/lora_dl", ignore_errors=True)
print("✅ 已保存到云盘:", dst)
```

#### ⑤ 画面精致度强化 (`krea2-masterpieces-v51.safetensors`)
```python
import os, shutil
from huggingface_hub import hf_hub_download
dst = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras/krea2-masterpieces-v51.safetensors"
os.makedirs(os.path.dirname(dst), exist_ok=True)
if not os.path.exists(dst):
    p = hf_hub_download("lucaszhouch/comfy-cloud-krea2-repro-20261011", "krea2-masterpieces-v51.safetensors", local_dir="/tmp/lora_dl")
    shutil.move(p, dst); shutil.rmtree("/tmp/lora_dl", ignore_errors=True)
print("✅ 已保存到云盘:", dst)
```

#### ⑥ 极光旧梦光影质感 (`krea2_auroraNostalgia_AURORAL_1.0.safetensors`)
*(注：此文件来自 Civitai，如直连受限可在浏览器下载后手动上传至云盘 `Krea2_Colab/ComfyUI/models/loras/`)*
```python
import os, subprocess
dst = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras/krea2_auroraNostalgia_AURORAL_1.0.safetensors"
os.makedirs(os.path.dirname(dst), exist_ok=True)
if not os.path.exists(dst):
    subprocess.run(["curl", "-fL", "--retry", "3", "-A", "Mozilla/5.0", "-o", dst, "https://civitai.com/api/download/models/3405205?fileId=3331328"], check=True)
print("✅ 已保存到云盘:", dst)
```

#### ⑦ 我全都要：一键下载以上全部 6 个 LoRA（不用改代码）
```python
import os, shutil, subprocess
from huggingface_hub import hf_hub_download

LORA_DIR = "/content/drive/MyDrive/Krea2_Colab/ComfyUI/models/loras"
os.makedirs(LORA_DIR, exist_ok=True)

ITEMS = [
    ("Krea_2_in_real_krea2.safetensors", "url", "https://www.modelscope.cn/models/hdsmlz/Krea_2_in_real_krea2/resolve/master/Krea_2_in_real_krea2_3320272_epoch_20.safetensors"),
    ("NIJISIS_krea2_V_2.safetensors", "hf", ("lucaszhouch/comfy-cloud-krea2-repro-20261011", "NIJISIS_krea2_V_2.safetensors")),
    ("kieed_style_krea2_v2.safetensors", "hf", ("Avoiex/kieed_style_krea2_v2", "kieed_style_krea2_v2.safetensors")),
    ("kazutake-hazano_k2_v1.safetensors", "hf", ("k2loras/krea2-lora-archive", "2026-07-19/Krea-2/2210902_Style---Kazutake-Hazano--Newbie---Anima---Krea2/3145974/kazutake-hazano_k2_v1.safetensors")),
    ("krea2-masterpieces-v51.safetensors", "hf", ("lucaszhouch/comfy-cloud-krea2-repro-20261011", "krea2-masterpieces-v51.safetensors")),
    ("krea2_auroraNostalgia_AURORAL_1.0.safetensors", "url", "https://civitai.com/api/download/models/3405205?fileId=3331328"),
]

for fname, kind, src in ITEMS:
    dst = os.path.join(LORA_DIR, fname)
    if os.path.isfile(dst) and os.path.getsize(dst) > 50 * 1024 * 1024:
        print("⏭️ 已存在，跳过:", fname); continue
    try:
        if kind == "hf":
            p = hf_hub_download(src[0], src[1], local_dir="/tmp/hf_lora")
            shutil.move(p, dst); shutil.rmtree("/tmp/hf_lora", ignore_errors=True)
        else:
            subprocess.run(["curl", "-fL", "--retry", "3", "-A", "Mozilla/5.0", "-o", dst, src], check=True)
        print("✅ 下载完成:", fname)
    except Exception as e:
        print("⚠️ 跳过失败项:", fname, e)

shutil.rmtree(os.path.expanduser("~/.cache/huggingface/hub"), ignore_errors=True)
print("🎉 全部 LoRA 已存入云盘:", LORA_DIR)
```

