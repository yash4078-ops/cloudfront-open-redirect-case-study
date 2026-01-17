# cloudfront-open-redirect-case-study
Responsible disclosure case study – Open Redirect in CloudFront Functions
# CloudFront Functions Open Redirect – Security Case Study

## 📌 Overview
This repository documents a responsibly disclosed Open Redirect vulnerability
identified during security research on a production SaaS banking platform.

All sensitive domains, URLs, identifiers, and user data have been fully redacted
to ensure ethical disclosure.

---

## 🛑 Vulnerability Summary
**Type:** Open Redirect  
**CWE:** CWE-601  
**OWASP:** Security Misconfiguration  
**Severity:** High (when chained with phishing techniques)

A CloudFront Function processed a user-controlled URL parameter without validating
the destination domain, enabling redirection to arbitrary external URLs.

---

## 🔍 Root Cause
The redirect logic accepted attacker-controlled input directly:

```javascript
// Vulnerable pattern
function handleRedirect(url) {
  return redirect(url); // ❌ No validation
}

⚠️ Security Impact (Chained Attacks)

Although an open redirect alone is sometimes classified as low risk, its real-world
impact becomes significant when combined with social engineering and trusted-domain abuse.
In high-trust environments such as banking and financial platforms, this vulnerability
acts as a powerful attack primitive.

🔗 Chained Attack Scenarios

1. Trusted Domain Phishing

Attackers send links using a legitimate, trusted domain.

Victims see a genuine brand URL in the browser address bar.

The redirect silently forwards users to an attacker-controlled destination.

This significantly increases click-through and success rates of phishing campaigns.

2. QR-Based Phishing Amplification

Redirect URLs embedded into QR codes inherit the trust of the original domain.

Victims scanning the QR code believe they are interacting with a legitimate service.

This technique is increasingly used in mobile-first and fintech attack scenarios.

3. Credential Harvesting Enablement

Redirects can be chained to fake login or authorization pages.

Victims may unknowingly submit credentials, session tokens, or MFA codes.

This can lead to full account compromise when combined with credential reuse.

4. Attack Surface Expansion

Open redirects are frequently chained with:

OAuth misconfigurations

Token leakage via referrer headers

Business logic flaws

The redirect becomes an entry point rather than the final exploit.

🎯 Why This Matters

Security impact should be assessed holistically, not in isolation.
Even indirect vulnerabilities like open redirects require strict controls in platforms handling:

Financial data

Authentication flows

User identity

🔄 Recommended Fix

Implement strict allow-list validation for redirect destinations:

function handleRedirect(inputUrl) {
  const allowedDomains = ['example.com', 'app.example.com'];
  const parsed = new URL(inputUrl);

  if (!allowedDomains.some(d => parsed.hostname.endsWith(d))) {
    return redirect('/'); // Safe fallback
  }
  return redirect(inputUrl);
}

🛡️ Security Best Practices

Always whitelist redirect destinations

Never trust user-controlled URLs

Sanitize and normalize parameters

Align UAT and production security controls

Treat redirects as security-sensitive logic

📅 Disclosure Timeline

Vulnerability identified during responsible research

Reported via private disclosure program

Classified as Informative per program policy

Public write-up released with full redaction

📚 References

CWE-601: Open Redirect

OWASP Top 10 – Security Misconfiguration

NIST Secure Coding Guidelines

⚖️ Disclaimer

This content is shared strictly for educational and defensive security purposes.
No live systems, users, or organizations are exposed.
