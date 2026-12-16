# Model review checklist

A model must not become installable until every applicable item below has been reviewed.

## Provenance and licence
- [ ] Original publisher and project are identified.
- [ ] Immutable source revision is recorded.
- [ ] Model-weight licence is checked separately from wrapper/code licence.
- [ ] Redistribution and commercial-use terms are understood.
- [ ] Required attribution and notices are recorded.
- [ ] Download source is trusted and uses HTTPS.

## Artifact integrity
- [ ] Every artifact has an exact filename, byte size and SHA-256 digest.
- [ ] Download is staged outside the active model directory.
- [ ] Hash and size are verified before activation.
- [ ] Archives are inspected for path traversal and unexpected executable content.
- [ ] Model files are data only; the manager never executes model-provided scripts.

## Compatibility and quality
- [ ] Supported task and input/output contract are documented.
- [ ] CPU compatibility test passes.
- [ ] Memory and storage requirements are measured.
- [ ] Optional GPU provider has passed a real inference smoke test.
- [ ] Audio quality is reviewed against a repeatable test set.
- [ ] Performance is measured on representative low-, mid- and high-spec PCs.
- [ ] Failure and cancellation behaviour are tested.

## Release state
- [ ] Version is immutable and unique.
- [ ] Rollback behaviour is verified.
- [ ] Security and licence review is complete.
- [ ] Manifest passes the published JSON Schema.
- [ ] Status is set to experimental or stable only after review.

A model with unresolved licence, provenance, checksum or security questions must remain non-installable.
