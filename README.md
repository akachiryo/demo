# demo-uifix

`/hb-implement` スキルの実演用デモアプリ (Demo Dashboard)。  
KPI カードを横並びにレイアウトしているが、`.card-grid` の Flex 設定誤りで 4 枚以上が画面外にはみ出るバグを含む。  

## 動作確認

```
open index.html
```

ブラウザのウィンドウ幅 1280px で開くと、KPI カード 8 枚のうち 4 枚以上が画面右端で切れ、横スクロールバーが表示される。  
