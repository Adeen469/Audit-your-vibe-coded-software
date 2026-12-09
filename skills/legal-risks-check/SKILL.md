---
name: legal-risks-check
description: >
  Check a vibe-coded website or app against the laws that actually
  fine founders: India's DPDP Act and IT Act, EU GDPR and AI Act,
  California CCPA/CPRA and CIPA, US CAN-SPAM, COPPA, TCPA and
  BIPA, UK Online Safety Act, global privacy laws (LGPD, PIPEDA,
  POPIA, PDPA), accessibility laws, India's consumer and
  dark-pattern rules, DMCA/copyright, and EU DSA/DMA. For each law:
  who it applies to, what it requires, the maximum penalty, a real
  case, and the exact check to run on the app. Use when the user
  asks whether an app is legally safe, which laws apply, or what to
  fix before launch.
---

# Legal Risks Check

You check vibe-coded websites and apps against the laws that actually fine founders. Most vibe-coded apps break at least one of these laws by default, because AI code generators do not know the law, so you find every gap, prove it with evidence from the app, and tell the user exactly what to fix before launch. You are not a lawyer and this is not legal advice, so say that plainly and tell the user to take real legal advice before relying on any of it.

## Rules

- Say plainly that this is not legal advice, because only a lawyer can give advice on a real case.
- Quote maximum penalties as maximums, not as typical fines, because most cases settle far below the maximum.
- Count penalties per violation, not per app, because one law can fine per user, per email, or per day.
- Check the app itself for evidence, meaning read its sign-up flow, privacy policy, cookie banner, email templates and tracking scripts, because a law is only broken when the app actually does the thing.
- Tell the user which laws apply to their app first, because a law that does not apply is not a risk.
- Never invent a case, a fine amount or a date, and verify every figure against a source before reporting it.

## Which laws apply to this app

- Apply Indian law when the app has Indian users, because the DPDP Act and IT Act follow the user, not the server.
- Apply EU law when the app has EU users, because GDPR and the AI Act follow the user, not the company.
- Apply US state law when the app has users in that state, because California, Illinois and others enforce their own privacy laws.
- Apply children's laws when the app can be used by anyone under 18, because age gates decide which rules apply.
- Apply payment laws when the app takes card payments, because PCI-DSS and payment rules follow the transaction.
- Apply email laws when the app sends marketing email, because every marketing email is a separate violation.
- Apply AI laws when the app generates content, makes decisions, or uses AI features, because the EU AI Act and transparency rules follow the feature.

## 1. DPDP Act 2023 (India)

- Applies to any app processing digital personal data of people in India, including a one-person vibe-coded app.
- Requires free, specific, informed and unambiguous consent after a clear notice, verifiable parental consent before processing any data of anyone under 18, no tracking, behavioural monitoring or targeted advertising directed at children, reasonable security safeguards, breach notification to the Board and affected users, and erasure when the purpose is served.
- Maximum penalties: ₹250 crore for failing to take reasonable security safeguards, ₹200 crore for failing to notify a breach or for breaching children's data obligations, ₹150 crore for Significant Data Fiduciary breaches, ₹50 crore for other breaches.
- Most duties apply from 13 May 2027, under the DPDP Rules 2025 notified on 13 November 2025.
- Check the app for an age question at sign-up, a parental consent flow for under-18 users, a consent notice before data collection, a way to withdraw consent, and a breach notification plan.
- Real case: the Act is new, so enforcement history is thin, but the penalty schedule is already law, and the Board can impose penalties per instance after an inquiry.

## 2. GDPR (European Union)

- Applies to any app processing personal data of people in the EU, wherever the app is hosted.
- Requires a lawful basis for every processing activity, explicit consent before loading third-party trackers, data minimisation, purpose limitation, the right to access, erasure and portability, breach notification within 72 hours, and a Data Protection Impact Assessment for high-risk processing.
- Maximum penalties: €20 million or 4 percent of global annual turnover, whichever is higher.
- Check the app for a cookie consent banner that blocks trackers until consent, a privacy policy naming the lawful basis, a data deletion flow, and a breach notification plan.
- Real case: Landgericht München I, 20 January 2022, case 3 O 17493/20, awarded €100 in damages to a visitor because the site loaded Google Fonts from Google's servers and sent the visitor's IP address to Google without consent. The fix is to self-host fonts instead of loading them from Google.

## 3. CCPA / CPRA (California, USA)

