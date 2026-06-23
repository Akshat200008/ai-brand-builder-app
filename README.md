# 🚀 AI Brand Builder: Multi-Medium Product Visualizer

## 📖 Overview
I developed this generative AI application to tackle a specific creative challenge: visualizing a single product across diverse marketing mediums—like billboards, newspapers, and social posts—without losing strict visual consistency. Built as part of the Google AI for App Building course, this project served as a hands-on laboratory. Using Google AI Studio, I was able to dive deep into the mechanics of prompt engineering, learn how to tightly manage model constraints, and use AI-assisted debugging to keep the build on track when errors popped up.


## 💻 Tech Stack
* 🛠️ **Platform:** Google AI Studio
* 🧠 **LLM:** Gemini 3.5 Flash
* 🎨 **Image Model:** gemini-2.5-flash-image (Nano-Banana) 
* 🎯 **Core Skill:** Applied Prompt Engineering & AI-Assisted Debugging

---

## 🛤️ Process Story

### 1.  Defining the App 📝
I engineered the initial prototype by writing a structured prompt in Google AI Studio to define the "Brand Builder App." The core constraints required visualizing a product across multiple mediums, maintaining visual consistency, excluding human subjects, and strictly utilizing the Nano-Banana model.

**prompt :**
> I want an app called the Brand builder app that lets me describe a product and imagine it across a bunch of different mediums, this could include a billboard, a newspaper, and a social post. Maintain product consistency between each shot. I do not want to see people in any of the images. You must use the Nano-Banana model for these images.

<img width="1470" height="833" alt="Screenshot 2026-06-23 at 2 21 56 PM" src="https://github.com/user-attachments/assets/a1aed2d3-dce4-4f18-8979-61a3bad8410b" />



### 2. Initial Product Test 🧪
To validate the application, I ran a test generation using the input: **"Minimalist matte-black aluminum water bottle with a laser-etched geometric logo. High-contrast lighting, studio setting. No people."**

<img width="928" height="688" alt="Screenshot 2026-06-23 at 2 56 07 PM" src="https://github.com/user-attachments/assets/824b01f4-ac61-4fb1-b0ff-4ea984a30347" />





### 3️⃣ The Bug & The Fix: The "Unexpected Interruption" 🐛🔧
During the initial testing phase, the application's workflow hit an "unexpected interruption" that halted generation. 

Instead of manually auditing the backend code, I utilized advanced AI-assisted debugging (via Gemini 3.5 Flash). I fed the failure context back to the model, and in just 22 seconds, the AI agent autonomously diagnosed the issue, restarted the dev server, and deployed a comprehensive patch that actually upgraded the app's capabilities:

* **Production Build Stability:** The agent verified all endpoints, cleared and synchronized temporary build buffers, and ran strict linter and compilation passes to prevent future interruptions.
* **Tailored Dynamic Product Rendering:** It extended the fallback visual engine to dynamically parse key product categories (like *Glasses*, *Shoes*, and *Watches*) from the user prompt to guarantee accurate, tailored mockups.
* **Interactive Palette Mapping:** It added live parsing for color keywords (e.g., *rose red*, *azure blue*) to adapt structural accent guides on the fly.

<img width="474" height="696" alt="Screenshot 2026-06-23 at 3 11 43 PM" src="https://github.com/user-attachments/assets/3d11cdd6-9d79-49ff-b957-7f04f2cf7c53" />



### 4. Final Verification ✅
Following the corrective prompt, the model successfully patched its code and generated the final, consistent campaign visuals for the water bottle across all specified mediums.

### **OUTPUT**

#### 1. Packshot

<img width="899" height="446" alt="Screenshot 2026-06-23 at 3 00 15 PM" src="https://github.com/user-attachments/assets/e2341902-836c-4a53-a6a3-629ea22d8550" />

#### 2. Billboard

<img width="876" height="531" alt="Screenshot 2026-06-23 at 2 59 49 PM" src="https://github.com/user-attachments/assets/8d6b2cfa-e0fd-4d1c-87dc-de7495817417" />

#### 3. Newspaper

<img width="906" height="558" alt="Screenshot 2026-06-23 at 3 00 05 PM" src="https://github.com/user-attachments/assets/24ddbad4-a63f-4731-926d-5ad6fd400837" />

#### 4. Social AD

<img width="892" height="445" alt="Screenshot 2026-06-23 at 3 00 27 PM" src="https://github.com/user-attachments/assets/8546017d-9f83-4d62-997c-9511c9f32a59" />


---

## 🔑 Key Takeaways
* **AI-Assisted Debugging is Powerful:** Feeding error logs directly back to the LLM with specific corrective instructions is a rapid and effective way to fix architecture and model confusion.
* **Negative Constraints Matter:** Explicitly prompting a model on what it *should not* do (e.g., "do not use any other image models") is a critical skill for keeping AI applications stable.
* **Rapid Prototyping:** Utilizing natural language in Google AI Studio allows for incredibly fast iteration loops, moving from concept to functional multi-medium visualizer in minutes.

---
