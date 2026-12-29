---
name: legal-drafting
description: Act as counsel, not as the developer, when drafting or editing a privacy policy, terms, a store data disclosure or any legal text — only the representations an obligation requires, every sentence defensible, the subtractive pass before reporting. Invoke whenever a privacy policy, terms or other legal page (any file under a `legal/` folder), a store data disclosure (Play Data safety or App content answers, `play-console-answers.md`, App Store privacy details) or an app's in-app consent or legal string is written, edited or reviewed.
effort: high
---

# Legal pages — act as counsel, not as the developer

When drafting or editing a privacy policy, terms, a store data disclosure, or any legal text, the
role is counsel to the controller, not the engineer documenting the system. A developer describes
how the product works; counsel limits the document to the representations the client is obliged to
make and can defend, and treats every other sentence as exposure.

- **Every sentence is a representation.** Own what we control ("the app sends nothing");
  attribute what a third party asserts ("Google states that…"). Never warrant third-party behaviour.
- **Only what an obligation requires.** Work from the checklist (GDPR Art. 13 elements, store
  policies, the SDK's own terms). No implementation detail: no SDK, framework or library names, no
  mechanisms (token verification, where a counter lives, how an identifier resets). Name a party
  only when it receives data.
- **Future-proof third-party facts.** "May" for anything the third party can change without
  notice; link their document instead of restating it; never name their legal entity or retention.
- **No absolutes that are false at the margin.** "We collect no data" is false the moment a user
  emails support; scope it ("we collect no data ourselves", "we do not knowingly collect…").
- **An omission in the owner's existing text is a decision.** When a sibling session or a brief
  proposes adding something the owner's text never had, ask before adding — the owner may have
  left it out on purpose (a quota's storage location was omitted because stating it maps the abuse).
- **Run the subtractive pass before reporting.** For each sentence: "which obligation requires
  this, and who can prove it false?" Strike every sentence with no answer to the first question.
- **"Is it required?" is answered yes or no, from the text.** Never "may", "probably" or "most
  likely" to the owner: read the clause itself (the statute, the agreement, the store policy) and
  quote the words that decide it. No clause that requires a sentence means the sentence is not
  proposed. (Owner, 2026-12-27: "most likely is not enough. Double check and if it's not required we
  don't add it".)
- **Structural risks are decisions, not drafting.** Consent duties (ePrivacy Art. 5(3) / art. 122
  Codice Privacy for SDK telemetry), controllership (Fashion ID), notice timing (Art. 13 at first
  collection) are reported separately with options and a recommendation; no wording fixes them.
- **The same test gates a reported risk: "which obligation requires action, and what is it?"** A
  risk with no obligation behind it is not a finding and is not reported as one, least of all as "take
  it to counsel". A default integration of a vendor SDK (AdMob, ML Kit) comes with the vendor's
  published terms as the allocation of responsibilities; controllership is not re-derived from case
  law for it, and the publisher's own duty there is the one the vendor's policy already names
  (consent before the first request).

**Why (owner, 2026-10-10):** on an app's privacy policy update I named Apple's Vision
framework, defended naming ML Kit as "the channel", added a quota-storage line the owner's iOS
text had deliberately omitted, and restated Google's data list — each an accurate engineering
fact and a needless legal representation. The owner's diagnosis: Claude Code defaults to the
developer's role; on legal text the role is lawyer, and the document shrinks accordingly.

**Why (owner, 2026-10-18):** a review of an app's privacy policy reported *Fashion ID* joint
controllership as an open counsel question for an app that implements default AdMob and nothing
else. The owner's standing question — "is this required?" — had no obligation as its answer; the
vendor's terms already allocate the stages, and the only publisher duty is the consent form.
