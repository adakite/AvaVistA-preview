# Publication readiness checklist

## Distribution assets

- [x] Confirm public repository and private development repository visibility.
- [x] Confirm frozen scientific tag resolves to `67deb78bf9cbce2c70c8d1f03f15632c0f27cdc1`.
- [x] Confirm packaging run `48072330388` completed successfully at `2aeb8dd98f50dbe50442fa5b3b2a36f765f19eb2`.
- [x] Verify remote artifact names, declared architectures, file formats, sizes and checksums.
- [x] Verify Intel DMG image integrity and inspect its Studio application bundle.
- [x] Verify local ARM64 DMG integrity, ad hoc signature and local graphical validation.
- [ ] Confirm the local ARM64 build's exact build features and release-specific third-party notice.
- [ ] Resolve the absolute local build path embedded in the ARM64 executable before publication.
- [ ] Complete Linux AppImage runtime redistribution and license review.
- [ ] Confirm platform-specific third-party notices are complete and apply to the final packages.
- [ ] Confirm the final uploaded asset set and hashes against the release manifest.

## Public documentation and media

- [x] Review solver capability claims against frozen user-facing Help and capability evidence.
- [x] Redact personal source paths and strip metadata from the approved genuine SHALTOP screenshots.
- [ ] Resolve the already-public legacy screenshots that visibly contain local filesystem paths; they are not reused in the new gallery, but remain in the current public tree/history.
- [x] State preview status, binary-only distribution, signing state and tested-vs-built distinctions.
- [ ] Review all public links again after publishing the documentation branch.
- [ ] Obtain cleared current-baseline screenshots for Research maps, offline Help and generated reports; MATTER and HySEA images currently show earlier UI builds.
- [ ] Confirm no scientific datasets or confidential research results are included.

## Final publication gate

- [ ] Review the final documentation branch diff and allowlist.
- [ ] Review current and historical public releases before making any removal decision.
- [ ] Obtain explicit approval before publishing the draft prerelease, merging the documentation branch or deleting any old release/assets.

The draft is not a public download. No institutional or legal redistribution clearance is asserted.
