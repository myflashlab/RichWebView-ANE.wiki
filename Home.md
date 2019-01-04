For ANE setup requirements and dependency ANEs, check [here](https://github.com/myflashlab/RichWebView-ANE).

## 1.Initializing the ANE ##
The AS3 API of this ANE is different if you are using it on Android or iOS. We made this decision because the native APIs of webview on Android and iOS work VERY different and making them look similar on the AIR side could limit us from providing you with their full potential. However, in this page you will learn how to initialize and work with this ANE on both sides.

Import the following packages:
```actionscript
import com.myflashlab.air.extensions.richWebView.*;
import com.myflashlab.air.extensions.richWebView.ios.*;
import com.myflashlab.air.extensions.richWebView.android.*;
import com.myflashlab.air.extensions.dependency.OverrideAir;
```

to initialize the ANE, call the ```init``` method and pass in the ```flash.display.Stage``` object as follow.
```actionscript
RichWebView.init(stage);
```
You must make sure that you are passing the ```stage``` when it is not null and when it has the correct stageWidth and stageHeight. The ANE will use those values to be able to correctly place the webview windows on the stage.

Then, you must know what platform you are running in. use [OverrideAir](https://github.com/myflashlab/common-dependencies-ANE/tree/master/overridAir) to find out.
```actionscript
// running on iOS or Android?
if(OverrideAir.os == OverrideAir.ANDROID) trace("You are running on an Android device");
else if(OverrideAir.os == OverrideAir.IOS) trace("You are running on an iOS device");
else trace("you are not running on a real device!");
```

After initializing the ANE, if you are on Android, you might want to set some global [properties/methods](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/richWebView/android/Android.html). While you can checkout the [asdoc](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/richWebView/android/Android.html) to see the complete list, below are a few important ones:

```actionscript
// set to false only if you have used "AIR_NOANDROIDFLAIR" to remove the 'air.' prefix from your app package name
RichWebView.android.airPrefixEnabled = true;

// call this only if you want to take snapshots from webview contents
RichWebView.android.enableSlowWholeDocumentDraw();
```

## 2.Initializing a new instance of WebView ##
On Android, you can create a new instance of WebView class by calling ```RichWebView.android.getInstance``` and iOS, you must call ```RichWebView.ios.getInstance```.

```actionscript
// on iOS, the WebView class is: com.myflashlab.air.extensions.richWebView.ios.WebView
var _webvie:WebView = RichWebView.ios.getInstance(0, 0, stage.stageWidth, stage.stageHeight * 0.5);

// on Android, the WebView class is: com.myflashlab.air.extensions.richWebView.android.WebView
var _webvie:WebView = RichWebView.android.getInstance(0, 0, stage.stageWidth, stage.stageHeight * 0.5);
```

**Notice:** If you are using both variables for Android and iOS in one class, make sure to use their full class name to avoid compilation conflicts.

Now that you have a new instance of the WebView class, it's time to configure its settings, attach the required listeners, add the native window to AIR stage and eventually load the content in it. 

Based on what kind of data you are trying to load in your webview instance, you may need to do things a bit differently which I'll explain in details below.

## 3.Adding Listeners ##
After you have initialized an instance of your WebView class, it's time to add listeners. Listeners will help you know the page load progress and other events like touch, screenshot or messages being received from JS.

**On Android**, you would might need the following listeners. Notice that the WebViewEvents class is **com.myflashlab.air.extensions.richWebView.android.WebViewEvents**
```actionscript
// dispatches when you hit the device's back button when there's a WebView window on the stage.
_webview.addEventListener(WebViewEvents.BACK_PRESSED, onBackPressed);

// dispatches when the page is about to start loading. This event
// gives you the chance to prevent the page from loading!
_webview.addEventListener(WebViewEvents.PAGE_STARTING, onPageStarting);

_webview.addEventListener(WebViewEvents.PAGE_STARTED, onPageStarted);
_webview.addEventListener(WebViewEvents.PAGE_FINISHED, onPageFinished);
_webview.addEventListener(WebViewEvents.PAGE_PROGRESS, onPageProgress);

// dispatches when JS is sending a message to AIR
_webview.addEventListener(WebViewEvents.RECEIVED_MESSAGE_FROM_JS, onReceivedMessage);

// dispatches if there's an error while loading the content
_webview.addEventListener(WebViewEvents.ERROR, onError);
_webview.addEventListener(WebViewEvents.ERROR_SSL, onError);

// dispatches when the web page screenshot is ready
_webview.addEventListener(WebViewEvents.SCREENSHOT, onScreenshot);

// dispatches when a touch happens somewhere in the webview window
_webview.addEventListener(WebViewEvents.TOUCH, onTouch);

function onBackPressed(e:WebViewEvents):void
{		
    if(_webview.canGoBack()) _webview.goBack(); else
    {
        _webview.close();
        _webview = null;
    }
}

function onPageStarting(e:WebViewEvents):void
{
    trace("onWebviewFile_PageStarting url = " + e.url);
	
    if(e.url.indexOf("mailto:") == 0)
    {
        // prevent webview from loading the url itself
        e.decision(false);
		
        _webview.callJS("diplayAlert('You have decided to let AIR handle this type of links! > mailto:*****')");
    } 
    else if(e.url.indexOf("tel:") == 0)
    {
        // prevent webview from loading the url itself
        e.decision(false);

        _webview.callJS("diplayAlert('You have decided to let AIR handle this type of links! > tel:*****')");
    } 
    else
    {
        // Let webview load the url normally
        e.decision(true);
    }
}

function onPageStarted(e:WebViewEvents):void
{
    trace("onPageStarted = " + e.url);
}
	
function onPageFinished(e:WebViewEvents):void
{
    trace("onPageFinished = " + e.url);
}
	
function onPageProgress(e:WebViewEvents):void
{
    trace("onPageProgress progress: ", e.progress);
}

function onReceivedMessage(e:WebViewEvents):void
{
    trace("onReceivedMessage: ", e.msg);
}

function onError(e:WebViewEvents):void
{
    trace("onError: " + e.msg);
}

function onScreenshot(e:WebViewEvents):void
{	
    trace("onScreenshot dimension: " + e.width + "x" + e.height);
    trace("onScreenshot file: " + e.file.nativePath);
}

function onTouch(e:WebViewEvents):void
{
    trace("onTouch > " + "x = " + e.x + " y = " + e.y);
}
```

On the **iOS** side however, you would add these listeners: Notice that the WebViewEvents here are all **com.myflashlab.air.extensions.richWebView.ios.WebViewEvents**

```actionscript
_webview.addEventListener(WebViewEvents.PAGE_STARTING, onPageStarting);
_webview.addEventListener(WebViewEvents.PAGE_STARTED, onPageStarted);
_webview.addEventListener(WebViewEvents.PAGE_FINISHED, onPageFinished);
_webview.addEventListener(WebViewEvents.PAGE_PROGRESS, onPageProgress);
_webview.addEventListener(WebViewEvents.RECEIVED_MESSAGE_FROM_JS, onReceivedMessage);
_webview.addEventListener(WebViewEvents.ERROR, onError);
_webview.addEventListener(WebViewEvents.SCREENSHOT, onScreenshot);
_webview.addEventListener(WebViewEvents.TOUCH, onTouch);
```

## 4.Configuring the WebSettings ##
Before adding the webview instance to your AIR stage, you must set its WebSettings. You can access these settings via ```_webview.settings```. On Android, it will point to this class: [**com.myflashlab.air.extensions.richWebView.android.WebSettings**](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/richWebView/android/WebSettings.html) but on iOS, it will point to this one: [	**com.myflashlab.air.extensions.richWebView.ios.WebSettings**](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/richWebView/ios/WebSettings.html)

There are many interesting settings for your webview instance; Read the asdoc to know what settings you can configure, but I should explain the important part. Which is to enable JS/AIR communication.

on **iOS**, make sure you have set the following settings:
```actionscript
_webview.settings.preferences.javaScriptEnabled = true;
_webview.settings.addJavascriptInterface();
```
This will make sure that when your page content is loaded, (when ```WebViewEvents.PAGE_FINISHED``` happens) the AirBridge Script will be injected to the content and you can send messages to and from JS.

on **Android**, make sure you have set
```actionscript
_webview.settings.javaScriptEnabled = true;
```
later, after you added the webview to the stage using ```_webview.addView();```, you must call
```
_webview.addJavascriptInterface();
```
to make sure the AirBridge Script will be injected to the content when ```WebViewEvents.PAGE_FINISHED``` happens.

## 5.Adding WebView to AIR Stage ##
On **Android**, simply call ```_webview.addView();``` and the webview instance will be added to the stage at the exact location where you specified when initializing it.

On **iOS** however, it will take a few miliseconds so you have to register a callback function to know when the native window will be added to the stage:

```actionscript
_webview.addView(onWebViewAddedToStage);

function onWebViewAddedToStage():void
{
    // now you can load content
}
```

## 6.Managing WebView Properties ##
After you have added the webview instance to the AIR stage, it's time to manage the properties. Scrollbar properties or background color or iOS keyboard dismiss behavior.

**Reminder:** As said before, to make sure JS/AIR communication is happening on **Android**, you must call ```_webview.addJavascriptInterface();``` AFTER ```_webview.addView();```

There are many different properties you may like to set for your webview which I suggest you check out the sample [Android](https://github.com/myflashlab/RichWebView-ANE/blob/master/AIR/src/MainAndroid.as) and [iOS](https://github.com/myflashlab/RichWebView-ANE/blob/master/AIR/src/MainIos.as) projects. But below, I will mention a few of them:

```actionscript
// Android and iOS
_webview.setBackgroundColor("#f8f7ff"); // color format is: AARRGGBB or RRGGBB

// iOS only
_webview.scrollView.keyboardDismissMode(ScrollViewKeyboardDismissMode.INTERACTIVE);

// Android only
_webview.scrollBarStyle = Scroller.INSIDE_OVERLAY;
```

## 7.Loading Content ##
In your webview, you are either loading a local html file, an HTML String or a URL. 

**Load HTML String:**
```actionscript
var dataSettings:HtmlDataSettings = new HtmlDataSettings();
dataSettings.baseUrl = null;
dataSettings.encoding = "UTF-8";
dataSettings.mimeType = "text/html";
dataSettings.data = "<html xmlns=\"http://www.w3.org/1999/xhtml\"><head><meta http-equiv=\"Content-Type\" content=\"text/html; charset=iso-8859-1\"><title>RichWebView ANE</title></head><body><p>This is a String which is shown on the RichWebView ANE as an HTML content.<br><br>Enjoy Building AIR apps<br><a href=\"http://www.myflashlabs.com/\">myflashlabs Team</a></p></body></html>";
			
// load content
_webview.loadData(dataSettings);
```

**Load Local File:**
```actionscript
// To make sure local files run correctly, you must copy them to File.applicationStorageDirectory
var src:File = File.applicationDirectory.resolvePath("demoHtml");
var dis:File = File.applicationStorageDirectory.resolvePath("demoHtml");
src.copyTo(dis, true);

// on Android:
_webview.loadFile(File.applicationStorageDirectory.resolvePath("demoHtml/index.html"));

// on iOS:
_webview.loadFile(File.applicationStorageDirectory.resolvePath("demoHtml/index.html"), File.applicationStorageDirectory);
```

**Load URL:**
```actionscript
_webview.loadUrl("https://www.google.com/");
```

## 8.Close/Remove WebView Instance ##
If you want to close the webview instance and free the resources, simply remove the listeners then call ```_webview.close();``` and eventually set ```_webview = null;```

But there are times when you want to hide the webview window for a short period of time and then show it back and you want this to happen very quickly. in this case, you should be using ```_webview.hide()``` and ```_webview.show()```.


## Using Android CustomTab and iOS SafariViewController
A webview window is very flexible but it has many settings and configurations. in your app, you might want to simply use the Android Custom Tab feature or the SafariViewController tool on iOS. We are calling this feature in our ANE, the Embedded browser. To open it, follow the below guidline:

**On Android**, after initializing the ANE, ```RichWebView.init(stage);```, you must make sure if the current running device supports CustomTabs or not. And if it does, pass in the probable url which it is supposed to open in future. This will load some resources in background to make sure the URL will open VERY fast when it is required.
```actionscript
if(RichWebView.android.embeddedBrowser.isSupported)
{
    // init and warm-up the embeddedbrowser
    RichWebView.android.embeddedBrowser.init("https://www.google.com/");
			
    // Add listeners for the embedded browser
    RichWebView.android.embeddedBrowser.addEventListener(WebViewEvents.EMBEDDED_BROWSER_ACTION, onEmbeddedBrowserAction);
    RichWebView.android.embeddedBrowser.addEventListener(WebViewEvents.EMBEDDED_BROWSER_NAVIGATION_EVENT, onEmbeddedBrowserNavigationEvent);
}

function onEmbeddedBrowserNavigationEvent(e:WebViewEvents):void
{
    switch(e.state)
    {
        case EmbeddedBrowser.NAVIGATION_STARTED:

            trace("EmbeddedBrowser NAVIGATION_STARTED");
				
        break;
        case EmbeddedBrowser.NAVIGATION_FINISHED:
				
            trace("EmbeddedBrowser NAVIGATION_FINISHED");
				
        break;
        case EmbeddedBrowser.NAVIGATION_FAILED:
				
            trace("EmbeddedBrowser NAVIGATION_FAILED");
				
        break;
        case EmbeddedBrowser.NAVIGATION_ABORTED:
				
            trace("EmbeddedBrowser NAVIGATION_ABORTED");
				
        break;
        case EmbeddedBrowser.CLOSED:
				
            trace("EmbeddedBrowser CLOSED");
				
        break;
        default:
    }
}
	
function onEmbeddedBrowserAction(e:WebViewEvents):void
{
    trace("onEmbeddedBrowserAction (" + e.item + ") URL: " + e.url);
}
```

Finally, when you are ready to open the embedded Browser in your Android page, do it like this:

**NOTICE:** the ```EmbeddedBrowserSettings``` class is this one: [com.myflashlab.air.extensions.richWebView.android.EmbeddedBrowserSettings](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/richWebView/android/EmbeddedBrowserSettings.html) don't confuse it with the iOS one.

```actionscript
var settings:EmbeddedBrowserSettings = new EmbeddedBrowserSettings();
settings.toolbarColor = "#3F51B5";
settings.secondaryToolbarColor = "#303F9F";
settings.addMenuItem("item 1");
settings.addMenuItem("item 2");
settings.addMenuItem("item 3");
settings.addMenuItem("item 4");
settings.actionButton("ic_default_action_btn_for_custom_tab", "action btn description"); // use the Resource Manager Tool in the ANELAB software to add more icons into "richWebView.ane"
settings.enableUrlBarHiding = true;
settings.closeBtnIcon = "ic_default_close_btn_for_custom_tab"; // use the Resource Manager Tool in the ANELAB software to add more icons into "richWebView.ane"
settings.showTitle = true;
settings.defaultShareMenuItem = true;
settings.isWeakActivity = false;

RichWebView.android.embeddedBrowser.open("https://www.google.com/", settings);
```

**On iOS**, you don't have to check if EmbeddedBrowser is supported or not. because this feature will always be supported on iOS 9.0+ and this ANE works on iOS 9.0+ so we're safe to go ahead.

```actionscript
// Add listeners for the embedded browser
RichWebView.ios.embeddedBrowser.addEventListener(WebViewEvents.EMBEDDED_BROWSER_ACTION, onEmbeddedBrowserAction);
RichWebView.ios.embeddedBrowser.addEventListener(WebViewEvents.EMBEDDED_BROWSER_NAVIGATION_EVENT, onEmbeddedBrowserNavigationEvent);

function onEmbeddedBrowserNavigationEvent(e:WebViewEvents):void
{
    switch(e.state)
    {
        case EmbeddedBrowser.NAVIGATION_FINISHED:
				
            trace("EmbeddedBrowser NAVIGATION_FINISHED");
				
        break;
        case EmbeddedBrowser.CLOSED:
				
            trace("EmbeddedBrowser CLOSED");
				
        break;
        default:
    }
}
	
function onEmbeddedBrowserAction(e:WebViewEvents):void
{
    trace("onEmbeddedBrowserAction (" + e.item + ") URL: " + e.url);
}
```

then open it when you need it:

```actionscript
var settings:EmbeddedBrowserSettings = new EmbeddedBrowserSettings();
settings.barColor = "#CCCCCC";
settings.controlColor = "#AAAAAA";
settings.entersReaderIfAvailable = true;

RichWebView.ios.embeddedBrowser.open("https://www.google.com/", settings);
```

On iOS, ```EmbeddedBrowserSettings``` is this one: [com.myflashlab.air.extensions.richWebView.ios.EmbeddedBrowserSettings](http://myflashlab.github.io/asdoc/com/myflashlab/air/extensions/richWebView/ios/EmbeddedBrowserSettings.html)
