# Android Remote Storage – हिंदी सेटअप गाइड

इस गाइड से आप अपने Android फोन की चुनी हुई फाइलों को Windows 10/11 PC या दूसरे Android फोन से अपने निजी Tailscale नेटवर्क पर एक्सेस कर सकते हैं।

## आवश्यक ऐप

- मुख्य Android फोन: [Tailscale](https://tailscale.com/download) और [Primitive FTPd](https://f-droid.org/packages/org.primftpd/)
- Windows PC: [Tailscale](https://tailscale.com/download) और [WinSCP](https://winscp.net/eng/download.php)
- दूसरा Android फोन: Tailscale और कोई SFTP सपोर्ट वाला file manager, जैसे [Voyager](https://github.com/AlanHuang99/Voyager)

## 1. मुख्य Android फोन पर सर्वर चालू करें

1. Tailscale और Primitive FTPd इंस्टॉल करें।
2. Tailscale खोलकर अपने अकाउंट से लॉगिन करें और फोन को tailnet से कनेक्ट करें।
3. Android Settings में Primitive FTPd को आवश्यक file/media permissions दें।
4. Primitive FTPd खोलें और **SFTP** मोड चुनें। साधारण FTP का उपयोग न करें।
5. मजबूत username और password सेट करें। Anonymous access बंद रखें।
6. केवल वही folder चुनें जिसे आप नेटवर्क पर उपलब्ध कराना चाहते हैं।
7. सर्वर Start करें और ऐप में दिखाया गया SFTP port नोट करें।
8. Tailscale ऐप में फोन का Tailscale IPv4 address देखें (आमतौर पर `100.x.x.x` जैसा होता है)।

**ध्यान दें:** SFTP port ऐप में जो दिखे वही इस्तेमाल करें। कोई port नंबर अनुमान से न डालें।

## 2. Windows 10/11 से कनेक्ट करें

1. Windows पर Tailscale इंस्टॉल करें और उसी tailnet में लॉगिन करें।
2. WinSCP खोलें और नया connection बनाएं:
   - File protocol: **SFTP**
   - Host name: Android फोन का Tailscale IP
   - Port number: Primitive FTPd में दिखाया गया SFTP port
   - User name / Password: Primitive FTPd में सेट किए गए credentials
3. पहली बार host-key fingerprint दिखे तो अपने फोन/server की पहचान जांचकर ही स्वीकार करें।
4. अब चुने हुए folder में फाइलें upload/download कर सकते हैं।

## 3. दूसरे Android फोन से कनेक्ट करें

1. दूसरे फोन में Tailscale इंस्टॉल करके उसी tailnet में लॉगिन करें।
2. SFTP सपोर्ट वाला file manager इंस्टॉल करें।
3. नया SFTP connection जोड़ें और मुख्य फोन का Tailscale IP, Primitive FTPd का port और username/password डालें।
4. Server identity जांचकर कनेक्ट करें।

## सुरक्षा

- SFTP का उपयोग करें; plain FTP encrypted नहीं होता।
- Anonymous access बंद रखें और मजबूत password लगाएं।
- Router में port forwarding न करें और SFTP port को public internet पर expose न करें।
- केवल भरोसेमंद devices/users को tailnet में अनुमति दें।
- काम पूरा होने पर Primitive FTPd server बंद कर दें।
- Android की scoped-storage सीमाओं के कारण protected app-private/system folders सामान्य non-root setup में उपलब्ध नहीं होंगे।
- Battery optimization के कारण background में server बंद हो सकता है; जरूरत हो तो ऐप की battery/background settings जांचें।

## समस्या समाधान

- **Connection timeout:** दोनों डिवाइस Tailscale में online हों; IP, port और server status जांचें।
- **Authentication failed:** username/password दोबारा जांचें।
- **Permission denied या folder खाली:** Android storage permission और Primitive FTPd में चुना गया folder जांचें।
- **Server अपने आप बंद:** Primitive FTPd के लिए battery optimization/background restrictions जांचें।
- **Host key changed:** बिना जांचे नई key स्वीकार न करें।

आधिकारिक लिंक: [Tailscale Docs](https://tailscale.com/docs/) · [Primitive FTPd](https://github.com/wolpi/prim-ftpd) · [WinSCP](https://winscp.net/eng/download.php)
