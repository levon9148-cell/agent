# WhatsApp AI Agent (Real Estate): White-Label Template

Ye template har naye client ke liye ek alag, apna WhatsApp AI agent banane ke liye hai. Har client ko milega:
- Apna WhatsApp number
- Apna dashboard aur password
- Apni properties, leads aur site visits

Ye sab 24×7 cloud par chalta hai, free services par.

Pehli baar dashboard kholne par ek **setup form** aata hai (business name, owner, number, city, services, API key). Client ki details wahin bhari jaati hain. Code mein kuch badalna nahi padta.

---

## A. Sirf ek baar (aapka apna setup)

1. **GitHub par template repo banayein**
   - GitHub par private repo banayein, naam `whatsapp-agent-template`.
   - Is folder ki saari files usme upload karein (Ctrl + A, drag karein, phir Commit).
   - Saare clients isi ek repo se chalenge. Aage koi update aaya to sirf yahan upload karna hoga, aur sab clients ke agent apne-aap update ho jayenge.

2. **MongoDB Atlas**
   - Aapka cluster pehle se bana hua hai. Usme **Network Access** mein `0.0.0.0/0` already hai.

3. **cron-job.org**
   - Aapka ek hi account kaafi hai. Har client ke liye usme ek naya cronjob jud jayega.

---

## B. Har naye client ke liye (20–30 minute)

### 1. Client se ye lein
- Business name, owner ka naam, **WhatsApp number** (alag business number best hai), city, office hours, email, website.
- Services, properties ki list (title, area, size, price, photo link) aur logo ka link.
- Client ka **Gmail**. Isse uska Render account aur Gemini API key banegi.

### 2. Database (do options)

**Option 1: Fast, aapke cluster mein**
1. Atlas mein **Database Access → + Add New Database User** dabayein.
   - Username: client ka naam, jaise `abcrealty`
   - Password: sirf letters aur numbers
   - Role: **Read and write to any database**
2. Client ki connection line aisi banegi:
   `mongodb+srv://abcrealty:PASSWORD@cluster0.co1o47n.mongodb.net/`
3. Render mein `MONGODB_DB` = `abc_realty` rakhein. Ye naam har client ka alag hona chahiye, taaki sabka data alag rahe.
4. Dhyan rahe: free cluster mein **512 MB jagah sab clients mil kar share karte hain**. 5–8 clients tak aaram se chalega.

**Option 2: Client ka apna Atlas account**
- Client ke Gmail se naya Atlas account aur free cluster banayein.
- Steps wahi hain jo Siri Homes ke liye kiye the.
- Isme data poori tarah client ka rehta hai. Bade clients ke liye ye best hai.

### 3. Render (har client ka alag account zaroori hai)
Ek Render account mein sirf **ek free service 24×7** chal sakti hai, isliye har client ke liye **client ke Gmail se naya Render account** banana hoga.

1. **New → Web Service** dabayein.
2. **GitHub connect karein**: apne GitHub se authorize karke `whatsapp-agent-template` repo chunein.
   - Agar Render aapka GitHub connect na kare, to client ke GitHub mein repo banakar files upload kar dein. Lekin us case mein updates har jagah alag se dalne honge.
3. Settings bharein:

| Setting | Value |
|---|---|
| Name | client ka naam, jaise `abc-realty-agent` |
| Region | Singapore |
| Build Command | `npm install` |
| Start Command | `node server.js` |
| Instance Type | **Free** |

4. **Environment Variables** daalein:

| Key | Value |
|---|---|
| `MONGODB_URI` | client ki connection line |
| `MONGODB_DB` | `abc_realty` (har client ka alag) |
| `DASHBOARD_PASSWORD` | client ke dashboard ka password |
| `NODE_VERSION` | `22` |
| `CLIENT_NAME` | `ABC Realty` (optional, setup form mein pehle se bhara aayega) |

5. **Deploy** dabayein. 3–5 minute mein **Live** ho jayega.
6. Check karne ke liye `https://abc-realty-agent.onrender.com/health` kholein. Agar `"ok":true` dikhe, to sab sahi hai.

### 4. cron-job.org
- Apne account mein **Create cronjob** dabayein.
- URL: `https://abc-realty-agent.onrender.com/health`
- Schedule: **Every 10 minutes**

### 5. Dashboard setup
1. Client ka link kholein. Username kuch bhi daalein, password wahi jo `DASHBOARD_PASSWORD` mein rakha.
2. **Setup form** apne-aap khulega. Client ki details aur **Gemini API key** bharein.
   - Har client ki **apni key** honi chahiye. Wo client ke Gmail se aistudio.google.com par free milti hai. Isse ek client ki limit doosre par asar nahi daalti.
3. **Properties** mein client ki listings daalein. **AI Agent Settings → FAQs** mein common sawaal-jawab daalein.
4. **Test Agent** mein 4–5 messages bhej kar check karein ki agent theek jawab de raha hai.

### 6. Client ka WhatsApp jodna (client door ho tab bhi)
1. Dashboard mein **Connect WhatsApp** kholein.
2. QR ke neeche client ka number daalein, jaise `919876543210`, aur **Get code** dabayein.
3. Phone call par client ko 8 akshar ka code batayein.
4. Client apne phone mein ye kare: **WhatsApp → Linked devices → Link a device → Link with phone number instead** → code daale.
5. Status **Connected** ho gaya, to agent live hai.

### 7. Client ko handover
Client ko dein:
- Dashboard ka link
- Dashboard ka password
- Ye 4 baatein samjhayein:
  1. **Har 14 din mein ek baar phone par WhatsApp kholna zaroori hai.** Warna agent logout ho jayega.
  2. Wo khud reply karega to us chat mein AI ruk jayega. Dashboard ke **"AI for this chat"** switch se wapas chalu kar sakta hai.
  3. **Bulk ya spam message na bheje.** Ye official API nahi hai, number ban ho sakta hai.
  4. Properties aur offers dashboard se khud update karta rahe.

---

## Updates kaise dein
- Jab main naya code dun, to sirf apne `whatsapp-agent-template` repo mein file upload karke **Commit** karein.
- Jin clients ki Render service is repo se judi hai, unka agent apne-aap naya version le lega (auto-deploy).
- Kisi client ka agent atak jaye, to us client ke Render mein **Manual Deploy → Clear build cache & deploy** dabayein.

## Paise kaise lein (suggestion)
- **Setup fee** ek baar. Isme setup, properties daalna aur training aata hai.
- **Monthly fee** support, updates aur reconnect ke liye.
- Kitna lena hai, wo aapke area aur client ke size ke hisaab se tay karein.
- Client ko pehle 7 din free trial dena achha rehta hai, taaki wo khud results dekh sake.

## Problem hone par

| Problem | Solution |
|---|---|
| Logs mein `bad auth : authentication failed` | MongoDB user/password galat hai. Naya user banakar `MONGODB_URI` update karein |
| `Could not connect to MongoDB` (timeout) | Atlas → Network Access mein `0.0.0.0/0` add karein |
| Page par "Set DASHBOARD_PASSWORD…" | Env variable ki spelling check karein: `DASHBOARD_PASSWORD` |
| Link 1 minute baad khulta hai | cron-job wala step check karein |
| "Logged out – link again" | Client ne phone se logout kiya, ya 14 din phone nahi khola. Dobara link karein |
| AI reply nahi kar raha | Test Agent mein error dekhein: API key galat hai ya limit khatam ho gayi |
