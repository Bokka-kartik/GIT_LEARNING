# Evidence-based pull request reviews

## Why is a comment on a pull request different from a review?

A general PR comment is a conversation message. A formal GitHub review groups findings and can attach them to specific lines in a diff. I want the reviewer to inspect the actual changes, not infer defects from the PR description. A finding should include the affected file, the consequence and a concrete correction.

The workflow is: review the diff at a pinned head, prepare the review, get the owner's approval, submit a COMMENT review under the authenticated GitHub identity, and read back the resulting review and discussion threads. It does not request automatic approval or merge. Keep personal publishing helpers local; the reusable reviewer can remain read-only. See GitHub's [pull request review API](https://docs.github.com/en/rest/pulls/reviews) and [review comment API](https://docs.github.com/en/rest/pulls/comments).

## What's the difference between publishing a review and proving it was published?

During a disposable test on December 31, 2026, a small fixture documented that zero must be preserved, but its defaulting expression used `count || 1`. The reviewer identified that defect, and a formal review containing one inline finding was published after a human approved the exact preview.

The REST response did not supply the current line, original line or side. Instead of blindly trying again, I checked the actual review and its thread through GitHub GraphQL. The original and current anchor, side, review identity and reviewed commit matched. The write had succeeded, even though the publisher's first receipt check could not verify it.

That example taught me to distinguish an API response from a verified outcome. A timeout or incomplete receipt is not evidence that a POST failed. Reserve the intended operation before sending it, reject stale heads and duplicate reviews, and reconcile uncertainty with read-only checks. A review head identifies the revision being reviewed; it is not an atomic guarantee that nobody pushed a newer head during the request.

### Why did authentication work in one terminal and fail in another?

A desktop GitHub CLI session could read the target, but a remote SSH shell returned HTTP 401. The login in one execution context did not establish authentication in the other. Before asking for a long JSON payload or starting a timed approval, I should validate the authenticated identity and target repository readability in that same shell. No credentials belong in a script, prompt or log.

The later publisher upgrade passed 29 mocked tests, including multiple inline findings, stale and duplicate requests, missing REST anchors and strict GraphQL corroboration. It also added a contract for chat-based approval. A digest and nonce bind the approved content to a preview, but are not proof of who approved it. The trusted host must authenticate and consume the real owner's response. At that checkpoint the actual chat transport had not yet been verified; the interactive path was still the default.

## How do I know a review finding has really been addressed?

A new push does not automatically fix review findings. Re-evaluate each open thread against the new head, original observation, actual changes and regression evidence.

In the same fixture, the zero assertion initially failed because the function returned 1. Changing the fallback to `count ?? 1` preserved zero while still defaulting an omitted count; the new assertions for zero and omission and the existing positive-count assertion passed. The fix was committed and pushed on the same test branch. Both hosted CI jobs passed on the verified head. When CI checks out a synthetic merge commit, its tree and parent relationship must be checked before treating its results as evidence for the proposed code.

GitHub then marked the old discussion outdated because its line changed. Outdated means the original anchor is no longer a current diff line; it does not mean the bug is fixed. The follow-up helper initially (correctly) refused to resolve it. The upgraded helper permits an explicitly opted-in, evidence-backed case: it proves the original immutable anchor, reviewed commit, descendant head, unique replacement and named successful regression. Unsupported, ambiguous or unrelated findings remain open. There are separate digest-bound approvals for posting a specific reply and resolving that original thread after the reply is verified.

**Earlier checkpoint:** 222 mocked follow-up tests passed, and one live preview identified an eligible reply for this exact zero-default fix. The reply still requires approval; resolution and the full live end-to-end workflow remain pending. This is not a claim that arbitrary outdated discussions can be resolved automatically. No test PR was merged.

The next live trial tested the reply and resolution readbacks separately. Keep the test disposable and do not expose private repository details or local credentials.

## What should happen after a draft PR is opened?

I want a separate review pass over the actual proposed diff rather than assuming the implementation agent's self-check is independent. A draft PR is a useful handoff point: capture its repository, PR number and current head, then ask a reviewer to evaluate it. The reviewer prepares formal findings with file-and-line evidence. A publisher handles the write separately.

A proposed flow is draft created -> independent review -> exact preview -> owner decision -> one formal review. A reviewer can group several inline findings in a single formal COMMENT submission, so one explicit approval can bind the whole preview, not grant permission to send arbitrary comments. Approval must remain limited to the specific repository, revision and exact content digest; any head or content change invalidates the preview.

The publishing helper has been exercised on a real disposable PR, including submission through a trusted chat approval relay without requiring another SSH approval step. The fully automatic trigger on every future draft PR remains a design, not a verified integration. I still need to test event delivery, duplicate dispatch prevention and changes to the head while work is in progress.

## Is an authenticated GitHub account the same as owner consent?

No. GitHub authentication establishes which account can make a request; it does not say whether this specific write was authorized. An approval UI must authenticate the decision maker and send the decision through a trusted boundary. A payload digest identifies the preview and an expiring one-time ticket limits reuse, but neither alone proves a human consented. A separate execution permission may also be necessary.

The real test published exactly one formal review and one inline comment through an explicit owner decision in chat. An independent readback confirmed the identity, target, comment and line without a duplicate. The strict automatic receipt check was still incomplete: one GraphQL response represented a single-line anchor with a start line equal to its end line, while the helper expected a null start line. A structurally different receipt is not proof the write failed. Preserve the attempt reservation, inspect the authoritative readback and never retry a possibly successful write blindly. Test equivalent single-line representations without weakening provenance checks.

The follow-up write had a related issue: a paginated timeline reported a different total count from the number of visible entries. The helper failed closed rather than treating this as proof of complete history. This is a reminder that a count mismatch and an incomplete receipt can be legitimate API edge cases without proving that the intended operation is absent.

## When is it safe to resolve a thread?

A fix and passing checks are evidence, not unconditional permission to resolve. First compare the original finding against the actual corrected diff and verify the current head. For outdated threads, prove the original anchor and replacement before deciding whether the finding is addressed. Then post a narrowly scoped evidence reply, read it back and verify the intended thread before resolving. An already-resolved discussion needs no duplicate write.

In the live trial, the corrected zero/default behavior and both platform CI jobs were independently verified. The fixed finding was then replied to and resolved, and the other review discussion was already resolved. The original test fixture was intentionally disposable: close the test PR without merging it into the default branch and remove only its verified test branch when no other open PR depends on it. The live reply and resolution prove the direct GitHub operations, not that the follow-up helper automatically passed its own strict receipt checks. Test that path separately before making it automatic.

## What must be true before a local helper is published?

A privacy review must cover source, documentation and tests, not just obvious credential files. Scan for secret patterns, local paths, personal handles, real private targets, pinned IDs or hashes, URLs, approval material and runtime state. Report categories and counts with values redacted; do not reproduce the private information in the audit.

A scoped audit inspected seven local helper files. No recognizable credentials were detected, but one helper contained a real private target, a pinned revision and test fixtures derived from that target. All seven files were ignored locally, and none appeared in the tracked or staged set or in the inspected history at those exact paths. This is not proof that the broader repository or renamed files never contained such data. Ignoring a file is a useful boundary, but not a substitute for inspecting the exact staged publication diff.

The release decision was GO for the inspected publisher source and NO-GO for the follow-up source until its private defaults and fixtures are removed. Replace real target data with explicitly supplied trusted runtime inputs, use wholly synthetic fixtures and keep local state and approval tickets excluded. Preserve the authorization gates through the change. The follow-up helper was subsequently updated to require an explicit, trusted target scope (repository identity, repository node identity, base ref and base revision), rejecting missing or invalid input before network access. All 252 offline tests passed. A reassessment of seven files (3,249 lines) found no recognizable secrets or the original private revision literal; all remain ignored locally. This is a stronger result for those inspected files, not yet an exact staged-diff release audit. Public release remains pending. If a real secret were found in published content, masking it would not be enough: revoke or rotate it and assess its history exposure.

My next experiment: exercise the automatic draft-to-review handoff on a harmless test PR, verify receipt variants and follow-up readback, then re-run the privacy checks on the intended publishable files before staging or release.
