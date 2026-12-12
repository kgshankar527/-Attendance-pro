# Vp Attendance Card

<p align="center">
  <a href="https://github.com/kgshankar527">
    <img src="https://img.shields.io/badge/Owner-kgshankar527-181717?style=for-the-badge&logo=github&logoColor=white" alt="Owner: kgshankar527">
  </a>
  <a href="https://kgshankar527.github.io/-Attendance-pro/">
    <img src="https://img.shields.io/badge/Open-Project-2ea44f?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the live project">
  </a>
  <img src="https://img.shields.io/github/last-commit/kgshankar527/-Attendance-pro?label=Last%20Updated&style=for-the-badge" alt="Last updated">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JSON-000000?style=flat&logo=json&logoColor=white" alt="JSON">
</p>

**Vp Attendance Card** एक हल्का, मोबाइल-फ्रेंडली और पूरी तरह ब्राउज़र-आधारित Attendance एवं Salary Management application है। यह HTML एकल और मल्टी-वर्कर दोनों प्रकार की attendance sheets बनाने, मासिक वेतन गणना करने, प्रिंट/PDF एक्सपोर्ट करने और डेटा बैकअप/restore करने के लिए बनाया गया है।

## मुख्य सुविधाएं

- एकल कर्मचारी के लिए दैनिक Attendance Card
- सभी कर्मचारियों के लिए Multi Attendance और Salary Summary
- Present (P), Half Day (½) और Absent (A) status
- दैनिक अतिरिक्त काम के घंटे (All Time)
- कर्मचारी और दिन के अनुसार उपादेयता/Advance
- Present, Half Day, ओवरटाइम और Net Salary की स्वचालित गणना
- अलग-अलग सिंगल और मल्टी PDF Print view
- कर्मचारी के नाम, Card ID, address और व्यक्तिगत daily rate का प्रबंधन
- महीने-दर-महीना डेटा
- केवल हाल के तीन महीनों का स्थानीय डेटा प्रबंधन
- Chrome से HTML/JSON backup और Restore
- Printable HTML backup और Gmail/Google Drive डाउनलोड सहायता
- कंप्यूटर, टैबलेट और मोबाइल पर responsive interface

## स्क्रीन और उपयोग

### सिंगल Attendance Card

सिंगल view में चयनित कर्मचारी का पूरा मासिक रिकॉर्ड दिखाई देता है। पिछला/अगला वर्कर बदलने के लिए arrows का उपयोग करें या Edit Section से कर्मचारी चुनें।

### Multi Attendance Card

Multi view में सभी कर्मचारियों की:

- Present और Half Day count
- Absent count
- कुल All Time hours
- Gross salary
- उपादेयता
- Net Salary

एक ही सारांश तालिका में दिखाई जाती हैं।

### Attendance दर्ज करना

1. ऊपरी control panel में महीना चुनें।
2. Default daily rate और आवश्यक होने पर hourly All Time rate दर्ज करें।
3. Single Card में हर तारीख के लिए P, ½ या A चुनें।
4. अतिरिक्त hours और उपादेयता संबंधित कॉलम में दर्ज करें।
5. `Show Calculation` दबाकर salary summary देखें।

`Half Day (½)` चुनने पर:

- उस दिन के लिए 4 All Time hours अपने आप जुड़ते हैं।
- salary में कर्मचारी की आधी daily wage जुड़ती है।

## वेतन गणना

फॉर्मूला इस प्रकार लागू होता है:

```text
Present Salary = Present Days × Effective Daily Rate
Half Day Salary = Half Days × Effective Daily Rate × 0.5
All Time Pay = (Manual All Time Hours + Half Day Hours) × Effective Hourly Rate
Gross Salary = Present Salary + Half Day Salary + All Time Pay
Net Salary = Gross Salary - कुल उपादेयता
```

यदि hourly All Time rate खाली रखा जाए, तो daily rate को 8 घंटे से विभाजित करके calculation में उपयोग किया जाता है। व्यक्तिगत worker daily rate उपलब्ध होने पर वह मासिक default rate से प्राथमिकता से उपयोग होता है।

## स्टार्ट कैसे करें

### विधि 1: सीधे ब्राउज़र में

1. इस रिपॉज़िटरी को डाउनलोड या clone करें।
2. `index.html` को किसी आधुनिक ब्राउज़र में खोलें।

```bash
git clone https://github.com/kgshankar527/-Attendance-pro.git
cd -Attendance-pro
```

इसके बाद `index.html` को Chrome, Edge या Firefox में खोलें।

### विधि 2: स्थानीय वेब सर्वर

Python उपलब्ध होने पर रिपॉज़िटरी folder से चलाएँ:

```bash
python3 -m http.server 8000
```

फिर ब्राउज़र में खोलें:

```text
http://localhost:8000
```

## डेटा सेव और बैकअप

Application Browser `localStorage` का उपयोग करके डेटा अपने आप सेव करती है। इस कारण डेटा उसी ब्राउज़र प्रोफाइल में उपलब्ध रहता है जिसमें उसे दर्ज किया गया है।

उपलब्ध बैकअप विकल्प:

- **Google Drive Save:** JSON backup डाउनलोड करता है और Google Drive खोलता है।
- **Save to Gmail / Google:** Printable HTML backup डाउनलोड करता है और Gmail compose window खोलता है।
- **Backup (Chrome File):** वर्तमान डेटा की HTML backup file डाउनलोड करता है।
- **Restore (Gmail/File):** HTML या JSON backup file से डेटा restore करता है।

> Google Drive या Gmail backup डाउनलोड और attachment workflow शुरू करता है। इनफेस पर सीधा OAuth/Google API integration नहीं है।

## PDF बनाना

सिंगल card के लिए `Single Attendance PDF` और Multi card के लिए `Multi Attendance PDF` दबाएँ। Print dialog में destination को `Save as PDF` चुनें।

PDF view में:

- केवल संबंधित card प्रिंट होता है।
- control buttons छिप जाते हैं।
- table और salary summary प्रिंट की जा सकने योग्य रूप में तैयार होते हैं।

## डेटा गोपनीयता

- कोई backend/server की आवश्यकता नहीं है।
- Attendance और salary डेटा किसी बाहरी सर्वर पर भेजा नहीं जाता।
- डेटा आपके browser के local storage में रहता है।
- बैकअप स्वयं रखने के लिए `Backup` या `Restore` विकल्प उपयोग करें।

## तकनीकी विवरण

- HTML5
- CSS3
- Vanilla JavaScript
- Browser Local Storage
- कोई external JavaScript framework नहीं
- कोई build step या dependency नहीं

## फ़ाइल संरचना

```text
-Attendance-pro/
├── index.html
└── README.md
```

## योगदान

बग रिपोर्ट, सुधार या नई सुविधा के लिए repository में Issue बनाएं। Changes submit करने से पहले desktop और mobile दोनों में application की जांच करें।
