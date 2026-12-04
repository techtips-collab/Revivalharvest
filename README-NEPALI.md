# रिभाइभल हार्भेस्ट चर्च, सुतैया — व्यवस्थापन एप

## फाइलहरू
| फाइल | काम |
|---|---|
| www/index.html | मुख्य एप |
| www/config.json | चर्चको नाम, भेटी/खर्चका प्रकार, पद, वि.सं. पात्रो |
| www/verses.json | बाइबल पद (सरल भावार्थ) |
| www/firebase-config.json | साझा डाटाबेसको जानकारी (अहिले खाली) |
| www/manifest.json, www/sw.js, icon*.png | मोबाइलमा install र offline |
| firestore.rules, firebase.json | डाटाबेस सुरक्षा र hosting |
| backup-template.json | ब्याकअप ढाँचा |

## १. कम्प्युटरमा तुरुन्त हेर्न
`www/index.html` लाई Chrome मा खोल्नुहोस्। पहिलो पटक Admin ID र पासवर्ड आफैं बनाउनुहोस्।
यो **स्थानीय मोड** हो: डाटा त्यही उपकरणमा मात्र रहन्छ, र लगइन कडा सुरक्षा होइन।

## २. साझा डाटाबेस (सबै फोनमा एउटै डाटा)
1. https://console.firebase.google.com मा नयाँ project बनाउनुहोस्।
2. Authentication > Sign-in method > Email/Password खोल्नुहोस्।
3. Firestore Database बनाउनुहोस् (production mode)।
4. Firestore > Rules मा `firestore.rules` को सबै लेख राखेर Publish गर्नुहोस्। **यो नछुटाउनुहोस्।**
5. Project settings > Your apps > Web app बनाएर आएका मानहरू `www/firebase-config.json` मा भर्नुहोस्।
6. Website राख्नुहोस् (तल ३)। एप खोलेर "नयाँ खाता" बाट आफ्नो खाता बनाउनुहोस्।
7. पहिलो Admin: Firestore > users > आफ्नो document मा `role` = `admin`, `status` = `approved` बनाउनुहोस्।
8. त्यसपछि अरू प्रयोगकर्ता एप भित्रैबाट Admin ले स्वीकृत गर्ने।

## ३. Website
- Firebase Hosting: `npm install -g firebase-tools`, `firebase login`, `firebase use --add`, `firebase deploy`
- वा `www` फोल्डर Netlify जस्तो HTTPS hosting मा upload गर्नुहोस्।

## ४. Android र iPhone
- Android: Chrome मा website खोल्नुहोस् > ⋮ > Install app / Add to Home screen
- iPhone: Safari मा खोल्नुहोस् > Share > Add to Home Screen
- APK / Play Store: https://www.pwabuilder.com मा website को ठेगाना राखेर package बनाउनुहोस्।
- App Store को लागि Mac, Xcode र Apple Developer खाता चाहिन्छ।

## थाहा पाउनुपर्ने कुरा
- नोटिफिकेसन एप खुला रहेको बेला (साझा डाटाबेसमा) आउँछ। एप बन्द हुँदा आउने push notification यसमा छैन।
- वि.सं. मिति २०८३ को मात्र राखिएको छ (२०२६-०४-१४ देखि २०२७-०४-१३)। नयाँ वर्ष `config.json` को `bsCalendar` मा थप्नुहोस्, र `www/index.html` भित्रको CONFIG मा पनि (file बाट सिधै खोल्दा)। अन्य मिति ई.सं. मा देखिन्छ।
- फारममा मिति ई.सं. (AD) क्यालेन्डरबाट छानिन्छ।
- हरेक महिना JSON ब्याकअप लिनुहोस्। ब्याकअप र प्रमाणपत्रमा व्यक्तिगत विवरण हुन्छ, सुरक्षित राख्नुहोस्।
- लोगोको फोटोमा stock image को हल्का watermark देखिन्छ। प्रयोग गर्नुअघि license लिनुहोस् वा आफ्नै लोगो राख्नुहोस्।
