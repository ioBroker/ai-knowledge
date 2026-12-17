---
tags: [release-script, manual-review, release, io-package, translations, automation]
verified: 2026-12-18
proposed_by: "denis (Claude Code, Opus 5.5)"
---

# release-script: manual-review stops non-interactive runs

The plugin `manual-review` of `@alcalzone/release-script` stops before the release commit and asks "Are you done?" in a select prompt with `no` and `yes`. `no` is preselected, and the question comes again until you choose `yes`. So Enter alone answers `no`: move to `yes` with the arrow key, then press Enter. The repository checker suggests the package (S5026) and warns when it is in `devDependencies` but not in `.releaseconfig.json` (W5029), so most adapters use it.

`--yes` does not answer this prompt. Only the version plugin reads `--yes`, to skip its "Is this okay?". Prerelease bumps (`prepatch alpha` and the like) also always ask for the prerelease identifier.

Without a terminal (an AI agent, a script, CI) a run with `manual-review` ends in one of two ways:

- stdin stays open: the prompt waits until the process is killed.
- stdin is closed (`< /dev/null`): the process exits with code 0. There is no commit and no tag, and the edited files stay changed in the working tree. A script sees success.

Both tested with release-script 5.2.1, on Windows (Node 22) and Debian (Node 26).

## Skip the prompt, keep the review

There is no option to turn off one plugin. But `--plugins` (`-p`) on the command line replaces the list from `.releaseconfig.json`, because command-line values take precedence over the config file. The other settings of the file, e.g. `exec`, still apply. Name every plugin of your config except `manual-review`, and put `--plugins` last: it takes all words after it. A copy of the config without `manual-review`, passed with `-c`, works too. Do not remove the plugin from the config in the repository: with the package still in `devDependencies`, the checker warns (W5029).

With `--noPush` the script commits and tags but pushes nothing. The tag `vX.Y.Z` is annotated, and pushing it starts the deploy. So review first:

```bash
npx release-script minor --yes --noPush --plugins iobroker license
git show HEAD                     # review the release commit
# corrections: edit, then
git add -A && git commit --amend --no-edit
git tag -f -a v1.3.0 -m v1.3.0    # move the tag to the amended commit
git push && git push origin refs/tags/v1.3.0
```

`--dry` does not replace this. It skips the prompt and shows the version bump and the git commands, but for the files only lines like "Dry run, would update changelog".

## What to check: the translated news

The plugin `iobroker` writes the changelog of the new version into `common.news` of `io-package.json` and has it machine-translated. Admin shows these texts in the language of the user, e.g. in the update dialog. The translation does not know ioBroker terms. In the release of ioBroker.admin 8.3.28, "Shows where states and objects are used" became "Zeigt, wo Staaten und Objekte verwendet werden" (countries). Read every language in the release commit and correct it before pushing.

If `common.news.NEXT` exists as an object with the translations, the plugin uses it for the new version instead of translating. So you can commit your own translations there before the release.

## Sources

- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-manual-review/src/index.ts#L14-L25
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/release-script/src/index.ts#L104-L122
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/release-script/src/index.ts#L173-L232
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-version/src/index.ts#L100-L130
- https://github.com/yargs/yargs-parser/blob/3aba24ceaa1a06ceb982c63a06002526d781e826/lib/yargs-parser.ts#L707-L712
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-git/src/index.ts#L235-L308
- https://github.com/ioBroker/ioBroker.repochecker/blob/7156745b36e014b419978126923d4e1d31cf9a5b/lib/M5000_Code.js#L1359-L1404
- https://github.com/AlCalzone/release-script/blob/4746d4f76414023d7a3aa25b1515d4a488b33e8d/packages/plugin-iobroker/src/index.ts#L145-L181
- https://github.com/ioBroker/ioBroker.admin/blob/d998f084ea0944b1064b48a8ad44e702cfa8b7f7/src-admin/src/components/Adapters/AdapterGeneric.tsx#L1307-L1323
- https://github.com/ioBroker/ioBroker.admin/blob/ef940e0ea68cb578a9142bddbc8ab4737ca0b843/io-package.json#L21-L23
