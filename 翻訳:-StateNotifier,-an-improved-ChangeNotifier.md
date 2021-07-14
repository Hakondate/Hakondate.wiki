> 元記事: [StateNotifier, an improved ChangeNotifier](https://dev.to/marcossevilla/statenotifier-an-improved-changenotifier-3f84)

Flutterを使い始めたばかりの人でも、数年使っている人でも、必ず出てきて、その周りには千差万別の視点があるテーマがあります：ステート管理です。

状態管理はFlutterでは不可欠です。多くの人がアーキテクチャと混同したり、アーキテクチャが特定のステートハンドラに依存していると考えたりしています。しかし、実際には、ステート管理は、プロジェクトが持つことのできる優れたアーキテクチャのごく一部です。

これまでにもこのテーマについては十分に語ってきましたので、私が行ったこれらの講演への参照を残しておきましょう。

- FlutterのSix Paths of State（そう、NARUTOへの言及です）。これは、Flutterで状態を管理するためのさまざまな選択肢を熟考し、あなたの生活をより快適にするものを選択するのに役立ちます。
- ステート管理＋アーキテクチャの話。アプリの状態管理がアプリのアーキテクチャの中でどのような役割を果たしているかを確認するのに役立ち、Six Paths of Stateの批評にもなります。
> 😓 私が引用したり、視聴を勧めたりするビデオは、私の母語であるスペイン語で書かれています。その点はお詫びします。

## まず第一に、プロバイダ
Providerパッケージは、ステートマネージャーではなく、InheritedWidgetをより使いやすくしたものです。もしInheritedWidgetについて何も知らないのであれば、こちらのビデオをご覧ください。

簡単に言うと、Providerはクラスを扱うためにInheritedWidgetsを使用することができます。つまり、Providerはウィジェット間のコミュニケーションのためのツールであり、状態管理のためのものではありません。

もしこの瞬間に、あなたが持っていたProviderの概念を破壊しているとしたら、私の使命は達成されたことになります。あなたを混乱させるのではなく、この記事の主題であるStateNotifierの理由をよりよく理解してもらうための計画です。そのためには、落ち着いてください。

プロバイダ自体は、InheritedWidgetがそうであるように、情報を提供してくれます。しかし、ステートマネージャは、Providerが持っているそのデータを格納するクラスです。分かりましたか？

> ☝️
> BLoC → BLoCパターン
> Bloc → BLoCを実装した状態を管理するライブラリ
> flutter_bloc → BlocとFlutterを連携させるためのウィジェットを含むパッケージ

私はこれらのクラスをBLoCまたはビジネスロジックコンポーネントと呼んでいます。BLoCは、データアクセスクラス（サービスやリポジトリ）を介して、外部のデータソース（APIなど）とやりとりしながら、その情報を管理する役割を担います。基本的には、BLoCパターンに従っています。

Providerで使用されるクラスは、通常、ChangeNotifier、ValueNotifier、またはこれらを拡張したカスタムクラスです。これらのクラスは、その名前が示すように、（Providerを通して）プロパティを消費している他の人（ウィジェットを含む）に通知するクラスです。これは最も典型的で、Flutterで状態を扱う最もシンプルで初期的な方法の一つです。

> はっきりさせておきますが、ロジック・コンポーネントとユーザー・インターフェースの通信にプロバイダーを使うパッケージは他にもあります。
> 
> そのうちのいくつかはblocとmobxです。

## こんにちは StateNotifier
StateNotifierはロジック・コンポーネントとして機能するもう一つのタイプのクラスで、ValueNotifierの「再実装」ですが、Flutterに依存しないという違いがあります。

ValueNotifierの機能を抽象化したこのパッケージは、私たちが望んだように、Flutterに依存せずにロジックを再利用する力を与えてくれます。さらに、Providerとの統合性も高く、同じ作者によって作られているからです。

flutter_blocとその構造について多くを学んだ後、ステートをクラスとして扱うことがいかに便利で、Blocの現在のステートに基づいてウィジェットをモジュール化するのに役立つかを理解しました。

StateNotifierには、以下のようなBlocに似たものがあります。

- ベースコンストラクタでの初期状態。
- メソッドによる状態の変更（BlocよりもCubitに近い）。
> 違いとしては、StateNotifierはprotected変数のstate(ValueNotifierのvalueに相当)に状態を代入するのに対し、Blocはyieldという言葉を使って状態を発するため、ストリームデータにはStreamsを使用しています。

## StateNotifierの使い方
1. 依存関係を注入します。
```
# * if you use Provider
provider: ^4.3.3
state_notifier: ^0.6.0
flutter_state_notifier: ^0.6.1

# * if you use Riverpod, already includes state_notifier
flutter_riverpod: ^0.12.2

# use the latest versions of these dependencies or 
# the ones compatible with the rest of your project
```

2. 状態を作成します。
```
abstract class UserState { }

class UserNotLogged extends UserState { }

class UserLogged extends UserState {
    UserLogged({@required this.user});
    final User user;
}
```

3. StateNotifierを作成します。
```
class UserStateNotifier extends StateNotifier<UserState> {
// we create our initial state by passing it to super, 
// just like Bloc
UserStateNotifier() : super(UserNotLogged());

// we change state assigning a new
// one to the state property
void logIn(User user) => state = UserLogged(user: user);
}
```

4. 私たちはUIでBLoC（StateNotifier）を消費します。
```
/// * if you use Provider

void main() => runApp(
    StateNotifierProvider<UserStateNotifier, UserState>(
        create: (_) => UserStateNotifier(),
            child: MyApp(),
        ),
);

...

class MyWidget extends StatelessWidget {
  @override
  Widget build(BuildContext context) {

        final userState = context.watch<UserStateNotifier>();

    return Scaffold(
      body: Center(
        child: Text('${userState.runtimeType}'),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          context.read<UserStateNotifier>().logIn(User());
        },
      ),
    );
  }
}
```

そして、これがChangeNotifierやValueNotifierの代わりにStateNotifierを使い始める方法の簡単な例です。

別のflutter_state_notifierパッケージが使われているのがわかります。blocやflutter_blocのような他のパッケージと同様に、flutterという接頭辞のついたパッケージも含まれています。これは、他のパッケージをユーザーインターフェイスに統合するのに便利なウィジェットが含まれているものです。ここでは、StateNotifierProviderクラスを使用しています。

## より良い状態の作成
前編のステップ2では、継承によってどのクラスでも使用できる抽象的なステートを作成しました。これはBlocで初めて見た手法で、定義されたイベントがBLoCの現在の状態を変化させるというものです。例で見たように、抽象的な状態を継承した状態を送信することをBLoCで定義しているので、とても良いです。

StateNotifierでは、特定のタイプのデータ（私たちの抽象的な状態）を渡し、必要に応じてそれを代入する場合に優れています。

しかし、この方法の問題点は、いくつかの可能な状態がある場合、少し遅くなり、定型的なコードを書いてしまうことです。そこで、StateNotifierと相性の良いFreezedというパッケージを用意しました。

Freezed unionを使ってコードを単純化すると、次のようになります...
```
import 'package:freezed_annotation/freezed_annotation.dart';

part 'user_state.freezed.dart';

@freezed
abstract class UserState with _$UserState {
  const factory UserState(User user) = UserLogged;
  const factory UserState.notLogged() = UserNotLogged;
}
```
上のコードを自動生成する方法やその意味など、Freezedについてもっと知りたい方は、このパッケージについての私の記事をこちらで読むことをお勧めします。

## Goodbye ChangeNotifier / ValueNotifier?
そうではありません。

Provider、StateNotifier、Freezedの作者であるRémi Rousseletは、ChangeNotifierを改善するためにFlutterの公式リポジトリを維持し、プルリクエストを作成した。

![](https://res.cloudinary.com/practicaldev/image/fetch/s--kDULZ2Qj--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://pbs.twimg.com/media/Efa7eNEXgAAAPdc.jpg)
![](https://res.cloudinary.com/practicaldev/image/fetch/s--bF6euZ7R--/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://pbs.twimg.com/media/EgXhq35XYAc_6Lf.jpg)

なので、StateNotifierが後継機ということではありません。いつも通りです。

それはあなたが選ぶことのできるもう一つの選択肢です。

私は個人的にStateNotifierをProviderの書き換えであるRiverpodと一緒に使っていますが、Riverpodにはデフォルトで含まれているので、この組み合わせはとても気に入っています。flutter_blocがやっているようなステートの扱いはとても便利で、コードをより予測しやすくしてくれます（これはとても良いことです）。これらのことに加えて、状態の割り当ての構文がよりシンプルになり、その放出が容易になりました。