# iRime相关配置资料

## 主题

主题文件树:

```txt
theme/melody
 |-- info.yaml
 `-- port
      `-- theme.yaml
```
`melody/info.yaml` 细项配置:

```yaml
Name: 饼式布局
Author: 王牌饼干
SupportPlatform: iOS,iPadOS
```

`melody/port/theme.yaml` 细项配置:

```yaml
# melody
# encoding: utf-8

config_version: "0.9"
name: 饼式布局
author: 王牌饼干

heights:
  - &key_height 42
  - &corner 16
  - &ver_gap 3
  - &hor_gap 3

style:
  #candidate_font: han.ttf
  candidate_padding: 4
  candidate_spacing: 4
  candidate_text_size: 20
  candidate_use_cursor: true
  candidate_view_height: 30
  #color_scheme: default
  comment_height: 16
  comment_on_top: false
  comment_text_size: 12
  #key_font: symbol.ttf
  key_height: *key_height
  key_long_text_size: 12
  key_text_size: 12
  key_width: 10
  keyboards:
    - default
    - symbols
    - number_t9
    - english
    - .symbols
    - .number
  label_text_size: 16
  preview_text_size: 32
  round_corner: *corner
  show_candidate: true
  show_comment: true
  show_preview: false
  symbol_text_size: 12
  text_height: 16
  text_size: 16
  vertical_correction: -10
  vertical_gap: *ver_gap

preset_keyboards:
  default:
    name: "默认键盘"
    author: "王牌饼干"
    ascii_mode: 0
    height: *key_height
    width: 10
    horizontal_gap: *hor_gap
    vertical_gap: *ver_gap
    round_corner: *corner
    keys:
      # - {width: 100, height: 1}
      - {click: q, label: Q, swipe_up: commit1, swipe_down: "1"}
      - {click: w, label: W, swipe_up: commit2, swipe_down: "2"}
      - {click: e, label: E, swipe_up: commit3, swipe_down: "3"}
      - {click: r, label: R, swipe_up: commit4, swipe_down: "4"}
      - {click: t, label: T, swipe_up: commit5, swipe_down: "5"}
      - {click: y, label: Y, swipe_up: commit6, swipe_down: "6"}
      - {click: u, label: U, swipe_up: commit7, swipe_down: "7"}
      - {click: i, label: I, swipe_up: commit8, swipe_down: "8"}
      - {click: o, label: O, swipe_up: commit9, swipe_down: "9"}
      - {click: p, label: P, swipe_up: commit0, swipe_down: "0"}
      - {width: 5}
      - {click: a, label: A, swipe_up: "!", swipe_down: "?"}
      - {click: s, label: S, swipe_up: "@", swipe_down: "@"}
      - {click: d, label: D, swipe_up: "#", swipe_down: "#"}
      - {click: f, label: F, swipe_up: "$", swipe_down: "$"}
      - {click: g, label: G, swipe_up: "%", swipe_down: "%"}
      - {click: h, label: H, swipe_up: "^", swipe_down: "^"}
      - {click: j, label: J, swipe_up: "&", swipe_down: "&"}
      - {click: k, label: K, swipe_up: "*", swipe_down: "*"}
      - {click: l, label: L, swipe_up: "(", swipe_down: ")"}
      - {width: 5}
      - {click: LeftShift}
      - {click: z, label: Z, swipe_up: "~", swipe_down: "`"}
      - {click: x, label: X, swipe_up: "-", swipe_down: "_"}
      - {click: c, label: C, swipe_up: "+", swipe_down: "="}
      - {click: v, label: V, swipe_up: '"', swipe_down: "'"}
      - {click: b, label: B, swipe_up: "/", swipe_down: '\'}
      - {click: n, label: N, swipe_up: ";", swipe_down: ":"}
      - {click: m, label: M, swipe_up: ",", swipe_down: "."}
      #- {click: ";", swipe_up: ".", swipe_down: ","}
      - {click: BackSpace, width: 20}
      - {width: 0}
      - {click: kbd_symbols, width: 13}
      - {click: kbd_number_t9, width: 13}
      - {click: CursorLeft, width: 12}
      - width: 24
        click: Space
      - {click: CursorRight, width: 12}
      - {click: kbd_english, width: 13}
      - {click: Return, width: 13}

  english:
    name: "英文键盘"
    author: "王牌饼干"
    ascii_mode: 1
    height: *key_height
    width: 10
    horizontal_gap: *hor_gap
    vertical_gap: *ver_gap
    round_corner: *corner
    keys:
      # - {width: 100, height: 1}
      - {click: q, swipe_up: "1",  swipe_down: "①"}
      - {click: w, swipe_up: "2",  swipe_down: "②"}
      - {click: e, swipe_up: "3",  swipe_down: "③"}
      - {click: r, swipe_up: "4",  swipe_down: "④"}
      - {click: t, swipe_up: "5",  swipe_down: "⑤"}
      - {click: y, swipe_up: "6",  swipe_down: "⑥"}
      - {click: u, swipe_up: "7",  swipe_down: "⑦"}
      - {click: i, swipe_up: "8",  swipe_down: "⑧"}
      - {click: o, swipe_up: "9",  swipe_down: "⑨"}
      - {click: p, swipe_up: "0",  swipe_down: "⓪"}
      - {width: 5}
      - {click: a, swipe_up: "!", swipe_down: "?"}
      - {click: s, swipe_up: "@", swipe_down: "@"}
      - {click: d, swipe_up: "#", swipe_down: "#"}
      - {click: f, swipe_up: "$", swipe_down: "$"}
      - {click: g, swipe_up: "%", swipe_down: "%"}
      - {click: h, swipe_up: "^", swipe_down: "^"}
      - {click: j, swipe_up: "&", swipe_down: "&"}
      - {click: k, swipe_up: "*", swipe_down: "*"}
      - {click: l, swipe_up: "(", swipe_down: ")"}
      - {width: 5}
      - {click: LeftShift}
      - {click: z, swipe_up: "~", swipe_down: "`"}
      - {click: x, swipe_up: "-", swipe_down: "_"}
      - {click: c, swipe_up: "+", swipe_down: "="}
      - {click: v, swipe_up: '"', swipe_down: "'"}
      - {click: b, swipe_up: "/", swipe_down: '\'}
      - {click: n, swipe_up: ";", swipe_down: ":"}
      - {click: m, swipe_up: ",", swipe_down: "."}
      - {click: BackSpace, width: 20}
      - {width: 0}
      - {click: kbd_symbols, width: 13}
      - {click: kbd_number_t9, width: 13}
      - {click: CursorLeft, width: 12}
      - {click: Space, width: 24}
      - {click: CursorRight, width: 12}
      - {click: kbd_default, width: 13}
      - {click: Return, width: 13}

  symbols:
    name: "符号键盘"
    author: "王牌饼干"
    ascii_mode: 1
    height: *key_height
    width: 10
    horizontal_gap: *hor_gap
    vertical_gap: *ver_gap
    round_corner: *corner
    keys:
      # - {width: 100, height: 1}
      - {click: 1}
      - {click: 2}
      - {click: 3}
      - {click: 4}
      - {click: 5}
      - {click: 6}
      - {click: 7}
      - {click: 8}
      - {click: 9}
      - {click: 0}
      - {width: 0}
      - {click: '-'}
      - {click: '/'}
      - {click: full_colon}
      - {click: full_semicolon}
      - {click: full_brackets}
      - {click: full_title_brackets}
      - {click: '$'}
      - {click: '&'}
      - {click: '@'}
      - {click: '¥'}
      - {width: 0}
      - {click: kbd_.symbols}
      - {click: full_period}
      - {click: full_comma}
      - {click: full_pause}
      - {click: full_question}
      - {click: full_exclaim}
      - {click: full_quotes}
      - {click: ".", swipe_up: ",", width: 10}
      - {click: BackSpace, width: 20}
      - {width: 0}
      - {click: kbd_default, width: 13}
      - {click: kbd_number_t9, width: 13}
      - {click: CursorLeft, width: 12}
      - {click: Space, width: 24}
      - {click: CursorRight, width: 12}
      - {click: kbd_english, width: 13}
      - {click: Return, width: 13}

  number_t9:
    name: "九宫格数字键盘"
    author: 王牌饼干
    ascii_mode: 1
    height: *key_height
    width: 20
    horizontal_gap: *hor_gap
    vertical_gap: *ver_gap
    round_corner: *corner
    keys:
      # - {width: 100, height: 1}
      - {click: '+', width: 18}
      - {width: 1}
      - {click: '1'}
      - {width: 1}
      - {click: '2'}
      - {width: 1}
      - {click: '3'}
      - {width: 1}
      - {click: BackSpace, width: 18}
      - {width: 0}
      - {click: '-', width: 18}
      - {width: 1}
      - {click: '4'}
      - {width: 1}
      - {click: '5'}
      - {width: 1}
      - {click: '6'}
      - {width: 1}
      - {click: Space, width: 18}
      - {width: 0}
      - {click: '*', width: 18}
      - {width: 1}
      - {click: '7'}
      - {width: 1}
      - {click: '8'}
      - {width: 1}
      - {click: '9'}
      - {width: 1}
      - {click: ':', width: 18}
      - {width: 0}
      - {click: '/', width: 18}
      - {width: 1}
      - {click: kbd_default}
      - {width: 1}
      - {click: '0'}
      - {width: 1}
      - {click: '.'}
      - {width: 1}
      - {click: Return, width: 18}

preset_color_schemes:
  default:
    #back_color: 0xffffff

preset_keys:
  CursorLeft: {label: '<', text: "{Left}"}
  CursorRight: {label: '>', text: "{Right}"}
  LeftShift: {label: Shift, send: Shift_L}
  RightShift: {label: Shift, send: Shift_R}
  Return: {label: Enter, send: Return}
  BackSpace: {send: BackSpace}
  Space: {label: Space, send: space}

  commit0: {label: '0', commit: '0'}
  commit1: {label: '1', commit: '1'}
  commit2: {label: '2', commit: '2'}
  commit3: {label: '3', commit: '3'}
  commit4: {label: '4', commit: '4'}
  commit5: {label: '5', commit: '5'}
  commit6: {label: '6', commit: '6'}
  commit7: {label: '7', commit: '7'}
  commit8: {label: '8', commit: '8'}
  commit9: {label: '9', commit: '9'}

  full_colon: {label: "：", text: "：{kbd_default}"}
  full_semicolon: {label: "；", text: "；{kbd_default}"}
  full_brackets: {label: "()", text: "（）{Left}{kbd_default}"}
  full_title_brackets: {label: "《》", text: "《》{Left}{kbd_default}"}
  full_left_bracket: {label: "（", text: "（{kbd_default}"}
  full_right_bracket: {label: "）", text: "）{kbd_default}"}
  full_period: {label: "。", text: "。{kbd_default}"}
  full_comma: {label: "，", text: "，{kbd_default}"}
  full_pause: {label: "、", text: "、{kbd_default}"}
  full_question: {label: "？", text: "？{kbd_default}"}
  full_exclaim: {label: "！", text: "！{kbd_default}"}
  full_quotes: {label: "“”", text: "“”{Left}{kbd_default}"}
  full_left_quote: {label: '“', text: "“{kbd_default}"}
  full_right_quote: {label: '”', text: "”{kbd_default}"}

  kbd_default: {label: 'zh', send: Eisu_toggle, select: default}
  kbd_symbols: {label: '#+=', send: Eisu_toggle, select: symbols}
  kbd_.symbols: {label: 'more', send: Eisu_toggle, select: .symbols}
  kbd_number_t9: {label: '123', send: Eisu_toggle, select: number_t9}
  kbd_english: {label: 'abc', send: Eisu_toggle, select: english}
```