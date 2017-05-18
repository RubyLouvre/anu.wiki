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

```javascript
       function ReactElement(type, props, children) {
            this.type = type
            this.props = props
            this.children = children
            this.hostParent = null
        }
        function Select(props, state){
            this.props = props
            this.state = state
        }
        Select.prototype = {
            render: function(){
                return {type: 'select',props:{ children: [] }}
            }
        }
        var vnode = new ReactElement(Select, {}, [])
        var instance = new Select()
        vnode.instance = instance
        instance.vnode = vnode
        instance.rendered = instance.render()
        function toDOM(){}
        var hostParent = {}
        if(typeof instance.rendered.type === 'string'){
            instance.rendered.hostParent = hostParent
            vnode.dom = toDOM(instance.rendered)
        }
        console.log(vnode)
```