# DFP Blueprint — releases

The update feed for [DFP Blueprint](https://github.com/danefros), and the
builds it points at. **No source lives here.**

- `appcast.xml` — the Sparkle feed. Every installed copy of Blueprint reads
  this file to find out whether there is a newer build.
- Releases — the notarised `.zip` for each build, attached to a tag of the
  form `v<version>-b<build>`.

The feed is public because Sparkle fetches it with no credentials. It is
written by `publish-update.sh` in the Blueprint repo; nothing here is edited by
hand, and an appcast edited by hand has to be re-signed before it is any use.

Every update is signed twice over: an EdDSA signature over the archive, and
Apple's own notarisation and Developer ID signature. Blueprint refuses an
update that fails either.

Blueprint is internal software for DF Productions. If you have arrived here
without a copy of it, there is nothing to download that will do anything.
