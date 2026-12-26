KEY 2 GO — ابتدائی PWA ریلیز

چلانے کا طریقہ:
1) ZIP extract کریں۔
2) index.html کو Chrome/Edge میں کھولیں۔ براہِ راست فائل کھولنے پر بنیادی سافٹ ویئر چلے گا۔
3) PWA install اور offline caching کے لیے اسے HTTPS hosting (مثلاً Cloudflare Pages) پر publish کرنا ضروری ہے۔
4) پہلی بار گاڑیاں، گاہک، مالکان، ڈرائیور اور کرایہ کے معاہدے درج کریں۔
5) Settings & Backup سے باقاعدگی سے JSON backup بنائیں۔

اس ریلیز میں:
Dashboard، گاڑیاں، گاہک، مالکان، ڈرائیور، کرایہ معاہدے، ادائیگیاں، اخراجات، مینٹیننس، GPS tracker register، رپورٹس، اسٹاف رول رجسٹر، JSON backup/restore، CSV export، responsive layout، PWA shell cache۔

اہم حدود:
- اس ریلیز میں Supabase login/cloud sync ابھی منسلک نہیں ہے۔ پہلے سے بنے Supabase project، Auth user اور database کو اگلے مرحلے میں درست schema mapping، RLS اور sync queue کے ساتھ connect اور test کرنا ہوگا۔
- GPS live location کے لیے tracker hardware، SIM/data اور provider API لازمی ہیں۔ GPS صفحہ فی الحال tracker register ہے۔
- Users & Roles فی الحال staff register ہے؛ حقیقی multi-user authentication/permissions نہیں۔
- مالیاتی reports درج شدہ payments/expenses کا خلاصہ ہیں؛ یہ مکمل audited accounting system نہیں۔
- اصل rental form اور logo بعد میں تبدیل کیے جا سکتے ہیں۔
- اسے sole business record بنانے سے پہلے cloud sync، security، backup restore اور real-world workflows کی مکمل testing ضروری ہے۔

برانڈنگ: KEY 2 GO
Currency: PKR
