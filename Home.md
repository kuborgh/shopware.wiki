This fork has the following proposed PRs already applied:

* ~[5.2-snippetCommand](https://github.com/kuborgh/shopware/tree/5.2-snippetCommand)~ merged
* ~[ComboBoxSuggestFix](https://github.com/kuborgh/shopware/tree/ComboBoxSuggestFix)~ refactored and merged
* [Combobox-ResetFix](https://github.com/kuborgh/shopware/tree/Combobox-ResetFix)
* ~[Commit 49d0322](https://github.com/kuborgh/shopware/commit/49d0322e9155a26335a122e564d549fa88b05d9f)  (symfony/dependency-injection "2.8.6" => "2.8.8")~
* [EmptyDateFix](https://github.com/kuborgh/shopware/tree/EmptyDateFix)

To update everything to the latest 5.2 do the following
```bash
git fetch upstream --tags
git checkout upstream/v5.2.21
git merge origin/ComboBoxSuggestFix
git merge origin/EmptyDateFix
git push origin HEAD:refs/heads/v5.2.21kb
```