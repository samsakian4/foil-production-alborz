# foil-production-alborz
Database: Supabase project `foil-production` (`iejlvamdxbapveeiihoi`), shared with the repo `samsakian4/rolling-report`.

- Tables and functions prefixed `rr_` belong to `rolling-report`. Never alter, truncate, drop or seed them from here.
- `auth.users` is shared: do not delete users or add triggers on it.
- Access to this app's tables needs a signed-in user listed in `foil_members` (or a rolling-report manager; rolling-report operators have no access). Never add `anon` policies.
- Members may only read and insert. `change_history` is written by triggers only.
