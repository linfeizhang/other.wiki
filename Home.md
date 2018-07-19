## 一、reason react中Flatlist列表滚动到指定位置

### 调用方法如下：

1. 定义一个ReasonReact ```ref``` 实例变量`myFlatlistRef`,来表示Flatlist。
2. 设置一个定时器，来设置个延迟，让flatlist控件先渲染出来，
2. 在回调函数中调用flatlist的`scrollToIndex`方法，将列表滚动到指定的位置。
参考文档：[React Ref](https://reasonml.github.io/reason-react/docs/zh-CN/react-ref)
,代码如下：
```java
...
open BsReactNative;
...
type state = {
  ...
  myFlatlistRef: ref(option(ReasonReact.reactRef)),
  timerId: ref(option(Js.Global.intervalId)),
};
...
let setFlatlistRef = (theRef, {ReasonReact.state}) => {
  state.myFlatlistRef := Js.toOption(theRef);
  /* wondering about Js.Nullable.toOption? See the note below */
};
...
let make = (~goBack: unit => unit, ~showLogin: unit => unit, _children) => {
  ...component,
  initialState: () => {
...
    myFlatlistRef: ref(None),
    timerId: ref(None),
  },
...
reducer: (action, state) =>
    switch (action) {
    | HandleClick =>
      ReasonReact.UpdateWithSideEffects(
        state,
        (
          _self =>
          switch (state.myFlatlistRef^) {
            | None => ()
            | Some(r) =>{
              switch (state.timerId^) {
                | Some(id) => Js.Global.clearInterval(id)
                | None => ()
              };
              ReasonReact.refToJsObj(r)##scrollToIndex({"viewPosition":0,"index":state.num,"animated":false});
            }
          }
        ),
      );
    | HideDevice =>
      ReasonReact.UpdateWithSideEffects(
        {...state, currentSystemId: None},
        (
          ...
             state.timerId := Some(Js.Global.setInterval(() => send(HandleClick), 100));
            //设置定时器，保证Flatlist控件渲染过后再去调scrollToIndex方法
        ),
      )
...
   <FlatList
       ref={self.handle(setFlatlistRef)}
       data=devices
       keyExtractor=((device, _) => device.device.systemId)
       onEndReachedThreshold=0.4
       getItemLayout= ((Some(devices),index)=>{ "length": 76, "offset": 76*index, "index": index})
...
 | Some(systemId) =>
        <EEDeviceInfo
          systemId
          showLogin
          goBack=(//返回页面时的回调函数
            () =>
              self.send(
                HideDevice,
              )
          )
        />
...          
```
### 使用过程中遇到的问题：
1. 定义`myFlatlistRef`变量的时候报以下错误：

```java
This has type:
  ref(resultValue)
But somewhere wanted:
  ref(option(ReasonReact.reactRef))

The incompatible parts:
  resultValue
  vs
  option(ReasonReact.reactRef)
```
代码：

```
...
type resultValue =
  | None
  | Error
  | NotMore;

type currentItem =
  | Initial
  | NoteInfo(int)
  | VideoInfo(int)
  | MonitorInfo(string);

type state = {
  devices: RemoteData.t(array(ServiceDevice.tDevice), string),
  currentSystemId: option(string),
  attention: int,
  pageNumber: int,
  isAttention: bool,
  isSift: bool,
  fuzzy: string,
  oldFuzzy: string,
  searchText: string,
  resultValue,
  currentItem,
...
```
原因是当state中用ref类型时，引用了多个Variant.修改只保留一个Variant：
```
...
type currentItem =
  | Initial
  | NoteInfo(int)
  | VideoInfo(int)
  | MonitorInfo(string);

type state = {
  devices: RemoteData.t(array(ServiceDevice.tDevice), string),
  currentSystemId: option(string),
  attention: int,
  pageNumber: int,
  isAttention: bool,
  isSift: bool,
  fuzzy: string,
  oldFuzzy: string,
  searchText: string,
  resultValue: string,
  currentItem,
...
```
2. 调用```scrollToIndex```时不起作用，
在node-modules/bs-react-native/src/components/flatList.re中
```java
...
[@bs.send]
external _scrollToIndex :
  (
    ReasonReact.reactRef,
    {
      .
      "index": int,
      "viewOffset": Js.undefined(int),
      "viewPosition": Js.undefined(int),
      "animated": Js.undefined(Js.boolean),
    }
  ) =>
  unit =
 /* "_scrollToIndex";*/  // 原始代码指向的原生方法名错误，没有“_”,


    "scrollToIndex"; // 修改为此方法名即可

let scrollToIndex =
    (ref, ~index, ~animated=?, ~viewOffset=?, ~viewPosition=?, ()) =>
  _scrollToIndex(
    ref,
    Js.Undefined.(
      {
        "index": index,
        "viewOffset": fromOption(viewOffset),
        "viewPosition": fromOption(viewPosition),
        "animated": fromOption(animated),
      }
    ),
  );
...
```
3. 在使用scrollToIndex方法的时候，要给flatlist配置getItemLayout，如果不设置getItemLayout属性的话，无法跳转到当前可视区域以外的位置，

### 设置itemLayout
getItemLayout属性是一个可选的优化，用于避免动态测量内容尺寸的开销。如果我们知道item的高度，就可以为FlatList指定这一个属性，来使FlatList更加高效的运行！
```
getItemLayout={(data, index) => ({
  length: 44, offset: (44 + 1) * index, index
})}
```
我们在上边使用的时候指定了item的高度为44，所以length参数为44；我们设置了分割线，且指定分割线的高度是1，所以offset参数为44+1。综合来看，设置这个属性应这样写：
```
getItemLayout={(data, index) => ({
  length: 你的item的height, offset: (你的item的height + ItemSeparator的height) * index, index
})}
```
设置这一属性，在调用FlatList的跳转函数的时候非常有用，否则可能会很卡顿！

## 二、键盘弹出后界面上移，导致DatePiker控件处在界面之外，当键盘收回时界面复原，DatePicker控件重新显示，键盘反复弹出返回导致DatePicker的内容高度被压缩。

原因暂时没找到，但是问题如下：

如果控件是个复合控件，那控件的第一层视图不会被压缩，第二层会被压缩，例如：
```
<View> // 这视图层不会被压缩
   <View> // 这个视图层会被压缩

   </View>
</View>
```

修改方法：
```
<Text value=date />
<DatePicker style=style />
// 设置Text来显示数据，设置DatePicker的背景色和文字颜色为透明，设置DatePicker的高度和Text高度一直为40，另设置DatePicker的mariginTop为-40，让DatePicker覆盖Text，
```

## 三、iOS推送点击通知app角标清0，通知栏不清空
```c
- (void)applicationDidBecomeActive:(UIApplication *)application{
    if (@available(iOS 11.0, *)) {
        [UIApplication sharedApplication].applicationIconBadgeNumber = -1;
    } else {
        UILocalNotification *localNotification = [[UILocalNotification alloc] init];
        localNotification.fireDate = [NSDate date];
        localNotification.applicationIconBadgeNumber = -1;
        [[UIApplication sharedApplication] scheduleLocalNotification:localNotification];
    }
    [JPUSHService setBadge:0];
}
```
可以控制角标的有三个对象，分别是

1.本地推送UILocalNotification的applicationIconBadgeNumber属性

2.远程推送的badge字段

3.UIApplication的applicationIconBadgeNumber属性

在这里，我们使用本地通知来控制角标。
因为当使用`[UIApplication sharedApplication].applicationIconBadgeNumber`方法清空角标的时候也会将通知栏清空，


