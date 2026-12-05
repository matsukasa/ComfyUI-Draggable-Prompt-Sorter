# ComfyUI Draggable Prompt Sorter

[![Publish to Comfy Registry](https://github.com/matsukasa/ComfyUI-Draggable-Prompt-Sorter/actions/workflows/publish.yml/badge.svg)](https://github.com/matsukasa/ComfyUI-Draggable-Prompt-Sorter/actions/workflows/publish.yml)
[![Version](https://img.shields.io/badge/dynamic/toml?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmatsukasa%2FComfyUI-Draggable-Prompt-Sorter%2Fmain%2Fpyproject.toml&query=%24.project.version&label=version)](https://registry.comfy.org/nodes/draggable-prompt-sorter)
[![ComfyUI Registry](https://img.shields.io/badge/ComfyUI-Registry-6a5acd)](https://registry.comfy.org/nodes/draggable-prompt-sorter)
[![Registry Downloads](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.comfy.org%2Fnodes%2Fdraggable-prompt-sorter&query=%24.downloads&label=Registry%20Downloads)](https://registry.comfy.org/nodes/draggable-prompt-sorter)
[![Python](https://img.shields.io/badge/python-%3E%3D3.9-blue)](pyproject.toml)
[![Stars](https://img.shields.io/github/stars/matsukasa/ComfyUI-Draggable-Prompt-Sorter)](https://github.com/matsukasa/ComfyUI-Draggable-Prompt-Sorter/stargazers)
[![Bluesky Followers](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fpublic.api.bsky.app%2Fxrpc%2Fapp.bsky.actor.getProfile%3Factor%3Dmatsukasa0608.bsky.social&query=%24.followersCount&label=Bluesky%20Followers&logo=bluesky)](https://bsky.app/profile/matsukasa0608.bsky.social)
[![Last Commit](https://img.shields.io/github/last-commit/matsukasa/ComfyUI-Draggable-Prompt-Sorter)](https://github.com/matsukasa/ComfyUI-Draggable-Prompt-Sorter/commits)

## 日本語

ComfyUI用のカスタムノードです。前段ノードからカンマ区切りの文字列を受け取り、各要素をドラッグ可能なボタンとして表示します。ボタンはクリックでオン・オフでき、オンの項目だけを現在の順番で次のノードへ渡します。

![Draggable Prompt Sorter resize UI](docs/screenshots/draggable-prompt-sorter-resize-ui.png)

### インストール

#### Comfy Registry / ComfyUI-Manager

このカスタムノードは[Comfy Registry](https://registry.comfy.org/ja/publishers/matsukasa/nodes/draggable-prompt-sorter)に公開済みです。
ComfyUI-Managerの`Custom Nodes Manager`から検索してインストールできます。

1. ComfyUI-Managerの`Custom Nodes Manager`を開きます。
2. `Draggable Prompt Sorter`を検索して`Install`を押します。
3. ComfyUIを再起動し、ブラウザを再読み込みしてください。

#### Gitから手動でインストール

ComfyUIの `custom_nodes` ディレクトリでcloneします。

```powershell
cd ComfyUI\custom_nodes
git clone https://github.com/matsukasa/ComfyUI-Draggable-Prompt-Sorter.git
```

clone後にComfyUIを再起動し、ブラウザを再読み込みしてください。

配置例:

```text
ComfyUI/
  custom_nodes/
    ComfyUI-Draggable-Prompt-Sorter/
      __init__.py
      web/
        prompt_flat_button_sorter.js
```

### Gitで更新

```powershell
cd ComfyUI\custom_nodes\ComfyUI-Draggable-Prompt-Sorter
git pull --ff-only
```

更新後はComfyUIを再起動し、ブラウザをリロードしてください。

### 使い方

1. `prompt` カテゴリから `Draggable Prompt Sorter` を追加します。
2. 前段ノードのカンマ区切りテキスト出力を `text` に接続します。`STRING` / `TEXT` 系の出力に対応しています。
3.  `Update` を押すと、ワークフロー全体ではなく、このノードまでを実行して前段テキストを取得します。
4. カンマごとの要素が1つずつボタンとして表示されます。
5. ボタンをドラッグ&ドロップして順番を入れ替えます。
6. ボタンをクリックしてオン・オフを切り替えます。オフの項目は出力から除外されます。
7. 必要に応じてボタンをダブルクリックし、出力用テキストを編集します。
8. 次のノードへ渡すときは通常どおりQueue / Runしてください。

入力例:

```text
masterpiece, best quality, 1girl, blue eyes
```

`best quality` をオフにして並べ替えた場合の出力例:

```text
blue eyes, masterpiece, 1girl
```

### 表示と状態

- ボタンのテキストは省略されません。長いテキストはボタン内で折り返して全文表示します。
- 入力項目が増減してもノードサイズは自動変更されません。ボタン領域を縦スクロールして確認できます。
- ボタン領域の下端にあるリサイズハンドルで、表示領域の高さを変更できます。
- ボタン領域の高さはワークフローに保存され、ボタン更新後も維持されます。
- ボタンをダブルクリックすると、出力用テキストを編集できます。
- Queue / Runや`Update`を実行しても、入力項目が同じなら現在の順序、オン・オフ状態、編集済みテキストを維持します。
- `Update`は前段入力だけを再取得し、現在オフのボタンをオンへ戻しません。
- 入力内容が変わった場合、元の入力項目が完全に揃っているときだけ保存済み状態を再利用します。それ以外は入力順・全オン・未編集状態で初期化します。
- 同じテキストが複数ある場合も、それぞれ別のボタンとして操作できます。

---

## English

A custom node for ComfyUI. It receives a comma-separated string from an upstream node and displays each item as a draggable button. Buttons can be toggled on or off, and only enabled items are passed to the next node in the current order.

### Installation

#### Comfy Registry / ComfyUI-Manager

This custom node is published on the [Comfy Registry](https://registry.comfy.org/publishers/matsukasa/nodes/draggable-prompt-sorter)
and can be installed through `Custom Nodes Manager` in ComfyUI-Manager.

1. Open `Custom Nodes Manager` in ComfyUI-Manager.
2. Search for `Draggable Prompt Sorter` and select `Install`.
3. Restart ComfyUI and reload the browser.

#### Manual installation from Git

Clone the repository inside ComfyUI's `custom_nodes` directory.

```powershell
cd ComfyUI\custom_nodes
git clone https://github.com/matsukasa/ComfyUI-Draggable-Prompt-Sorter.git
```

Restart ComfyUI and reload the browser after cloning.

Example layout:

```text
ComfyUI/
  custom_nodes/
    ComfyUI-Draggable-Prompt-Sorter/
      __init__.py
      web/
        prompt_flat_button_sorter.js
```

### Update with Git

```powershell
cd ComfyUI\custom_nodes\ComfyUI-Draggable-Prompt-Sorter
git pull --ff-only
```

Restart ComfyUI and hard-refresh the browser after updating.

### Usage

1. Add `Draggable Prompt Sorter` from the `prompt` category.
2. Connect an upstream comma-separated text output to `text`. `STRING` / `TEXT`-style outputs are supported.
3. Press `Update` on the same row as the input socket to execute only up to this node and fetch the upstream text without running the whole workflow.
4. Each comma-separated item appears as one button.
5. Drag and drop buttons to reorder them.
6. Click a button to toggle it. Disabled items are omitted from the output.
7. Double-click a button when you want to edit the output text for that item.
8. Queue/run normally when you want to pass the result to the next node.

Input example:

```text
masterpiece, best quality, 1girl, blue eyes
```

Example output after disabling `best quality` and reordering:

```text
blue eyes, masterpiece, 1girl
```

### Display and State

- Button text is never truncated. Long text wraps inside the button and remains fully visible.
- The raw upstream input and internal state fields are hidden; only item buttons are displayed.
- Internal JSON remains serialized in the workflow without being shown; only `Update` and item buttons are visible on the node.
- `Update` appears directly below the title bar on the input socket row and refreshes upstream input by executing only up to this node.
- The tag button area starts immediately below `Update` without an extra input-row gap.
- The node does not resize when items change. Use the button area's vertical scrollbar when needed.
- Use the resize handle below the button area to change the visible button-list height.
- The button-list height is saved in the workflow and preserved when buttons update.
- Double-click a button to edit its output text.
- Button order, enabled state, edited text, and button-list height are saved in the workflow.
- Queue / Run and `Update` preserve the current order, enabled state, and edited text when the incoming source items are unchanged.
- `Update` refreshes upstream input without turning currently disabled buttons back on.
- Saved state is reused only when the incoming text contains exactly the same source items. Otherwise, items reset to input order, enabled, and unedited.
- Duplicate text items remain separate buttons and can be controlled independently.
