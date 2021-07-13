> 元記事：[Riverpod: Rewriting Provider](https://dev.to/marcossevilla/riverpod-rewriting-provider-359n)

Flutterに関するコンテンツのほとんどが状態管理に関するものだと言っても過言ではないと思います。クライアントサイドのリアクティブなフレームワークであるFlutterは、その誕生以来、ステートの概念を統合してきた。しかし、複雑なプロジェクトを行う場合、setStateでは問題を解決できないため、ステート・マネージャーが存在する。

Flutterの最もポピュラーな状態管理ツールはProviderです。私が言っているのではなく、科学がそう言っているのです。  
![](https://res.cloudinary.com/practicaldev/image/fetch/s---tZadJPU--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/atkm37y423br607dvf9m.png)

これに続くのがBlocのようなパッケージで、同じProviderに依存しているものさえあります。

Providerについては、StateNotifierの記事で重要と思われる点をすでに明らかにしているので、ここでは多くを語らないことにします。

しかし...Riverpodとは何か、そしてなぜ私がこれほど好きなのか？

## 原因
StateNotifierの記事で、ProviderはInheritedWidgetを簡単に使えるようにするツールだと説明しました。InheritedWidgetとは、Flutterでウィジェットツリーの子にプロパティへのアクセスを与えるクラスです。

このInheritedWidgetとの関係のために、Provider自体には多くの問題があります。

まず、同じタイプのプロバイダを2つ作ることはできません。アプリの異なるモジュールで同様のロジックを処理するために、2つの別々のオブジェクトを作成したいクラスがある場合、InheritedWidgetがツリーで特定のデータタイプ（またはクラス）を探しているため、それは不可能です。また、Providersも見つからず、コンパイル時に回避できたはずのランタイムエラーが発生してしまいます。これは大変です。

プロバイダの組み合わせは面倒で、必要以上に複雑になり、同じ異常なInheritedWidgetの操作から予期せぬエラーが発生することもあります。ProxyProviderやChangeNotifierProxyProviderを使って、プロバイダに他のプロバイダの変更を認識させ、そのロジックに反応させるのが一般的な方法ですが、これらは同期や構文の面で最良の選択肢とは言えず（非常にネスト化してしまいます）、依存関係の注入であり、イベントのリスナーとは言えません。第二の課題です。

最後に、InheritedWidgetはFlutterに依存しており、ビジネスロジックを別のパッケージにカプセル化し、ユーザーインターフェースのSDKから独立したロジックで関心事の分離を維持したい場合には最適ではありません。三振......というわけではありませんが、改善の余地はたくさんあると思いますか？

## 効果
これらの問題を解決するために、Providerの作者であるRémi Rousseletは、InheritedWidgetをゼロから作り直し、Riverpodを開発しました。

Riverpodは現在、製品として使用できる安定したバージョンになっていますが、それは実験的なプロジェクトであり、まだProviderの公式な代替とはなりません。

このリンクでは、Rémi氏によるRiverpodの状況を見ることができます。

簡単に言うと、RiverpodはFlutterに依存していないので、InheritedWidgetにも依存していません。Providerを組み合わせて、その変更を聞いて反応することができ、コンパイル段階から信頼できるコードを保証します。

そう、これはProviderの問題を解決するものであり、私に言わせればとても良いものだ。

それでは、実際に動作しているところを見てみましょう。また、Providerと同等のものも見てみましょう。

### どのパッケージを使えばいいのか

pub.devで検索すると、Riverpodの3つのバージョンを見つけることができますが、それぞれの機能を説明します。

- riverpod - Riverpodのコア、Flutterに依存せずに使用するための基本的な機能が含まれています。グラフィカル・インターフェース以外のビジネス・ロジック・レイヤーのパッケージを作成する場合は、これを使用します。
- flutter_riverpod - Riverpodのコアに加えて、ロジックとインターフェースをリンクさせるために使用されるすべてのクラスとウィジェットを含み、Flutterに依存しています。プロジェクトがすでにFlutterを必要としており、ロジックをプロジェクト外の別のパッケージに分離していない場合に使用しなければならないものです。プロジェクトをどのように構成するかによって、最も一般的なものになります。
- hooks_riverpod - Riverpodのコアと、flutter_hooksと組み合わせて使用するために必要な機能が含まれており、依存関係として追加する必要があります。プロジェクトでフックを使用して、グラフィカルインターフェースでコードを簡素化し、Riverpodで状態にアクセスする場合に使用します。この記事では、このパッケージについてあまり深くは説明しません。
また、わかりにくかったかもしれませんが、この画像はドキュメントの中で、よりグラフィックにするためのものです。

![](https://res.cloudinary.com/practicaldev/image/fetch/s--c9z4dqEm--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/11nfppj1dee9m5gekyb4.png)

## ProviderからRiverpodへの移行
### マルチプロバイダからプロバイダスコープへ
当初、ウィジェット・ツリーにプロバイダを挿入したい場合、次のようにしていました。
```
void main() {
  runApp(
    MultiProvider(
      providers: [
        Provider(create: (_) => MyProvider()),
      ],
      child: MyApp(),
    ),
  );
}
```
プロバイダのリストは、マルチプロバイダ、シングルプロバイダ、ChangeNotifierProviderのいずれかによって異なります。このようにして、ウィジェット・ツリーのどこでロジック・ホルダーを使用できるかを決定する範囲が与えられます。

Riverpodでは、ProviderはProviderScopeと呼ばれるグローバル・スコープで消費できるグローバル変数とみなすことができ、このスコープはツリー内で必要に応じて上書きすることができます。
```
void main() {
  runApp(
    ProviderScope(
      child: MyApp(),
    ),
  );
}
```
### プロバイダの新たな作成方法
いったんProviderScopeが宣言されると、その下で任意のProviderを使用することができます。では、どのようにしてProviderを作るかを見てみましょう。

Providerの場合、ChangeNotifier、StateNotifier、または独自のリポジトリやサービスクラスを継承したクラスを作成します。RiverpodにはデフォルトでStateNotifierが搭載されているので、この代替手段を実装するのが良いでしょう。また、Providerにはもっと多くの種類があります。
```
class NamesNotifier extends StateNotifier<List<String>> {
  NamesNotifier([List<String>? initialNames]) : super(initialNames ?? []);

  void add(String newName) {
    state = [...state, newName];
  }
}
```
このNamesNotifierはProviderでもRiverpodでも使用することができます。なぜなら、ロジックコンポーネントはパッケージの影響を受けず、このコンポーネントを使用するためにウィジェットツリーに組み込むことがすでに行われているからです。

Providerではstate_notifierとflutter_state_notifierのパッケージを含める必要がありますが、Riverpodではflutter_riverpodにConsumerWidget(ProviderのConsumer widgetに相当しますが、StatelessWidgetに近い使い方をします)が含まれているので、これらのパッケージは必要ありません。

> パッケージのコアは riverpod と state_notifier にあり、flutter という接頭辞がついているだけで同じ名前の他のパッケージには、これらのパッケージのロジックをインターフェイスで伝えるためのウィジェットが含まれていることを簡単に説明します。

RiverpodでStateNotifierProviderを作るには、次のようにします。
```
final myProvider = Provider((ref) => MyProvider());
```
そして、RiverpodでStateNotifierProviderを作成するには、次のようになります。
```
final namesNotifierProvider = StateNotifierProvider((_) => NamesNotifier());
```
一度宣言されたプロバイダは、それがどのファイルにあっても、ProviderScopeの中にあり、ProviderReferenceを介して必要なところで利用できます。

この構文を少し分析してみてほしい。

1. 最終変数として宣言しています。
1. プロバイダはクラスProviderで作成され、クラスを返すコールバック関数を含んでいます。注意：この関数は後で大いに役立つだろう。
1. このコールバック関数は、Providerを作成する際に使用するために、ProviderReference型の変数（refと呼ぶ）を返します。
1. このref変数は、RiverpodのProviderのBuildContextに相当します。この変数を使って、ツリー内の他のProviderにアクセスすることができますし、Providerの作成時にもアクセスすることができます。

彼をFlutterから切り離すことがなぜ良いのか分かるだろうか？もうBuildContextは必要ないのだ。

### グラフィカル・インターフェースでのプロバイダーの使用
プロバイダは、InheritedWidgetなので、プロバイダにアクセスするために、任意のウィジェットのbuild()メソッドのBuildContextを使用します。

これには2つの方法があります...

- ConsumerWidget.BuildContextを使用する。
```
class WidgetToShowNames extends ConsumerWidget {
  @override
  Widget build(BuildContext context, ScopedReader watch) {
    final names = watch(namesNotifier.state);

    return ListView.builder(
      itemCount: names.length,
      itemBuilder: (_, index) {
        final name = names[index];
        return Text(name);
      }
    );
  }
}
```
- Consumerウィジェットを使用します。
```
class WidgetToShowNames extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Consumer(
      builder: (_, watch, __) {
        final List<String> names = watch(namesNotifier).state;

        return ListView.builder(
          itemCount: names.length,
          itemBuilder: (_, index) {
            final name = names[index];
            return Text(name);
          }
        );
      },
    );
  }
}
```
このConsumerWidgetはStatelessWidgetとよく似ていますが、build()メソッドのパラメータとしてScheduledReaderを追加しています。この新しいパラメータにより、作成したプロバイダにアクセスして、その変更を監視することができます。

同様に、Consumer widgetと一緒にStatelessWidgetを使うこともできます。このWidgetはProviderと同じように動作しますが、同じタイプのProviderが複数存在する可能性があり、タイプを送信しても希望の値が得られることが保証されないため、定義したタイプの代わりにSchedopedReaderが与えられます。

> 💡 「マルコスのおすすめ」のこのセクションでは...
> 
> 私はConsumerWidgetを使っています。なぜなら、Consumerでさらにウィジェットをネストするのは好きではないし、コードはより読みやすくなり、StatelessWidget、StatefulWidget、ConsumerWidgetにウィジェットを分類することで、どこでProviderが使われているかを見つけるのが簡単になるからです。

### プロバイダの組み合わせ
Riverpodがプロバイダの問題を解決する一つの方法は、プロバイダ間のコミュニケーションを容易にすることです。これは、ProviderReferenceによって実現されています。

プロバイダを作成すると、デフォルトで、その参照にある別のプロバイダとの組み合わせが可能になります。このようにして、プロバイダの依存関係を注入し、その変更に基づいて動作を確立することができます。
```
final tokenProvider = StateProvider<String>((_) => '');

final authenticateUser = FutureProvider<void>(
  (ref) async {
    final authResult = await ref.read(authProvider).login();
    ref.read(tokenProvider).state = authResult.token;
  },
);
```
認証機能を持つプロバイダを authProvider と呼び、その login() メソッドを使用してアクセストークンを返すとします。このトークンを使ってtokenProviderの状態を更新すると、その値が保存され、他のクエリで使用できるようになります。

え？StateProviderとFutureProviderってなんですか？そんなこと言われても...。

## すべてはプロバイダ
ご覧のように、Providerには多くの種類があり、Riverpodを使っているとどこにでも出てくる言葉である。

Flutterがフレームワーク内のすべてのものをウィジェットとみなすように言っているように、Riverpodではすべてのものをプロバイダとみなすことを提案します。プロバイダには、関数（関数自体で作られている）、状態変数、グローバル変数（文字通り）などがある。

### プロバイダの種類
これまでに最も一般的で使用されているプロバイダの種類を紹介します。

- StateProvider - 外部から変更可能な値を公開します。先ほどの例で見たように、state変数を通して状態にアクセスし、それを変更することができます。ValueNotifierとよく似ています。
- FutureProvider - 非同期の値またはAsyncValueを構築し、通常のFutureの操作を行います。非同期呼び出しから来た値の例で見たように、データを取得するメソッドが非同期であるサービスからデータをロードし、それをStateProviderに保存するのに便利です。
- StreamProvider - Streamの最後の値を作成して公開します。Firebaseや、イベントをStreamで解釈できる他のAPIとのリアルタイムなコミュニケーションに最適です。
- StateNotifierProvider - StateNotifierを作成し、その状態を公開します。ロジック・コンポーネントに最もよく使われ、通常はパブリック・メソッドによって変更されるプライベート・プロパティであるステートに簡単にアクセスできるようになります。
- ScopedProvider - プロジェクトのどこかで異なる動作をするProvider<T>(任意のタイプ)を定義します。ProviderScopeのoverridesプロパティと一緒に使用され、このScopedProviderが修正されるスコープを定義します。
- ProviderFamily - このタイプのプロバイダはモディファイアであり、上記のすべてのプロバイダが使用できます。それ自体は、プロバイダの作成に関与する追加のパラメータ（Stringなど）を定義します。
```
final usersFamily = FutureProvider.family<User, String>(
    (ref, id) async => dio.get('https://my_api.dev/users/$id');
);
```
- AutoDisposeProvider - プロバイダを自動的にdispose()することができるもう一つのモディファイアで、プロバイダが使用されているウィジェットが破棄されたときに、状態を削除することができます。
```
final numbersProvider = StreamProvider.autoDispose(
    (ref) {
      final streamController = StreamController<int>();

      ref.onDispose(() {
        streamController.close();
      });

      return streamController.stream;
    },
);
```

## ベストプラクティス
### プロバイダの構造について
Riverpodは、アプリの状態からエフェメラルな状態まで、さまざまなタイプのProviderで多くのユースケースをカバーしているという特徴があります。

問題は、Providerをどのように構成するかについてのガイドがないことで、私は常にロジックをうまく分離することを推奨しています。

私の個人的なルールをまとめてみました。

- プロジェクトフォルダを機能性（フィーチャー）とコアで分ける。
- コアでは、/providersフォルダを使用し、アプリの複数の部分で使用する予定の各プロバイダをファイルに分けます。例えば、私のプロジェクトのコアでは、プロバイダと一緒にpackage_infoを常に使用しています。
- 特定の機能の中では、/logicフォルダにすべてのProviderを入れるようにしています。
- 私は機能性のために1つ以上のロジックホルダー（StateNotifier）を持っていません。
- ロジックでは、ステート、ロジックホルダー、プロバイダーをそれぞれ別のファイルに分けています。

先ほどのルールでは、次のようなフォルダ構造になっています。

![](https://res.cloudinary.com/practicaldev/image/fetch/s--jJPWUOZJ--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://dev-to-uploads.s3.amazonaws.com/uploads/articles/s8p463a6rvfz7sr1r75l.png)

## いくつかの注意点
リバーポッドの欠点や注意点がないか、ずっと考えていました。正直なところ、客観的に見て、あまり多くのものは見つかりませんでしたし、見つかったものも致命的なものではありませんでした。

Riverpodは見ての通り、すでに安定した段階にあります。これからあなたのプロジェクトに導入することができますし、あえて言うならば、Providerよりも良い選択肢かもしれません。使いこなすのに時間がかかるパッケージですが、いったん使いこなせば非常に有能なツールになります。

また、Providerはまだ多くのニーズを解決しているので、まだProviderの代わりにはならないということも明確にしています。私にとっては、より多くの開発者がRiverpodをマスターし、それが解決する問題が理解されるようになれば、Riverpodが新しい標準となるでしょう。なぜならば、多くの人がProviderの欠点を示すシナリオをまだ見つけていないからです。