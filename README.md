# ChatGPT Desktop のデザインシステム研究

Windows版ChatGPTの日本語が読みやすい理由を、**画面の設計、書体、描画**に分けて調べる。目的は見た目の完全な複製ではなく、長文を読みやすくする原則を取り出し、**.NET 11のWPF標準だけ**で設計・検証できる形にすること。WebView2、追加NuGet、フォントの同梱は前提にしない。

## 01｜Windows版の本文組版（2026-12-12）

### 確認したこと

| 層 | 確認結果 | 根拠と範囲 |
| --- | --- | --- |
| 描画基盤 | インストールされたWindows版はChromiumを同梱。実行中のプロセスで Chromium と Windows DirectWrite のモジュールを確認。 | 1つの配布ビルドの実機確認。各描画面のアンチエイリアス方式までは不明。 |
| DPI | 確認したウィンドウは 144 DPI（150%）、Per-Monitor v2。 | Win32 APIでウィンドウを確認。別ディスプレイや他の設定では未計測。 |
| 書体 | 同梱 OpenAI Sans の Regular／Medium／Semibold に、ひらがな・カタカナ・漢字の字形はない。 | 3ファイルの文字マップを確認。システム書体を含むフォールバック指定がある。実画面で選ばれた日本語の書体名は未確認。 |
| 本文 | 配布スタイルに 16px の本文サイズ、24px・26px相当の行高、標準字間 0 の定義がある。 | 配布CSSの静的確認。画面・モードによって指定が異なり、実画面の適用値ではない。 |
| 列幅・余白 | 一部のコンパクトな面に最大幅 40–42rem。幅や余白の別設定、4px 基準の間隔もある。 | 一部の配布CSSから確認。40–42remは基準16pxなら640–672px。通常の会話画面全体に共通の寸法とはみなさない。 |

### デザインに取り出せる原則

1. **読む幅とウィンドウ幅を分ける。** ウィンドウを広げても本文を無制限に伸ばさない。サイドバーや一覧は密度を上げてよいが、長文は中央の列に収める。
2. **本文とUIラベルの階層を分ける。** 長文は読書向けのサイズと行高。タブや補助情報は役割に応じて一段小さく。階層はサイズ・太さ・余白を組み合わせ、色だけで伝えない。
3. **行間と段落間を別に調整する。** 行間は連続した文章を読むため、段落間は話題の区切りを示すために使う。日本語本文の字間は標準値から始める。
4. **組版と描画を切り分ける。** 書体、ウェイト、列幅、行高が変わると、同じ描画方式でも読み味が変わる。輪郭のにじみだけはDPI、座標、合成、描画モードの順に切り分ける。

### WPFで試す初期値（ChatGPTの実測値ではない）

| トークン | 初期値 | 比較の軸 |
| --- | --- | --- |
| 本文の書体 | Windows標準の Yu Gothic UI、Regular、言語 `ja-JP` | 同じサイズと行高で、必要なら環境に既にある日本語書体とのみ比較。 |
| 本文サイズ・行高 | 16 / 26 DIP | 行高24・26・28。150%では16 DIP=24物理px、26 DIP=39物理px。実際の字面の高さとは別。 |
| 本文列 | 中央、最大650 DIP、窓端との余白は左右24 DIP | 狭い幅で折り返しても、列の最小幅を強制しない。 |
| 段落間 | 12 DIP | 段落の外側で付ける。一つの長文に空行を挿入して調整しない。 |
| 色 | 前景 #202124、背景 #FAFAFA | 検証用の不透明な配色。製品色の採取値ではない。 |

WPFの最小サンプル。段落が複数なら、各 `TextBlock` の下マージンか `FlowDocument` の `Paragraph.Margin` で段落間を管理する。

```xml
<Grid Background="#FAFAFA" UseLayoutRounding="True">
    <Border Margin="24,0">
        <TextBlock MaxWidth="650"
                   HorizontalAlignment="Center"
                   Language="ja-JP"
                   FontFamily="Yu Gothic UI"
                   FontSize="16"
                   FontWeight="Normal"
                   Foreground="#202124"
                   LineHeight="26"
                   LineStackingStrategy="BlockLineHeight"
                   TextOptions.TextFormattingMode="Ideal"
                   TextWrapping="Wrap"
                   Text="本文の幅と行間を揃えて、日本語の読みやすさを比べる。" />
    </Border>
</Grid>
```

### 次の測定

- **条件を揃える**：同一ディスプレイ、同一DPI、同一テーマ・ズームで、漢字・かな・英数字・長い折り返しを含む共通サンプルを表示する。固定した比較画像では、列の左右端、同段落の行送り、段落間の空きをピクセルで記録する。
- **組版**：書体 → 行高 → 列幅 → 段落間隔の順に一つずつ変え、「行を追いやすい」「読み返しやすい」を比較する。
- **描画**：WPFの `Ideal` と `Display` を比較。輪郭がぼやける場合は `PerMonitorV2` の実動作を確認し、最小例に戻して `Viewbox`・`ScaleTransform`・半透明の親やマスクの影響を切り分ける。ClearTypeを一律に強制しない。
- **未確認**：通常の会話画面に適用された実寸、日本語の実書体、アンチエイリアス方式。スクリーンショットからは実寸と見え方を調べられるが、書体名や描画方式は画像だけで断定しない。

## 研究の記録方法

各テーマは **確認したこと → 設計原則 → WPFでの初期値 → 再現方法と未確認項目** の順に残す。次は「画面とナビゲーションの階層」「操作部品の状態」「色・コントラスト」「狭い幅とDPI切り替え」を扱う。製品の画像やフォント、個人の会話はコミットせず、比較には自前のサンプルを用いる。

## 参考

- [Chromium: DirectWrite Font Proxy](https://www.chromium.org/developers/design-documents/directwrite-font-proxy/)
- [Microsoft Learn: WPFのタイポグラフィ](https://learn.microsoft.com/dotnet/desktop/wpf/advanced/typography-in-wpf)
- [Microsoft Learn: WPFのレイアウト](https://learn.microsoft.com/dotnet/desktop/wpf/advanced/layout)
- [Microsoft Learn: TextFormattingMode](https://learn.microsoft.com/dotnet/api/system.windows.media.textformattingmode)
- [Microsoft Learn: ClearTypeHint](https://learn.microsoft.com/dotnet/api/system.windows.media.renderoptions.cleartypehint)
