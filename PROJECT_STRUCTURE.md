# Smart Expense Tracker - Project Structure

```
SpendWise/
├── app/
│   ├── build.gradle.kts
│   ├── proguard-rules.pro
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/com/spendwise/
│       │   │   ├── SpendWiseApp.kt (Application class)
│       │   │   │
│       │   │   ├── di/ (Dependency Injection - Hilt)
│       │   │   │   ├── AppModule.kt
│       │   │   │   ├── DatabaseModule.kt
│       │   │   │   ├── RepositoryModule.kt
│       │   │   │   └── NetworkModule.kt
│       │   │   │
│       │   │   ├── data/
│       │   │   │   ├── local/
│       │   │   │   │   ├── database/
│       │   │   │   │   │   ├── AppDatabase.kt
│       │   │   │   │   │   ├── TransactionDao.kt
│       │   │   │   │   │   ├── CategoryDao.kt
│       │   │   │   │   │   └── MerchantDao.kt
│       │   │   │   │   ├── preferences/
│       │   │   │   │   │   ├── PreferencesManager.kt
│       │   │   │   │   │   └── CacheManager.kt
│       │   │   │   │   └── datastore/
│       │   │   │   │       └── UserPreferencesDataStore.kt
│       │   │   │   │
│       │   │   │   ├── remote/
│       │   │   │   │   ├── firebase/
│       │   │   │   │   │   ├── FirebaseService.kt
│       │   │   │   │   │   ├── FirebaseSyncManager.kt
│       │   │   │   │   │   └── FirebaseAuth.kt
│       │   │   │   │   └── api/
│       │   │   │   │       └── ApiService.kt
│       │   │   │   │
│       │   │   │   ├── mapper/
│       │   │   │   │   ├── TransactionMapper.kt
│       │   │   │   │   ├── CategoryMapper.kt
│       │   │   │   │   └── MerchantMapper.kt
│       │   │   │   │
│       │   │   │   ├── model/
│       │   │   │   │   ├── entity/
│       │   │   │   │   │   ├── TransactionEntity.kt
│       │   │   │   │   │   ├── CategoryEntity.kt
│       │   │   │   │   │   ├── MerchantEntity.kt
│       │   │   │   │   │   └── UserEntity.kt
│       │   │   │   │   ├── dto/
│       │   │   │   │   │   ├── TransactionDto.kt
│       │   │   │   │   │   └── CategoryDto.kt
│       │   │   │   │   └── remote/
│       │   │   │   │       └── FirebaseModels.kt
│       │   │   │   │
│       │   │   │   └── repository/
│       │   │   │       ├── TransactionRepository.kt
│       │   │   │       ├── CategoryRepository.kt
│       │   │   │       ├── MerchantRepository.kt
│       │   │   │       └── SyncRepository.kt
│       │   │   │
│       │   │   ├── domain/
│       │   │   │   ├── model/
│       │   │   │   │   ├── Transaction.kt
│       │   │   │   │   ├── Category.kt
│       │   │   │   │   └── Merchant.kt
│       │   │   │   │
│       │   │   │   ├── repository/
│       │   │   │   │   ├── ITransactionRepository.kt
│       │   │   │   │   ├── ICategoryRepository.kt
│       │   │   │   │   └── IMerchantRepository.kt
│       │   │   │   │
│       │   │   │   └── usecase/
│       │   │   │       ├── GetTransactionsUseCase.kt
│       │   │   │       ├── GetCategoryStatsUseCase.kt
│       │   │   │       ├── AddTransactionUseCase.kt
│       │   │   │       ├── CategorizeMerchantUseCase.kt
│       │   │   │       ├── LearnMerchantCategoryUseCase.kt
│       │   │   │       └── SyncTransactionsUseCase.kt
│       │   │   │
│       │   │   ├── presentation/
│       │   │   │   ├── MainActivity.kt
│       │   │   │   │
│       │   │   │   ├── ui/
│       │   │   │   │   ├── theme/
│       │   │   │   │   │   ├── Color.kt
│       │   │   │   │   │   ├── Type.kt
│       │   │   │   │   │   └── Theme.kt
│       │   │   │   │   │
│       │   │   │   │   ├── components/
│       │   │   │   │   │   ├── TransactionCard.kt
│       │   │   │   │   │   ├── CategoryChart.kt
│       │   │   │   │   │   ├── StatCard.kt
│       │   │   │   │   │   └── CustomBottomNav.kt
│       │   │   │   │   │
│       │   │   │   │   └── screen/
│       │   │   │   │       ├── home/
│       │   │   │   │       │   ├── HomeScreen.kt
│       │   │   │   │       │   └── HomeViewModel.kt
│       │   │   │   │       ├── analytics/
│       │   │   │   │       │   ├── AnalyticsScreen.kt
│       │   │   │   │       │   └── AnalyticsViewModel.kt
│       │   │   │   │       ├── transactions/
│       │   │   │   │       │   ├── TransactionListScreen.kt
│       │   │   │   │       │   ├── TransactionDetailScreen.kt
│       │   │   │   │       │   └── TransactionViewModel.kt
│       │   │   │   │       ├── categories/
│       │   │   │   │       │   ├── CategoryManagementScreen.kt
│       │   │   │   │       │   └── CategoryViewModel.kt
│       │   │   │   │       └── settings/
│       │   │   │   │           ├── SettingsScreen.kt
│       │   │   │   │           └── SettingsViewModel.kt
│       │   │   │   │
│       │   │   │   └── state/
│       │   │   │       ├── UiState.kt
│       │   │   │       └── NavigationEvent.kt
│       │   │   │
│       │   │   ├── core/
│       │   │   │   ├── sms/
│       │   │   │   │   ├── SmsBroadcastReceiver.kt
│       │   │   │   │   ├── SmsService.kt
│       │   │   │   │   ├── SmsPermissionManager.kt
│       │   │   │   │   └── SmsSyncWorker.kt
│       │   │   │   │
│       │   │   │   ├── parser/
│       │   │   │   │   ├── SmsParserEngine.kt
│       │   │   │   │   ├── parser/
│       │   │   │   │   │   ├── BankParser.kt
│       │   │   │   │   │   ├── HdfcParser.kt
│       │   │   │   │   │   ├── IciciParser.kt
│       │   │   │   │   │   ├── SbiParser.kt
│       │   │   │   │   │   ├── AxisParser.kt
│       │   │   │   │   │   ├── KotakParser.kt
│       │   │   │   │   │   ├── IndusIndParser.kt
│       │   │   │   │   │   ├── YesBankParser.kt
│       │   │   │   │   │   └── UpiParser.kt
│       │   │   │   │   ├── RegexPatterns.kt
│       │   │   │   │   ├── ParseResult.kt
│       │   │   │   │   └── ParserConfig.kt
│       │   │   │   │
│       │   │   │   ├── categorization/
│       │   │   │   │   ├── CategorizationEngine.kt
│       │   │   │   │   ├── MerchantCategoryMap.kt
│       │   │   │   │   ├── CategoryLearningEngine.kt
│       │   │   │   │   ├── AmbiguityResolver.kt
│       │   │   │   │   ├── CategoryPredictor.kt
│       │   │   │   │   └── CategoryRules.kt
│       │   │   │   │
│       │   │   │   ├── sync/
│       │   │   │   │   ├── SyncManager.kt
│       │   │   │   │   ├── OfflineFirstStrategy.kt
│       │   │   │   │   ├── ConflictResolver.kt
│       │   │   │   │   └── SyncWorker.kt
│       │   │   │   │
│       │   │   │   └── utils/
│       │   │   │       ├── Logger.kt
│       │   │   │       ├── Constants.kt
│       │   │   │       ├── DateUtils.kt
│       │   │   │       ├── CurrencyUtils.kt
│       │   │   │       └── Validators.kt
│       │   │   │
│       │   │   └── security/
│       │   │       ├── Encryption.kt
│       │   │       ├── BiometricAuth.kt
│       │   │       └── SecurityManager.kt
│       │   │
│       │   └── res/
│       │       ├── values/
│       │       │   ├── strings.xml
│       │       │   ├── colors.xml
│       │       │   ├── dimens.xml
│       │       │   └── styles.xml
│       │       ├── drawable/
│       │       ├── mipmap/
│       │       └── xml/
│       │           ├── backup_rules.xml
│       │           └── network_security_config.xml
│       │
│       └── test/
│           └── java/com/spendwise/
│               ├── parser/
│               │   ├── SmsParserTest.kt
│               │   └── BankParserTest.kt
│               ├── categorization/
│               │   ├── CategorizationEngineTest.kt
│               │   └── LearningEngineTest.kt
│               ├── repository/
│               │   └── TransactionRepositoryTest.kt
│               └── usecase/
│                   └── UseCaseTests.kt
│
├── build.gradle.kts (Root)
├── settings.gradle.kts
├── gradle.properties
├── local.properties
├── .gitignore
└── README.md
```

