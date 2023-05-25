## リポジトリをチェックアウトする

WAICのaria-practicesリポジトリをチェックアウトする

```bash
git clone git@github.com:waic/aria-practices.git
```

[本家のリポジトリ](https://github.com/w3c/aria-practices)をリモート`w3c`として登録する。

```bash
git remote add w3c git@github.com:w3c/aria-practices.git
```

以上で、`origin`がWAICのリポジトリ、`w3c`が本家のリポジトリとしてチェックアウトされます。

## WAICリポジトリを本家に追随する

WAICリポジトリを最新の本家のコミットまで追随するには次の手順をなぞってください。

※この手順によって本家で行われた変更が日本語版に適用されることはありません。

作業は`main`ブランチで実行します。

```bash
git checkout main
```

`main`ブランチを`w3c`から最新化

```bash
git pull w3c main
```

`origin` = WAICのリポジトリにpush

```bash
git push origin main
```

## 現在公開中のAPGのバージョンを特定する

[w3c/wai-aria-practicesリポジトリのpublicationブランチ](https://github.com/w3c/wai-aria-practices/tree/publication)から参照されている[aria-practicesリポジトリのバージョン](https://github.com/w3c/wai-aria-practices/tree/publication/_external)を確認する。

## ページ洗い出し

| page                                                  | url                                                                                 |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Home                                                  | https://www.w3.org/WAI/ARIA/apg/                                                    |
| Read Me First                                         | https://www.w3.org/WAI/ARIA/apg/practices/read-me-first/                            |
| Patterns                                              | https://www.w3.org/WAI/ARIA/apg/patterns/                                           |
| Accordion (Sections With Show/Hide Functionality)     | https://www.w3.org/WAI/ARIA/apg/patterns/accordion/                                 |
| Alert                                                 | https://www.w3.org/WAI/ARIA/apg/patterns/alert/                                     |
| Alert and Message Dialogs                             | https://www.w3.org/WAI/ARIA/apg/patterns/alertdialog/                               |
| Breadcrumb                                            | https://www.w3.org/WAI/ARIA/apg/patterns/breadcrumb/                                |
| Button                                                | https://www.w3.org/WAI/ARIA/apg/patterns/button/                                    |
| Carousel (Slide Show or Image Rotator)                | https://www.w3.org/WAI/ARIA/apg/patterns/carousel/                                  |
| Checkbox                                              | https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/                                  |
| Combobox                                              | https://www.w3.org/WAI/ARIA/apg/patterns/combobox/                                  |
| Dialog (Modal)                                        | https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/                              |
| Disclosure (Show/Hide)                                | https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/                                |
| Feed                                                  | https://www.w3.org/WAI/ARIA/apg/patterns/feed/                                      |
| Grid (Interactive Tabular Data and Layout Containers) | https://www.w3.org/WAI/ARIA/apg/patterns/grid/                                      |
| Landmarks                                             | https://www.w3.org/WAI/ARIA/apg/patterns/landmarks/examples/general-principles.html |
| Link                                                  | https://www.w3.org/WAI/ARIA/apg/patterns/link/                                      |
| Listbox                                               | https://www.w3.org/WAI/ARIA/apg/patterns/listbox/                                   |
| Menu and Menubar                                      | https://www.w3.org/WAI/ARIA/apg/patterns/menubar/                                   |
| Menu Button                                           | https://www.w3.org/WAI/ARIA/apg/patterns/menu-button/                               |
| Meter                                                 | https://www.w3.org/WAI/ARIA/apg/patterns/meter/                                     |
| Radio Group                                           | https://www.w3.org/WAI/ARIA/apg/patterns/radio/                                     |
| Slider                                                | https://www.w3.org/WAI/ARIA/apg/patterns/slider/                                    |
| Slider (Multi-Thumb)                                  | https://www.w3.org/WAI/ARIA/apg/patterns/slider-multithumb/                         |
| Spinbutton                                            | https://www.w3.org/WAI/ARIA/apg/patterns/spinbutton/                                |
| Switch                                                | https://www.w3.org/WAI/ARIA/apg/patterns/switch/                                    |
| Table                                                 | https://www.w3.org/WAI/ARIA/apg/patterns/table/                                     |
| Tabs                                                  | https://www.w3.org/WAI/ARIA/apg/patterns/tabs/                                      |
| Toolbar                                               | https://www.w3.org/WAI/ARIA/apg/patterns/toolbar/                                   |
| Tooltip                                               | https://www.w3.org/WAI/ARIA/apg/patterns/tooltip/                                   |
| Tree View                                             | https://www.w3.org/WAI/ARIA/apg/patterns/treeview/                                  |
| Treegrid                                              | https://www.w3.org/WAI/ARIA/apg/patterns/treegrid/                                  |
| Window Splitter                                       | https://www.w3.org/WAI/ARIA/apg/patterns/windowsplitter/                            |
| Practices                                             | https://www.w3.org/WAI/ARIA/apg/practices/                                          |
| Landmark Regions                                      | https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/                         |
| Providing Accessible Names and Descriptions           | https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/                   |
| Developing a Keyboard Interface                       | https://www.w3.org/WAI/ARIA/apg/practices/keyboard-interface/                       |
| Grid and Table Properties                             | https://www.w3.org/WAI/ARIA/apg/practices/grid-and-table-properties/                |
| Communicating Value and Limits for Range Widgets      | https://www.w3.org/WAI/ARIA/apg/practices/range-related-properties/                 |
| Structural Roles                                      | https://www.w3.org/WAI/ARIA/apg/practices/structural-roles/                         |
| Hiding Semantics with the `presentation` Role         | https://www.w3.org/WAI/ARIA/apg/practices/hiding-semantics/                         |
| Index                                                 | https://www.w3.org/WAI/ARIA/apg/example-index/                                      |
| About                                                 | https://www.w3.org/WAI/ARIA/apg/about/                                              |
| Introduction                                          | https://www.w3.org/WAI/ARIA/apg/about/introduction/                                 |
| ARIA Basics                                           | https://www.w3.org/WAI/ARIA/apg/about/aria-basics/                                  |
| Acknowledgements                                      | https://www.w3.org/WAI/ARIA/apg/about/acknowledgements/                             |
| Change History                                        | https://www.w3.org/WAI/ARIA/apg/about/change-history/                               |
| Related Specifications                                | https://www.w3.org/WAI/ARIA/apg/about/related-specifications/                       |
| Coverage and Quality Report                           | https://www.w3.org/WAI/ARIA/apg/about/coverage-and-quality/                         |
