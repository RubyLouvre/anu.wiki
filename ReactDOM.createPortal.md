```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <script src="./dist/React.js"></script>
   <!-- <script src="./test/react.development.js"></script>
    <script src="./test/react-dom.development.js"></script>-->

    <script src="./test/babel.js"></script>
   

</head>
<body>

    <pre>
            
    </pre>
    <div id='example'></div>
    <div id='console'></div>
    <script type='text/babel'>
        var expect = function(a) {
            return {
                toBe: function(b) {
                    console.log(a, b, a === b)
                }
            }
        }
        var PropTypes = React.PropTypes

        var container = document.getElementById("example")
      
        class Container extends React.Component {
          constructor(props) {
            super(props);
            this.state = {
              show: false
            }
          }
          
          _show() {
            if(this.state.show){
                return //防止创建多个弹窗
            }
            console.log("show")
            document.getElementById('console').innerHTML += 'SHOW<br>';
            this.setState({show: true});
          }
          
          _close(e) {
            e.stopPropagation()
            console.log(e.target)
            console.log("hide")
            document.getElementById('console').innerHTML = '';
            this.setState({show: false});
          }
          
          render() {
            const {show} = this.state;
            
            return (
                <div className="Container" onClick={()=>{ console.log("测试stopPropagation")}}>
              <div style={{background: '#00bcd4'}} onClick={this._show.bind(this)}>
                <div>Click me to show the Portal content</div>
                <div>State: {show && 'visible' || 'hidden'}</div>
                {show && <Portal>
                  <div style={{background: '#ffeebb',height:200}}>
                    <button onClick={this._close.bind(this)}>&times; close portal</button>
                  </div>
                </Portal>}
              </div>
              </div>
            )
          }
        }
        
        class Portal extends React.Component{
          constructor(props) {
            super(props);
            this.node = document.createElement('div');
            document.body.appendChild(this.node);
          }
          
          render() {
              console.log("this.props.children",this.props.children)
            return ReactDOM.createPortal(this.props.children, this.node);
          }
        }
       var s = ReactDOM.render(<Container />, document.getElementById('example'));
        
        
               </script>
</body>

</html>

```