ノードジェネレータ
----
ノードジェネレータは、SwaggerおよびファンクションノードのソースコードなどからNode-REDのノードを生成するためのコマンドラインツールです。
このツールを使用すると、ノード開発者はNode-REDノードの実装時間を大幅に短縮できます。

## 利用ケース
Node-REDは、フローライブラリ上の既存のノードを使用し、コーディングすることなく迅速な開発ができることが利点です。
一方、独自の処理を実現するために、Node-REDユーザがノードを開発すると、JavaScriptとHTMLのコーディングに時間がかかり、Node-REDの迅速な開発ができる利点が薄れてしまいます。
この問題を解決するために、ノードジェネレータはコーディングなしで独自のノードを自動生成し、パッケージ化します。
ノードジェネレータには4つの利用ケースがあります。

#### (1) クラウドサービスへの接続
httpリクエストノードは、REST API経由でクラウドサービスに簡単に接続できます。
しかし、マーケティングの観点から考えると、httpリスエストの代替として、クラウドサービス向けに専用に独自に開発したノードを公開することは、クラウドサービスのユーザ数を増やすために効果的です。
なぜなら、クラウドサービスとの接続方法を詳細に解説したのノードプロパティ、ノード情報、ドキュメントがユーザビリティに貢献するためです。
一般的に、クラウドサービスプロバイダは、ユーザーがSwagger UIでREST APIをテストできるよう、Swagger定義を公開しています。
ノードジェネレータは、このSwagger定義を使用して、クラウドサービスへの接続用のノードを作成します。
したがって、クラウドサービスプロバイダーは、ノード開発コストなしで独自のノードを公開できるようになります。

#### (2) ファンクションノードを独自のノードとして再利用
Node-REDユーザは、ファンクションノードにJavaScriptコードを記述し、簡単な処理を動作させています。
しかし、試行錯誤を繰り返す開発を行い、フローを徐々に改善すると、大量のJavaScriptコードをファンクションノードに追加してしまうことがあります。
この時、ファンクションノードに便利な機能が備わっている場合、他のNode-REDユーザにこのファンクションノードを共有し、再利用をしてほしいというニーズが挙がってきます。なぜなら、ノードを再利用することで、他のNode-REDユーザは同じ機能を作成する必要がなく、フローの開発に集中できるためです。
ノードジェネレータは、この様なニーズを満たすために、既存のファンクションノードから独自のノードの開発する作業を助けます。

#### (3) サブフローを独自のノードとして再利用（将来機能）
他のNode-REDユーザーとフローを共有するには、サブフローの単位で行うことが最適です。
将来、ノードジェネレータは、サブフローから独自のノードを作成する機能をサポートします。
Node-REDユーザは、サブフローを独自のノードとしてカプセル化できるようになります。
たとえば、認証ヘッダーを持つテンプレートノードとURLを持つhttp要求ノードは、多くのNode-REDユーザーがクラウドサービスに接続するために使用する典型的なペアです。
ノードジェネレータは、フローを含むサブフローから独自のノードを生成することができきます。 そして、Node-REDユーザは、フローライブラリを介して、生成したノードを他のNode-REDユーザと容易に共有できます。

