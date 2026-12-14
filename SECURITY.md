# Security policy

We take the security of Vizlyra and of our customers' data seriously. Thank you for helping keep it safe.

## Reporting a vulnerability

**Please do not report security issues in public GitHub issues.**

Use one of these private channels instead:

- GitHub's **[Report a vulnerability](../../security/advisories/new)** form on this repository, or
- Email **vizlyra.product@gmail.com** with the subject line `Security report`.

Please include:

- What you found and where (Vizlyra Cloud, a self-hosted version number, the license portal or the website)
- Steps to reproduce, or a proof of concept
- The impact as you understand it

## What to expect

- We acknowledge reports within **3 business days**.
- We keep you updated while we investigate and fix the issue.
- We credit you in the changelog once a fix ships, unless you would rather stay anonymous.

## Scope

In scope: Vizlyra Cloud, the self-hosted bundle (`install.sh`, `deploy.sh`, the Docker images and the owner console), the license portal and the Vizlyra websites:

- vizlyra-staging.vercel.app (the product)
- vizlyra-portal.vercel.app (the license portal)
- vizlyra.vercel.app (the website)
- vizlyra-docs.vercel.app (the docs)

Please do not run automated scans that degrade the service, access or change other users' data, or use social engineering. Test only with accounts and data you own.

## Supported self-hosted versions

Security fixes are released for the latest self-hosted version. Upgrade with:

```bash
./deploy.sh --upgrade --version latest
```
