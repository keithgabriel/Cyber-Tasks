# Cross-Site Scripting (XSS) Lab Documentation

## 1. Overview
This lab documents a practical Cross-Site Scripting (XSS) assessment conducted against the Damn Vulnerable Web Application (DVWA). The objective was to identify, exploit, and analyze XSS vulnerabilities across different security levels and to understand their real-world impact.

---

## 2. Lab Environment
- **Target Application:** Damn Vulnerable Web Application (DVWA)
- **Target URL:** http://10.6.6.13
- **Attacker Machine:** Kali Linux
- **Browser Used:** Firefox
- **Credentials:** admin / password
- **Security Levels Tested:** Low, Medium, High

---

## 3. Initial Setup
1. DVWA was accessed via Firefox.
2. Authentication was performed using default credentials.
3. The DVWA security level was configured from the security panel.
4. Testing began at the *Low* security level and progressed upward.

---

## 4. Reflected XSS Testing

### 4.1 Low Security
At the low security level, DVWA performs no input filtering.

**Result:**
- JavaScript payloads executed immediately.
- Input was reflected directly into the page output.

**Impact:**
Attackers can execute arbitrary scripts via crafted URLs.

---

### 4.2 Medium Security
The medium security level applies basic string filtering.

**Observation:**
- Filtering was case-sensitive.
- Variations in capitalization bypassed protections.

**Impact:**
Partial defenses give a false sense of security and remain exploitable.

---

### 4.3 High Security
The high security level uses regular-expression-based filtering.

**Observation:**
- `<script>` tags were blocked.
- Alternative HTML elements and event handlers executed successfully.

**Impact:**
Even strong filtering mechanisms failed to prevent script execution.

---

## 5. Stored XSS Testing

### 5.1 Low Security
Stored XSS was tested using the DVWA Guestbook feature.

**Result:**
- Malicious scripts were saved in the database.
- Scripts executed for every user viewing the page.

**Impact:**
Persistent compromise of all users accessing the page.

---

### 5.2 Medium Security
Client-side restrictions were identified and bypassed.

**Observation:**
- Input limits were enforced in the browser.
- Modifying form attributes allowed payload submission.

**Impact:**
Client-side validation alone is ineffective.

---

### 5.3 High Security
More restrictive filtering was applied.

**Observation:**
- Script tags were blocked.
- SVG and image-based event handlers bypassed filters.

**Impact:**
Stored XSS remained exploitable even at higher security levels.

---

## 6. Impact Analysis

### Potential Attacker Capabilities
- Stealing session cookies
- Hijacking authenticated sessions
- Redirecting users to phishing sites
- Injecting malicious content
- Defacing web pages

### Risk Level
Stored XSS vulnerabilities pose the highest risk due to persistence and scale of impact.

---

## 7. Why the Attacks Were Successful
- Inadequate input validation
- Reliance on blacklist-based filtering
- Lack of proper output encoding
- Absence of Content Security Policy (CSP)

---

## 8. Security Lessons Learned
- Input validation alone is insufficient
- Output encoding must be applied consistently
- Filtering `<script>` tags is not enough
- Defense-in-depth is required to mitigate XSS risks

---

## 9. Ethical Considerations
This assessment was performed in a controlled lab environment for educational purposes. Exploiting XSS vulnerabilities without authorization is illegal and unethical.

---

## 10. Conclusion
The DVWA application demonstrated exploitable XSS vulnerabilities across all tested security levels. Although defenses increased in complexity, all levels were bypassed using known techniques. This lab reinforces the importance of proper input handling, output encoding, and modern browser security controls in preventing XSS attacks.
