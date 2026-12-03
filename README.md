# runpod-templates

RunPod で AI 環境を起動するためのテンプレート集です。

この repo には公開利用者向けの配布物だけを置きます。作業メモ、検証ログ、API key、template ID、pod ID は含めません。

## 開発中

- [vLLM + SSH](templates/vllm/README.md): モデルIDを指定できる推論API用Pod。SSH鍵の設定とsshd起動を含む。A40（host CUDA 13.2）でSSH・認証付きチャット・ツール呼び出しを検証済み。RunPodテンプレート `wpnp3v0v5n`。

## Templates

wan22 / acestep15xl は CUDA 12.8 image を推奨、CUDA 13.0 image を選択肢として用意しています。
minimax-h3 は `int8_convrot` カーネルのため CUDA 13.0 image を推奨します。
imagegen は CUDA 12.8 image だけです。host の CUDA は、実機で確かめた 12.8 と 13.0 に限っています（理由は template の README）。

| Name | Path | Use case | UI | Ports |
|---|---|---|---|---|
| `ComfyUI-Wan2.2-cuda12.8-v3-FreeCraftLog` | `templates/wan22/` | Wan2.2 動画生成用 ComfyUI 環境 | ComfyUI | `8188/http`, `22/tcp` |
| `ComfyUI-ACE-Step1.5XL-cuda12.8-v3-FreeCraftLog` | `templates/acestep15xl/` | ACE-Step 1.5 XL 音楽生成用 ComfyUI 環境 | ComfyUI | `8188/http`, `22/tcp` |
| `ComfyUI-ImageGen-cuda12.8-FreeCraftLog` | `templates/imagegen/` | 静止画生成用 ComfyUI 環境。モデルは URL と SHA256 で指定 | ComfyUI | `8188/http`, `22/tcp` |
| `ComfyUI-MiniMaxH3-R2V-cuda130-FreeCraftLog` | `templates/minimax-h3/` | MiniMax H3 Ref2VA（映像＋音声）用 ComfyUI 環境。**地域制約あり** | ComfyUI | `8188/http`, `22/tcp` |

## Deploy Links

### v3（推奨）

| Template | CUDA | RunPod deploy link |
|---|---|---|
| `ComfyUI-Wan2.2-cuda12.8-v3-FreeCraftLog` | 12.8 | <https://console.runpod.io/deploy?template=tfcpp13sns&ref=zc2sdxqc> |
| `ComfyUI-Wan2.2-cuda130-v3-FreeCraftLog` | 13.0 | <https://console.runpod.io/deploy?template=429co6ch6n&ref=zc2sdxqc> |
| `ComfyUI-ACE-Step1.5XL-cuda12.8-v3-FreeCraftLog` | 12.8 | <https://console.runpod.io/deploy?template=02uvewl5gg&ref=zc2sdxqc> |
| `ComfyUI-ACE-Step1.5XL-cuda130-v3-FreeCraftLog` | 13.0 | <https://console.runpod.io/deploy?template=lebbkuupd8&ref=zc2sdxqc> |
| `ComfyUI-ImageGen-cuda12.8-FreeCraftLog` | 12.8（host は 12.8 / 13.0） | <https://console.runpod.io/deploy?template=yr11a1zp1n&ref=zc2sdxqc> |

**CUDA 12.8 のほうを推奨します。** 対応する host が広く、イメージも軽いためです。

`v3.2.0` で 12.8 image のベースを runtime 版に差し替えたため、この image は
`NVIDIA_REQUIRE_CUDA` を持ちません。**要件を満たさない host でも container は起動してしまい、
実行時に CUDA のエラーになります。** template の `allowedCudaVersions` で `12.8` 以上のみを
許可することで代替しています。console から自分で template を作る場合は同じ設定が要ります。

13.0 image は従来どおり `cuda>=13.0` を要求するので、13.0 host が必要です。

### v1.0.0（据え置き）

CUDA 12.4 版です。`v3.0.0` で 12.4 は廃止しましたが、既存の利用者と公開記事の導線のため残しています。