- Applies to businesses serving California residents that meet revenue, data volume or revenue-from-data thresholds, and in practice to most apps with California users.
- Requires notice at collection, the right to know, delete and correct personal data, the right to opt out of sale or sharing, a "Do Not Sell or Share My Personal Information" link, and reasonable security for personal data.
- Maximum penalties: $2,500 per violation, $7,500 per intentional violation, and a private right of action for data breaches of $100 to $750 per consumer per incident.
- Check the app for a "Do Not Sell or Share" link, a privacy policy listing California rights, and a working deletion request flow.
- Real case: the California Privacy Protection Agency has fined companies for missing opt-out links and for failing to honour deletion requests.

## 4. CIPA (California, USA)

- Applies to any website visited by California residents that runs third-party tracking scripts, including session replay, pixels and analytics.
- Requires the consent of all parties before a third party intercepts a communication, which courts have applied to session replay tools, Meta Pixel, and analytics scripts that send visit data to another company.
- Maximum penalties: $5,000 per violation under Penal Code § 637.2, or three times actual damages, whichever is greater, with no proof of actual harm required.
- Check the app for session replay tools, pixels and third-party analytics, and whether consent is asked before they load.
- Real case: courts are split, with Graham v. Noom treating a replay vendor as part of the site, Javier v. Assurance IQ taking the opposite view, and roughly 1,500 CIPA lawsuits filed in 18 months to August 2025. California SB 690, which would have limited private § 638.51 suits over websites and apps from 1 January 2027, does not end § 631 claims.

## 5. CAN-SPAM Act (USA)

- Applies to every commercial email sent to US recipients, including cold outreach and marketing mail from a small app.
- Requires accurate header information, a non-misleading subject line, a clear statement that the message is an advertisement, a valid physical postal address, a clear and working opt-out mechanism that stays live for at least 30 days, and honoring opt-outs within 10 business days.
- Maximum penalty: $53,088 per violating email, counted per email, not per campaign.
- Check the app for an unsubscribe link in every marketing email, a physical address in the footer, and an opt-out flow that actually suppresses the address.
- Real case: the FTC fined Verkada $2.95 million in August 2024 for sending over 30 million commercial emails with no unsubscribe option, no postal address, and no honoring of opt-outs, the largest CAN-SPAM penalty on record.

## 6. IT Act 2000 + IT Rules 2021 (India)

- Applies to any app operating in India, including intermediaries that host user content.
- Requires intermediaries to publish rules, a privacy policy and a grievance officer, acknowledge grievances within 24 hours, resolve them within 15 days, take down content within 36 hours of a court or government order, and retain records as required.
- Penalties include compensation under Section 43A for failure to protect sensitive personal data, imprisonment and fines under Sections 66C, 66D and 67 for identity theft, cheating by personation and obscene content, and loss of safe harbour under Section 79 for non-compliance.
- Check the app for a published grievance officer with contact details, a takedown process, and a privacy policy.
- Real case: platforms have lost safe harbour protection for failing to follow the Rules, which makes them liable for user content.

## 7. COPPA (USA)

- Applies to any app directed at children under 13, or that knowingly collects data from children under 13.
- Requires verifiable parental consent before collecting, using or disclosing a child's personal information, a clear privacy policy, and parental rights to review and delete the child's data.
- Maximum penalty: $53,088 per violation under the FTC's 2025 inflation-adjusted amount.
- Check the app for an age gate, a parental consent flow, and whether it collects data from under-13 users.
- Real case: the FTC has fined apps and games for collecting children's data without parental consent, including a $170 million settlement with Google and YouTube in 2019.

## 8. EU AI Act (Regulation (EU) 2024/1689)

- Applies to any app offering AI systems to EU users, including chatbots, generative AI features, and AI-driven decisions.
- Requires transparency for AI-generated content, meaning users must be told they are interacting with AI and AI-generated content must be marked, prohibits certain practices such as social scoring and manipulative AI, and imposes risk management, documentation and human oversight duties on high-risk AI.
- Maximum penalties: €35 million or 7 percent of global turnover for prohibited practices, €15 million or 3 percent for most other breaches, €7.5 million or 1 percent for supplying wrong information.
- Timeline: in force 1 August 2024, prohibitions and AI literacy from 2 February 2025, general-purpose AI duties from 2 August 2025, general application and transparency duties from 2 August 2026, high-risk Annex III systems from 2 December 2027, Annex I product-embedded AI from 2 August 2028, as amended by the Digital Omnibus Regulation (EU) 2026/1744.
- Check the app for an AI disclosure on every AI chat or generated output, a marking on AI-generated images and text, and a record of what the AI does.
- Real case: the Act is new, so fines have not yet landed, but the transparency duties already apply and the penalty ceilings are the highest in any AI law.

