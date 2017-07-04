#官方连接：
https://facebook.github.io/react/docs/state-and-lifecycle.html

# 定义一个Component， 并且render这个component
class Welcome extends React.Component{ // Use Capital as Component name, use extends and class to define a React Component
     render(){
        return <h1> Hello, {this.props.name}</h1> //{} to include JS code in HTML!
                                                  // And the html must be wrapped by one html element!
                                                  // use props! props 最好是不变的
                                                  // if return multiple html line, use ()
     }
}

const element = <Welcome name="React" />
ReactDOM.render(
  element,
  document.getElementById('container')
);

# React 的生命周期
  class Clock extends React.Component {
    constructor (props){　//constructor and props to set the state
      super(props); //super to call first.
      this.state = {
        time : new Date(),
      }
    }
    
    render(){
      return <div> {this.state.time.toLocaleTimeString()} </div>
    }  
  }


