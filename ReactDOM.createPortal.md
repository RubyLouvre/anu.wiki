```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
    <script type='text/javascript' src="./test/react-dom.js"></script>-->
    <script src="./test/react.development.js"></script>
    <script src="./test/react-dom.development.js"></script>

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
      
        class Container extends React.Component
        {
          constructor(props) {
            super(props);
            this.state = {
              show: false
            }
          }
          
          _show() {
            console.log("show")
            document.getElementById('console').innerHTML += 'SHOW<br>';
            this.setState({show: true});
          }
          
          _close(e) {
            e.stopPropagation()
            console.log("hide")
            document.getElementById('console').innerHTML = '';
            this.setState({show: false});
          }
          
          render() {
            const {show} = this.state;
            
            return (
              <div style={{background: 'red'}} onClick={this._show.bind(this)}>
                <div>Click me to show the Portal content</div>
                <div>State: {show && 'visible' || 'hidden'}</div>
                {show && <Portal>
                  <div style={{background: 'green'}}>
                    <button onClick={this._close.bind(this)}>&times; close portal</button>
                  </div>
                </Portal>}
              </div>
            )
          }
        }
        
        class Portal extends React.Component
        {
          constructor(props) {
            super(props);
            this.node = document.createElement('div');
            document.body.appendChild(this.node);
          }
          
          render() {
            return ReactDOM.createPortal(this.props.children, this.node);
          }
        }
        ReactDOM.render(<Container />, document.getElementById('example'));
        
        
               </script>
</body>

</html>

```