# Apple全新的UI框架：SwiftUI

## 一、SwiftUI简介
> Better apps，Less Code

![avatar](./logo.png)

SwiftUI是一种基于Swift的强大能力，简单创新地构建用户界面的解决方案，可以适用于Apple所有的平台上。

SwiftUI使用力声明式语法，将UI对象的创建，销毁全部交给机器去做，而我们只需要声明我们想要的UI是什么样的。所以我们在使用SwiftUI的时候，可以用更少的代码量来实现（和之前）同样的功能。

此外，Xcode还为SwiftUI提供了预览功能，我们构建的UI界面可以「所写即所得」，可以帮助我们更快速地调整UI效果。而OC或者Swift只能借助类似与InjectionIII这种工具才能实现这种效果。

## 二、工具使用指南
### 1、环境准备：
macOS 卡特琳娜系统（Catalina）、Xcode 10.15以上

### 2、创建项目
> 和创建普通项目的步骤类似，需要注意的一点就是在UserInterface选项中选择SwiftUI来创建

![create](./create.png)

> 创建好之后，系统会自动为我们生成一个三个文件
* AppDelegate.Swift
```
管理App的生命周期 
```
* SceneDelegate.Swift
```
为整个SwiftUI创建入口的场景
```
* ContentView.Swift
```
一个默认的SwiftUI界面
```


### 3、在Xcode中预览界面
````
选中Cavans之后，点击Resume就可以预览当前SwiftUI的界面效果。
````
![yulan](./yulan.gif)

```
在预览界面，按住command，点击控件，我们可以查看当前控件的一些属性，并添加一些控件。点击Xcode右上角+，可以添加一些SwiftUI的组件，例如Image，Button等
```
![add](./add.gif)



## 三、实战部分
> 接下来我们实现一个地标详情页的设计，UI效果如下图：

![s](./landmark.png)

这个界面主要有三部分组成：地图界面（LocationView）、地标界面（CircleView）和文案界面（ContentView）

### 1、地图界面
> 实现地图效果，我们需要引入原生的地图组件，所以LocationView 需要实现UIViewRepresentable协议，而不是默认的View协议。
```
struct LocationView: UIViewRepresentable {
    func makeUIView(context: Context) -> MKMapView {
        return MKMapView(frame: .zero)
    }

    func updateUIView(_ uiView: MKMapView, context: Context) {
        let coordinate = CLLocationCoordinate2DMake(40.080606, 116.349358)
        let span = MKCoordinateSpan(latitudeDelta: 0.04, longitudeDelta: 0.04)
        let region = MKCoordinateRegion(center: coordinate, span: span)
        
        uiView.setRegion(region, animated: true)
    }
    
}
```
![avatar](./code_location.png)
### 2、地标界面
> 地标界面，主要是展示一张图片，所以我们使用到了Image组件。
```
struct LandMarkView: View {
    var body: some View {
    Image("typark").clipShape(Circle()).overlay(Circle().stroke(Color.white, lineWidth: 4)).shadow(radius: 5)
    }
}
```
![avatar](./code_landmark.png)
### 3、文案界面
> 在这个界面中，我们使用到了HStack和VStack，这是SwiftUI中提供的两个伸缩布局的容器，类似于UIStackView。“见名知义”，HStack就是水平容器，VStack是垂直容器。
````
import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            LocationView().edgesIgnoringSafeArea(.all).frame(height:300)
            LandMarkView().offset(y: -110).padding(.bottom, -110)
            VStack(alignment: .leading) {
                Text("回龙观体育公园").font(.title)
                HStack {
                    Text("开放式公园").font(.subheadline)
                    Spacer()
                    Text("北京市").font(.subheadline)
                }
            }.padding()
            Spacer()
        }
        
    }
}
````
```
预览图如下
```
![image](./code_content.png)