## Module Organization

### **app/** - Main Application Module
Contains all source code, resources, and tests.

### **Layered Architecture:**

1. **Presentation Layer** - UI (Jetpack Compose)
2. **Domain Layer** - Business Logic (Use Cases)
3. **Data Layer** - Data Access (Repository)
4. **Core Layer** - Cross-cutting concerns (SMS, Parser, Sync)
5. **DI Layer** - Dependency Injection (Hilt)

### **Key Packages:**

| Package | Purpose |
|---------|---------|
| `di/` | Hilt dependency injection modules |
| `data/` | Data access, repositories, mappers |
| `domain/` | Business logic, use cases, models |
| `presentation/` | UI screens, ViewModels, Compose components |
| `core/` | Core services (SMS, Parser, Sync, Categorization) |
| `security/` | Encryption, biometric auth |
| `ui/` | Theme, colors, typography, components |

---

## Database Schema

### **Transaction Table**
```sql
CREATE TABLE transactions (
    id TEXT PRIMARY KEY,
    userId TEXT NOT NULL,
    amount REAL NOT NULL,
    merchantName TEXT NOT NULL,
    bankName TEXT,
    category TEXT NOT NULL,
    paymentMethod TEXT,
    transactionDate LONG NOT NULL,
    description TEXT,
    isAmbiguous BOOLEAN DEFAULT 0,
    confidence FLOAT,
    createdAt LONG NOT NULL,
    updatedAt LONG NOT NULL,
    syncedToCloud BOOLEAN DEFAULT 0,
    FOREIGN KEY(category) REFERENCES categories(id)
);

CREATE INDEX idx_user_date ON transactions(userId, transactionDate);
CREATE INDEX idx_category ON transactions(category);
CREATE INDEX idx_merchant ON transactions(merchantName);
```

