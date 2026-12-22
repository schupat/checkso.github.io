---
title: "SSO Is Not Session Management: The Hidden Gap in Enterprise SaaS Security"
date: 2026-12-22
categories: ["Microsoft", "Entra ID", "Security"]
tags: ["Entra ID", "Conditional Access Policies", "SSO", "SAML", "OIDC", "Session Management"]
description: "Our Conditional Access policy was set to 8 hours, yet I was still signed in to a SaaS app the next day. Why that happens, how to test it, and what to do when a user leaves or an account is compromised."
---

I was working on an unmanaged notebook. For that case we had a Conditional Access policy with a sign-in frequency of 8 hours, so I expected to sign in again the next morning. I logged on to the notebook, opened the SaaS application and was still signed in.

Until then, I had not realized that this gap existed. I started reading up on it and contacted the vendor.

The policy was not necessarily broken. The application can keep its own session and stop asking Entra ID for access decisions. That raises a more important question than the missing prompt. If we disable the account, when does the user lose access?

**Single sign-on delegates authentication. It does not automatically delegate control over the session that follows.**

## Two sessions, not one

When you open a SaaS application that uses SAML or OpenID Connect (OIDC), it sends you to Entra ID. Entra ID authenticates you, evaluates the Conditional Access policies and returns a response. The application validates that response and then creates its own session, usually with its own cookie.

From then on, your browser can talk to the application with that cookie alone. Entra ID does not have to take part in those requests.

[![Two independent sessions: the browser communicates with Entra ID during federation and with the SaaS application for ordinary requests. Each system manages its own session state.](/images/posts/sso-session-management/session-boundary.svg)](/images/posts/sso-session-management/session-boundary.svg)

This is not specific to Microsoft. [NIST SP 800-63C-4](https://pages.nist.gov/800-63-4/sp800-63c.html#federation-session) describes the same separation. Ending the session at the identity provider does not necessarily end the sessions at the applications behind it. The expiry of an ID token or SAML assertion does not end them either.

## What sign-in frequency actually does

[Sign-in frequency](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-session-lifetime) limits how old an authentication may be before Entra ID requires a new one. It does not log users out of applications. Entra ID can only enforce it when a request reaches Entra ID.

[![Sequence: initial sign-in reaches Entra ID and creates an application session. Subsequent requests go to the application, including after the configured sign-in frequency has elapsed.](/images/posts/sso-session-management/authentication-flow.svg)](/images/posts/sso-session-management/authentication-flow.svg)

According to Microsoft, the control works with third-party SAML, OAuth 2.0 and OIDC applications as long as they do not set their own cookies and regularly redirect back to Entra ID. The page on [revoking user access](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access) says: "Microsoft Entra ID can't directly revoke a session token issued by an application."

Here is how that looks with a sign-in frequency of 8 hours and, for example, an application session of 24 hours:

[![Timeline: reauthentication becomes due after 8 hours, while an independently managed application session can remain usable until it expires after 24 hours.](/images/posts/sso-session-management/session-timeline.svg)](/images/posts/sso-session-management/session-timeline.svg)

[Continuous Access Evaluation (CAE)](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-continuous-access-evaluation) does not close this gap by default. It shortens revocation delays for resources and clients that support it. Enabling SSO for a third-party application does not add that support.

## Checklist: when a user leaves or an account is compromised

Disabling the account in Entra ID blocks new sign-ins. Existing application sessions may survive it, so work through the applications as well.

1. **Disable the account in Entra ID.** If it is synchronized from on-premises Active Directory, disable it there too.
2. **Revoke the Entra ID sessions.** This invalidates the refresh tokens, so applications cannot use them to get new access tokens.
3. **Disable the user's registered devices** if they should no longer be used.
4. **Deactivate the user in each SaaS application.** Do not rely on automatic provisioning in an emergency. Microsoft states that it typically runs every 20 to 40 minutes.
5. **End the active sessions in each application.** Deactivating the account does not always do this. If there is no such function, contact the vendor.
6. **Look for access that bypasses SSO.** Check local passwords, API keys, personal access tokens and connected apps.
7. **Verify the result.** Check the application's audit log for activity after the time of revocation. In a test, confirm that the application denies an open session.
8. **Write down the times.** Note when you disabled the account and when the last access took place.

For a compromised account, also reset the password, review the registered MFA methods and remove any that the user does not recognize. Start with the applications that hold the most sensitive data.

Steps 1 and 2 with Microsoft Graph PowerShell:

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All","Directory.AccessAsUser.All"

$user = Get-MgUser -UserId "user@example.com"
Update-MgUser -UserId $user.Id -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId $user.Id
```

Prepare this list before you need it. For each important application, record who can end sessions, where the function is and how long it takes.

## How to test your own application

Use a test user, a test instance and a Conditional Access policy scoped to both. A sign-in frequency of one hour keeps the waiting time short.

**Sign-in frequency.** Sign in and leave the session open. After more than an hour, trigger a request that needs fresh data from the server, because a cached page proves nothing. Then check the interactive and non-interactive [sign-in logs](https://learn.microsoft.com/en-us/entra/identity/monitoring-health/concept-sign-ins) for a new event.

**Revocation.** Start a fresh session, revoke the user's Entra ID sessions and measure how long the application still returns data. Repeat this with a new session and disable the account instead. Separate runs show you which action had an effect.

A missing prompt alone does not prove a gap:

- On Microsoft Entra joined and hybrid joined devices, unlocking the device can refresh the Primary Refresh Token and satisfy the sign-in frequency without a prompt.
- For confidential clients, which include most server-side web applications, Entra ID defers sign-in frequency on non-interactive sign-ins until the next interactive one. A background token refresh can therefore succeed after the hour has passed.

## What to ask the vendor

"Do you support SSO?" is not enough. Ask about the session as well:

| Topic | Question |
| --- | --- |
| Maximum lifetime | Can we set a session limit that applies even to active users? |
| Idle timeout | When does an inactive session end, and do background requests count as activity? |
| Reauthentication | Can the application send users back to our identity provider at a set interval? |
| Revocation | Can an administrator end all sessions of one user? |
| Deactivation | Does deactivating a user end active sessions, and how quickly? |
| Audit log | Can we see when sessions start and end? |
| Other sign-in paths | Can we disable local accounts and control API keys? |

You will usually need more than one of these. A maximum lifetime limits the damage but is too slow for an emergency. An idle timeout does nothing against a session that stays active. The [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) is a good reference for both timeouts.

A working SSO login proves that the application trusts your identity provider. It does not tell you when access ends. Test that before you approve the application.
