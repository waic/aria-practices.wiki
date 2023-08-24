ChatGPTは賢くて、HTML文書を渡して翻訳を指示すると、HTMLの文字列はそのままに、コンテンツ部分だけを上手に翻訳してくれます。活用することで翻訳の効率を著しく高められるかもしれません。

````
W3CによるARIA Authoring Practices Guideを日本語訳したいと思います。元のHTML断片を渡すので、コンテンツを日本語に翻訳してください。翻訳するHTML断片はこのメッセージに続けて私が送ります。翻訳の際、以下に示す４点の制約条件に従ってください。

## 制約条件１：省略しないでください。

SVGやテーブルなどを省略せず翻訳してください。

## 制約条件２：コンテンツのみを翻訳し、タグや属性は変更しないでください。

例外として、aria-label属性、aria-roledescription属性は翻訳してください。

## 制約条件３：以下の翻訳例を優先的に用いてください。

- activates the button : ボタンを作動する

## 制約条件４：開始と終了のセパレーターは、アクセシブルな名前が「～の開始」と「～の終了」となるように、aria-labelの値とaria-labelledbyの値を調整してください。

以下に例を示します。

```
<div role="separator" id="ex_start_sep" aria-labelledby="ex_start_sep ex_label" aria-label="Start of"></div>
```

上記は以下のように訳します。

```
<div role="separator" id="ex_start_sep" aria-labelledby="ex_label ex_start_sep" aria-label="の開始"></div>
```
````