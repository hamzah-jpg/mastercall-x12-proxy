==========================
MasterCall X12 Proxy Server (untuk Render.com)
==========================

Cara pakai:
1. Upload semua file (server.js, package.json, readme.txt) ke repository GitHub.
2. Buka https://render.com -> New -> Web Service.
3. Hubungkan dengan repository GitHub kamu.
4. Pilih environment Node.js dan branch utama (main).
5. Setelah deploy, buka tab Environment di Render.
6. Tambahkan variable:
   Key: OPENAI_API_KEY
   Value: (API key OpenAI kamu)
7. Klik Save, lalu Redeploy.
8. Link proxy kamu akan seperti:
   https://namaproject.onrender.com/api/chat

Edit file HTML kamu:
const API_URL = "https://namaproject.onrender.com/api/chat";
