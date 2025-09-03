# Sayak-Sathi

## 🚀 Overview
Sayak-Sathi is an **AI-powered request analysis system** that allows users to upload handwritten or typed PDF requests.  
The AI extracts Name, Phone, Ward, and Problem details, categorizes issues, and generates **ward-wise reports and graphical analysis**.  
Admins have full access to manage users and view **all analyses created by users**.

## 👥 Roles
- **Admin**
  - Created via server migration file
  - Manages users
  - Views all user requests and AI analysis
  - Accesses **ward-wise reports & problem categorization**
- **User**
  - Created by admin
  - Uploads handwritten/typed PDFs
  - Triggers AI analysis
  - Generates reports (later reviewed by admin)

## 🛠 Tech Stack
- **Frontend:** React (TypeScript)
- **Backend:** Node.js + Express
- **Database:** MongoDB
- **AI/ML:** OCR (Tesseract / Google Vision), NLP for categorization
- **Visualization:** Recharts / Chart.js

## 📂 Folder Structure



## ⚙️ Installation & Setup
cd frontend && npm install
cd ../backend && npm install


cd backend
npm start or nodemon index.js


cd frontend
npm start or npm run dev
