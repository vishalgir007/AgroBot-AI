# 🌾 AgroBot – The Universal AI

**Developer:** Vishal Goswami  
**Internship:** Infosys Springboard Virtual Internship 6.0  

AgroBot is an **AI-powered multilingual plant disease detection system** that accepts both **text and image input** from users.  
It predicts the **disease name and provides a solution** in the same language the user interacts with.  
The project bridges the gap between advanced AI models and real-world farmers through an accessible, inclusive design.

---

## 🚀 Features

- 🗣️ **Multilingual Support** – Accepts and responds in the same language using **Deep Translator**  
- 🌿 **AI Disease Detection** – Uses a **TensorFlow CNN model** trained on the **PlantVillage dataset**  
- 📸 **Image Upload Functionality** – Predicts disease from plant leaf images  
- 🧠 **Text-Based Prediction** – Detects disease names using **FuzzyWuzzy semantic matching**  
- 🔐 **User & Admin Authentication** – Secure login using **hashlib and JSON-based authentication**  
- 📊 **Admin Dashboard** – View statistics of user and admin logins for the past 24 hours  
- 🧩 **Scalable Architecture** – Easy to add new diseases, solutions, and languages

---

## 🏗️ System Architecture

```text
+-------------------+
|   User/Admin UI   |
+-------------------+
          |
          v
+-------------------+
|  Authentication   |
| (JSON + Hashlib)  |
+-------------------+
          |
          v
+-----------------------------+
|   Text / Image Input Layer  |
+-----------------------------+
   |                    |
   v                    v
(Text) Deep Translator  (Image) TensorFlow CNN
   |                    |
   +--------+-----------+
            v
+-----------------------------+
|  Disease Prediction Engine  |
| (FuzzyWuzzy + Model Output) |
+-----------------------------+
            |
            v
+-----------------------------+
|   Output Translation Layer  |
+-----------------------------+
            |
            v
+-----------------------------+
|   Result (Disease + Cure)   |
+-----------------------------+