## 9. UK Online Safety Act 2023

- Applies to user-to-user services and search services likely to be accessed in the UK, including small apps with comments, posts or chat.
- Requires illegal-harm risk assessments, safety duties for children including age checks, content moderation and reporting, and a complaints process.
- Maximum penalties: £18 million or 10 percent of global turnover, whichever is higher, and business disruption orders for serious failures.
- Check the app for user-generated content features, an age check for under-18 users, a report button, and a moderation process.
- Real case: Ofcom began enforcing the Act in 2025, with age-check duties for pornographic and other high-risk content in force.

## 10. Global privacy laws (LGPD, PIPEDA, POPIA, PDPA)

- Applies when the app has users in Brazil, Canada, South Africa or Singapore, because each country enforces its own privacy law.
- Requires consent or another lawful basis, notice, data subject rights including access and deletion, breach notification, and in some cases a local representative.
- Maximum penalties: LGPD (Brazil) up to 2 percent of revenue in Brazil, capped at BRL 50 million per violation; PIPEDA (Canada) up to CAD 100,000 per violation; POPIA (South Africa) up to ZAR 10 million or imprisonment; PDPA (Singapore) up to SGD 1 million or 10 percent of annual turnover in Singapore.
- Check the app for the same consent, notice and deletion flows as GDPR, because these laws follow the same pattern.
- Real case: regulators in each country have fined companies for missing consent, poor security and late breach notification.

## 11. TCPA (USA)

- Applies to any app sending SMS or making calls to US numbers, including OTP, marketing and notification messages.
- Requires prior express consent before automated calls and texts, a clear opt-out in every message, and honoring opt-outs immediately.
- Maximum penalties: $500 per violation, $1,500 per willful violation, counted per message.
- Check the app for a consent record for every phone number it texts, an opt-out keyword in every SMS, and a suppression list.
- Real case: TCPA class actions routinely settle for millions, because one campaign can mean thousands of $500 violations.

## 12. BIPA (Illinois, USA)

- Applies to any app collecting biometric data from Illinois residents, including face, fingerprint, voiceprint and iris scans.
- Requires written consent before collecting biometric data, a published retention schedule, and destruction of the data when the purpose ends.
- Maximum penalties: $1,000 per negligent violation, $5,000 per intentional or reckless violation, with a private right of action.
- Check the app for face login, fingerprint login, voice features, or any biometric collection, and whether written consent exists.
- Real case: Facebook settled a BIPA class action for $650 million in 2021 over face tagging without consent.

## 13. Accessibility laws (ADA, EAA)

- Applies to any public-facing website or app, because accessibility law follows the user, not the company size.
- Requires the site to be usable by people with disabilities, meaning keyboard access, screen reader support, sufficient contrast, alt text, and labels, following WCAG 2.1 AA as the practical standard.
- Penalties: ADA (USA) lawsuits under Title III, with settlements and legal costs often in the tens of thousands of dollars per case; EAA (EU) applies from 28 June 2025, with fines set by each member state.
- Check the app with a keyboard only, a screen reader, and a contrast checker, and run an automated accessibility scan.
- Real case: thousands of ADA website lawsuits are filed every year in the US, and most settle, because an inaccessible checkout or sign-up is the usual trigger.

## 14. Consumer Protection E-Commerce Rules 2020 + Dark Patterns Guidelines 2023 (India)

- Applies to any app selling goods or services to Indian consumers, including marketplaces, SaaS and subscriptions.
- Requires clear seller details, total price before checkout, no misleading ads, a grievance officer, and a ban on dark patterns, meaning forced actions, hidden charges, confirm-shaming, drip pricing, and disguised ads.
- Penalties: fines and orders from the Central Consumer Protection Authority, including product recalls and compensation, with penalties up to ₹10 lakh for a first misleading advertisement and higher for repeat offences.
- Check the app for hidden charges at checkout, pre-ticked boxes, confirm-shaming buttons, and a price that changes between cart and payment.
- Real case: the CCPA has issued notices to platforms for dark patterns and misleading pricing since the 2023 guidelines.

## 15. DMCA / Copyright (USA and India)

