# Frame-Renamer

Frame Renamer is a Figma plugin built around a three-field workflow—prefix, base layer, and suffix. Each field can point to another layer or contain literal text, and every reference honors `{+…}` insertions and `{‑…}` exclusions so you can compose node names while splicing in or stripping out pieces on the fly.

## How to Use

1. Fill Prefix / Layer / Suffix: Enter any combination of prefix, base layer, and suffix lookups. Each field can reference another layer (text content or descendant node names) or literal text, and none of them ship with a default value—"Headline" is only used if you type it. Tokens such as `{+…}` and `{‑…}` work in every field, letting you insert extra strings or strip matched fragments. Wrap patterns in slashes—`/pattern/flags`—to run regex lookups; without slashes the value is matched literally. When inverse mode is enabled, the composed result is written back into the matched text node instead of the node name.
2. Select Nodes: Manually select the nodes you want to rename. If nothing is selected, the plugin targets every supported node on the current page.
3. Choose Node Type: Use the dropdown to restrict renaming to a specific node type, or leave it on "All" to rename every supported type.
4. Toggle & Rename: Use the "Only selected nodes" checkbox to choose between renaming every eligible node or just your selection. Enable "Inverse mode" to mirror node names into the referenced text node (with optional prefix and suffix) instead of renaming the node itself. Click "Rename" to run the scan; the button displays a spinner and progress text while nodes are processed.
5. Review: After the renaming process is complete, review the nodes to ensure they meet your requirements.

## Core Features

- Multi-layer Composition: Combine prefix, base layer, and suffix references to build node names from multiple sources in a single pass.
- Token-aware Editing: Use `{+…}` insertions and `{‑…}` exclusions in any field to fine-tune how text is inserted or removed.
- Selective Renaming: Choose to rename either all nodes on the current page or only those you've selected.
- Node Type Filtering: Limit the operation to a single node type or apply it to all supported types.
- Batch Renaming: Rename multiple nodes at once using content pulled from referenced layers.
- Inverse Mode: Optionally write each node's current name into the referenced text node (alongside prefix and suffix edits) instead of renaming the node.

## Key Benefits

- Efficiency: Save time and effort by composing node names from layered references and running batch updates.
- Flexibility: Tailor the workflow with token-driven insert/strip operations, selective targeting, and inverse mode.
- Clarity: Maintain a cleaner, more organized project by keeping node names in sync with underlying text content.
- User-Friendly: The plugin features an intuitive interface with straightforward options, making it accessible for users of all skill levels.

### Regex quick reference

| Token | Meaning | Example |
| --- | --- | --- |
| `.` | Matches any single character except newlines | `/hero./` matches `hero1` or `heroa` |
| `\d` | Matches a digit (`0-9`) | `/imagename(\d+)/` captures the trailing digits in `imagename42`; the rename only receives `42` because the first capturing group overrides the full match |
| `\w` | Matches a word character (`A-Z`, `a-z`, `0-9`, `_`) | `/section_(\w+)/` captures the suffix in `section_main` |
| `\s` | Matches whitespace | `/Title\s+-\s+(\w+)/` captures `Headline` from `Title – Headline` |
| `+` | One or more of the preceding token | `/copy(\d+)/` captures the number in `copy12` |
| `*` | Zero or more of the preceding token | `/v(\d*)/` matches `v` or `v2` |
| `?` | Makes the preceding token optional | `/hero_v(\d?)/` matches `hero_v` or `hero_v3` |
| `^` / `$` | Anchors to the start / end of the text | `/^Draft/` matches only text that begins with `Draft` |
| `[]` | Character set | `/frame[AB]/` matches `frameA` or `frameB` |
| `()` | Capturing group | `/component-(\w+)/` captures the part after `component-` |

When you want to keep a grouping without overriding the full match, switch to a non-capturing group. For example, `/imagename(?:\d+)/` matches `imagename42` and passes the entire `imagename42` string through because no capturing group is present. Use this approach whenever you need a quantified subpattern to stay inside the match result instead of replacing it.

#### Enabling regex mode

Wrap patterns in slashes and append optional flags (such as `/pattern/i`) or prefix the value with `regex:` (for example, `regex:pattern` or `regex:/pattern/gi`) to explicitly enable regex mode. Either syntax runs the expression against the node name and the names of all descendant nodes (alongside text content), so you can reach nested layers with a single pattern. If you omit both the slashes and the `regex:` prefix, the lookup stays literal, so `headline` finds only the literal text `headline`. To match characters that are normally meaningful in regex, escape them with a backslash—use `/headline\./` to match `headline.`. When you prefer literal lookups, simply type the text exactly as it appears (for example, `headline.`).

### Excluding text

Append `{-text}` to any prefix, layer name, or suffix to remove occurrences of `text` from the result. For example, using a layer name of `Headline{-™}` will pull text from a layer named `Headline` and strip `™` from the final frame name.

The text inside `{-…}` can also be a regular expression wrapped in slashes. A layer name of `Headline{-/\d+/}` removes all numbers, while `Headline{-/copy/i}` strips the word “copy” regardless of case.

You can chain multiple removals by repeating the pattern. A layer name of `Headline{-world}{-copy}` applied to text `Hello-world-copy` will produce `Hello`.

### Inserting text

Wrap text in `{+…}` to insert it at a specific point in the result. The `{+…}` segment is removed from the lookup string and reinserted at the same position after exclusions are applied.

For example, using a layer name of `{+: }label` finds a layer named `label` and adds `: ` in front of its text. Insertions can be combined with removals: `label{-™}{+!}` will strip `™` and then append `!` where the `{+!}` token appeared.