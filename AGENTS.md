# AGENTS.md

金沢八景 一之瀬丸の釣り船料金計算ツール。構成と料金変更の手順は [CLAUDE.md](./CLAUDE.md) を参照。

## Code Review Rules

レビューコメントは日本語で書く。

### 料金の整合性

- `plans-data.js` の `basePrice` が変わったら、`charter` の weekday / holiday / sunday すべての `minPrice` も見合う額か確認する。通常は men の料金 × `minPeople`。
- レンタル品の料金が変わったら、同じレンタル品を持つ他プランとの食い違いを指摘する。
- 料金の変更に、テストの期待値の更新が伴っているか確認する。

### プランの表示

- プランデータの削除は指摘する。非表示は `visibleShared` / `visibleCharter` で制御する。
- 乗合と仕立ての片方だけを変えるPRでは、もう片方のフラグが意図せず変わっていないか確認する。

### 祝日と料金タイプ

- `holidays` の変更では、日付の形式（`YYYY-MM-DD`）、抜け、振替休日を確認する。誤りは仕立て船の料金に直結する。