| Template | RunPod deploy link |
|---|---|
| `ComfyUI-Wan2.2-FreeCraftLog` | <https://console.runpod.io/deploy?template=soj5tjnbex&ref=zc2sdxqc> |
| `ComfyUI-Wan2.2-cuda12.8-FreeCraftLog` | <https://console.runpod.io/deploy?template=x4ckgbo5gt&ref=zc2sdxqc> |
| `ComfyUI-ACE-Step1.5XL-FreeCraftLog` | <https://console.runpod.io/deploy?template=whhlf8rbip&ref=zc2sdxqc> |
| `ComfyUI-ACE-Step1.5XL-cuda12.8-FreeCraftLog` | <https://console.runpod.io/deploy?template=0obn96ivv6&ref=zc2sdxqc> |

## Usage

各テンプレートの設定、環境変数、Start Command はテンプレートごとの README を参照してください。

- [Wan2.2](templates/wan22/README.md)
- [ACE-Step 1.5 XL](templates/acestep15xl/README.md)
- [MiniMax H3 (Ref2VA)](templates/minimax-h3/README.md)
- [ImageGen（静止画）](templates/imagegen/README.md)

MiniMax H3 template は MiniMax H3 Community License の Excluded Territories（EU / 英国 / 韓国 / 米国）で
使用できません。Pod を起動するデータセンターの選択に注意してください。詳細は template の README を参照してください。

## Versioning

公開用の RunPod template は GHCR image tag を release tag に固定します。
現在の安定版は `v3.5.0` です。

`v3.5.0`（imagegen を追加。wan22 / acestep15xl / minimax-h3 の template は image tag 据え置き）:

- **静止画用の `imagegen` を追加した。** モデルを URL / SHA256 / 置き場所の環境変数で指定して起動時に取得し、
  SHA256 が合わなければ ComfyUI を起動しない。GPU を初期化できない host では、モデルを取得する前に止まる。
  詳細は [templates/imagegen/README.md](templates/imagegen/README.md)
- imagegen の template は host の CUDA を **12.8 と 13.0 に限る**。Secure Cloud の 12.8 host（A100）と
  13.0 host（RTX 4090）で、起動から生成・アップスケールまで実機で確かめた2つだけを許可している
- **イメージのビルドをテンプレートごとのワークフローに分けた。** main への push では、変更のあった
  テンプレートだけがビルドされる。リリースタグは従来どおり全テンプレート共通で、タグを打てば全部ビルドされる
- ほかのテンプレートの中身は変わっていない。タグを打つと `v3.5.0-*` の image は作られるが、
  公開中の template は `v3.3.0` / `v3.4.0` / `v2.1.0` のまま指し続ける

`v3.4.0`（acestep15xl のみ変更）:

- **text encoder を常に `qwen_0.6b` + `qwen_4b` の組で入れるようにした。** 公式の ACE-Step 1.5 XL
  ワークフローはどれも `DualCLIPLoader` でこの2本を読むため、`ACESTEP_LM` で1本だけ選べる作りでは
  4択のうち3つがワークフローを動かせなかった。`ACESTEP_LM` は廃止し、指定されていても警告を出して無視する
- wan22 は `v3.3.0`、minimax-h3 は `v2.1.0` のまま据え置いた

`v3.3.0`（3 テンプレートすべて変更。ただし minimax-h3 は image tag 据え置き）:

- **`MODEL_ROOT` と `LOG_DIR` を環境変数で上書きできるようにした。** 置き場所はこれまで
  すべて `WORKSPACE` から導出していて、この 2 つだけ `:-` のフォールバックが付いていなかった。
  `WORKSPACE` / `COMFY_DIR` / `OUTPUT_DIR` / `HF_HOME` と同じ流儀に揃えている。
  **既定値は変えていないので、環境変数を設定しなければ従来と同じパスになる。**
- 動機は RunPod の Global Volume（2026-09-15 ベータ・Pod 専用）との組み合わせ。
  Global Volume はオブジェクトストレージが実体で、容量課金に加えて操作回数（IOPS）でも
  課金され、頻繁な書き込みには非推奨とされている。`WORKSPACE` ごと向けるとログ・生成物・
  HF cache まで載るため、`MODEL_ROOT` だけを向けられるようにした。
  **Global Volume 上での初回ダウンロードが通るかは未検証。** アトミックな rename に
  非対応なので、`hf download` が失敗する可能性が残っている。
- 起動ログに `[start] models: ${MODEL_ROOT}` を追加した。
- **`MODEL_ROOT` を template JSON の `env` には入れていない。** 入れると値が常に設定済みになり、
  `WORKSPACE` への追従が止まる。ネットワークボリュームを `/runpod-volume` にマウントして
  `WORKSPACE` を差し替えている利用者が、モデルだけコンテナディスクに落とすようになってしまう。
  使いたい人が Pod 起動時に自分で追加する前提とし、代わりに各テンプレートの
  `runpod-readme.cuda*.md` に説明を置いた。
