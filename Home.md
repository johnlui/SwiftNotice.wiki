#Documentation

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

## make it auto-clear

```swift
self.noticeTop("OK!", autoClear: true)

self.noticeSuccess("Success!", autoClear: true)
self.noticeError("Error!", autoClear: true)
self.noticeInfo("Info", autoClear: true)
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