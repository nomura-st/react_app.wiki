# Tutorial

 https://ja.reactjs.org/docs/getting-started.html

## コンポーネント
```
// 関数コンポーネント
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// クラスコンポーネント
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

[コンポーネントの使い方](https://ja.reactjs.org/docs/components-and-props.html#rendering-a-component)
```
const root = ReactDOM.createRoot(document.getElementById('root'));
const element = <Welcome name="Sara" />;
root.render(element);
```

### props
コンポーネントに渡す引数。内部から変更はできない。オブジェクトも渡せる
```
<Welcome name="Sara" /> 
→ ・・・ function Welcome(props){ return <h1>Hello, {props.name}</h1>; }
→ ・・・ render() { return <h1>Hello, {this.props.name}</h1>; }
```

### state
クラスコンポーネントで使用する [state](https://ja.reactjs.org/docs/state-and-lifecycle.html#using-state-correctly)
- state を直接変更しない
  - 代わりに setState() を使用
  - this.state に直接代入してよい唯一の場所はコンストラクタ
- state の更新は非同期に行われる可能性がある
  - 複数の setState() 呼び出しを 1 度の更新にまとめて処理することがあります
- state の更新はマージされる
  - setState() を呼び出した場合、React は与えられたオブジェクトを現在の state にマージします

```
class Clock extends React.Component {
  constructor(props) {
    super(props);
    this.state = {xxxx: ....};  // ★★★  stateの初期化

// クラスにフィールド追加するのは自由
// this.aaa = xxx;
// this.zzz = yyy;
  }

  componentDidMount() {
// コンポーネントがDOM として描画されるとき
// setIntervalでstateを定期更新など

    // ★★★  stateの更新は以下のように
    // state: 1つ前のstate
    // props: 更新が適用される時点での props 
    this.setState((state, props) => ({
      counter: state.counter + props.increment
    }));
  }

  componentWillUnmount() {
// コンポーネントが生成したDOM が削除されるとき
  }


  render() {
    return (
// コンポーネント本体
// ★★★  this.state.xxxx のように使う
    );
  }
}
```
