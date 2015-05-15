#Documentation

## how to use

```swift
self.pleaseWait()

self.noticeTop("转发成功！")

self.successNotice("Success!")
self.errorNotice("Error!")
self.infoNotice("Info")

self.noticeOnlyText("Only Text")

self.clearAllNotice() // clear
```

## do not auto-clear

```swift
self.noticeTop("转发成功！", autoClear: false)

self.successNotice("Success!", autoClear: false)
self.errorNotice("Error!", autoClear: false)
self.infoNotice("Info", autoClear: false)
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
SwiftNotice.noticeOnSatusBar("noticeOnSatusBar", autoClear: false)
SwiftNotice.showText("showText")
SwiftNotice.showNoticeWithText(NoticeType.success, text:"showNoticeWithText", autoClear: true)
SwiftNotice.clear()
```