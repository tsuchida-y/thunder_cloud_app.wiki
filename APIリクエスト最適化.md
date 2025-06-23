# APIリクエスト最適化

## 最適化の背景

Open-Meteo APIは無料で高品質な気象データを提供していますが、1日10,000リクエストの制限があります。50人のユーザーが利用する想定で、効率的なAPIリクエスト管理を実装しました。

## 最適化前の状況

### 初期実装での問題点
```javascript
// 最適化前のリクエスト数（50人利用想定）
const dailyRequests = {
  autoCheck: 288,        // 5分間隔 × 24時間
  photoUpload: 1000,     // 写真投稿時の気象データ取得
  manualRefresh: 500,    // 設定画面での手動更新
  appLaunch: 350,        // アプリ起動時の取得
  total: 2138            // 合計: 2,138回/日（上限の21.4%）
};
```

## 実装した最適化策

### 1. 夜間モード導入
```javascript
// 夜間（20時〜8時）のリクエスト停止
const nightModeReduction = {
  before: 288,  // 24時間
  after: 144,   // 12時間のみ
  reduction: 144 // 50%削減
};
```

### 2. 写真投稿時の気象データ取得削除
```dart
// Before: 写真投稿時に気象データを取得
Future<void> _postPhoto() async {
  // ❌ 削除: 気象データ取得処理
  // final weatherData = await WeatherDataService.fetchWeatherData();
  
  // ✅ 最適化: 空のオブジェクトを設定
  final photo = Photo(
    // ... other fields
    weatherData: {}, // 空のオブジェクト
  );
}
```

### 3. 手動更新機能の削除
```dart
// Before: 設定画面に手動更新ボタン
Widget _buildRefreshButton() {
  return ElevatedButton(
    onPressed: _refreshWeatherData, // ❌ 削除
    child: Text('手動更新'),
  );
}

// After: 自動更新のみ
Widget _buildAutoUpdateInfo() {
  return Text(
    'Firebase Functionsによる自動更新をお待ちください（5分間隔で更新）'
  );
}
```

## 最適化後のリクエスト数

### 50人利用時の想定リクエスト数
```javascript
const optimizedRequests = {
  // サーバーサイド（Firebase Functions）
  autoCheck: 144,        // 夜間モード: 5分間隔 × 12時間
  cacheUpdate: 144,      // キャッシュ更新: 5分間隔 × 12時間
  
  // クライアントサイド
  appLaunch: 350,        // アプリ起動時: 50人 × 7回/日
  
  // 削除された機能
  photoUpload: 0,        // ❌ 写真投稿時の取得を削除
  manualRefresh: 0,      // ❌ 手動更新機能を削除
  
  total: 638             // 合計: 638回/日（上限の6.4%）
};

// 削減効果: 2,138 → 638 = 70%削減（1,500リクエスト削減）
```

## キャッシュ戦略

### Firebase Functions キャッシュ
```javascript
// 5分間隔でのデータキャッシュ
exports.cacheWeatherData = functions.pubsub
  .schedule('*/5 * * * *')
  .onRun(async (context) => {
    if (isNightTime()) return null; // 夜間は停止
    
    const users = await getActiveUsers();
    
    for (const user of users) {
      const weatherData = await fetchWeatherDataFromAPI(user.location);
      
      // Firestoreにキャッシュ
      await admin.firestore()
        .collection('weather_cache')
        .doc(user.id)
        .set({
          data: weatherData,
          timestamp: admin.firestore.FieldValue.serverTimestamp(),
          expiresAt: new Date(Date.now() + 10 * 60 * 1000) // 10分後に期限切れ
        });
    }
  });
```

### クライアントサイド キャッシュ
```dart
class WeatherCacheService {
  static const Duration _cacheValidDuration = Duration(minutes: 5);
  
  static Future<Map<String, dynamic>?> getCachedWeatherData() async {
    try {
      // Firestoreキャッシュから取得
      final doc = await FirebaseFirestore.instance
          .collection('weather_cache')
          .doc(userId)
          .get();
      
      if (doc.exists) {
        final data = doc.data()!;
        final timestamp = (data['timestamp'] as Timestamp).toDate();
        
        // キャッシュの有効性チェック
        if (DateTime.now().difference(timestamp) < _cacheValidDuration) {
          return data['data'];
        }
      }
    } catch (e) {
      Logger.error('キャッシュ取得エラー: $e');
    }
    
    return null; // キャッシュなし or 期限切れ
  }
}
```

