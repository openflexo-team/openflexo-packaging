# openflexo-packaging — Fixed defects

Defects of openflexo-packaging that are fixed: entries moved from `KNOWN_DEFECTS.md` once their status is `DONE`, with what was
verified, the cause and the fix. Identifiers `PKG-D-<n>`, never reused.

---

## Publication of the installers

### PKG-D-1 — Every published `SHA256SUMS` lists itself, so its check always fails  ·  `DONE`

**GitHub:** [openflexo-team/openflexo-packaging#3](https://github.com/openflexo-team/openflexo-packaging/issues/3)

**Symptom.** Each `SHA256SUMS` written by `tools/publish-installers.sh` next to the installers on downloads.openflexo.org ends with a
line for `SHA256SUMS` itself, whose hash is that of the file while it was being written. `sha256sum -c SHA256SUMS` therefore always
reports one failure, even when every installer is intact. Seen on 2026-12-07 in
`PamelaEditor/2.0-SNAPSHOT/2026-12-07/{Linux,Mac,Windows}`; every publication of the script (openflexo, Formose, PamelaEditor) has it.

**Cause.** `( cd dir && { sha256sum -- * ... ; } > SHA256SUMS )`: the redirection of the group creates `SHA256SUMS` in the directory
before the commands inside it run, so `*` already includes it.

**Fix (2026-12-07).** The list is written outside the directory (`$stage/<os>.sha256`), then moved in as `SHA256SUMS`. Verified on
staged test artifacts (`--from-dir`, `--dry-run`): each list holds only the installers and `shasum -a 256 -c` answers OK for all.
The job runs the pushed script: publications made before the push keep the extra line (ignore the `SHA256SUMS: FAILED` line of
`sha256sum -c` there).
