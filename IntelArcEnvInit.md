# 📖 Intel Arc XPU Environment Initialization

**Target Model:** 👁️ Qwen3-VL / Multimodal Inference

**Verified Environment:** 🖥️ Windows 11 Pro, 🐍 Python 3.11, 🔥 Torch 2.6.0+xpu

**Status:** ✅ [Verified 2026-05-11]

## 🏗️ Project Scaffolding (IDE)

1. 📂 **Create New Project:**
* Location: `C:\Users\<user>\PycharmProjects\Intel_Arc`
* Interpreter: 🛠️ **New Virtualenv** (Base: Python 3.11)


2. 📟 **Verify Activation:** Ensure the terminal prompt displays `(.venv)`.
## 🧹 The "Fresh Start" Protocol

Standard `pip` updates often fail to resolve dependency conflicts. Use these specific flags to clear the cache and upgrade the installer core.

```powershell
python -m pip install --upgrade pip
pip cache purge

```

## 📦 The Framework Installation (Tiered)

Installation must be performed in two distinct steps to ensure the Intel Extension (IPEX) correctly maps to the Torch binaries.

### 🔹Step A: Core XPU Torch Stack

```powershell
pip install torch==2.6.0 torchvision==0.21.0 torchaudio==2.6.0 --index-url https://download.pytorch.org/whl/xpu

```

### 🔸Step B: Intel Extension & Pinned Runtimes

⚠️ **Critical Note:** We force the **2025.0.2** runtimes even if the resolver requests newer versions. This prevents the "Circular Firing Squad" DLL error.

```powershell
pip install intel-extension-for-pytorch==2.6.10+xpu --extra-index-url https://pytorch-extension.intel.com/release-whl/stable/xpu/us/

pip install dpcpp-cpp-rt==2025.0.2 intel-sycl-rt==2025.0.2 intel-opencl-rt==2025.0.2 intel-openmp==2025.0.2 mkl==2025.0.1 mkl-dpcpp==2025.0.1

```

## 🧪 Post-Installation Verification Checklist

To run a Python script for XPU connectivity, the following "Invisible Hand" mechanisms must be present in the script code:

| Requirement | Implementation Detail |
| --- | --- |
| 💉 **DLL Injection** | Must call `os.add_dll_directory` pointing to `site-packages/torch/lib`. |
| 🛣️ **Path Fallback** | Add `torch/lib` to `os.environ['PATH']` for legacy C++ dependencies. |
| 🎭 **OS Masking** | Check build version (`>=22000`) to correctly label Windows 11. |
| 🔍 **Functional Probing** | Allocate a `torch.bfloat16` tensor directly rather than checking `props.has_bf16`. |

## 5. Execution Command

Run the diagnostic script from the project root using the venv interpreter:

```powershell
.\.venv\Scripts\python.exe arc_postflight.py

```

### Expected Clean Output Indicators:

* 🔵 `[*] Path Injected:` (Confirming the DLL fix is active)
* 🟢 `[*] System: Windows 11` (Confirming build-aware detection)
* 🟣 `| BFloat16 | SUCCESS |` (Confirming functional hardware support)

---

> 💡 **Troubleshooting Note:** If the output shows `WinError 126`, repeat **Step 3B** to ensure the specific 2025.0.2 DLLs have overwritten any 2025.0.4 files that may have been pulled in by `pip` auto-resolution.