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

# React 的生命周期，componentWillMount -> render -> componentDidMount -> compoenetWillUnmount
    class Clock extends React.Component {
    constructor (props){ // constructor 生成构造函数
      super(props);　//调用父类
      this.state = {　//定义state
        time : new Date(),
      }
    }
    
    tick(){
      this.setState({　//setState　去改变state的值
        time : new Date(),
      }
      );
    }
    
    componentWillMount(){
      //alert("Will");
    }
    
    render(){
      //alert("Rendering");
      return <div> {this.state.time.toLocaleTimeString()} </div>
    }  
    
    componentDidMount(){
      //alert("Did");
      this.timerID = setInterval(
        () => this.tick()
        ,1000
      );
    }
    
    componentWillUnmount(){
        clearInterval(this.timerID);
    }
  }

