```
class App extends React.Component{
    render(){
        return <div><A ref='a'/></div>
    }
}
var index = 1
class A extends React.Component{
componentWillReceiveProps(){
    index = 0
    this.forceUpdate()
}
   render(){
       return index ? <strong>111</strong> : <em>111</em>
   }
}
var s 
window.onload = function(){
   s = ReactDOM.render( <App />, document.getElementById('example'))
}
```
s是组件时，props是空对象，refs里面是A的实例
