# ক্লায়েন্ট টাইমজোন প্ল্যানার — Freelance Client Timezone Planner BD

বাংলাদেশের ফ্রিল্যান্সারদের জন্য একটি ছোট্ট ওয়েব অ্যাপ: ঢাকার সময় দিলেই ক্লায়েন্টের ওখানে কটা বাজবে, দুই পাশের অফিস সময় কখন মিলবে, আর ক্লায়েন্টকে পাঠানোর মতো তৈরি ইংরেজি বার্তা — সব এক পেজে।

A small web app for freelancers in Bangladesh: enter a Dhaka time and instantly see what time that is for your client, when both sides' office hours overlap, and get a ready-to-send English meeting message — all on one page.

**Live demo:** https://nafiz-xd.github.io/freelance-client-timezone-planner-bd/

## যা যা আছে / Features

- **লাইভ ঘড়ি / Live clocks** — ঢাকা ও ক্লায়েন্টের শহরের বর্তমান সময়, প্রতি সেকেন্ডে আপডেট, সঙ্গে কে কত ঘণ্টা এগিয়ে/পিছিয়ে।
- **২০টি ক্লায়েন্ট টাইমজোন / 20 curated client timezones** — যুক্তরাষ্ট্র (ইস্টার্ন, সেন্ট্রাল, মাউন্টেন, প্যাসিফিক), কানাডা, যুক্তরাজ্য, জার্মানি, ফ্রান্স, নেদারল্যান্ডস, দুবাই, সৌদি আরব, সিঙ্গাপুর, জাপান, অস্ট্রেলিয়া, নিউজিল্যান্ডসহ আরও। ব্রাউজারের `Intl` API দিয়ে হিসাব, তাই ডে-লাইট সেভিং (DST) নিজে থেকেই ঠিক থাকে।
- **ঢাকার তারিখ ও সময় → ক্লায়েন্টের সময়** — দিন বদলে গেলে (আগের/পরের দিন) বা ক্লায়েন্টের ওখানে গভীর রাত হলে সতর্কবার্তা।
- **২৪ ঘণ্টার ওভারল্যাপ ছবি / 24-hour overlap strip** — ঢাকার প্রতিটি ঘণ্টায় দুই পাশের অফিস সময় (সকাল ৯টা–সন্ধ্যা ৬টা) রঙ দিয়ে দেখানো; গাঢ় সবুজ ঘর মানেই সেরা মিটিং সময়। যেকোনো ঘর বা সেরা-সময়ের বোতামে ক্লিক করলেই সময় বসে যায়।
- **কপি-রেডি বার্তা / Copy-ready message** — দুই পাশের তারিখ ও সময়সহ ভদ্র ইংরেজি মিটিং বার্তা, এক ক্লিকে কপি।
- **সংরক্ষিত ক্লায়েন্ট / Saved client presets** — নিয়মিত ক্লায়েন্টের নাম ও টাইমজোন `localStorage`-এ সেভ থাকে।
- **বাংলা / English** — বাংলা স্ক্রিপ্ট ডিফল্ট, EN/BN টগল; Baloo Da 2 ফন্ট।
- কোনো সার্ভার নেই, কোনো তথ্য ব্রাউজারের বাইরে যায় না। / No server, nothing leaves your browser.

## কীভাবে চালাবেন / How to run

শুধু `index.html` ফাইলটি ব্রাউজারে খুলুন — বিল্ড বা ইনস্টলের কিছু নেই। GitHub Pages-এ প্রকাশ করতে রিপোতে ফাইলটি রেখে Pages চালু করলেই হবে।

Just open `index.html` in a browser — no build step, no dependencies. To publish, drop it in a repo and enable GitHub Pages.

## প্রযুক্তি / Tech

- একটিমাত্র HTML ফাইল (HTML + CSS + vanilla JavaScript)
- সময়ের হিসাব: `Intl.DateTimeFormat` (IANA টাইমজোন, DST-সচেতন)
- ফন্ট: Baloo Da 2 (বাংলা) + Inter (সংখ্যা/ইংরেজি)

## লেখক / Author

**Nafiz** — [@nafiz-xd](https://github.com/nafiz-xd)
