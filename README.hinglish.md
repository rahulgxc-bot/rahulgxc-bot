<picture>
  <source media="(max-width: 600px)" srcset="assets/all-services-mobile.svg">
  <img src="assets/all-services.svg" width="100%" alt="Hello, main Rahul. Aap kaam bataiye, main bana dunga. String par das samples: Excel, bill checking, plans aur 3D homes, websites, wedding invites, resume, research data, typing, slides, logos.">
</picture>

[English](https://github.com/rahulgxc-bot/rahulgxc-bot/blob/main/README.md) · [हिंदी](https://github.com/rahulgxc-bot/rahulgxc-bot/blob/main/README.hi.md) · **Hinglish**

# Excel, design aur documents ka kaam, aapke liye

Main Rahul hoon, India mein data analyst. Chhote business, accountants, architects, advocates, students aur families mujhe bikhra hua material dete hain aur main use taiyar kaam mein badalta hoon: saaf Excel file, 3D ghar, website, wedding invite ya resume.

Aap kisi bhi language mein likh sakte hain.

**[Kaam ke liye likhein](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?template=project-request.yml)** · [Saari services](#services) · [BillSaaf bill checker](#billsaaf-gst-bill-checker) · [Excel files khol kar dekhein](#excel-files-abhi-khol-kar-dekhein)

## Services

### Excel aur reports
- Messy files se saaf dashboard
- Stock aur sales register, low stock alert ke saath
- Online orders aur payouts ka match
- Hospital, clinic aur chhote business ke MIS reports
- Supplier quotations ka side by side comparison

### Bills, typing aur documents
- PDF aur scan bills se saaf Excel sheet
- Hindi aur English typing, haath se likhe pages aur voice notes se bhi
- Hindi aur English version side by side

### Advocates ke liye
- Typed draft, date list, case diary, aur bahut saare papers se ek searchable PDF
- Har draft aap khud check karke final karte hain. Yeh legal advice nahi hai.

### Architects aur ghar banane walon ke liye
- Floor plan, section, front elevation, electrical layout, door-window list, quantity sheet
- Aapke plan se 3D ghar jisme aap ghoom sakein, live cost estimate ke saath
- Kothi, duplex ya flat ke concept plans
- Kuch bhi banane se pehle architect ya engineer ka approval zaroori hai.

### Shaadi aur family events
- Wedding invitation pages, ek ya kai languages mein
- Birthday, anniversary aur event invites

### Websites aur local shops
- Chhote business ki website jo phone par bhi achhi chale
- Aapke Instagram page aur Google listing ka check, sudhaar ki saaf list ke saath

### Slides, lessons aur stories
- Presentations jisme dekhne wale khud click karke samjhein
- Teachers aur students ke liye interactive lessons
- Chhoti story aur explainer pages

### Logos aur posts
- Logo ideas, posters aur Instagram carousels

### Research aur study data
- Thesis aur MBA project ke liye data cleaning, analysis, charts aur tables
- Thesis aap likhte hain, data mein madad main karta hoon.

### Jobs aur career
- Resume, LinkedIn profile, job shortlist, aur job ke hisaab se resume ka check


<picture>
  <source media="(max-width: 600px)" srcset="assets/sample-work-mobile.svg">
  <img src="assets/sample-work.svg" width="100%" alt="Made-up data wale chaar samples: stock register mein toner par order now ki stamp, orders mein ₹70 short, clinic mein Friday sabse busy, aur floor plan se uthta 3D ghar.">
</picture>

**Naye ideas, pehle sample.** WhatsApp booking, QR menu aur catalogue, property video, product photos, purani photo repair aur map poster. Inke liye main pehle ek chhota sample banata hoon, phir aap decide karein.

## BillSaaf GST bill checker

<picture>
  <source media="(max-width: 600px)" srcset="assets/bills-on-a-string-mobile.svg">
  <img src="assets/bills-on-a-string.svg" width="100%" alt="String par teen fictional bills. A-104 par matches ki stamp, uske scan par same bill twice, aur A-105 ke ₹5,990 par laal pencil ka ghera aur ₹90 extra.">
</picture>

Un accountants, CA firms, bookkeepers aur chhote businesses ke liye jo purchase bills haath se check karte hain. BillSaaf PDF aur scan padhta hai, GST aur total check karta hai, aur batata hai ki kaunse bills dobara dekhne hain.

- **A-104, PDF.** ₹10,000 + ₹1,800 GST = ₹11,800. Total sahi hai.
- **A-104, scan.** Wahi number, wahi amount. Duplicate ho sakta hai, isliye hold.
- **A-105, PDF.** ₹5,000 + ₹900 GST = ₹5,900, par bill par ₹5,990 likha hai. Check karne ke liye flag kiya.

**[BillSaaf demo maangein](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?template=demo-request.yml)**

### Aapki baari: galat total pakdiye

<picture>
  <source media="(max-width: 600px)" srcset="assets/spot-the-mistake-mobile.svg">
  <img src="assets/spot-the-mistake.svg" width="100%" alt="Teen fictional bills. A: ₹18,500 + ₹3,330 GST, total ₹21,830. B: ₹3,600 + ₹648 GST, total ₹4,246. C: ₹8,000 + ₹400 GST, total ₹8,400.">
</picture>

Jo bill galat lage, us par tap karein.

<details>
<summary><b>Bill A, ₹21,830</b></summary>

Yeh sahi hai. ₹18,500 + ₹3,330 = ₹21,830. Doosra dekhiye.

</details>

<details>
<summary><b>Bill B, ₹4,246</b></summary>

**Aapne pakad liya.** ₹3,600 + ₹648 = ₹4,248. Bill mein ₹2 kam hain. Itna chhota farak aankh se aasaani se chhoot jaata hai.

</details>

<details>
<summary><b>Bill C, ₹8,400</b></summary>

Yeh sahi hai. ₹8,000 + ₹400 = ₹8,400. Doosra dekhiye.

</details>

### Yeh kaise kaam karta hai

1. **Read:** bahut saare PDF bills ek saath. Scan pages ke liye OCR.
2. **Check:** total, GST lines aur GSTIN. Duplicate lagne wale bills hold hote hain.
3. **Review:** jo saaf na ho, use pehle ek insaan confirm karta hai.
4. **Export:** Excel summary aur PDF report.

**Ab tak ka test:** 42 synthetic bills par screen, Excel aur PDF ke totals paise tak match hue. Asli client documents par abhi test nahi hua, isliye ise accuracy ka daava mat maaniye. BillSaaf bill nahi banata aur GST compliance certify nahi karta.

## Excel files, abhi khol kar dekhein

Yeh fictional data wali working files hain. Blue text ki jagah apna likhiye, result apne aap badlega. Headings English aur Hindi dono mein hain.

- **[GSTR-2B match](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/gstr-2b-match.xlsx)** dono taraf ke missing bills aur alag GST amounts dhoondhti hai
- **[Udhaar aur pending payments](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/udhaar-pending-payments.xlsx)** batati hai kisse kitna lena hai aur kitna late hai
- **[Income aur kharcha](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/income-expense-dashboard.xlsx)** barah mahine ek page par, chart ke saath
- **[Quotation comparison](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/quotation-comparison.xlsx)** teen suppliers, GST aur transport ke saath
- **[GST bill check](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/gst-invoice-check.xlsx)** galat total aur repeat bills pakadti hai
- **[Stock register](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/stock-register.xlsx)** batata hai kya bacha hai aur kya order karna hai
- **[Orders aur payouts](https://github.com/rahulgxc-bot/rahulgxc-bot/raw/main/samples/orders-vs-payouts.xlsx)** short, missing aur extra payments dikhati hai

Yeh simple Excel samples hain, BillSaaf app se alag.

## Kaam kaise hota hai

1. Aap kaam aur apni zaroorat batate hain.
2. Main batata hoon ki kya possible hai, kya clear nahi hai, aur kaam shuru hone se pehle price.
3. Aap sample ya pehla version dekhte hain.
4. Main naam, date aur total aapki original file se match karke deliver karta hoon.

## Common sawaal

<details>
<summary><b>Kis language mein likh sakte hain?</b></summary>

Kisi bhi language mein. Main English ya Hindi mein reply karta hoon aur baaki ke liye translator use karta hoon.

</details>

<details>
<summary><b>Kya asli files yahan deni hongi?</b></summary>

Nahi. GitHub issues public hote hain, isliye kaam made-up details se samjhaiye. Kaam tay hone par pehle files bhejne ka private tareeka tay karenge.

</details>

<details>
<summary><b>Scan saaf na ho to?</b></summary>

Use ek insaan ke check ke liye alag rakha jaata hai. Naye layout wale bills mein zyada checking lag sakti hai.

</details>

<details>
<summary><b>Jo list mein nahi hai, woh pooch sakte hain?</b></summary>

Haan. Form mein likhiye, main bata dunga ki kar sakta hoon ya nahi.

</details>

## Yahan se shuru karein

**[Kaam ke liye likhein](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?template=project-request.yml)** · **[BillSaaf demo](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?template=demo-request.yml)** · [Feedback dein](https://github.com/rahulgxc-bot/rahulgxc-bot/issues/new?title=BillSaaf%20feedback)

Form bhejne ke liye free GitHub account chahiye.

> [!IMPORTANT]
> **GitHub issues public hote hain.** Asli bills, GSTIN, bank details, client ya patient ka naam, phone number ya email yahan mat daaliye.

Yahan ki saari pictures fictional data wale samples hain. BillSaaf ka source code yahan publish nahi kiya gaya hai.
