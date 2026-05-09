# Day074 Story — Pet Feeding Shift Board

## Why
毎日使う小さな課題を、1ページで即解決できる形にしたかったため。

## Requirements
- Webブラウザだけで完結すること
- 1画面で主要操作が終わること
- GitHub Pagesで公開できること

## Design highlights
- Day074専用にテーマをseed固定して再生成時の見た目を安定化
- utility用途に寄せた単機能UIで迷いを減らす
- 出力をそのまま再利用できるテキスト構造
- Family: pet_care_shift_board
- Mechanic: drag_assign
- Input/Output: people_chips -> assignment_board
- Audience Promise: 外出前に世話の穴を見える形で潰せる。
- Publish Hook: 世話内容、時間、担当を入れると、抜け枠と重複担当がボード上で分かる。
- Complexity Tier: medium
- Selected components: none
- Complexity hint: Implement the locked brief with one clear hero interaction and keep the main screenshot readable.

## Trade-offs / Known issues
- ローカル保存機能は未実装
- 複雑な入力バリデーションは最小限

## Next ideas
- 履歴保存
- プリセット追加
- エクスポート形式拡張

## Social copy
Day074｜留守番ごはん番
留守中のペット世話を分けるツールです。
