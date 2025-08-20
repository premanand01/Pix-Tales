# Pix-Tales
# Pix-Tales - Text-to-Video Generator 🎬

*"Turn your text into videos with AI in just a few clicks!"*

---

## **What is Pix-Tales?**

Pix-Tales is a Google Colab-based **text-to-video generator** that creates short videos from user-provided text prompts. Powered by the **damo-vilab/text-to-video-ms-1.7b** model, it transforms your descriptions into smooth, high-quality video clips using AI.

---

## **Features**

- **Text-to-Video**: Generate videos directly from text prompts.  
- **GPU Accelerated**: Uses GPU in Colab for faster generation.  
- **Reproducible Results**: Fixed random seed ensures consistent outputs.  
- **Inline Video Display**: Watch your generated video directly in Colab.  
- **Error Handling**: Friendly messages if the model fails or input is invalid.

---

## **Quick Start**

### **1. Open in Colab**
Click the badge below to launch the notebook:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/premanand01/Pix-Tales/blob/main/Pix_Tales.ipynb)

---

### **2. Set Runtime**
- Go to `Runtime > Change runtime type`  
- Select **GPU** as the hardware accelerator  

---

### **3. Install Dependencies**
```bash
!pip install diffusers transformers accelerate