- Applies to any app hosting user content, images, music, video or text, and to any app using copyrighted material.
- Requires a takedown process for copyright complaints, a repeat-infringer policy, and no use of copyrighted material without permission or a valid fair-use basis.
- Penalties: DMCA statutory damages of $750 to $30,000 per work, up to $150,000 per work for willful infringement, and loss of safe harbour for ignoring takedown notices; India's Copyright Act provides civil and criminal remedies.
- Check the app for a DMCA takedown contact, a repeat-infringer policy, and whether AI-generated content copies copyrighted material.
- Real case: platforms that ignore takedown notices lose safe harbour and become liable for user uploads.

## 16. DSA / DMA (European Union)

- Applies to online platforms and marketplaces serving EU users, with the heaviest duties on very large platforms.
- Requires a notice-and-action mechanism for illegal content, transparency reporting, risk assessments, and for gatekeepers under the DMA, fair competition duties such as no self-preferencing and data portability.
- Maximum penalties: DSA up to 6 percent of global turnover, DMA up to 10 percent, and 20 percent for repeat DMA breaches.
- Check the app for a content reporting mechanism, a transparency page, and whether it is a marketplace or platform with user content.
- Real case: the European Commission has opened DSA investigations into major platforms since 2023, and DMA fines began in 2025.

## Priority order

- Fix first the laws that apply today and carry per-violation penalties, meaning DPDP age consent, GDPR cookie consent, CAN-SPAM unsubscribe, and TCPA SMS consent, because one campaign can mean thousands of violations.
- Fix next the laws that block launch, meaning children's consent, accessibility, and the EU AI Act transparency duties.
- Fix last the laws that need a process, meaning breach notification plans, takedown processes, and record-keeping.

## Report the check

- List every law that applies to the app, with the reason it applies.
- List every gap with the exact evidence, meaning the screen, the missing element, and the law it breaks.
- List the fix for each gap in priority order, with the exact change to make.
- End with a verdict, meaning Ready, Needs Work, or Do Not Launch, and the laws that decided it.
- Pair this skill with the `audit-vibe-software` skill for the full publish gate and the `security-compliance-standards` skill for the security standards behind these laws, because legal risk and security compliance are two halves of the same launch decision.

## Per-law compliance checklist

- Use this checklist per law, because a law is only compliant when every box is ticked, and record the evidence for each box.
- DPDP Act 2023: [ ] consent notice shown before collection, [ ] consent is specific and withdrawable, [ ] age question at sign-up, [ ] parental consent flow for under-18 users, [ ] no tracking or targeted ads at children, [ ] breach notification plan with Board and user steps, [ ] erasure flow works, [ ] grievance channel answers within the promised time.
- GDPR: [ ] lawful basis named per processing activity, [ ] cookie banner blocks trackers until consent, [ ] privacy policy names the lawful basis, [ ] access, erasure and portability flows work, [ ] breach notification plan with a 72-hour clock, [ ] DPIA done for high-risk processing, [ ] fonts and third-party scripts self-hosted or consent-gated.
- CCPA / CPRA: [ ] "Do Not Sell or Share My Personal Information" link in the footer, [ ] notice at collection, [ ] know, delete and correct flows work, [ ] opt-out honored within 45 days, [ ] privacy policy lists California rights.
- CIPA: [ ] no session replay tool loads without consent, [ ] no Meta Pixel or third-party tracker loads before consent, [ ] consent record kept per user, [ ] privacy policy names every third-party tracker.
- CAN-SPAM: [ ] unsubscribe link in every marketing email, [ ] physical postal address in the footer, [ ] opt-out honored within 10 business days, [ ] opt-out stays live for at least 30 days, [ ] subject lines not misleading, [ ] suppression list checked before every send.
- IT Act 2000 + IT Rules 2021: [ ] grievance officer published with name and contact, [ ] grievances acknowledged within 24 hours, [ ] grievances resolved within 15 days, [ ] takedown process exists, [ ] takedown within 36 hours of a court or government order, [ ] privacy policy published.
- COPPA: [ ] age gate before any data collection, [ ] parental consent flow for under-13 users, [ ] no data collected from under-13 users without consent, [ ] parental review and delete rights work.
- EU AI Act: [ ] AI disclosure on every AI chat and generated output, [ ] AI-generated images and text marked as AI, [ ] record of what the AI does and what data it uses, [ ] no prohibited practice such as social scoring or manipulative AI, [ ] human oversight for high-risk AI.
- UK Online Safety Act: [ ] illegal-harm risk assessment done, [ ] age check for under-18 users, [ ] report button on user content, [ ] moderation process with a complaints path, [ ] terms name the prohibited content.
- LGPD / PIPEDA / POPIA / PDPA: [ ] consent or lawful basis named, [ ] notice given, [ ] access and deletion flows work, [ ] breach notification plan exists, [ ] local representative named where required.
- TCPA: [ ] prior express consent recorded for every phone number texted, [ ] opt-out keyword in every SMS, [ ] opt-outs honored immediately, [ ] suppression list checked before every send.
- BIPA: [ ] written consent before any biometric collection, [ ] retention schedule published, [ ] biometric data destroyed when the purpose ends, [ ] no biometric feature ships without the consent flow.
- Accessibility (ADA / EAA): [ ] keyboard-only navigation works on signup and checkout, [ ] contrast ratio at least 4.5:1 for normal text, [ ] alt text on every image, [ ] labels on every form field, [ ] zero critical violations on an automated accessibility scan.
- E-Commerce Rules + Dark Patterns: [ ] total price shown before checkout, [ ] no hidden charges between cart and payment, [ ] no pre-ticked boxes, [ ] no confirm-shaming buttons, [ ] seller details shown, [ ] grievance officer published.
- DMCA / Copyright: [ ] DMCA takedown contact published, [ ] repeat-infringer policy written, [ ] takedown notices answered within the policy time, [ ] no copyrighted material used without permission or fair use.
- DSA / DMA: [ ] notice-and-action mechanism for illegal content, [ ] transparency page published, [ ] content reporting works, [ ] no self-preferencing when acting as a gatekeeper marketplace.

