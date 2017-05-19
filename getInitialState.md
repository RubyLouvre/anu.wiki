
测试getInitialState 方法
```html
<!DOCTYPE html>
<html>

<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width">
   
    <script src='./dist/anu.js'></script>
    <script src="./test/babel.js"></script>
    <script type='text/babel'>
  
     
        var Counter = React.createClass({
            getInitialState: function() {
                // naming it initialX clearly indicates that the only purpose
                // of the passed down prop is to initialize something internally
                return {
                    count: this.props.initialCount
                };
            },

            handleClick: function() {
                this.setState({
                    count: this.state.count + 1
                });
            },

            render: function() {
                return (<div onClick={this.handleClick.bind(this)}>{this.state.count}</div>);
            }
        });
        window.onload = function() {
            ReactDOM.render(<Counter initialCount={7}/>, document.body);
        }
    </script>
</head>

<body>
    <div>这个默认会被清掉</div>
</body>

</html>
```