# Prime Scenes
বাংলা Telegram Mini App: ভিডিও তালিকা, প্রোফাইল, পয়েন্ট ব্যালেন্স, আনলক ও ওয়াচ অ্যাক্সেস। যৌন স্পষ্ট/প্রাপ্তবয়স্ক কনটেন্টের ব্যবস্থা নেই; কেবল অনুমতিপ্রাপ্ত ভিডিও ব্যবহার করুন।

## প্রয়োজনীয় সেটআপ
1. Cloudflare D1 database তৈরি করে `schema.sql` চালান।
2. `worker.js` Cloudflare Worker হিসেবে deploy করুন। D1 binding-এর নাম `DB` দিন।
3. Worker secret `BOT_TOKEN` হিসেবে Telegram bot token দিন। এটি কখনো GitHub frontend ফাইলে দেবেন না।
4. Worker variable `ADMIN_IDS`-এ অ্যাডমিনের Telegram numeric ID দিন।
5. `config.js`-এ `API_BASE`-এর জায়গায় Worker HTTPS URL বসান।
6. এই repository Cloudflare Pages-এ deploy করুন; root directory-তে `index.html` থাকবে, build command লাগবে না।
7. BotFather-এ Pages HTTPS URL Mini App URL হিসেবে সেট করুন এবং Bots.Business-এর Web App button-এ একই URL ব্যবহার করুন।

## Admin API
Telegram Mini App থেকে authenticated POST `/api/admin/video` body: `{"title":"নাম","description":"বিবরণ","category":"movie","poster_url":"https://...","video_url":"https://...","price":25}`

POST `/api/admin/points` body: `{"telegram_id":"123456","amount":20,"note":"পুরস্কার"}`

## সীমাবদ্ধতা ও নিরাপত্তা
Task তালিকা API আছে, কিন্তু task submission/approval workflow এই সংস্করণে নেই। Admin-এর ভিডিও যোগ ও পয়েন্ট যোগ API প্রস্তুত; এন্ডপয়েন্টগুলো Telegram initData যাচাই করে। ভিডিও URL এমন HTTPS ভিডিও লিংক হতে হবে যা HTML video player সমর্থন করে। এটি পূর্ণ DRM নয়; সংবেদনশীল ভিডিওর জন্য private signed streaming ব্যবহার করুন। Telegram Mini App-এর বাইরে খুললে authentication কাজ করবে না।