# 🚀 Motion Banswara Online Exam Portal (MOST)

## 🎯 Parichay (Introduction)

यह प्रोजेक्ट एक **Real-Time Online Exam Portal** का Student-facing Dashboard है, जिसे **HTML, CSS, JavaScript** का उपयोग करके बनाया गया है और इसके Backend के लिए **Google Firebase** का इस्तेमाल किया गया है। इसका मुख्य उद्देश्य छात्रों के लिए एक सुरक्षित, समय-आधारित (timed) और सहज (intuitive) ऑनलाइन परीक्षा अनुभव प्रदान करना है।

***

## 🌟 Mukhya Visheshtaayein (Key Features)

इस एप्लीकेशन में निम्नलिखित महत्वपूर्ण फीचर्स लागू (implemented) की गई हैं:

1.  **🎨 Branded Landing Page:** रजिस्ट्रेशन पेज का डिज़ाइन प्रसिद्ध **Motion MOST** पोर्टल जैसा है, जिसमें Self-Registration और Mobile Responsive UI है।
2.  **🔒 Authentication & Security:**
    * Firebase Authentication (Email/Password) का उपयोग।
    * **Strict Firestore Rules** लागू, जो सुनिश्चित करते हैं कि छात्र केवल अपना डेटा पढ़ सकते हैं और लिख सकते हैं।
3.  **🏆 Advanced Exam Engine:**
    * **Timed Test Flow:** परीक्षा शुरू होते ही Countdown Timer शुरू होता है।
    * **Question Rotation (Shuffling):** प्रत्येक छात्र के लिए प्रश्नों का क्रम Random होता है (Anti-Cheat Feature)।
    * **One-Time Attempt Check:** छात्र किसी भी परीक्षा को केवल एक बार ही दे सकता है।
    * **Answer Key & Result View:** परीक्षा के तुरंत बाद Score और Detailed Answer Key (उत्तर कुंजी) देखने की सुविधा।
4.  **💼 Admin Content Management (CMS):**
    * **Bulk Upload:** Exams में एक साथ 1000+ प्रश्न **CSV/Excel** फाइल के माध्यम से अपलोड करने की सुविधा।
    * **Student Data Viewer & Export:** सभी रजिस्टर्ड छात्रों के व्यक्तिगत विवरण (नाम, मोबाइल, क्लास) को देखना और Excel में Export करना।
    * **Test Management:** Exam बनाने, हटाने (Delete) और परिणाम (Results) प्रबंधित करने की सुविधा।

***

## 🛠️ Technology Stack

| Category | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | **HTML5 / CSS3 / Vanilla JavaScript** | Clean, Responsive डिज़ाइन और सभी Client-Side लॉजिक के लिए। |
| **Backend / DB** | **Google Firebase** | User Authentication, Firestore Database (Real-time storage), और Hosting (Live Deployment)। |

***

## ⚙️ Setup Aur Deployment (GitHub के लिए)

इन चरणों का पालन करके आप इस प्रोजेक्ट को Localhost पर या सीधे Firebase Hosting पर चला सकते हैं:

1.  **Prerequisites:** सुनिश्चित करें कि आपके पास **Node.js** और **Firebase CLI** इनस्टॉल हैं।
2.  **Code Clone:** अपने GitHub अकाउंट पर यह प्रोजेक्ट अपलोड करें और किसी भी नए कंप्यूटर पर Clone करें।
3.  **Config Update:** सभी HTML फ़ाइलों के `<script>` टैग में अपना `firebaseConfig` ऑब्जेक्ट अपडेट करें।
4.  **Firebase Login:** टर्मिनल में `firebase login` चलाएँ।
5.  **Deployment:** अपने प्रोजेक्ट फोल्डर के रूट में जाकर यह कमांड चलाएँ:
    ```bash
    firebase deploy
    ```

---
**ALL THE BEST!**