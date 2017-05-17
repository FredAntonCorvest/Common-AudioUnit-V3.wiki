# Preface

Building a UI that can be resized nicely has always been a challenge, and this is still true with the advent of the Audio Unit extension technology. Even if _Auto Layout_ provides a great solution you may find yourself having a UI composed by some fixed size sub views that may conflict with the size provided by a custom host parent view. You may think that following the Apple guideline will ride you away from any troubles … but the reality is not so clear.

Let's remember the Apple recommendation for most of the device, below you have the view size guideline for GarageBand iOS [(session 508 of the WWDC15)](http://devstreaming.apple.com/videos/wwdc/2015/508691kyzp/508/508_audio_unit_extensions.pdf):

* iPad Air 2048 x 670
* iPhone 6+ 2208 x 726
* iPhone 6 1334 x 404
* iPhone 5s 1136 x 350

Those recommendations are not carved in stone. The host parent view size may follow a specific manufacturer design and some hosts may also support both portrait and landscape mode. This support cannot be desactivated through your Audio Unit Extension, so even if you choose to support a specific mode you won’t have a choice and the width of your view may be shrinked heavily, especially e.g. in portrait mode.

# One possible solution I've implemented to face the issue: **the scroll view embedding** 

Since I've started my project I try to force myself to use _Auto Layout_ more and more. It currently doesn’t fit all my requirements but I'm sure it’s more a lack of knowledge from my side than something that is not supported by the technology itself.

Having my views already supporting _Auto Layout_, helps me finding a simple trick to fit my Audio Unit Extension V3 UI nicely in any host parent view. All I had to do is to embed my main view in a scroll view responsible to move its content across the horizontal axis, and to provide three constraints... There you go, problem solved.

The first diagram below provides an overview of the hierarchy and the constraints. I’ve deliberately removed the constraints on widgets for clarity purpose. Note that if your root is not a scroll view, embed your view (Editor/Embed in/Scroll View). The second diagram is the view controller (content view embedded in scroll view).

![storyboard](https://raw.githubusercontent.com/FredAntonCorvest/Common-AudioUnit-V3/master/misc/images/fac_storyboard.png)

![controller](https://raw.githubusercontent.com/FredAntonCorvest/Common-AudioUnit-V3/master/misc/images/fac_controller.png)

> Some important notes about the scroll view. To ensure a better user experience you should provide a custom UIScrollView. Look at the first diagram, have you noticed FAC Scroll View? I’ve set, in the identity inspector, my custom scroll view class. Here you have the version. It's a very simple approach but it ensures smooth scrolling.

```swift
public class FacScrollView: UIScrollView {
    public override init(frame: CGRect) {
        super.init(frame: frame)
        setup()
    }
    
    required public init?(coder aDecoder: NSCoder) {
        super.init(coder: aDecoder)
        setup()
    }
    
    public override func touchesShouldCancel(in view: UIView) -> Bool {
        return (view as? FacKnob) == nil;
    }
    
    func setup() {
        self.delaysContentTouches = false
    }
}
```

The class is responsible for blocking the scroll while you are touching the knobs and ensures proper animation on buttons (I’ve encoutered the issue on iPad). So replace _FacKnob_ by your favourite knob class and your are ready.

# Here you have the result

![demo](https://raw.githubusercontent.com/FredAntonCorvest/Common-AudioUnit-V3/master/misc/images/demoScroll.gif)

# Conclusion

As I've already said in the title, this is one possible solution. It's the solution I choose but maybe it will not fit your requirements. In this case you may think of implementing a scaling management of your view, or even something else.

I'm not a big fan of the scale solution because it can lead to weird tiny views. In addition, this solution implies modifying your views programmaticaly, requires special _KVO_ on bounds change... But nevermind, it may work for you, it’s just another approach.

I hope this little summary will help you to speed up your development, avoiding headache on basic UI stuff and giving you more room to develop your creativity on topics with more values.

Fred Anton Corvest [(Follow me)](https://twitter.com/fac_corvest)

***

_My name is Fred Anton Corvest alias FAC, I’m a software engineer by education with a passion for sound design. I'm the author of FAC Chorus, an Audio Unit v3 for iOS 10 (iPhone/iPad), engineered to emulate the behaviour of some famous classic chorus modules. It provides some unique features, such as the choice of the chorus character or the amount of feedback fed into each delay line. It suits any situation requiring subtle to drastic changes. [FreAntonCorvest.com](http://fredantoncorvest.com)_