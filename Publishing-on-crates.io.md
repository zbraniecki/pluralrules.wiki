`pluralrules` is available on crates.io as [cldr_pluralrules_parser](https://crates.io/crates/cldr_pluralrules_parser).

### Setup

To publish new versions, first follow the [setup instructions](http://doc.crates.io/crates-io.html).

### Publishing new versions

 1. Update version number in `Cargo.toml`
 2. Finalize `CHANGELOG.md` and move it to a new section under the new release version.
 3. Commit:

        $ git commit -m "$CRATE_NAME X.Y.X"

 4. On GitHub releases click `Draft a new release` and paste the `CHANGELOG.md` section 

 5. Publish:

        $ cargo publish