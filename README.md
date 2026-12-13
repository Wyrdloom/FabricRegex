# Fabric Regex

Fabric Regex is Fabric's own regular expression engine, with no outside crates: a backtracking matcher over chars that reads two dialects. `Regex::new` reads .NET's (Proxy Terminal's `-match`, `-replace`, `-split` and Select-String), `Regex::oniguruma` reads Oniguruma's (what Sublime Text syntaxes are written in, for Fabric Highlighter). It has lookahead and lookbehind of any length, possessive, lazy and atomic quantifiers, backreferences, `\G`, `\K`, `\R`, `\g<name>` subexpression calls, POSIX and Unicode classes, nested class union and intersection (Oniguruma) and subtraction (.NET), inline options, and .NET's replacement syntax. A step budget stops a pattern that would backtrack without end, and a search skips the places no match can start at. Positions are byte offsets into the text.

Fabric Regex's docs live in [Task Proxy](https://www.taskproxy.com), as pages in this repository's `.taskproxy/` folder:
[Fabric Regex](.taskproxy/pages/6b836275-f97b-46a2-bf06-85c1219b5401.md) and
[Publish](.taskproxy/pages/be855854-27a2-488b-ade9-e6ce6c1afee5.md) (it goes to crates.io; `PowerShell/Publish.ps1` runs before each commit).

Licensed under the MIT license or the Apache License 2.0, at your option.
