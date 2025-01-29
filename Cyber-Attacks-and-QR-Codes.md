# Cyber Attacks and QR Codes

## TL;DR
Phishing & Malware: Malicious QR codes can link to harmful websites or APK installers.
Rogue Wi-Fi & Custom Schemes: Attackers trick users into joining compromised networks or trigger hidden app actions.
Overlay Attacks: Fake QR stickers on top of real ones lead to unintended destinations.
Defense: Check the decoded text, confirm network names, beware of suspicious links, and always keep devices updated.

## Overview
While QR codes are incredibly convenient (open a link, add a contact, join Wi-Fi, etc.), they can also be weaponized by cybercriminals. By encoding harmful or deceptive data (like malicious URLs) into a seemingly innocuous grid of squares, attackers can trick users into **unwittingly** visiting phishing sites, installing malware, or connecting to compromised networks.

---

## 1. Phishing & Malicious Links
- **What happens**: Attackers embed a **phishing URL** in a QR code. A user scans it and is prompted to visit a site posing as a legitimate login page (bank, email, social media).  
- **Outcome**: Users who enter their credentials on the fake site unintentionally provide them directly to attackers.  
- **Real-world example**: QR codes distributed on flyers or stickers in public places, directing users to a login page that looks like their bank.

### Mitigation
- Always double-check the **domain name** before entering credentials.  
- Be cautious of short-link services (like bit.ly) encoded in a QR—they obscure the final destination.

---

## 2. Malware/APK Installers (Drive-by Downloads)
- **What happens**: A QR code links to an **.apk** (Android package) file hosted on a shady server. When the user scans it, they’re prompted to download and install the app.  
- **Outcome**: Users might unknowingly install malware, giving attackers control over their device (keyloggers, spyware, ransomware, etc.).  
- **Real-world example**: Fake promotional posters claiming “Download our official event app here!” with a QR that leads to a malicious APK.

### Mitigation
- On Android, disable installation from unknown sources.  
- Inspect the URL thoroughly; if it doesn’t come from a trusted app store or known domain, **do not** proceed.

---

## 3. Rogue Wi-Fi Networks
- **What happens**: The QR encodes **WIFI:T:WPA;S:FakeNetwork;P:password;;**. Scanning can prompt the phone to join a suspicious hotspot.  
- **Outcome**: This “rogue access point” can perform **man-in-the-middle (MITM)** attacks, capturing sensitive data like passwords or banking details if the connection is not fully secured.  
- **Real-world example**: Attackers post a QR in a coffee shop labeled “Free Wi-Fi,” but it actually connects to their hidden laptop hotspot.

### Mitigation
- Confirm the network name (SSID) and credentials with a trusted source before connecting.  
- Use a **VPN** or secure connections (HTTPS) to limit exposure on public/unknown networks.

---

## 4. Custom URI Scheme Exploits
- **What happens**: A QR might contain a **deep link** to a mobile app (e.g., `myapp://some_action`). If the target app has **insecure URL handling**, scanning it can trigger unintended actions (like resetting settings, sending data, or opening privileged screens).  
- **Outcome**: Attackers exploit the vulnerable app’s deep link logic to hijack sessions, extract tokens, or cause destructive actions (like deleting user data).  
- **Real-world example**: A QR at a conference leads to `mybankapp://transfer?amount=9999`, which (if the banking app is poorly secured) could attempt an unauthorized transfer.

### Mitigation
- App developers should **validate** deep link parameters and require user confirmation for sensitive actions.  
- Users: if you scan a QR and it opens an app unexpectedly, be cautious. Deny suspicious prompts.

---

## 5. Social Engineering & Scams
- **What happens**: Attackers create a QR that leads to a **payment request** or **money transfer** page, disguised as a charity or legitimate service.  
- **Outcome**: Users unknowingly transfer funds or share personal data, thinking they are donating or paying for goods.  
- **Real-world example**: QR codes posted near donation boxes, claiming to be an “official relief fund,” but actually route money to the attacker’s wallet.

### Mitigation
- Double-check official donation URLs.  
- Use known, trusted sites or official apps to donate or make payments.

---

## 6. Image-Based Exploits (Rare)
- **What happens**: The QR code is just the **carrier** of a maliciously crafted image file (JPEG, PNG). If there’s a **vulnerability** in the device’s image-rendering library, **merely opening** the image might trigger code execution.  
- **Outcome**: Attackers gain **remote access** or escalate privileges, similar to other malicious image exploits (e.g., Android’s Stagefright vulnerability).  
- **Real-world example**: Not specifically about the QR pattern, but the image file’s internal structure is manipulated to crash or compromise the system.

### Mitigation
- Keep operating systems and apps **up to date** with the latest security patches.  
- Avoid scanning random or suspicious QR images from untrusted sources.

---

## 7. Fake or Overlaid QR Codes
- **What happens**: Attackers print their **malicious QR code** on a sticker and place it over a legitimate code (on restaurant menus, posters, tourist info, etc.).  
- **Outcome**: Scanners are directed to the attacker’s site or link instead of the intended official one.  
- **Real-world example**: A city parking meter’s genuine QR code is covered with a fake link that leads users to pay the wrong person.

### Mitigation
- Visually inspect the code. If it looks tampered with (a sticker over another code), don’t scan.  
- Official signage often has branding or watermarks—check authenticity.

---

## Recognizing & Responding to Suspicious QR Codes

1. **Check the Decoded Text**:  
   - If it’s a **URL**, does it look suspicious or use odd domains (`.ru`, `.cn`, random strings)?  
   - If it’s a **Wi-Fi** config, is that network name familiar?  
2. **Use a Dedicated Scanner**:  
   - Some scanners (or custom apps like this QR Analyzer) show the decoded data and run **analysis** before acting.  
3. **Stay Updated**:  
   - Zero-day vulnerabilities in image decoders or app link handling can be patched with OS updates.  
4. **Educate Yourself**:  
   - Understand that scanning a QR is effectively opening a hyperlink. The same precautions for suspicious links apply here.

---

## Conclusion
QR codes are a **double-edged sword**: extremely convenient yet vulnerable to **abuse** if users are not cautious. By verifying the content behind a QR code (or using an app that pre-analyzes it), you reduce the risk of **phishing**, **malware installation**, or **rogue network connections**. Always practice **cyber hygiene** when scanning codes in public spaces or from unknown sources.