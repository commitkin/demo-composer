# Composer’s package pool and lockrot

This independent [Commitkin](https://www.commitkin.com) demo supplies the library change from [Composer #13100](https://github.com/composer/composer/pull/13100) to an [existing lockrot solver test](https://github.com/commitkin/demo-lockrot-composer). Neither project sponsors the replay.

The package directory contains the unmodified GitHub distribution trees at [dfda78af1ece](https://github.com/composer/composer/tree/dfda78af1ece6a86d32e728d70697f1e3ae2fedf) on main and [8d71acb56192](https://github.com/composer/composer/tree/8d71acb56192556908a3bce3409aa5ca9a66b6b7) on the comparison branch. The second revision landed October 1, 2026. It replaced separate maps of package versions removed by each policy with one map of reasons. The MIT license remains in the package.

Only the installed composer/composer library varies. The Composer CLI that packages and installs both snapshots stays at 2.11.3. Both builds report 2.11.999-dev+source and use the consumer lock’s 2.10.3 label. They are development snapshots. [lockrot #151](https://github.com/somework/lockrot/pull/151) explains the downstream impact and fix.
