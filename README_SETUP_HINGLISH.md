# J.A.R.V.I.S Android Assistant — Setup Guide (Hinglish)

Ye ek ready-to-import **Android Studio (Kotlin)** project hai jo tumhare Android phone par voice se baat karta hai aur main phone controls handle karta hai.

## 1. Isme kya-kya kaam karega?
- **Call by Name:** *"Rahul ko call karo"* / *"Call Mummy"* (Contacts search karke direct call lagata hai)
- **Torch / Flashlight:** *"Torch on karo"* / *"Torch band karo"*
- **Internet / Mobile Data & Hotspot:** *"Net on karo"* / *"Hotspot on karo"* / *"Wi-Fi kholo"*
- **Open Apps:** *"YouTube kholo"* / *"WhatsApp open karo"*
- **Battery & Time:** *"Battery kitni hai?"* / *"Time kya hua hai?"*
- **Tony Stark Jarvis Chat:** Gemini API key daalte hi har sawal ka smart, loyal Hinglish mein jawab dega!

## 2. APK kaise banayein?
1. Is `.zip` ko extract karo.
2. **Android Studio** open karo -> **Open** -> `JarvisPhoneAssistant` folder select karo.
3. Gradle sync hone do (pehli baar internet chahiye).
4. Apna phone USB se connect karke **Run** dabao, ya **Build > Build Bundle(s) / APK(s) > Build APK(s)** se APK nikal kar phone mein install kar lo.

## 3. Free Gemini API Key (Smart Brain)
1. [Google AI Studio](https://aistudio.google.com/) par jakar apni free API key copy karo.
2. App kholo -> top-right **Settings (gear icon)** -> key paste karke **Save** dabao.
*(Bina key ke bhi torch, call, hotspot, net, time, battery offline commands chalenge.)*

## 4. Zaroori Permissions & Mobile Data / Hotspot Note
- Pehli baar app kholte hi **Microphone, Contacts, Phone, Camera, Notifications** permissions **Allow** karo.
- **Mobile Data & Hotspot Limitation:** Android 10+ par koi normal app chupchaap background se Mobile Data ya Hotspot switch on/off nahi kar sakta. Isliye:
  - Normal mode mein Jarvis seedha Internet panel / Hotspot settings khol dega (ek tap kaafi hai).
  - Agar auto-tap try karna ho to **Phone Settings > Accessibility > Installed apps > JARVIS** on kar do.
- **Battery:** Continuous listening ON rakhne ke liye phone settings mein is app ki battery setting **Unrestricted** rakhein.

## 5. Next Upgrade: Real "Hey Jarvis" Wake Word
Screen off hone par bhi *"Hey Jarvis"* bolte hi jagane ke liye is project mein **Picovoice Porcupine Android SDK** (`"Jarvis"` built-in keyword) add kiya ja sakta hai.
