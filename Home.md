#Documentation

## screen orientation switching problem

The simulator and the physical device are totally different on screen orientation changing. SwiftNotice can't play well in a simulator but plays very well on device. Just try it!

## how to use

```swift
self.pleaseWait()

self.noticeTop("OK!")

self.noticeSuccess("Success!")
self.noticeError("Error!")
self.noticeInfo("Info")

self.noticeOnlyText("Only Text")

self.clearAllNotice() // clear
```

## use custom images in self.pleaseWait()

```swift
var imagesArray = Array<UIImage>()
for i in 1...7 {
    imagesArray.append(UIImage(named: "loading\(i)")!)
}
self.pleaseWaitWithImages(imagesArray, timeInterval: 50)
```

## make it auto-clear

```swift
self.noticeTop("OK!", autoClear: true)

self.noticeSuccess("Success!", autoClear: true)
self.noticeError("Error!", autoClear: true)
self.noticeInfo("Info", autoClear: true)
```

## auto-clear and set auto-clear-time

```swift
self.noticeTop("OK!", autoClear: true, autoClearTime: 1)

self.noticeSuccess("Success!", autoClear: true, autoClearTime: 10)
self.noticeError("Error!", autoClear: true, autoClearTime: 10)
self.noticeInfo("Info", autoClear: true, autoClearTime: 10)
```
## old api with full power

```swift
self.notice("Success!", type: NoticeType.success, autoClear: true)
self.notice("Error!", type: NoticeType.error, autoClear: true)
self.notice("Info", type: NoticeType.info, autoClear: true)
```

## use SwiftNotice anywhere

```swift
SwiftNotice.wait()
SwiftNotice.noticeOnSatusBar("noticeOnSatusBar", autoClear: true, autoClearTime: 1)
SwiftNotice.showText("showText")
SwiftNotice.showNoticeWithText(NoticeType.success, text:"showNoticeWithText", autoClear: true, autoClearTime: 3)
SwiftNotice.clear()
```