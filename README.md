# Krea-2 Colab 一键云端部署指南（Gemini 付费会员专享极简版）

> **零本地显卡要求、零复杂第三方插件**——只要你有 **Google AI Pro / Ultra** 付费会员，就能直接用自带的 Colab 云端 GPU 算力，几步跑通 **Krea-2 Turbo** 8 步极速出图。

---

## 一、前置说明：会员权益与算力点消耗

Google 已将 Colab 算力整合进 Google AI 付费会员权益中：

| 订阅方案 | 每月 Colab 算力点 | 可用 GPU 与核心特点 |
| :--- | :--- | :--- |
| **Google AI Pro**（$19.99/月） | **200 点 / 月** | 可连接 **T4 (15GB)** / **L4 (24GB)** 等云端 GPU，90 天滚动有效 |
| **Google AI Ultra** | **2,000 点 / 月** | 可连接 **A100 / H100** 高阶 GPU，并支持 24 小时后台防断线 |

### 算力消耗与生图数量预估（以 Pro 用户 200 点为例）

- **显卡每小时大致消耗**：
  - **NVIDIA T4（15GB）**：约 `1.4 ~ 1.7 点/小时` → **200 点约可用 115 ~ 140 小时**
  - **NVIDIA L4（24GB）**：约 `2.1 ~ 3.0 点/小时` → **200 点约可用 66 ~ 95 小时**（显存更大、速度更快，有 L4 推荐优先选）
- **首次完整部署消耗**：
  - 安装 ComfyUI + 下载官方三件套（约 `17.3 GB`）+ 启动，在 T4 上约花 `8 ~ 12 分钟`，**约消耗 `0.25 ~ 0.35` 点**。
- **后续生图预估（纯原生 8 步直出）**：
  - 默认 `1280×720` / `1024×1024` 8 步出图，200 点一个月约可生成 **2,000 ~ 3,000+ 张图**。
- **⚠️ 省点提醒**：画完不玩时，务必点 Colab 右上角 `▼` → **「断开连接并删除运行时」**，避免空载挂机继续扣点。

---

## 二、完整文字操作流程（从登录到出图）