- minimax-h3 は image tag を `v2.1.0` のまま据え置いた。**公開テンプレートにはこの変更は
  含まれない。** 必要になった時点で tag を上げる。

`v3.2.0`（wan22 / acestep15xl のみ変更。minimax-h3 は据え置き）:

- **`cuda12.8` image を軽くした。** ベースを devel から runtime に差し替えた。`devel` は nvcc や
  ヘッダを含むが ComfyUI は実行時に使わない。圧縮後 **10.10GB → 4.81GB**（52%減）。
  起動時間の大半はイメージの pull と展開で、モデルのダウンロードではなくそこが律速。
  **ただし pull 速度はデータセンターで数倍振れるので、短縮幅を固定値で書かないこと。**
  同日・同一イメージでも 4分01秒 と 4分27秒 の開きがあった。各テンプレートの README に
  実測の内訳を載せている。
  PyTorch は `2.8.0.dev20250319+cu128` から正式版の `2.8.0+cu128` になる。
- **`allowedCudaVersions` を template に追加した。** runtime ベースは `NVIDIA_REQUIRE_CUDA` を
  持たないため、旧ベースが container 起動前に弾いていた host を通してしまう。
  `12.8` 以上のみを許可して同じ範囲を再現している。
- **cgroup の「上限なし」で桁の狂った値が出るのを直した。** `max` という文字列は弾いていたが、
  cgroup v2 は巨大な数値で返すことがあり素通りしていた。判定結果は元から正しく、表示だけの問題。

`v3.1.0`（wan22 / acestep15xl のみ変更）:

- **メモリ不足によるコンテナの突然死を自動で回避するようにした。** ComfyUI と `comfy-aimdo` は
  ホストの RAM を見ておりコンテナの上限を見ないため、ホストが大きくコンテナの取り分が小さいマシンでは
  2本目のモデルを積んだ時点で pinned memory が上限を超え、traceback なしで OOM kill されていた。
  `start.sh` が cgroup から実際の上限を読み、ホスト RAM より明らかに小さければ
  `--disable-pinned-memory` を付ける。`COMFY_PINNED_MEMORY=on|off|auto` で上書きできる。
- **`COMFY_EXTRA_ARGS` を追加。** `--lowvram` や `--cache-none` などを、イメージを作り直さずに
  Pod の環境変数から ComfyUI に渡せる。

`v3.0.0`（wan22 / acestep15xl のみ変更。minimax-h3 は v2.1.0 と同じ内容）:

- **`v2.0.0` / `v2.1.0` の wan22 / acestep15xl は ComfyUI が起動しません。使わないでください。**
  `requirements.txt` の `comfy-kitchen>=0.2.8` が浮動指定だったため、`COMFYUI_REF` を固定していても
  ビルド日によって入る版が変わり、8月ビルドの `comfy-kitchen` が PyTorch 2.4.1 と非互換になりました。
  import 時に `ValueError: Parameter kernel_size has unsupported type list[int]` で落ちます。
- **ComfyUI を `v0.19.3` から `v0.32.0` に更新。** `v0.32.0` の `requirements.txt` は
  `comfy-kitchen` / `comfy-aimdo` を `==` で固定しているため、この浮動指定の問題ごと解消します。
  13 マイナーバージョン分の差があるため、既存ワークフローがノード API 変更で壊れる可能性があります。
- **CUDA 12.4 image を廃止。** `comfy-kitchen` が PyTorch 2.5 以上を要求するためです。
- **CUDA 12.8 image を既定にした。** どちらのベースイメージも `NVIDIA_REQUIRE_CUDA` を持っており、
  `cuda12.8` は host に `cuda>=12.8`、`cuda13.0` は `cuda>=13.0` を要求します。
  **`cuda12.8` のほうが起動できる host が広い**（12.8 host と 13.0 host の両方）ため、こちらを既定にしています。
  `cuda13.0` は最新 CUDA を使いたい場合の選択肢です。
- **ベースイメージの PyTorch を constraints で固定。** ComfyUI の `requirements.txt` が torch を
  裸で要求するため、pip が PyPI の既定ビルドで置き換えうる経路を塞ぎました。
