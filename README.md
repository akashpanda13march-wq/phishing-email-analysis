# Phishing Email Analysis

## Objective

Analyze a public phishing email training sample and identify suspicious indicators.

## Method

Reviewed the sender, email headers, message content, and link. Used Google Admin Toolbox Messageheader to inspect the header information. Did not open or visit the embedded link.

## Findings

- The display name claims to be PayPal Security, but the sender domain is `paypa1-security.com` (the number `1` is used in place of the letter `l`).
- The analyzer reported SPF and DMARC failures. It showed the sending IP as unknown.
- The subject and message pressure the recipient to verify an account quickly.
- The verification link uses a separate lookalike domain: `hxxp://paypa1-verify-security[.]com/login.html`. It was not opened.
- The message uses a generic greeting. No attachment or obvious spelling errors were observed.

## Assessment

The sample is highly suspicious and likely intended to impersonate PayPal and prompt account verification.

## Limitations

This is a public training sample, not an email received in my own inbox. The analyzer output does not independently confirm the sample’s real-world delivery or sender.

## Sources

- [Training email sample](https://github.com/SilentVeil/phishing-email-analysis-lab/blob/main/samples/phishing-sample.eml)
- [Google Admin Toolbox Messageheader](https://toolbox.googleapps.com/apps/messageheader/)