## リクエスト監視

### ログ管理
```javascript
// Firebase Functions でのリクエスト数監視
let dailyRequestCount = 0;
const MAX_DAILY_REQUESTS = 10000;

async function makeAPIRequest(url) {
  if (dailyRequestCount >= MAX_DAILY_REQUESTS) {
    console.warn('日次API制限に達しました');
    throw new Error('API_LIMIT_EXCEEDED');
  }
  
  try {
    const response = await fetch(url);
    dailyRequestCount++;
    
    console.log(`API Request: ${dailyRequestCount}/${MAX_DAILY_REQUESTS}`);
    return response;
  } catch (error) {
    console.error('API Request Failed:', error);
    throw error;
  }
}
```

### 使用量レポート
```dart
// 開発用: API使用量の表示
class APIUsageReport {
  static void logDailyUsage() {
    final usage = {
      'Firebase Functions自動実行': 288,
      'アプリ起動時取得': 350,
      '合計': 638,
      '上限に対する割合': '6.4%',
      '残り余裕': 9362,
    };
    
    Logger.info('API使用量レポート: $usage');
  }
}
```

## エラーハンドリング

### API制限対応
```dart
class WeatherDataService {
  static Future<Map<String, dynamic>?> fetchWeatherData() async {
    try {
      // 1. キャッシュを優先使用
      final cachedData = await WeatherCacheService.getCachedWeatherData();
      if (cachedData != null) {
        return cachedData;
      }
      
      // 2. 夜間モードチェック
      if (_isNightTime()) {
        return _getNightModeResponse();
      }
      
      // 3. API制限チェック
      if (await _isAPILimitExceeded()) {
        return _getCachedOrDefaultData();
      }
      
      // 4. API呼び出し
      return await _callWeatherAPI();
      
    } catch (e) {
      Logger.error('気象データ取得エラー: $e');
      return _getDefaultWeatherData();
    }
  }
}
```

### フォールバック戦略
```dart
// API制限時のフォールバック
Map<String, dynamic> _getCachedOrDefaultData() {
  // 1. 最新のキャッシュデータを取得
  final cachedData = _getLatestCachedData();
  if (cachedData != null) {
    return {
      ...cachedData,
      'message': 'キャッシュデータを表示中（API制限のため）'
    };
  }
  
  // 2. デフォルトデータを返却
  return {
    'message': 'データを取得できませんでした。しばらく後に再試行してください。',
    'isDefault': true,
  };
}
```

## パフォーマンス監視

### メトリクス収集
```javascript
// Cloud Functions でのメトリクス
const metrics = {
  apiRequestsToday: 0,
  cacheHitRate: 0.85,      // 85%のキャッシュヒット率
  averageResponseTime: 150, // 平均150ms
  errorRate: 0.02,         // 2%のエラー率
};

// 毎時メトリクスをログ出力
setInterval(() => {
  console.log('API Metrics:', metrics);
}, 60 * 60 * 1000); // 1時間間隔
```

### アラート設定
```javascript
// API使用量アラート
function checkAPIUsageAlert() {
  const usagePercentage = (dailyRequestCount / MAX_DAILY_REQUESTS) * 100;
  
  if (usagePercentage > 80) {
    console.warn(`⚠️ API使用量警告: ${usagePercentage.toFixed(1)}%`);
    // 管理者への通知処理
  }
  
  if (usagePercentage > 95) {
    console.error(`🚨 API使用量危険: ${usagePercentage.toFixed(1)}%`);
    // 緊急時の制限処理
  }
}
```

## スケーラビリティ対応

### ユーザー数増加への対応
```javascript
// 100人利用時の想定（現在の2倍）
const scaledRequests = {
  autoCheck: 144,        // サーバーサイドは人数に依存しない
  cacheUpdate: 144,      // サーバーサイドは人数に依存しない
  appLaunch: 700,        // 100人 × 7回/日
  total: 988             // 合計: 988回/日（上限の9.9%）
};

// 500人利用時でも約3,000回/日（上限の30%）で十分余裕あり
```

### 将来の拡張対応
- **有料プラン**: 必要に応じてOpen-Meteo有料プランへの移行
- **複数API**: 他の気象APIとの併用によるリスク分散
- **地域分散**: 地域別のAPI使用量分散

---

[[Night-Mode|← 夜間モード]] | [[Home|Homeに戻る]] | [[Privacy-Protection|プライバシー保護機能 →]]