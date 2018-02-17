Iron Tank's versioning scheme maintains the following convention: mcversion-major.minor.patch. Major mod releases are released infrequently (roughly following major releases of BuildCraft), and are not generally suited for untested upgrade in your world. Minor and patch releases may be released as often as every week. Minor releases add features to the mod, where patch releases should be limited to bug fixes.

# What You Should Install Where

As a rule of thumb

 - **Alpha versions** should only be installed on **dev boxes** and **integration environments**.
 - **Beta versions** should be installed in **dedicated test environments**. In an emergency, a release candidate can be installed into the production environment if it addresses a major issue, but in this case the production release should be hot on the tails of any hotfix.
 - **Releases** can be installed anywhere - and they are the only kind of build that should be installed into a **live environment**.

# Automatic Versioning

Iron Tanks makes use of [conventional changelogs](https://github.com/angular/angular.js/blob/master/DEVELOPERS.md#-git-commit-guidelines) and automatic versioning though an npm tool called [standard-version](/conventional-changelog/standard-version)