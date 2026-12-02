# CoolCloud App Developer Terms

**Last updated: 2 December 2026**

These terms apply when you build, submit, publish, distribute or maintain an app for CoolCloud or the Official CoolCloud App Registry. By submitting a manifest, opening a pull request, publishing to a registry, or distributing an app for installation through CoolCloud, you agree to these terms.

If you do not agree, do not publish or distribute the app.

## 1. The short version

- Build useful, honest apps that respect users, permissions and the law.
- **Never use an app to bypass CoolCloud Enterprise apps, features, licence checks, seat limits or controls.**
- Never bypass authentication, permissions, consent, access controls or rate limits.
- Do not hide what the app does, where data goes or what it stores.
- You keep ownership of your app; you give us permission to list and distribute it.
- We may review, reject or remove an app that breaks these terms.

## 2. Enterprise and paid-edition restrictions

An app must not be used, marketed or designed to:

1. unlock, enable, recreate, imitate, proxy or provide access to an Enterprise-only app, feature or edition;
2. bypass or defeat licence enforcement, entitlement checks, seat limits, organisation limits, trial limits or paid-feature gates;
3. bypass Enterprise security or governance controls, including SSO, audit logs, retention rules, approval workflows, encryption, role controls, device controls or data-residency settings;
4. redistribute, bundle, mirror or expose Enterprise-only files, source code, keys, APIs or private endpoints;
5. label an Enterprise-only entry as Community, free, open, included or generally available when it is not;
6. use an app as a wrapper, proxy, importer, automation or companion service whose primary purpose is to avoid buying the Enterprise capability it replaces;
7. help a customer misrepresent their edition, seat count, organisation or entitlement to CoolCloud or to another customer.

An app may integrate with an Enterprise system only through an authorised, documented interface and only for the customer's own licensed use. Integration is not permission to bypass the licensed feature.

## 3. Security and access controls

You must not:

- bypass or weaken authentication, authorisation, consent prompts, ACLs, audit logging, rate limits or sandbox boundaries;
- collect, request or expose passwords, session cookies, API keys, private keys or other credentials without a clear, lawful and necessary reason;
- exfiltrate data to an undisclosed host, hide network requests, or collect more data than the app needs;
- include malware, spyware, ransomware, cryptominers, destructive code or hidden remote-control capability;
- exploit a vulnerability, test against systems without permission, or retain data after a user revokes access;
- disable, obscure or interfere with CoolCloud security warnings, permission screens or update notices.

Security issues in your app must be fixed promptly. If you discover a vulnerability in CoolCloud, report it privately to the operator rather than exploiting it.

## 4. Privacy and user data

You are responsible for the data your app collects, stores, transmits and deletes.

- Collect the minimum data needed for the stated purpose.
- Explain in the app's README what it stores, which endpoints it calls and where data goes.
- Respect user consent and access revocation. Stop using data when permission is withdrawn.
- Do not sell, rent or repurpose personal data without a lawful basis and clear disclosure.
- Do not publish another person's private information, customer content or confidential material without permission.
- Comply with applicable privacy, records-retention and data-protection laws.
- Keep secrets out of the app package. Never ship API keys, tokens or private URLs in `web/` or the manifest.

## 5. Honest behaviour and intellectual property

You must not:

- impersonate CoolCloud, another developer, a customer or an app;
- use names, logos, trademarks or branding in a way that suggests endorsement you do not have;
- copy another app's code, content, design or data without the rights to do so;
- publish misleading screenshots, descriptions, permissions, version numbers or changelogs;
- manipulate reviews, votes, installs or registry rankings;
- use the registry to distribute spam, unlawful content or material that infringes someone else's rights;
- interfere with the registry, CoolCloud servers, other apps or other users.

You retain ownership of your app. You grant CoolCloud a non-exclusive, worldwide, royalty-free licence to list, cache, reproduce, display, distribute and update the app package and metadata for the purpose of operating the App Store and registry. You represent that you have the rights needed to grant that licence.

## 6. Paid apps and third-party services

If your app charges users or connects to a paid third-party service, you must disclose the cost, renewal terms and who the customer is contracting with. CoolCloud is not the merchant for your app unless a separate written agreement says so.

You are responsible for your own terms, refunds, support, service availability and compliance with third-party platform rules. Do not describe a third-party service as included with CoolCloud unless it is.

## 7. Updates, support and removal

- Keep the manifest version accurate and bump it for every published change.
- Maintain the app while it is listed, or mark it unmaintained and help users migrate.
- Publish security fixes promptly and describe breaking changes.
- Do not push an update that adds a permission, data recipient or paid requirement without clear notice.
- We may review, reject, delist, suspend or remove an app at any time if we believe it violates these terms, creates a security or legal risk, or misleads users.
- We may remove an app immediately for a credible security, malware, Enterprise-bypass or access-control concern.
- Removal does not automatically delete data that users or the app stored. You must provide a reasonable deletion path where required.

## 8. Review is not a guarantee

A registry listing or App Store review is a catalogue decision, not a security audit, legal review, endorsement or warranty. You remain responsible for your app, its code, its dependencies, its data handling and its support.

## 9. No warranty

The registry and CoolCloud platform are provided on an "as is" and "as available" basis to the extent permitted by law. We do not promise that an app will be accepted, remain listed, be compatible with every future release, or be free from errors. You are responsible for testing your app against a real CoolCloud instance.

## 10. Limitation and indemnity

To the extent permitted by law, CoolCloud and its operators are not liable for indirect, incidental, special, consequential or punitive damages, or for lost profits, data, goodwill or business opportunity, arising from your app or your use of the registry.

You agree to indemnify and hold CoolCloud and its operators harmless from claims, losses, liabilities and reasonable costs arising from your app, your data handling, your breach of these terms or your infringement of another person's rights.

Nothing in these terms limits liability that cannot lawfully be limited.

## 11. Changes and termination

We may update these terms as the registry and CoolCloud evolve. The current version will be published with the registry, and material changes will be dated. Continuing to publish or distribute an app after a change means you accept the updated terms. We may suspend or end your publishing access if you repeatedly or seriously breach these terms.

## 12. Contact

Questions about these terms, an app review or a security report:

**coolcloud.getenterprise@hatcat.me**

Please include the app id, version, registry URL and a clear description. For a security issue, do not open a public issue with exploit details.
