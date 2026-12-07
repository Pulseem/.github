# Security policy

This policy covers the code in Pulseem's GitHub repositories. If you believe you have
found a security vulnerability in it, please report it to us privately as described
below.

## Report privately, never in public

**Do not report security vulnerabilities in public GitHub issues, discussions or pull
requests.** Use one of these private channels instead:

1. **GitHub private vulnerability reporting.** Open the repository's **Security** tab
   (called **Security and quality** in some GitHub layouts) and click **Report a
   vulnerability**. If the repository shows no such button, use email.
2. **Email** [support@pulseem.com](mailto:support@pulseem.com) with a subject line that
   starts with `SECURITY:`.

## What to include

- The repository, and the release tag or commit you tested.
- The affected file or component.
- The type of issue, and what an attacker could do with it.
- Step-by-step instructions to reproduce it, with any configuration it needs.
- Proof-of-concept code, if you have it.
- How we can reach you with follow-up questions.

**Do not include real secrets or personal data.** Leave out API keys, passwords,
one-time codes, real phone numbers, encrypted request bodies and raw provider
responses. Replace them with placeholders. If we need any of them, we will ask you for
them over a private channel.

## What happens next

We will confirm that we received your report, keep you informed while we investigate,
and tell you when a fix is released. Please give us reasonable time to fix the issue
before you disclose it publicly.

Fixes go into the latest release of the affected repository. Before you report, check
that the issue still exists in that release.

## Issues that belong to Microsoft

Report vulnerabilities in Microsoft products, including Microsoft Entra ID itself, to
Microsoft through the [MSRC Researcher Portal](https://msrc.microsoft.com/create-report).
