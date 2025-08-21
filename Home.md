# Set Timer アプリ 🕒

Windows 用の軽量タイマーアプリです。指定した時間後に音で通知し、作業 <-> 休憩を促します。  
- 概要：Work timer -> last 〇秒でPre通知音 -> 休憩通知音 ->  
    -> (Work pre通知音) -> Work時間、通知音 -> (以下無限に繰り返し)


---
## 📸 スクリーンショット
![Set Timer メイン画面](https://github.com/Dramsuko/Set-timer/blob/master/Doc/ScreenShotSetTimer.png?raw=true)


---
## 🔧 主な機能

- 時間指定(秒単位)で音を鳴らす。
- 1セット：作業時間 -> 休憩Pre通知 -> 休憩 -> 作業時間Pre通知 -> 作業時間 -> (永遠にループ)
- WAV ファイルによるアラーム音
- 設定はRegistryへ保存  
	- コンピューター\HKEY_CURRENT_USER\Software\WaveFlat\SetTimer


---
## 🚀 使い方
1. アプリを起動
1. 自動でスタートされるので一旦止める(Stop)
1. 時間を指定（例：Work(作業時間) 20分, Last(最後何秒でPre通知するか) 10秒, Rest(休憩) 30秒）
1. 「スタート」ボタンをクリック
1. 時間になると音が鳴ります
1. Last 右のチェックボックスは、Workが終了する何秒前、Restが終了する何秒前、とかそんなイメージです。


---
## 💡 開発メモ
- Visual Basic (.NET Framework 8.0)
- レジストリを使った設定保存（`RegistrySetting.vb`）
	- レジストリPath
		```
		コンピューター\HKEY_CURRENT_USER\Software\WaveFlat\SetTimer
		```



---
## 📂 ファイル構成
| フォルダ | 内容 |
|---------|------|
| `Form/` | メイン画面のフォームコード  
| `Class/` | レジストリ操作などの補助クラス  
| `Doc/` | スクリーンショットやドキュメント

---

## 📝 ライセンス
GPL


---
## 🙋‍♂️ 作者
Dramsuko


---
## 注意点
1. まだバグが沢山あると思います。。。
    - コメントは Issues に書いてもらえると助かります(バグじゃなくてもOKです)
1. タイマーが動いていると、時間の変更はできません。




---
## 関連リンク(検討中)
