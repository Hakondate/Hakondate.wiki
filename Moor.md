# 概要
SQLiteとMoorについての概要と，はこんだて内での使い方について記述する

# SQLite
[SQLite](https://www.sqlite.org/index.html)はモバイル端末内で完結するデータベース．  
はこんだてでは，リモートリポジトリから取得したデータを保存するために利用している．保存データは以下の2点が中心．
1. 献立データ：登録学校の献立データを取得
2. 学校データ：登録の際に全学校データが必要になるため

基本的に，SQLiteはSQLがそのまま使える．また，よりシンプルに安全にデータを管理するために[Moor](https://moor.simonbinder.eu/)というパッケージを用いている．

# Moor
Flutterにおいて，SQLiteを管理するパッケージ．SQLiteに関する全ての操作はMoorを通して行う．  
正直言って色々足りていない部分はあるが，カスタマイズもまぁまぁできるため，機能として実装されていない部分はここで補う．

# Moor利用方法
## 基本方針
Moorを使う上での簡単な流れを先に説明する．大体以下の流れに従って実装すれば良い．
1. パッケージのインストール
2. テーブル設計
3. 管理・操作クラスの実装
4. 操作関数の実装(INSERT/SELECT/DELETE/UPDATE)
5. テーブル定義の修正
6. 関数の追加・修正
7. 5,6の繰り返し

## テーブル設計
基本的に事前に設計したテーブルをSQLiteで定義しようとすると，Moorでも定義が簡単にできる．  
これに関しては[公式ページ](https://moor.simonbinder.eu/docs/getting-started/starting_with_sql/#declaring-tables-and-queries)がかなりわかりやすいので大いに参考にして良い．  
はこんだての献立テーブルを例に軽く解説．
```
@DataClassName('MenusSchema')                  // @DataClassNameアノテーションをつけることで各スキーマを表すクラス名を定義できる
class MenusTable extends Table {               // 必ずTableを継承する
  IntColumn get id => integer()();             // 一意のID integer().autoIncrement()()とすることで自動振り分け+主キー設定ができる
                                                   (ここではIDを指定したかったのでそうしてない)
  DateTimeColumn get day => dateTime()();      // DateTime型も普通に定義できる(内部処理としてUNIX標準時が利用されていることに注意)
  IntColumn get schoolId => integer()();
  TextColumn get event => text().nullable()(); // Nullを許容する場合は.nullable()()を付与

  @override
  Set<Column> get primaryKey => {id};          // 明示的に主キーを選択する(複数選択も可能)

  @override
  List<String> get customConstraints => [      // ここでカスタムのテーブル設計ができる(各カラム名がスネークケースになっていることに注意)
    'FOREIGN KEY(school_id) REFERENCES schools_table(id)'  // 外部キーの設定を行なっている(はこんだて内ではほかにUNIQUE制約等を記述)
  ];
}
```

## 管理・操作クラスの実装
テーブル設計を行った後は，そのテーブルを操作するクラスを作る必要がある．これもはこんだてのコードベースで解説する．  
まず，ここまで書く．
```
part 'database_manager.g.dart';  // 自動生成を行うので，そのファイル名を指定する

LazyDatabase _openConnection() { // DBとのコネクションを繋ぐ関数，ファイルの場所だけ要確認で後はコピペでおk
  return LazyDatabase(() async {
    final _dbFolder = await getApplicationDocumentsDirectory();
    final _file = File(p.join(_dbFolder.path, 'db.sqlite')); // SQLファイルの置き場所
    return VmDatabase(_file);
  });
}

final DatabaseManager databaseManager = DatabaseManager(); // シングルトンで処理したいのでここで変数定義

@UseMoor(tables: [ // @UseMoorアノテーションでMoorを識別，tables配列にこのDBmanagerで使うテーブルを定義
  SchoolsTable,
  MenusTable,
  MenuDishesTable,
  DishesTable,
  DishFoodstuffsTable,
  FoodstuffsTable,
])
class DatabaseManager extends _$DatabaseManager { // _$XXXを継承
  DatabaseManager() : super(_openConnection());   // _openConnectionを行いながら継承先のコンストラクタを呼ぶ
}
```
ここまで実装したら，色々エラーが吐かれていると思うが`flutter pub run build_runner build`することでファイルの生成とエラー解消ができる．  
その後にDatabaseManagerの内部実装を行う．

## 操作関数の実装
操作系統はSQLの理解ができていれば問題なく読めると思う．また，[公式ページ](https://moor.simonbinder.eu/docs/getting-started/writing_queries/)を参考にすることで実装もできる．  
ただ，Moorでカバーできない部分もあるのでそこだけ解説する．
1. UNIQUE制約  
UNIQUE制約自体はテーブル定義の時点で行えるが，UNIQUE制約によるエラーのみを検知することができない(主キーによる競合は検知できる)．  
よって，はこんだて内ではINSERT前にSELECTを行うことでUNIQUE制約による競合を解消している．  
    ```
    final DishesSchema? _conflictSchema = await (select(dishesTable)..where((t) => // 競合データの検索
        t.name.equals(entry.name.value))).getSingleOrNull();
    if (_conflictSchema != null) return _conflictSchema.id;  // 競合データが存在した場合はそのIDを返して処理を終了させる
    ```
2. 一部上書き  
データの更新などがあった場合に一部だけを上書きする処理が必要になる．
    ```
    return await (update(dishesTable)..where((t) =>
          t.name.equals(entry.name.value))).write(DishesTableCompanion(category: entry.category));
    ```
    一部だけを指定してwriteすることで上書きできる．