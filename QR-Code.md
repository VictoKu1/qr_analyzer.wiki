# QR Codes

## TL;DR
Basics: A QR code is just encoded data (often a URL or command). When scanned, mobile devices interpret the data to do something (open links, join Wi-Fi, add contacts, etc.).
Common Formats: WIFI:, mailto:, tel:, vCard, event (iCalendar), etc.
Device Actions: Automatically open browser, dialer, SMS, email client, or connect to Wi-Fi.
Risks: Attackers can embed phishing links, rogue Wi-Fi credentials, or malicious prompts, making it vital to analyze QR text before proceeding.

## What is a QR Code?
A **QR (Quick Response) Code** is a two-dimensional barcode containing encoded data—often text. When scanned by an app or device camera, the code is decoded into a string of characters that can represent URLs, Wi-Fi settings, contact details, etc. Mobile devices can interpret these data strings and automatically perform actions like opening a website, adding a contact, or connecting to a Wi-Fi network.

---

## Common QR Data Formats & Actions

### 1. URLs (Website Links)
- **Format**:  
```
https://example.com/some/page
```
- **Device Action**:  
  Prompt to open the URL in a web browser.
- **Typical Use Case**:  
  Advertising campaigns, product information, quick app downloads.

---

### 2. Wi-Fi Credentials
- **Format**:  
  ```
  WIFI:T:<encryption>;S:<SSID>;P:<password>;;
  ```
  Where:
  - **T** is the encryption type (WPA, WEP, or nopass)  
  - **S** is the SSID (network name)  
  - **P** is the password (if required)
- **Device Action**:  
  Prompt the user to join the specified Wi-Fi network with the given password—no manual typing needed.
- **Typical Use Case**:  
  Guest Wi-Fi access at cafes, events, or offices.

---

### 3. Contact / vCard / MeCard
- **vCard Format**:
  ```
  BEGIN:VCARD
  VERSION:3.0
  N:Doe;John;;;
  FN:John Doe
  TEL:+123456789
  EMAIL:johndoe@example.com
  END:VCARD
  ```
- **MeCard Format**:
  ```
  MECARD:N:Doe,John;TEL:+123456789;EMAIL:johndoe@example.com;;
  ```
- **Device Action**:  
  The phone will offer to “Add Contact” with pre-filled details (name, phone, email, etc.).
- **Typical Use Case**:  
  Digital business cards, trade shows, or personal contact sharing.

---

### 4. Telephone URIs
- **Format**:
  ```
  tel:+1234567890
  ```
- **Device Action**:
  Opens the phone’s dialer with the number pre-filled, ready for the user to tap “Call.”
- **Typical Use Case**:
  Print ads, billboards, or flyers where you want someone to quickly call a specific number.

---

### 5. SMS
- **Format**:
  ```
  sms:+1234567890?body=Hello
  ```
- **Device Action**:
  Opens the messaging app with the recipient and “Hello” text already filled in.
- **Typical Use Case**:
  Quick sign-ups, feedback forms, or text-based campaigns (like SMS-based donations).

---

### 6. Email (mailto:)
- **Format**:
  ```
  mailto:someone@example.com?subject=Your+Subject&body=Your+Body
  ```
- **Device Action**:
  Launches the default mail app with a pre-populated recipient, subject, and optional body.
- **Typical Use Case**:
  Customer service requests, job applications, feedback links.

---

### 7. Geo Coordinates
- **Format**:
  ```
  geo:37.7749,-122.4194
  ```
  Optionally: `geo:37.7749,-122.4194?q=Golden+Gate`
- **Device Action**:
  Opens a map app centered on the provided coordinates, optionally with a label.
- **Typical Use Case**:
  Tourist info boards, event location sharing, real estate listings.

---

### 8. Calendar Events (iCalendar / vEvent)
- **Format** (simplified):
  ```
  BEGIN:VCALENDAR
  VERSION:2.0
  BEGIN:VEVENT
  SUMMARY:My Event
  DTSTART:20250301T100000Z
  DTEND:20250301T120000Z
  LOCATION:123 Main Street
  END:VEVENT
  END:VCALENDAR
  ```
- **Device Action**:
  Offers to add the event to the device’s calendar with the specified title, date/time, and location.
- **Typical Use Case**:
  Conferences, webinars, or any scheduled event that you want users to quickly import.

---

## How Devices Interpret These Formats

1. **Decoding**: The phone scans the QR code and converts the pattern of squares into a text string.
2. **Pattern Recognition**: The system or scanning app checks for known prefixes (e.g., `WIFI:` for Wi-Fi, `BEGIN:VCARD` for a contact, or `tel:` for phone calls).
3. **Action Prompt**: If recognized, the user is typically prompted to perform an action (open a URL, connect to Wi-Fi, etc.).  
4. **User Consent**: Most modern devices require the user to confirm before executing the action, reducing the risk of automatic malicious actions.

---

## Potential Security Concerns

1. **Malicious Links**  
   - Attackers might encode a phishing or malware link in the QR. When scanned, it prompts the user to visit a dangerous site.
2. **Rogue Wi-Fi Networks**  
   - A Wi-Fi QR code could connect the user to a **malicious hotspot**, enabling man-in-the-middle attacks.
3. **App-Installation Links**  
   - Could lead to downloading shady APK files (on Android) from unknown sources, potentially installing malware.
4. **Phishing / Credential Stealing**  
   - The QR might open a fake login page disguised as a legitimate bank or email site.
5. **Custom URI Schemes**  
   - Attackers can abuse custom URI schemes (like `myapp://`) to trigger hidden actions in vulnerable apps if they handle deep links insecurely.

This is why **analyzing QR code content** before letting the phone act on it is so valuable. By sending the decoded text to an AI (or your own heuristic checks), you can spot suspicious domains, untrusted app downloads, or manipulative links.

---

## Conclusion

QR codes are powerful and convenient—they can direct phones to perform a wide range of tasks automatically. However, **user vigilance** and **security checks** (like the ones this app provides via OpenAI analysis) are crucial for preventing malicious or unwanted actions.