## Security

Security vulnerabilities should be reported according to the project's `SECURITY.md` policy.

Do not publicly disclose sensitive vulnerabilities before they have been investigated.

### Sensitive Information

The following information must not be committed to the public repository:

- API keys
- Secret keys
- Access tokens
- Passwords
- GitHub tokens
- Private signing keys
- Other confidential credentials

### Cloudflare Turnstile

The Turnstile site key may appear in frontend code because it is intended for client-side use.

The Turnstile secret key must remain private.

### API Credentials

Sensitive API credentials should be handled using an appropriate server-side system rather than being exposed in client-side JavaScript.

### Automated Security

Recommended GitHub security features include:

- Code scanning
- Secret scanning
- Push protection
- Dependabot
- AI-assisted security findings, when available
- Private vulnerability reporting