- **未参照だった `setup.sh` を wan22 / acestep15xl から削除。**

`v2.1.0`（minimax-h3 のみ変更。wan22 / acestep15xl は v2.0.0 と同じ内容）:

- **Turbo LoRA を既定で取得するようにした。** ワークフロー側で無効にしていても、
  `LoraLoaderModelOnly` がグラフにある限り ComfyUI は `lora_name` を検証するため、
  取得しないと公式テンプレート由来のワークフローが生成時に落ちる。
- **「CUDA 13.0 ホストが必要」の記述を撤回。** forward compatibility が効くため、
  `cudaVersion: 12.8` の Pod でも cuda13.0 版は動作する（実機確認済み）。
- ComfyUI の clone を `--depth 1` にし、pip キャッシュを削除（イメージ縮小）。

`v2.0.0` は既存利用者の挙動が変わるため major を上げています。

- **sshd を起動するようにした。** `CMD` で公式イメージの entrypoint を置き換えているせいで、
  `PUBLIC_KEY` は届いているのに sshd がおらず、**全テンプレートで SSH が繋がらなかった。**
- **`--enable-cors-header "*"` を外した。** ブラウザから別オリジンで叩いていた場合は壊れます。
- `HF_HUB_ENABLE_HF_TRANSFER` を `HF_XET_HIGH_PERFORMANCE` に変更（`hf_transfer` は no-op）。

`v1.0.0` のテンプレートは `v1.0.0-*` の image tag を指しているため、この変更の影響を受けません。
移行するかどうかは利用者の判断に任せ、既存テンプレートはそのまま残します。

- `main`: 開発・検証用。最新変更を試す場合のみ Pod 起動時に指定します。
- `v1.0.0`: 初回安定版。公開 deploy link と template JSON の既定値です。
- `v1.0.x`: 起動失敗修正、download URL 修正、README 修正などの互換性を壊さない修正。
- `v1.x.0`: variant 追加や環境変数追加など、既存利用者を壊さない機能追加。
- `v2.0.0`: 既定モデル、環境変数名、必要 disk など、既存利用者の挙動が変わる変更。

release tag を切る前に、template JSON、README、RunPod console 側の container image tag が同じ release tag を指していることを確認してください。

## Repository layout

```text
runpod-templates/
  README.md
  templates/
    wan22/
      Dockerfile
      README.md
      runpod-readme.cuda128.md
      runpod-readme.cuda130.md
      start.sh
      template.cuda128.json
      template.cuda130.json
    acestep15xl/
      Dockerfile
      README.md
      runpod-readme.cuda128.md
      runpod-readme.cuda130.md
      start.sh
      template.cuda128.json
      template.cuda130.json
    minimax-h3/
      Dockerfile
      README.md
      start.sh
      template.cuda128.json
      template.cuda130.json
    imagegen/
      Dockerfile
      README.md
      runpod-readme.cuda128.md
      start.sh
      fetch-model.sh
      install-custom-node.sh
      template.cuda128.json
```

imagegen だけ `start.sh` 以外のスクリプトを持ちます。モデルの取得（`fetch-model.sh`）を別プロセスにして、
固まった取得を止めてもコンテナの主プロセスを巻き込まないようにするためです。

`template.json`（CUDA 12.4 版）はどのテンプレートにもありません。`v3.0.0` で CUDA 12.4 を廃止したためです。

`runpod-readme.cuda128.md` / `runpod-readme.cuda130.md` は RunPod console の template README に
貼る用の原稿です。**console の README は API から書き込めない**（`create-template` / `update-template` の
`readme` が反映されない）ため、ここを正として手で貼り付けます。

console で template を public にするには、README を既定のひな形から変えることと、
各ポートにラベルを付けることの両方が必要です。ラベルは `8188/http` を `ComfyUI`、`22/tcp` を `SSH` にします。

`setup.sh` はどのテンプレートにもありません。ComfyUI をイメージに焼き込んだ（`ac47f8f`）あと、
Pod の起動処理は `start.sh` だけが担っています。`setup.sh` は Dockerfile からも template からも
参照されない死にコードだったため削除しました。

## Notes

- モデルファイルはこの repo には含めません。
- 公開運用時は Container image の tag を release tag に固定してください。
- 検証後は想定外の GPU 課金を避けるため、test pod を停止または削除してください。

## License

MIT License
