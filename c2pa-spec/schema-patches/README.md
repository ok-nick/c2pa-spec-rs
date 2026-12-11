# Schema patches

Each `schema-patches/<version>/foo.cddl.patch` is a unified diff against
`schemas/<version>/cddl/foo.cddl`. `c2pa-spec-codegen` applies it when it
merges that version's CDDL.

To write one, edit a copy of the upstream file and diff it:

```sh
cp schemas/2.4/cddl/foo.cddl /tmp/foo.cddl   # then fix /tmp/foo.cddl
diff -u --label a/foo.cddl --label b/foo.cddl \
  schemas/2.4/cddl/foo.cddl /tmp/foo.cddl > schema-patches/2.4/foo.cddl.patch
```

Patches only fix CDDL that is invalid or contradicts the rest of the same
spec version. Every patch should also be reported upstream, and deleted once
the published schemas are fixed. The nightly refresh lists patches whose
upstream file now parses on its own.
