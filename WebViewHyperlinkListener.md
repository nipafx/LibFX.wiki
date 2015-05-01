This feature is concerned with adding a listener to JavaFX' [`WebView`](https://docs.oracle.com/javase/8/javafx/api/javafx/scene/web/WebView.html) which gets called when the user interacts with hyperlinks.

The feature's [concept is described below](#concept) before [examples](#examples) demonstrates its use. A [self-contained demo](https://github.com/CodeFX-org/LibFX/blob/master/src/demo/java/org/codefx/libfx/control/ControlPropertyListenerDemo.java) showcases it in action. There is also an explanatory comment on the package [`org.codefx.libfx.control.webview`](http://libfx.codefx.org/javadoc/org/codefx/libfx/control/webview/package-summary.html).

## Concept

JavaFX contains a `WebView`, which is basically a small browser. Unfortunately it does not provide an easy way to add a listener which gets called when the user interacts with hyperlinks. It is necessary to wriggle into the control's current [DOM document](https://docs.oracle.com/javase/8/docs/api/org/w3c/dom/Document.html) and work on the naked DOM classes.

This feature remedies the situation. It provides an interface `WebViewHyperlinkListener`, which is very similar to Swing's [`HyperlinkListener`](https://docs.oracle.com/javase/8/docs/api/javax/swing/event/HyperlinkListener.html) and also processes a [`HyperlinkEvent`](https://docs.oracle.com/javase/8/docs/api/javax/swing/event/HyperlinkEvent.html). The only difference is that its return value can prevent the `WebView` from further processing the event.

Listeners are added by calling the corresponding methods on the utility class `WebViews`. They are aware of [ListenerHandles](https://github.com/CodeFX-org/LibFX/wiki/ListenerHandle) and return such instances.

## Examples

Let's create a listener which prints the hyperlink event to the console:

``` Java
WebViewHyperlinkListener eventPrintingListener = event -> {
	System.out.println(WebViews.hyperlinkEventToString(event));
	return false;
};
WebViews.addHyperlinkListener(webView, eventPrintingListener);
```

If a listener should only be called for one event type, a filter can be used when adding it:

``` Java
WebViewHyperlinkListener activationCancelingListener =
		this::cancelSomeActivations;
WebViews.addHyperlinkListener(
		webView, activationCancelingListener,
		HyperlinkEvent.EventType.ACTIVATED);
```

In order to detach and reattach a listener the returned [listener handle](https://github.com/CodeFX-org/LibFX/wiki/ListenerHandle) can be used:

``` Java
WebViewHyperlinkListenerHandle printingListener = 
		WebViews.addHyperlinkListener(webView, this::printEvent);

// code...

printingListener.detach()

// code...

printingListener.attach()
```