### 第 1 步：登录 Colab → 新建笔记本 → 选显卡（前置准备）
1. 打开 [Google Colab](https://colab.research.google.com/)。
2. 如果尚未登录，点击网页右上角 **`Sign in / 登录`** 按钮，登录你开通了 **Google AI Pro / Ultra** 的 Google 账号。
3. 登录后回到主界面，点击左上方蓝色的 **`+ 新建笔记本`**（`+ New notebook`），创建一个空白笔记本。
4. 配置云端显卡：点击顶部菜单 **`代码执行程序（Runtime）` → `更改运行时类型（Change runtime type）`**。
5. 在「硬件加速器」里选 **`T4 GPU`**（列表有 **`L4 GPU`** 可优先选 L4）→ 点击 **`保存（Save）`**，等待右上角连上显卡出现 **`RAM / 磁盘`** 状态条。

---

### 第 2 步：依次复制运行代码 1 ~ 4（挨个运行）

在新建的 Colab 笔记本里点击 **`+ 代码`** 多建几个代码格，按 **1 → 2 → 3 → 4** 的顺序复制粘贴下方代码，**上一格跑出绿色对勾后再点下一格左上角的 `▶` 运行**（*你也可以按这个 4 步结构自行改写下载源，去部署自己的 ComfyUI 插件、底模或 LoRA；不想折腾的话直接复制下面的代码用就行*）：

#### 代码 1：检查 GPU 并挂载 Google Drive（保存工作流与成图）
> 弹出「允许此笔记本访问您的 Google 云端硬盘文件吗？」时，点击 **`连接到 Google 云端硬盘`** 并选账号允许授权。

```python
# === 代码 1：检查 GPU 并挂载 Google Drive（保存工作流与成图）===
import os, shutil, torch
from google.colab import drive

if torch.cuda.is_available():
    print(f"🖥️ 已连接 GPU: {torch.cuda.get_device_name(0)} | 显存: {torch.cuda.get_device_properties(0).total_memory/(1024**3):.1f} GB")
else:
    raise RuntimeError("❌ 未检测到 GPU！请点击顶部【代码执行程序 -> 更改运行时类型】选择 T4 或 L4 GPU 后重试。")

drive.mount("/content/drive", force_remount=False)

PERSIST_DIR = "/content/drive/MyDrive/Krea2_Colab"
for sub in ["user/default/workflows", "output", "input"]:
    os.makedirs(os.path.join(PERSIST_DIR, sub), exist_ok=True)

drive_free_gb = shutil.disk_usage("/content/drive/MyDrive").free / (1024**3)
print(f"☁️ Google Drive 剩余空间: {drive_free_gb:.1f} GB")
if drive_free_gb >= 22.0:
    print("✅ Drive 空间充足：本次会将 17.3GB 官方模型也缓存到 Drive，下次重启免重下！")
else:
    print("ℹ️ Drive 剩余空间 < 22 GB：仅把工作流和出图保存到 Drive（模型放 Colab 高速临时盘，避免撑爆空间）。")
```

#### 代码 2：安装 ComfyUI 并写入纯原生 8 步基础工作流
> 自动拉取最新 ComfyUI 并写入 `krea2_turbo_basic.json`（仅 9 个官方内置节点，零第三方插件依赖）。

```python
# === 代码 2：安装 ComfyUI 并写入纯原生基础工作流 ===
import base64, json, os, shutil, zlib

os.chdir("/content")
PERSIST_DIR = "/content/drive/MyDrive/Krea2_Colab"
if not os.path.exists(PERSIST_DIR):
    raise RuntimeError("❌ 请先运行代码 1 完成 Google Drive 挂载！")

if not os.path.exists("/content/ComfyUI/main.py"):
    !rm -rf /content/ComfyUI
    print("🔄 正在克隆 ComfyUI 主程序...")
    !git clone -q https://github.com/comfyanonymous/ComfyUI.git /content/ComfyUI

%cd /content/ComfyUI
print("📦 正在安装依赖（约 1 分钟）...")
!pip install -q -r /content/ComfyUI/requirements.txt

def ensure_symlink(local_path, drive_path):
    os.makedirs(drive_path, exist_ok=True)
    if os.path.islink(local_path):
        if os.readlink(local_path) == drive_path:
            return
        os.unlink(local_path)
    elif os.path.exists(local_path):
        shutil.rmtree(local_path)
    os.makedirs(os.path.dirname(local_path), exist_ok=True)
    os.symlink(drive_path, local_path)

for rel in ["user", "output", "input"]:
    ensure_symlink(os.path.join("/content/ComfyUI", rel), os.path.join(PERSIST_DIR, rel))

drive_free_gb = shutil.disk_usage("/content/drive/MyDrive").free / (1024**3)
has_cached = os.path.exists(f"{PERSIST_DIR}/models/diffusion_models/krea2_turbo_fp8_scaled.safetensors")
if drive_free_gb >= 22.0 or has_cached:
    for sub in ["diffusion_models", "text_encoders", "vae"]:
        ensure_symlink(f"/content/ComfyUI/models/{sub}", f"{PERSIST_DIR}/models/{sub}")

WF_B64 = (
    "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"
)
wf_target = os.path.join(PERSIST_DIR, "user/default/workflows/krea2_turbo_basic.json")
if not os.path.exists(wf_target):
    with open(wf_target, "w", encoding="utf-8") as f:
        json.dump(json.loads(zlib.decompress(base64.b64decode(WF_B64)).decode("utf-8")), f, ensure_ascii=False, indent=2)
    print(f"📄 已部署基础工作流: {wf_target}")

print("\n✅ 代码 2 完成：ComfyUI 与基础工作流已就绪！请继续运行代码 3。")
```

#### 代码 3：下载 Krea-2 官方模型三件套（约 17.3 GB，免登录 Token）
> 从 Hugging Face [`Comfy-Org/Krea-2`](https://huggingface.co/Comfy-Org/Krea-2) 下载底模、文本编码器与 VAE（如果云盘剩余空间 ≥ 22 GB 会自动缓存到云盘）。

```python
# === 代码 3：下载 Krea-2 官方模型三件套（共约 17.3 GB）===
import os, shutil
from huggingface_hub import hf_hub_download

if not os.path.exists("/content/ComfyUI/main.py"):
    raise RuntimeError("❌ 请先按顺序运行代码 1 和代码 2！")

BASE_MODELS = "/content/ComfyUI/models"
targets = [
    ("diffusion_models/krea2_turbo_fp8_scaled.safetensors", 8000),
    ("text_encoders/qwen3vl_4b_fp8_scaled.safetensors", 3000),
    ("vae/qwen_image_vae.safetensors", 150),
]

for rfile, min_mb in targets:
    dst = os.path.join(BASE_MODELS, rfile)
    if os.path.isfile(dst) and os.path.getsize(dst) >= min_mb * 1024 * 1024:
        print(f"⏭️ 已存在，跳过: {os.path.basename(dst)}")
        continue
    tmp = "/tmp/hf_dl"
    shutil.rmtree(tmp, ignore_errors=True)
    print(f"⬇️ 正在从 Hugging Face (Comfy-Org/Krea-2) 下载 {os.path.basename(dst)} ...")
    dl = hf_hub_download(repo_id="Comfy-Org/Krea-2", filename=rfile, local_dir=tmp)
    os.makedirs(os.path.dirname(dst), exist_ok=True)
    shutil.move(dl, dst)
    shutil.rmtree(tmp, ignore_errors=True)

shutil.rmtree(os.path.expanduser("~/.cache/huggingface/hub"), ignore_errors=True)
print("\n✅ 代码 3 完成：Krea-2 官方三件套已就绪！请继续运行代码 4 启动网页。")
```

#### 代码 4：启动 ComfyUI 并生成网页链接
> 等待底部输出出现 `To see the GUI go to: http://127.0.0.1:8188`，点击上方打印出的 **`https://xxxx.trycloudflare.com`** 链接进入 ComfyUI 网页（**务必只点 `trycloudflare.com` 链接，不要点其他地址**）。

```python
# === 代码 4：启动 ComfyUI 并生成本机可直接点击打开的公网链接 ===
import os, re, socket, subprocess, threading, time, torch

if not os.path.exists("/content/ComfyUI/main.py") or not os.path.exists("/content/ComfyUI/models/diffusion_models/krea2_turbo_fp8_scaled.safetensors"):
    raise RuntimeError("❌ 请先按顺序运行代码 1、2、3！")

%cd /content/ComfyUI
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

### 第 3 步：进入 ComfyUI 网页 8 步出图 & 用完关闭
1. 点击第 4 格输出的蓝色 `https://xxxx.trycloudflare.com` 链接，在新标签页打开 ComfyUI。
2. 点击左侧边栏 **工作流图标（快捷键 `W`）** → 双击打开 **`krea2_turbo_basic.json`**。
3. 在 **`4. 正向提示词`** 框里修改英文画面描述，右侧采样器保持默认 **`8 步` / `CFG = 1.0` / `euler` / `simple`**。
4. 点击右上角蓝色 **`运行（Run）`** 按钮，等待出图完成（成图会自动保存在你的 Google Drive `Krea2_Colab/output/` 目录下）。
5. **用完释放算力**：回到 Colab 页面，先点第 4 格停止键 **`■`**，再点右上角 `RAM/磁盘` 旁的 **`▼` → `断开连接并删除运行时`**。

---

## 三、配套文件说明
- 完整 4 格笔记本文件（也可以直接在 Colab 里点「上传笔记本」导入）：[`notebooks/Krea2_Colab_Quickstart.ipynb`](notebooks/Krea2_Colab_Quickstart.ipynb) · [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/zhenyuhan671-lab/krea2-colab-quickstart/blob/main/notebooks/Krea2_Colab_Quickstart.ipynb)
- 纯原生基础工作流文件：[`workflows/krea2_turbo_basic.json`](workflows/krea2_turbo_basic.json)
- 官方模型来源：[`Comfy-Org/Krea-2`](https://huggingface.co/Comfy-Org/Krea-2)

---

## 四、常见问题 FAQ
- **Q：为什么重启 Colab 后还要等几分钟下模型？**
  - 如果 Google Drive 只有 15 GB 免费空间，放不下 17.3 GB 模型，每次重启临时盘会重新拉取模型，但你的**工作流和生成的所有图片**都在 Drive `Krea2_Colab/` 里保留着。若 Drive 空间充足，后续重启会自动跳过下载。
- **Q：从左侧 `workflows` 点不开/拉不出工作流？**
  - 请确认打开的是 **`https://xxxx.trycloudflare.com`** 链接，不要点 `colab.dev` 链接；也可以直接把本仓库的 `workflows/krea2_turbo_basic.json` 拖进 ComfyUI 网页空白处加载。
- **Q：出图发糊或颜色过曝怎么办？**
  - Krea-2 Turbo 是 8 步蒸馏模型，请确认 `KSampler` 里的 **`CFG` 为 `1.0`**、**`steps` 为 `8`**、**`sampler_name` 为 `euler`**，不要调高步数或 CFG。
