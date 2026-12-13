# Security policy

## Reporting a vulnerability

Please report security issues privately through GitHub: open the **Security** tab of this repository and choose **Report a vulnerability**. Don't open a public issue for anything that could be exploited.

Include what you found, how to reproduce it and what an attacker could do with it. I'll reply within a week.

## Scope

This is a hackathon prototype for learning and demonstration. It is not a medical device and shouldn't be relied on to prevent injury.

## Secrets

No keys or credentials belong in this repository. Keep your Gemini API key in an environment variable, never in the code. Every push is scanned for leaked secrets, and if a key is ever exposed, rotate it straight away.
