# 🔐 MetaMask署名ベース暗号化システム

MetaMaskの署名機能を活用した強力で実用的な暗号化・復号化システムのデモンストレーションです。

## 🚀 概要

このプロジェクトは、MetaMaskの `personal_sign` API のみを使用して、安全な暗号化・復号化を実現します。従来の `eth_decrypt` API に依存せず、将来的にも安定して動作する新しいアプローチを提供します。

## 🛡️ セキュリティ設計

### 暗号化フロー
```
1. Salt生成 (タイムスタンプ + UUID)
2. MetaMask署名 (personal_sign)
3. PBKDF2でStorageKey導出 (100,000回反復)
4. ランダムDataKey生成 (AES-256)
5. コンテンツをDataKeyで暗号化 (AES-GCM)
6. DataKeyをStorageKeyで暗号化 (Key Wrapping)
```

### 復号化フロー
```
1. 保存された署名を再利用
2. PBKDF2でStorageKey導出
3. DataKeyを復号化
4. コンテンツを復号化
```

### セキュリティ特徴
- ✅ **決定論的復号化**: 同じ署名を再利用して一意性問題を解決
- ✅ **2層暗号化**: Key Wrapping による多重セキュリティ
- ✅ **鍵強化**: PBKDF2 100,000回反復
- ✅ **認証付き暗号化**: AES-GCM でデータ完全性を保証
- ✅ **リプレイ攻撃防止**: Saltにタイムスタンプを含める
- ✅ **秘密鍵依存**: MetaMaskの秘密鍵所有者のみが復号可能

## 📁 プロジェクト構成

```
metamask/
├── README.md                           # このファイル
├── signature-encryption-demo.html     # メインデモサイト
├── signatureKey.html                  # 暗号化ライブラリ（関数のみ）
└── metamask-encryption-demo.html      # 旧版（eth-sig-util使用）
```

## 🎯 使用方法

### 1. 前提条件
- MetaMask拡張機能がインストール済み
- モダンブラウザ（Chrome, Firefox, Safari等）

### 2. デモサイトの起動
```bash
# ファイルをブラウザで開く
open signature-encryption-demo.html
```

### 3. 操作手順
1. **MetaMask接続**: 「MetaMaskに接続」ボタンをクリック
2. **データ暗号化**: テキストを入力して「暗号化実行」
3. **データ保存**: クリップボードまたはローカルストレージに保存
4. **データ読み込み**: 保存したデータを読み込み
5. **データ復号化**: 「復号化実行」ボタンで元のテキストを復元

## 🔧 技術仕様

### 使用API
- `ethereum.request({method: 'eth_requestAccounts'})` - アカウント取得
- `ethereum.request({method: 'personal_sign'})` - 署名生成

### 暗号化仕様
- **鍵導出**: PBKDF2-SHA256 (100,000回反復)
- **対称暗号**: AES-GCM-256
- **Salt**: タイムスタンプ + UUID (高エントロピー)
- **IV**: ランダム生成 (12バイト)

### データ構造
```json
{
  "salt": "1699123456789-550e8400-e29b-41d4-a716-446655440000",
  "signature": "0x123abc...",
  "wrappedKey": "base64EncodedWrappedKey",
  "wrappedIv": "base64EncodedWrappedIv", 
  "contentIv": "base64EncodedContentIv",
  "contentCipher": "base64EncodedCiphertext"
}
```

## 💡 従来手法との比較

| 項目 | 従来手法 (eth_decrypt) | 本手法 (署名ベース) |
|------|----------------------|-------------------|
| API依存 | eth_decrypt (廃止済み) | personal_sign (安定) |
| 署名一意性 | 問題なし | 署名保存で解決 |
| 将来性 | ❌ API廃止 | ✅ 長期安定 |
| セキュリティ | 標準 | ✅ 多重暗号化 |
| 実装複雑度 | 低 | 中程度 |

## 🧪 実験・カスタマイズ

### 暗号化ライブラリの単体使用
```javascript
// signatureKey.htmlから関数をコピーして使用
const encrypted = await encryptFlow("秘密のメッセージ");
console.log("暗号化データ:", encrypted);

const decrypted = await decryptFlow(encrypted);
console.log("復号化結果:", decrypted);
```

### PBKDF2反復回数の調整
```javascript
// deriveStorageKey関数内で調整
iterations: 100_000, // この値を変更
```

### カスタムSalt生成
```javascript
// encryptFlow関数内で調整
const salt = `custom-${Date.now()}-${crypto.randomUUID()}`;
```

## ⚠️ セキュリティ考慮事項

### ✅ 安全な点
- 秘密鍵の所有証明が必要
- Saltと署名の両方がないと復号不可
- ブルートフォース攻撃に対する耐性
- データベース漏洩時の安全性

### ⚠️ 注意事項
- 署名データの安全な保管が必要
- Saltの十分なエントロピー確保
- クライアントサイド実行のリスク
- メタマスクへの依存性

## 🔄 アップグレードパス

### v1.0 → v2.0 想定機能
- [ ] サーバーサイド暗号化対応
- [ ] 複数ウォレット対応
- [ ] 暗号化アルゴリズムの選択
- [ ] バルク処理機能
- [ ] 暗号化ファイル対応

## 🤝 貢献方法

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチをプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

## 📄 ライセンス

このプロジェクトはMITライセンスの下で公開されています。

## 🙏 謝辞

- MetaMask チーム - 素晴らしいWeb3インターフェース
- Web Crypto API - 標準暗号化機能
- ECMAScript - モダンJavaScript機能

---

**🔗 関連リンク**
- [MetaMask公式サイト](https://metamask.io/)
- [Web Crypto API仕様](https://www.w3.org/TR/WebCryptoAPI/)
- [PBKDF2仕様](https://tools.ietf.org/html/rfc2898)

**📞 サポート**
質問や問題がある場合は、Issuesを作成してください。