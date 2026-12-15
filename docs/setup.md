# 環境構築手順（asobe_game）

本ドキュメントでは、要件定義書（[README.md](../README.md)）の技術スタックに基づき、**Phase 1（バーティカルスライス）の開発をすぐ開始できる順**に環境構築手順をまとめます。

---

## 1. Git / Git LFS の初期設定（最優先）

3Dモデル（FBX）やテクスチャ、音声ファイルなどのバイナリを扱うため、Unityプロジェクトを作成する前に **Git LFS** を有効化します。
※リポジトリには Unity 6 ＋ Git LFS 向けの `.gitignore` と `.gitattributes` が既に配置されています。

1. **Git LFS のインストール・有効化（macOS / Homebrew）**
   ```bash
   brew install git-lfs
   git lfs install
   ```
2. **有効化の確認**
   ```bash
   git lfs version
   ```

---

## 2. Unity 6（URP）開発環境の構築

1. **Unity Hub のインストール**
   * [Unity 公式サイト](https://unity.com/download) から Unity Hub をインストールし、Unity ID でサインインします。
2. **Unity 6 のインストール**
   * Unity Hub の「Installs」→「Install Editor」から **Unity 6 (6000.x LTS)** を選択してインストールします。
   * 追加モジュール：
     * **Windows Build Support (Mono / IL2CPP)** または **Mac Build Support**（Steam向けPCビルド用）
     * **Documentation**（任意）
3. **プロジェクトの作成**
   * テンプレート：**Universal 3D（URP）** を選択
   * 保存先：本リポジトリ配下の `unity/` ディレクトリ（`asobe_game/unity/`）
4. **必須パッケージの確認（Package Manager）**
   * **Universal RP**（URP テンプレートに同梱）
   * **Shader Graph**（インク転写・艶表現に必須／URPに同梱）
   * **Input System**（マウス・スティックの繊細なスキージ操作制御用。導入後 `Project Settings > Player > Active Input Handling` を `Both` または `Input System Package (New)` に設定）
   * **TextMeshPro**（UI表示用）
5. **プロジェクト設定の推奨調整**
   * `Edit > Project Settings > Editor > Asset Serialization`：**Force Text**（Gitの差分管理のため）
   * `Edit > Project Settings > Graphics`：URP Asset が割り当てられていることを確認
   * `Edit > Project Settings > Quality`：VSync / ターゲットフレームレート（60fps以上安定維持の確認）

---

## 3. コードエディタ（C# IDE）の設定

以下のいずれかをインストールし、Unity と連携させます。

* **Visual Studio Code（無料・軽量）**
  * 拡張機能 **C# Dev Kit** および **Unity**（Microsoft公式）をインストール
* **JetBrains Rider（高機能・非商用無料プランあり）**
  * Unity 連携機能が標準搭載されており、Shader / HLSL の補完も強力

**Unity 側の連携設定：**
`Unity > Settings > External Tools > External Script Editor` で使用するエディタを選択し、`Regenerate project files` を実行します。

---

## 4. 3Dモデリング環境（Blender ＋ Blender MCP）

Phase 1 で必要なコア機材（スキージ、アルミ枠、作業台、Tシャツ素体）を作成するための環境です。

1. **Blender のインストール**
   * [Blender 公式サイト](https://www.blender.org/download/) から最新の **LTS版（4.2 LTS 以降）** をインストールします。
2. **Blender MCP の導入（AI連携モデリング用）**
   * Python パッケージ管理ツール `uv` をインストール：
     ```bash
     brew install uv
     ```
   * Blender MCP のアドオン（`addon.py`）を入手し、Blender の `Edit > Preferences > Add-ons > Install from Disk...` で有効化します。
   * Blender 画面右側のサイドバー（`N`キー）→「BlenderMCP」タブからサーバーを起動します。
   * 利用している AI エージェント側の MCP 設定に `uvx blender-mcp` を登録します。
3. **Unity 向け FBX エクスポート規約の統一**
   * 単位系：メートル（`1.0m` = Unity `1 unit`）
   * エクスポート設定：`Apply Transform` 有効化、スケール `1.0`、UV 展開を均一化（インク転写時の歪み防止のため最重要）

---

## 5. 音響・その他ツール（フェーズ別導入）

すべて最初から入れる必要はなく、フェーズに合わせて導入します。

| フェーズ | ツール | 用途・準備内容 |
| --- | --- | --- |
| **Phase 1（今すぐ）** | **Audacity**（無料）または **Reaper** | スキージの摩擦音・粘着音・ドライヤー音のループ編集・音量調整 |
| **Phase 1〜2** | **Meshy / Tripo**（Web） | インク缶・ヘラ・工房小物などの3D生成（GLB/FBX出力→Blenderでリダクション） |
| **Phase 2〜3** | **Figma / CLIP STUDIO PAINT** | PCモニター風UI設計、顧客依頼のお題イラスト作成 |
| **Phase 4** | **Steamworks SDK / Steamworks.NET** | Steam実績・クラウドセーブ・ワークショップ連携（リリース準備段階で導入） |

---

## 6. 推奨ディレクトリ構成

```text
asobe_game/
├── README.md              # 要件定義書・技術スタック
├── .gitignore             # Unity / macOS / Blender 一時ファイル除外
├── .gitattributes         # Git LFS 設定
├── docs/                  # 設計書・環境構築手順・仕様メモ
├── assets_raw/            # Blender元データ(.blend)・音声元データ・Figma素材
└── unity/                 # Unity 6 (URP) プロジェクト本体
```
