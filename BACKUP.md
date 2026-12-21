# Watchdrip 再インストール用バックアップセット

Amazfit Active 2 Round (deviceSource 10092803) 用。
開発者モードで入れたミニアプリは Zepp のバックアップ対象外なので、
zpk + QR + 手順をここに保管する。アプリの設定は含まれない。

## 中身
- `watchdrip.zpk` … classic版 WatchDrip+ v2.0.7 (appId 28962, bigdigital)
- `watchdrip2.zpk` … 同じ classic版の preview モード版
- `watchdrip-github-qr2.png` … watchdrip2.zpk 用QR
  (中身: zpkd1://raw.githubusercontent.com/nyan750/watchdrip-zpk/main/watchdrip2.zpk)
- 公式 Watchdrip Service (appId 25977) は https://watchdrip.org/apps/watchdrip-service/ のQRから入れる

## 入れる前の最重要チェック
時計の空き容量を先に確認する。
**設定 → システム → バージョン情報 → 利用可能なストレージ**
空きが少ない (目安 50MB未満) と、QRを読んでも
「bluetooth channel is not available」で無言で失敗する。
2026-12-21 実例: 空き 19.04MB で失敗 → 62MB まで空けたら成功。
空け方: オフラインマップ / 音楽 / 使っていないウォッチフェイスを削除。

## 手順
1. 時計の空き容量を 50MB 以上にする
2. Zeppアプリで開発者モードを有効化
   (プロフィール → 設定 → Zeppについて → Zeppロゴを7回タップ)
3. デバイス → 一般 → 開発者モード → 右上の ＋ でQRを読む
4. 入ったら時計で一度アプリを開く
5. スマホ側は WatchDrip+ アプリとデータ元 (xDrip+ / Juggluco /
   GlucoDataHandler 等) が別途必要

## 注意
- classic版は常駐サービスではない。公式 Service の方が電池・AODで有利
- 両方入っていても上書きにはならない (appId が違う)
- 設定はバックアップできない。再インストール後に再設定する
