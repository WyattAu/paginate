# PATTERN_ADOPTION: api-paginate

Relationship to the WyattAu pattern canon. Statuses follow the closed
vocabulary: adopted, partial, planned, refused, n/a. Evidence paths are
relative to this repo.

| Pattern | Status | Evidence |
|---|---|---|
| P7 | partial | src/cursor.rs:5-10 (opaque cursor vehicle; the caller owns keyset semantics), src/cursor.rs:37-44 (next-cursor response envelope). The crate carries cursor state but pins no snapshot: no consistency mechanism exists in-crate, and the offset path src/params.rs:35-37 stays skip/dupe-prone under concurrent writes |
| T1 | partial | src/params.rs:17-22 (constructor clamps values into the valid range), src/params.rs:8-11 (fields are private, so downstream code re-checks nothing). Clamping coerces rather than rejects, so this is invariant normalization, not the full parse-don't-validate form |