### **Category Table**
```sql
CREATE TABLE categories (
    id TEXT PRIMARY KEY,
    userId TEXT NOT NULL,
    name TEXT NOT NULL,
    icon TEXT,
    color TEXT,
    isCustom BOOLEAN DEFAULT 0,
    createdAt LONG NOT NULL,
    budget REAL DEFAULT 0,
    UNIQUE(userId, name)
);
```

### **Merchant Table**
```sql
CREATE TABLE merchants (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL UNIQUE,
    category TEXT NOT NULL,
    confidence FLOAT DEFAULT 0.9,
    transactionCount INT DEFAULT 1,
    lastSeen LONG NOT NULL,
    userLearned BOOLEAN DEFAULT 0,
    FOREIGN KEY(category) REFERENCES categories(id)
);
```

### **Learning Table**
```sql
CREATE TABLE merchantLearning (
    id TEXT PRIMARY KEY,
    userId TEXT NOT NULL,
    merchantId TEXT NOT NULL,
    originalCategory TEXT,
    userSelectedCategory TEXT,
    feedback LONG NOT NULL,
    timestamp LONG NOT NULL,
    FOREIGN KEY(merchantId) REFERENCES merchants(id),
    FOREIGN KEY(originalCategory) REFERENCES categories(id),
    FOREIGN KEY(userSelectedCategory) REFERENCES categories(id)
);
```

---

## Build Configuration

### **Dependencies Overview**

- **Jetpack Compose**: UI framework
- **Room**: Local database
- **Firebase**: Cloud sync, auth, analytics, crashlytics
- **Hilt**: Dependency injection
- **Coroutines**: Async operations
- **Retrofit**: HTTP client (optional for future APIs)
- **WorkManager**: Background jobs
- **DataStore**: Preferences

---

## Technology Stack Summary

| Layer | Technology |
|-------|------------|
| **UI Framework** | Jetpack Compose |
| **Architecture** | MVVM + Clean Architecture |
| **DI** | Hilt |
| **Local Database** | Room + SQLite |
| **Cloud** | Firebase (Realtime DB, Storage, Auth) |
| **Async** | Kotlin Coroutines + Flow |
| **Background Jobs** | WorkManager |
| **Preferences** | DataStore |
| **Analytics** | Firebase Analytics |
| **Crash Reporting** | Firebase Crashlytics |
| **Authentication** | Firebase Auth + Google Sign-In |
| **Language** | Kotlin |
| **Build Tool** | Gradle (Kotlin DSL) |

