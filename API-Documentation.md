## Settings
* [Native Settings](http://sachinchoolur.github.io/lightslider/settings.html) - Native JS library settings.

#### [LightSlider](https://github.com/BenDol/gwt-lightslider/blob/master/src/main/java/nz/co/doltech/gwtls/client/ui/LightSlider.java) Settings
Note that all settings must be applied before the LightSlider widget is attached or you need to call [LightSlider#reinitialize()](https://github.com/BenDol/gwt-lightslider/blob/master/src/main/java/nz/co/doltech/gwtls/client/ui/LightSlider.java#L590) after the settings are changed.
```java
/**
 * number of slides to show at a time.
 */
public void setItem(int item)

/**
 * Custom width for each slide.
 */
public void setAutoWidth(boolean autoWidth)

/**
 * Number of slides to be moved at a time.
 */
public void setSlideMove(int slideMove)

/**
 * Spacing between each slide.
 */
public void setSlideMargin(int slideMargin)

/**
 * Add custom class for slider, can be used to set different
 * style for different sliders.
 */
public void setAddClass(String addClass)

/**
 * Type of transition 'slide' and 'fade'.
 */
public void setMode(String mode)

/**
 * If true LightSlider will use CSS transitions. if falls jquery
 * animation will be used.
 */
public void setUseCss(boolean useCss)

/**
 * Type of easing to be used for css animations.
 */
public void setCssEasing(String cssEasing)

/**
 * Type of easing to be used for jquery animations.
 */
public void setEasing(String easing)

/**
 * Transition duration (in ms), e.g. speed:400.
 */
public void setSpeed(int speed)

/**
 * If true, the Slider will automatically start to play.
 */
public void setAuto(boolean auto)

/**
 * Pause autoplay on hover.
 */
public void setPauseOnHover(boolean pauseOnHover)

/**
 * If false, will disable the ability to loop back to the
 * beginning of the slide when on the last element.
 */
public void setLoop(boolean loop)

/**
 * Enable slideEnd animation.
 */
public void setSlideEndAnimation(boolean slideEndAnimation)

/**
 * The time (in ms) between each auto transition.
 */
public void setPause(int pause)

/**
 * Enable keyboard navigation.
 */
public void setKeyPress(boolean keyPress)

/**
 * If false, prev/next buttons will not be displayed.
 */
public void setControls(boolean controls)

/**
 * Custom html for prev control.
 */
public void setPrevHtml(String prevHtml)

/**
 * Custom html for next control.
 */
public void setNextHtml(String nextHtml)

/**
 * Change direction to right-to-left.
 */
public void setRtl(boolean rtl)

/**
 * Dynamically adjust slider height based on each slide's height.
 */
public void setAdaptiveHeight(boolean adaptiveHeight)

/**
 * change slide's direction from horizontal to Vertical.
 */
public void setVertical(boolean vertical)

/**
 * Set height of slider if vertical mode is active and item more than 1.
 */
public void setVerticalHeight(int verticalHeight)

/**
 * Width of gallery thumbnail while vertical mode active
 */
public void setVThumbWidth(int vThumbWidth)

/**
 * Number of gallery thumbnail to show at a time.
 */
public void setThumbItem(int thumbItem)

/**
 * Enable pager option.
 */
public void setPager(boolean pager)

/**
 * Enable thumbnails gallery.
 */
public void setGallery(boolean gallery)

/**
 * Spacing between gallery and slide.
 */
public void setGalleryMargin(int galleryMargin)

/**
 * Spacing between each thumbnails.
 */
public void setThumbMargin(int thumbMargin)

/**
 * Position of thumbnails . 'left', 'middle', 'right'.
 */
public void setCurrentPagerPosition(String currentPagerPosition)

/**
 * Enables touch support.
 */
public void setEnableTouch(boolean enableTouch)

/**
 * Enables desktop mouse drag support.
 */
public void setEnableDrag(boolean enableDrag)

/**
 * Enable free move(no limit) while swipe or drag.
 */
public void setFreeMove(boolean freeMove)

/**
 * Threshold for swipe actions to move left or right.
 */
public void setSwipeThreshold(int swipeThreshold)

/**
 * Separate settings per breakpoint.
 */
public void setResponsive(Responsive responsive)
```

## Events
```java
/**
 * Executes before slider start loading.
 */
public HandlerRegistration addBeforeStartHandler(BeforeStartHandler handler)

/**
 * Executes immediately after the slider is fully loaded.
 */
public HandlerRegistration addSliderLoadHandler(SliderLoadHandler handler)

/**
 * Executes immediately before each slide transition.
 */
public HandlerRegistration addBeforeSlideHandler(BeforeSlideHandler handler)

/**
 * Executes immediately after each slide transition.
 */
public HandlerRegistration addAfterSlideHandler(AfterSlideHandler handler)

/**
 * Executes immediately before each "Next" slide transition.
 */
public HandlerRegistration addBeforeNextSlideHandler(BeforeNextSlideHandler handler)

/**
 * Executes immediately before each "Prev" slide transition.
 */
public HandlerRegistration addBeforePrevSlideHandler(BeforePrevSlideHandler handler)
```

## Methods
```java
public final void goToSlide(int slide)

public final void goToPrevSlide()

public final void goToNextSlide()

public final void getCurrentSlideCount()

public final void refresh()

public final void play()

public final void pause()

public final void destroy()

protected final JsLightSlider getImpl()
```