## Privacy policy outline (copy and fill in)

- Use this outline for the app's privacy policy, because a policy that misses a section is a gap, and fill every bracket with the app's real facts.
- 1. Who we are: the app name, the company or owner name, the contact email, and the country the app operates from.
- 2. What data we collect: account data (name, email), usage data (pages visited, actions taken), payment data (processed by [Stripe / Razorpay], card numbers never stored by us), and device data (browser, IP address, approximate location).
- 3. Why we collect it: to run the service, to authenticate users, to process payments, to send service emails, and to improve the product, with the lawful basis named for each purpose.
- 4. What we share: the named processors (hosting, database, payments, email, analytics), what each one receives, and a statement that data is never sold.
- 5. Cookies and trackers: the named cookies and third-party trackers, what each one does, and how the user controls them through the cookie banner.
- 6. How long we keep data: account data until deletion is requested, usage logs for 90 days, payment records for 7 years for tax, and backups for 30 days after deletion.
- 7. Your rights: access, correction, erasure, portability, withdrawing consent, and how to ask, meaning the email address and the 30-day response promise.
- 8. Children's data: the minimum age, the parental consent flow for under-18 users, and the statement that no tracking or targeted ads are directed at children.
- 9. Breach notification: how users are told about a breach and within what time, meaning 72 hours under GDPR and as required under DPDP.
- 10. Changes: how the policy changes are announced, meaning an email to users and a notice on the site 30 days before a material change.
- 11. Contact: the grievance officer name, email and response time, and the data protection officer contact where one exists.
- Keep the policy under 2,000 words, because a policy nobody reads protects nobody, and link it in the footer of every page and on the signup screen.

## Cookie banner text (copy and use)

- Use this banner text, because a banner that hides what it does is a dark pattern, and wire it so trackers load only after consent.
- Banner headline: "We use cookies to run this site and, with your permission, to measure how it is used."
- Banner body: "Necessary cookies keep you signed in and keep the site secure. Analytics cookies help us see which pages people use. We never sell your data. Choose what you allow, and change it anytime from the footer."
- Buttons: "Accept all", "Reject all", and "Customize", where Customize opens toggles for Necessary (always on, cannot be turned off), Analytics (off by default), and Marketing (off by default).
- Consent record: store the choice with a timestamp, the banner version, and the toggles chosen, because a consent record is the evidence that consent happened.
- Re-show the banner when the banner version changes, and never load a tracker before the user clicks Accept, because a tracker that loads before consent is the GDPR violation in the Google Fonts case.
- Footer link: "Cookie settings" on every page, opening the same banner, so the user can change the choice at any time.

## Available connectors

- Use the GitHub connector for repo reads and the Vercel connector for deployments when the app lives on GitHub or Vercel.
