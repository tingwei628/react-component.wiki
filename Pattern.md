### 1. Render Props 
> Reference [Use a Render Prop!@Michael Jackson](https://cdb.reacttraining.com/use-a-render-prop-50de598f11ce)

```js

class M extends React.Component {
  static propTypes = {
    render: PropTypes.func.isRequired
  }

  state = { x: 0 }

  handleAction = (event) => {
    this.setState({
      x: event.clientX
    })
  }

  render() {
    return (
      <div  onMouseMove={this.handleAction}>
        {this.props.render(this.state)}
      </div>
    )
  }
}



const App = React.createClass({
  render() {
    return (
      <div>
        // use render function to pass component!
        <M render={({ x }) => (
          <h1>The mouse position is ({x})</h1>
        )}/>
      </div>
    )
  }
})

ReactDOM.render(<App/>, document.getElementById('your_root'))

```

### 2. [react-higher-order-component-patterns-in-typescript@jrwebdev](https://medium.com/@jrwebdev/react-higher-order-component-patterns-in-typescript-42278f7590fb)