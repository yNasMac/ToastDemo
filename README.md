

# ToastDemo
类似 Android 的 Toast 基于 Xcode 7 / Swift 2.0。将 `OrderedSet.swift` 拖入项目即可使用。

  Toast.makeActivity(self, message: "activity view is show").show()   // 弹出一个活动状态
  
  Toast.makeText(self, message: "Toast \(++index)", duration: 3).show() // 弹出一个提示文字
