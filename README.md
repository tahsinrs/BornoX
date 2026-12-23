# BornoX (`.brx`)

**BornoX** হলো একটি সহজ, হালকা এবং মজার **বাংলিশ (Banglish) প্রোগ্রামিং ল্যাঙ্গুয়েজ**। পরিচিত বাংলা-ইংরেজি শব্দ (`dhoro`, `dekhao`, `jodi`, `nahole`) ব্যবহার করেই আপনি সহজে প্রোগ্রামিং শিখতে ও কোড লিখতে পারবেন।

---

## ১. ইনস্টলেশন (Windows)

1. এই রিপোজিটরির ডানপাশের **Releases** সেকশনে যান।
2. সর্বশেষ রিলিজ থেকে **`BornoX-Setup.exe`** ফাইলটি ডাউনলোড করুন।
3. ডাউনলোড করা ফাইলে ডাবল-ক্লিক করে **Next → Install → Finish** দিয়ে ইনস্টল সম্পন্ন করুন।
4. ইনস্টল হলে `bornox` কমান্ডটি স্বয়ংক্রিয়ভাবে আপনার Windows-এর `PATH`-এ যুক্ত হয়ে যাবে।

### ইনস্টল ঠিকমতো হয়েছে কি না পরীক্ষা করুন
একটি নতুন **CMD** বা **PowerShell** টার্মিনাল খুলে যেকোনো ফোল্ডার থেকে নিচের কমান্ডটি রান করুন:

```bash
bornox "C:\Program Files\BornoX\examples\BornoX_OOP_Example.brx"
```

আউটপুট যদি নিচের মতো আসে, তাহলে বুঝতে পারবেন BornoX পুরোপুরি প্রস্তুত:
```text
Naam: Tahsin
Boyosh: 22
23
Student: Tahsin
Roll: 35
```

---

## ২. প্রথম প্রোগ্রাম লিখুন

১. Notepad বা VS Code খুলে **`hello.brx`** নামে একটি নতুন ফাইল তৈরি করুন।  
২. নিচের কোডটি লিখুন:

```brx
dhoro naam = "Tahsin"
dhoro boyosh = 22

dekhao naam
dekhao boyosh
```

৩. ফাইলটি সেভ করে ওই ফোল্ডারে টার্মিনাল খুলে রান করুন:

```bash
bornox hello.brx
```

**আউটপুট:**
```text
Tahsin
22
```

---

## ৩. মূল কীওয়ার্ড (Core Keywords)

| কীওয়ার্ড | কাজ | উদাহরণ |
| :--- | :--- | :--- |
| `dhoro` | ভ্যারিয়েবল ডিক্লেয়ার করতে | `dhoro x = 10` |
| `dekhao` | আউটপুট প্রিন্ট করতে | `dekhao "Hello BornoX"` |
| `jodi` | শর্ত (If) চেক করতে | `jodi x >= 10:` |
| `nahole` | বিকল্প শর্ত (Else) দিতে | `nahole:` |

---

## ৪. শর্তের ব্যবহার (If / Else)

```brx
dhoro mark = 80

jodi mark >= 80:
    dekhao "A+"
nahole:
    dekhao "Passed"
```

**আউটপুট:**
```text
A+
```

---

## ৫. ফাইল এক্সটেনশন ও উদাহরণ ফাইল

* সকল BornoX কোড ফাইলের এক্সটেনশন হবে **`.brx`** (যেমন: `app.brx`, `test.brx`)।
* ইনস্টল করার পর আরও উদাহরণ কোড পাবেন এই ফোল্ডারে:
  `C:\Program Files\BornoX\examples\`
  * `BornoX_smoke_test.brx`
  * `BornoX_OOP_Example.brx`

---

## ৬. ডেভেলপার

* **তৈরি করেছেন:** Tahsin Rabbi Siam
* **ভার্সন:** 3.0
