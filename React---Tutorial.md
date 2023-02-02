# Tutorial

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