#### (4) デバイスへの接続（将来機能）
Web of Things（WoT）は、IoTデバイスを接続するための標準仕様です。
ノードジェネレータはWeb of Thingsの記述から独自のノードを作成することを支援します。
現在のところ、GitHub上にプロトタイプ実装の[スライド](https://github.com/w3c/wot/blob/master/plugfest/2018-bundang/images/Plugfest-Bundang-WoT.pdf)と[スクリーンショット](https://github.com/w3c/wot/blob/master/plugfest/2018-bundang/result-hitachi.md)があります。

## ノードパッケージに含まれる生成ファイル
ノードジェネレータによって自動生成されるノードパッケージの典型的なディレクトリ構造は以下の通りです。
Node-REDユーザは、自動生成されたノードをローカルNode-RED環境にインストールしたり、追加開発なくフローライブラリに公開したりすることができます。

    - node.js         <- JavaScript file for node processing
    - node.html       <- HTML file for node property UI
    - icons
       |-icon.png     <- Icon file for node
    - package.json    <- node package information
    - README.md       <- Explanation file for node package
    - LICENSE         <- License description of node
    - test
       |-node_spec.js <- Test case for node
    - locales
       \-en-US
          \-node.json <- Message catalog for English language
       \-ja
          \-node.json <- Message catalog for Japanese language
       \-zh-CN
          \-node.json <- Message catalog for Chinese language
       \-de-DE
          \-node.json <- Message catalog for German language

## ノードジェネレータの使い方
ノードジェネレータをローカル環境にインストールするには、コマンドプロンプト（Windows）またはターミナル（macOS / Linux）で次の「npm install」コマンドを入力する必要があります。
コマンド実行にはroot権限が必要なので、macOSまたはLinux環境では "npm install"コマンドの前に "sudo"が必要です。

    npm install -g node-red-nodegen

ノードジェネレータの現在のバージョンは、ファイクションノードとSwagger定義をソースファイルとしてサポートしています。
ノードジェネレータのコマンド、node-red-nodegenは、以下のようにコマンドの引数で指定されたファイルをノードに変換します。

    node-red-nodegen \<source file\> -> The command tool outputs the node from the source file

次のドキュメントでは、2種類のソースファイルからノードを作成する方法の詳細について説明しています。

 - [Swagger定義からノードを作成する方法](#how-to-create-node-from-swagger-definition)
 - [ファンクションノードからノードを作成する方法](#how-to-create-node-from-function-node)

<a name="how-to-create-node-from-swagger-definition"></a>
## Swagger定義からノードを作成する方法
node-red-nodegenコマンドの最初の引数としてSwagger定義のURLまたはファイルパスを指定することができます。

(1) node-red-nodegenコマンドを使用してノードを生成する

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json

Node-REDユーザは、通常、追加の手順を使用して、生成されたノードをNode-REDフローエディタのパレットにインポートします。

(2) 生成されたノードのディレクトリにディレクトリを変更する

    cd node-red-contrib-swagger-petstore

(3) シンボリックリンクを準備する

    sudo npm link

(4) ディレクトリをNode-REDのホームディレクトリに変更します（通常、ノード-REDホームディレクトリはホームディレクトリの下の".node-red"です）

    cd ~/.node-red

(5) シンボリックリンクを作成する

    npm link node-red-contrib-swagger-petstore

(6) Node-REDを起動する

    node-red

Node-REDを起動すると、Node-REDフローエディタのパレットに生成されたノードが表示されます。
生成されたノードをカスタマイズする場合は、次の手順が役立ちます。

#### モジュール名
ノードジェネレータは、モジュール名のデフォルトプレフィックスとして "node-red-contrib-"を使用します。
したがって、ノード名が "swagger-petstore"の場合、モジュール名は "node-red-contrib-swagger-petstore"となります。
デフォルトのモジュール名を変更したい場合は、--moduleまたは--prefixオプションを使用してモジュール名を指定できます。

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --module node-red-node-swagger-petstore
    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --prefix node-red-node

#### ノード名
Swagger定義から生成されたノードの場合、Swagger定義の "info.title"値が生成ノードの名前として使用されます。
ノードジェネレータは、npmモジュールとNode-REDノードで利用できる適切な名前を変換するために、大文字とスペースをハイフンに置き換えます。

##### Swagger定義の例
```
{
  "swagger": "2.0",
  "info": {
    "description": "This is a sample server Petstore server.",
    "version": "1.0.0",
    "title": "Swagger Petstore",  <- Node generator converts this value to "swagger-petstore" and uses it as node name.
    "license": {
      "name": "Apache 2.0",
      "url": "http://www.apache.org/licenses/LICENSE-2.0.html"
    }
  },
  "host": "petstore.swagger.io",
  "basePath": "/v2",
  ...
}
```

デフォルト名を変更する場合は、--nameオプションを使用してノード名を設定できます。
特に、"info.title"の値にアルファベットと数字の代わりに2バイト文字が含まれる場合、ノードジェネレータがノードを正しく作成できないため、--nameオプションを使用してノード名を指定する必要があります。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --name new-node-name

#### バージョン
デフォルトでは、ノードジェネレータはモジュールバージョンとして "info.version"値を使用します。

##### Swagger定義の例
```
{
  "swagger": "2.0",
  "info": {
    "description": "This is a sample server Petstore server.",
    "version": "1.0.0",  <- Node generator uses this version number as the module version.
    "title": "Swagger Petstore",
    "license": {
      "name": "Apache 2.0",
      "url": "http://www.apache.org/licenses/LICENSE-2.0.html"
    }
  },
  "host": "petstore.swagger.io",
  "basePath": "/v2",
  ...
}
```

Swagger定義のバージョンをインクリメントせずにモジュールのバージョンを更新する場合は、--versionオプションを指定する必要があります。
特に、生成されたノードを2回目にフローライブラリに公開する場合、--versionオプションを指定してモジュールのバージョンを更新する必要があります。

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --version 0.0.2

#### キーワード
--keywordsは、フローライブラリ上のモジュールのキーワードのために用いる便利なオプションです。
フローライブラリのWebサイトで、訪問者はこのキーワードを使用してモジュールを検索します。
たとえば、 "petstore"をキーワードとして使用する場合は、--keywordsオプションを使用して単語を指定できます。
デフォルトでは、ノードジェネレータは "node-red-nodegen"をキーワードとして使用します。

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --keywords petstore

2つ以上のキーワードを追加するには、コンマ区切りのキーワードを使用することもできます。

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --keywords petstore,petshop

"--keywords node-red"を指定すると、ノードはフローライブラリに登録され、Node-REDフローエディタでノードをインストールできるようになります。

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --keywords petstore,petshop,node-red

#### カテゴリ
Node-REDフローエディタのパレットでは、生成されたノードはデフォルトとして機能カテゴリに配置されます。
カテゴリを変更したり、製品名を使用するには、--categoryオプションを使用します。
例えば、次のコマンドが出力するノードは、Node-REDフローエディタの「分析」カテゴリに配置されます。

    node-red-nodegen http://petstore.swagger.io/v2/swagger.json --category analysis

#### ノードアイコン
現在、ノードジェネレータは、生成されたノードのアイコンファイルを指定するための--iconオプションをサポートしていません。
したがって、アイコンファイルを手動で変更する必要があります。
（--iconオプションは、将来のバージョンのノードジェネレータでサポートされます）
デフォルトのアイコンファイルは "icons/icon.png"にあるため、アイコンファイルを上書きする必要があります。

    mv new-icon.png node-red-contrib-swagger-petstore/icons/icon.png

公式ドキュメントで説明されているように、アイコンは透明な背景上に白色で表示する必要があります。
アイコンのサイズも20 x 30でなければなりません。

#### ノードの色
現在のバージョンのノードジェネレータは、生成されたノードの色を指定する--colorオプションもサポートしていません。
そのため、生成されたノードの色設定を手動で変更する必要があります。
（--colorオプションは、ノードジェネレータの将来のバージョンでサポートされます）

    vi node-red-contrib-swagger-petstore/node.html

```html:
<script type="text/javascript">
    RED.nodes.registerType('swagger-petstore', {
        category: 'function',
        color: '#89bf04',    <- Change this value if you want to change node color.
        defaults: {
            method: { value: "" },
            ...
```

"RED.nodes.registerType()"は、"color:"#C0DEED""という色の設定を持っています。
ノードの色を変更するには、 この"#C0DEED"をノードの色を表す他の16進数に変更する必要があります。

#### 情報タブ内のノードの情報
ノードジェネレータは、Swagger定義の次の値を使用して、情報タブにノードの情報を自動的に生成します。

- info.description : Node description
- paths.[path].[http method].summary : Method description
- paths.[path].[http method].operationId : Method name

##### Swagger定義の例
```
{
  "swagger": "2.0",
  "info": {
    "description": "This is a sample server Petstore server.",  <- Node generator uses this value as the node description.
    "version": "1.0.0",
    "title": "Swagger Petstore",
    "license": {
      "name": "Apache 2.0",
      "url": "http://www.apache.org/licenses/LICENSE-2.0.html"
    }
  },
  "host": "petstore.swagger.io",
  "basePath": "/v2",
  ...
  "paths": {
    "/pet": {
      "post": {
        "tags": [
          "pet"
        ],
        "summary": "Add a new pet to the store",  <- Node generator uses this value as the method description.
        "description": "",
        "operationId": "addPet",  <- Node generator uses this value as the method name.
  ...
}
```

情報タブのノード情報を変更する場合は、手動でノードのHTMLファイルの最後のセクションを編集します。

    vi node-red-contrib-swagger-petstore/node.html

```html:
<script type="text/x-red" data-help-name="swagger-petstore">

    <p>This is a sample server Petstore server.</p>   <- Modify the node description
    <h2>Methods</h2>
        <h3>addPet</h3>                               <- Modify the method name
        <h4>Add a new pet to the store</h4>           <- Modify the method description
        ...
        <h3>deleteUser</h3>
        <h4>This can only be done by the logged in user.</h4>
</script>
```

#### README
ノードの詳細を説明するには、README.mdファイルにドキュメントを書く必要があります。
フローライブラリにノードを公開すると、ドキュメントはフローライブラリのWebサイトで使用されます。
ノードジェネレータはREADME.mdのテンプレートを出力するので、ファイルを変更するだけです。

    vi node-red-contrib-swagger-petstore/README.md

```
node-red-contrib-swagger-petstore
=====================

Node-RED node for swagger-petstore

This is a sample server Petstore server.

Install
-------

Run the following command in your Node-RED user directory - typically `~/.node-red`

        npm install node-red-contrib-swagger-petstore
```

#### テストケース
テストケースは、本番環境で利用するノードの品質を維持するために最も重要です。
ノードジェネレータは、生成されたディレクトリの下にあるファイル "test/node_spec.js"にテストケースのテンプレートファイルを出力します。
テストケースファイルでは、（1）、（2）、（3）の3行を変更する必要があります。
Swagger定義に "info"値にホスト名が含まれていない場合は、各テストケースに手動でホスト名を（4）に記述する必要があります。

    vi node-red-contrib-swagger-petstore/test/node_spec.js

```JavaScript:
    it('should handle addPet()', function (done) {
        var flow = [
            { id: 'n1', type: 'swagger-petstore', name: 'swagger-petstore',
                method: 'addPet',
                addPet_body: '<node property>', // (1) define node properties
                wires: [['n3']]
            },
            { id: 'n3', type: 'helper' }
        ];
        helper.load(node, flow, function () {
            var n3 = helper.getNode('n3');
            var n1 = helper.getNode('n1');
            n3.on('input', function (msg) {
                try {
                    msg.should.have.property('payload', { "id": 4513 }); // (3) define output message
                    done();
                } catch (e) {
                    done(e);
                }
            });
            n1.receive({ payload: { "id": 4513 } }); // (2) define input message
        });
    });
```

この例では、生成されたノードはペットストアのREST APIにデータ"{ "id": 4513 }"を送信します。
そして、REST APIは同じデータ"{ "id": 4513 }"を返します。
したがって、入力メッセージと出力メッセージは同じです。
生成されたディレクトリの下で "npm test"コマンドを使用してテストケースを実行できます。

    cd node-red-contrib-swagger-petstore
    npm install
    npm test

#### メッセージカタログ
デフォルトでは、ノードジェネレータは英語、日本語、中国語のテンプレートファイルを出力します。
これらのパラメータの言語メッセージをファイルに追加することができます。

vi node-red-contrib-swagger-petstore/locales/ja
```
{
    "SwaggerPetstore": {
        "label": {
            "service": "サービス",
            "method": "メソッド",
            "host": "ホスト",
            "header": "ヘッダ",
            "value": "値",
            "isQuery": "クエリ"
        },
        "status": {
            "requesting": "要求中"
        },
        "parameters": {
            "addPet": "addPet",
            "body": "body",
            "updatePet": "updatePet",
            "findPetsByStatus": "findPetsByStatus",
            ...
            "optionalParameters": "任意項目"
        }
    }
}
```

ノードが一部の言語をサポートしない場合は、言語ディレクトリを削除できます。
（たとえば、中国語でメッセージを使用したくない場合は、「zh-CN」ディレクトリを削除してください）

<a name="how-to-create-node-from-function-node"></a>
## ファンクションノードからノードを作成する方法
ファンクションノードにJavaScriptコードを記述した後、ファンクションノードの "ライブラリへ保存..."メニューを使用して、JavaScriptコードをjsファイルとして書き出すことができます。
ノードジェネレータはファンクションノード名を生成ノードの名前として使用するため、ファンクションノードをエクスポートする前にノード名を入力する方がよいでしょう。
Node-REDは、jsファイルを"<Home directory>/.node-red/lib/functions/"ディレクトリに保存します。
したがって、ディレクトリとファイルパスをコマンドラインの引数として指定する必要があります。

(1) ファンクションノードをjsファイルとしてエクスポートする

![Export function node](https://raw.githubusercontent.com/node-red/node-red-nodegen/master/docs/library_ja.png)

(2) node-red-nodegenコマンドを使用してノードを生成する

    node-red-nodegen ~/.node-red/lib/function/lower-case.js

Node developer typically imports generated node to pallet of Node-RED flow editor using the additional procedures.

(3) 生成されたノードのディレクトリにディレクトリを変更する

    cd node-red-contrib-lower-case

(4) シンボリックリンクを準備する

    sudo npm link

(5) ディレクトリをNode-REDのホームディレクトリに変更します（通常、Node-REDホームディレクトリはホームディレクトリの下の".node-red"です）

    cd ~/.node-red

(6) シンボリックリンクを作成する

    npm link node-red-contrib-lower-case

(7) Node-REDを起動する

    node-red

Node-REDを起動すると、Node-REDフローエディタのパレットに生成されたノードが表示されます。
生成されたノードをカスタマイズする場合は、次の手順が役立ちます。

#### モジュール名
ノードジェネレータは、モジュール名のデフォルトプレフィックスとして "node-red-contrib-"を使用します。
したがって、ノード名が "lower-case"の場合、モジュール名は "node-red-contrib-lower-case"になります。
デフォルトのモジュール名を変更したい場合は、--moduleまたは--prefixオプションを使用してモジュール名を指定できます。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --module node-red-node-lower-case
    node-red-nodegen ~/.node-red/lib/function/lower-case.js --prefix node-red-node

#### ノード名
ファンクションノードの場合、ファンクションノード内のノード名が生成ノードの名前として使用されます。
デフォルト名を変更する場合は、--nameオプションを使用してノード名を設定できます。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --name new-node-name

#### バージョン
デフォルトでは、モジュールのバージョンは常に"0.0.1"です。
モジュールのバージョンを更新するときは、--versionオプションを指定する必要があります。
特に、生成されたノードを2回目にフローライブラリに公開する場合、--versionオプションを指定してモジュールのバージョンを更新する必要があります。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --version 0.0.2

#### キーワード
--keywordsは、フローライブラリ上のモジュールのキーワードを指定できる便利なオプションです。
フローライブラリのWebサイトでは、訪問者はこのキーワードを使用してモジュールを検索します。
たとえば、キーワードとして"lower-case"を使用する場合は、--keywordsオプションを使用してこの単語を指定できます。
デフォルトでは、ノードジェネレータは"node-red-nodegen"をキーワードとして使用します。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case  

2つ以上のキーワードを追加するには、コンマ区切りのキーワードを使用することもできます。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case,function

"--keywords node-red"を指定すると、ノードはフローライブラリに登録され、Node-REDフローエディタでノードをインストールできるようになります。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --keywords lower-case,function,node-red

#### カテゴリー
Node-REDフローエディタのパレットでは、生成されたノードはデフォルトとして機能カテゴリに配置されます。
カテゴリを変更したり、製品名を使用するには、--categoryオプションを使用します。
例えば、次のコマンドが出力する生成ノードは、Node-REDフローエディタの「分析」カテゴリに配置されます。

    node-red-nodegen ~/.node-red/lib/function/lower-case.js --category analysis

#### ノードアイコン
現在、ノードジェネレータは生成されたノードのアイコンファイルを指定するための--iconオプションをサポートしていません。
したがって、アイコンファイルを手動で変更する必要があります。
（--iconオプションは、将来のバージョンのノードジェネレータでサポートされます）
デフォルトのアイコンファイルは"icons/icon.png"にあるため、アイコンファイルを上書きする必要があります。

    mv new-icon.png node-red-contrib-lower-case/icons/icon.png

公式ドキュメントで説明されているように、アイコンは透明な背景上に白色で表示する必要があります。
アイコンのサイズも20 x 30でなければなりません。

#### ノードの色
現在のバージョンのノードジェネレータは、ノードの色を指定する--colorオプションもサポートしていません。
そのため、生成されたノードの色設定を手動で変更する必要があります。
（--colorオプションは、ノードジェネレータの将来のバージョンでサポートされます）

    vi node-red-contrib-lower-case/node.html

```html:
<script type="text/javascript">
    RED.nodes.registerType('lower-case',{
        color:"#C0DEED",
        category: 'function',
        defaults: {
            name: {value:""},
        },
        inputs:1,
        outputs: 1,
        icon: "icon.png",
        label: function() {
            return this.name || 'lower-case';
        }
    });
</script>
```

"RED.nodes.registerType()"は、"color:"#C0DEED""という色の設定を持っています。
ノードの色を変更するには、 この"#C0DEED"をノードの色を表す他の16進数に変更する必要があります。

#### 情報タブ内のノードの情報
ノードジェネレータはノード情報のテンプレートをnode.htmlファイルに出力します。
ノードとともにテンプレートを変更する必要があります。
（将来のバージョンのNode-REDとノードジェネレータでは、ノード開発者はノード記述プロパティを使用して、ノード情報を指定することができます）

    vi node-red-contrib-lower-case/node.html

```html:
<script type="text/x-red" data-help-name="lower-case">
    <p>Summary of the node.</p>
    <h3>Inputs</h3>
    <dl class="message-properties">
       <dt>payload<span class="property-type">object</span></dt>
       <dd>Explanation of payload.</dd>
       <dt class="optional">topic <span class="property-type">string</span></dt>
       <dd>Explanation of topic.</dd>
    </dl>
    <h3>Outputs</h3>
    <dl class="message-properties">
        <dt>payload<span class="property-type">object</span></dt>
        <dd>Explanation of payload.</dd>
        <dt class="optional">topic<span class="property-type">string</span></dt>
        <dd>Explanation of topic.</dd>
    </dl>
    <h3>Details</h3>
    <p>Explanation of the details.</p>
    <p><b>Note</b>: Note of the node.</p>
</script>
```

テンプレートには、ノードの説明と3つのセクションのサマリーがあります。
Inputセクションには、入力されたメッセージの情報を記載します。
Outputセクションには、出力されたメッセージの情報を記載します。
Detailsセクションには、生成されたノードの追加情報を記載します。

#### README
ノードの詳細を説明するには、README.mdファイルにドキュメントを書く必要があります。
フローライブラリにノードを公開すると、ドキュメントはフローライブラリのWebサイトで使用されます。
ノードジェネレータはREADME.mdのテンプレートを出力するので、ファイルを変更するだけです。

    vi node-red-contrib-lower-case/README.md

```
node-red-contrib-lower-case
=====================

Node-RED node for lower case

Install
-------

Run the following command in your Node-RED user directory - typically `~/.node-red`

        npm install node-red-contrib-lower-case
```

#### テストケース
テストケースは、本番環境で使用するノードの品質を維持するために最も重要です。
ノードジェネレータは、生成されたディレクトリの下にあるファイル"test/node_spec.js"にテストケースのテンプレートファイルを出力します。
テストケースファイルでは、（1）と（2）の2行を修正する必要があります。

    vi node-red-contrib-lower-case/test/node_spec.js

```JavaScript:
    it('should have payload', function (done) {
        var flow = [
            { id: "n1", type: "lower-case", name: "lower-case", wires: [["n2"]] },
            { id: "n2", type: "helper" }
        ];
        helper.load(node, flow, function () {
            var n2 = helper.getNode("n2");
            var n1 = helper.getNode("n1");
            n2.on("input", function (msg) {
                msg.should.have.property('payload', 'abcd'); // (2) define output message
                done();
            });
            n1.receive({ payload: "AbCd" }); // (1) define input message
        });
    });
```

この例では、生成されたノードは大文字を小文字に変換します。
したがって、入力メッセージは「AbCd」であり、出力メッセージは「abcd」である。
生成されたディレクトリの下で "npm test"コマンドを使用してテストケースを実行できます。

    cd node-red-contrib-lower-case
    npm install
    npm test