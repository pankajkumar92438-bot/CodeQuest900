# CodeQuest 90

## शामिल चीजें
- मोबाइल-फ्रेंडली responsive coding practice app
- 90 दिनों का हिंदी curriculum और 10 अभ्यास टास्क प्रति दिन
- Python, JavaScript, HTML, CSS, SQL, C, C++, Java और React language selector
- XP, day/task completion और progress tracking
- Hint, basic keyword-based checker, local browser save
- PWA manifest और service worker (HTTPS/localhost पर install/offline cache)

## मोबाइल पर चलाना
`index.html` को ब्राउज़र में खोलें। PWA install के लिए इसे HTTPS hosting (जैसे GitHub Pages/Netlify) पर रखें, फिर Android Chrome में मेन्यू → Add to Home screen / Install app चुनें।

## Android APK बनाने का रास्ता
यह ZIP वेब ऐप है, signed APK नहीं। APK बनाने के लिए Node.js और Android Studio चाहिए:
1. इस folder में terminal खोलें और चलाएँ: `npm init -y`
2. `npm install @capacitor/core @capacitor/cli`
3. `npx cap init CodeQuest90 com.example.codequest90 --web-dir .`
4. `npm install @capacitor/android`
5. `npx cap add android`
6. `npx cap open android`
7. Android Studio में Build → Build Bundle(s) / APK(s) → Build APK(s)

## जरूरी सीमा
Checker compiler नहीं है। यह कोड चलाकर output verify नहीं करता; यह beginner-friendly keyword/pattern checklist है। Python, Java, C/C++ आदि execute करने के लिए आगे dedicated runtime/compiler integration चाहिए। XP और progress इसी browser/device में localStorage में सेव होती है; browser data clear करने पर मिट सकती है।
