# SIL
<p style='color:red'>This is some red text.</p>
* [UINT sil_initSil(UINT width, UINT height, char *title, void *hInstance)](#uint-sil_initsiluint-width-uint-height-char-title-void-hinstance)
* [void sil_mainLoop()](#void-sil_mainloop)
* [UINT sil_setLog(char *logname, BYTE flags)](#uint-sil_setlogchar-logname-byte-flags)
* [void sil_quitLoop()](#void-sil_quitloop)

***

### UINT sil_initSil(UINT width, UINT height, char *title, void *hInstance)

Initialize Global SIL context. It will be used to contain SIL related paramaters like logging and dimensions of window / display. This function will also trigger the creation of a global display context (_sil_initDraw_) and global logging context  (_log_init_)
Per program, there can only one SIL context, so only a single window/display and one logging mechanism.
This function will initialize logging with default values, using stdout (plain console, no files) as output and "LOG_INFO|LOG_VERBOSE" as flags for kind of messages. This can be overridden by [_sil_setLog()_](#sil_setlogchar-logname-byte-flags) function, a good practice to call this next after initialization is ok.

**Input:**
| parameter           | description |
|---------------------|-------------------------------------------------------------------------------------|
| UINT width, height  | dimensions of window to create (or screen display, depending on target environment) |
|char *title    | Title to use for window (in windowed environments)|
|void *hInstance| Only for Windows/GDI; Windows instance handle from WinMain|



**Return Values:**

SILERR_ALLOK (0) when there is no error, above 0 will be error.

**Note:** 

Since this is the initialization of all error and logging functions, you can't use _log_lasterr()_ for this function itself.

***


### void sil_mainLoop()

Enters a endless loop to capture events, until display or window is closed or _sil_quitloop()_ is called. It will be responsible for figuring out what event has to send to which eventhandler. All layers can have an eventhandler attached to it. Those eventhandlers are self-writen C-functions of the type 

    UINT handlerfunctionname(SILEVENT *event) 

All information of the event will be stored inside the event struct itself and function may return 0 if it ignored the event or don't want to update the display. Any other value will trigger a _sil_displayUpdate()_.
Mouse events are only send to eventhandler of top most layer _that is visible_ (and do have set an eventhandler for it, of course).


check the separate functions for more information about using the handlers and event struct:
| name | description |
|------|-------------|
|sil_setTimerHandler| Timer events (not bound to single layer) |
|sil_setClickHandler| Mouse Click events, when mouse pointer is above a layer |
|sil_setKeyHandler| Key events, send to topmost layer who matches the filter (for quickkeys) or just has a "catchall" set |
|sil_setHoverHandler | When mouse enters or leaves a layer |
|sil_setDragHandler | Combination of Hover & Click, used to make drag & drop easier |



**Note:** 

Although it makes lives easier, it is not required to use this mainloop. You could also get the events yourself calling _sil_getEventDisplay()_ directly to receive events. This might be usefull if you want to incorporate other triggers as well, like updates on sockets or files. Be aware though, that on most systems, delaying GUI events, because of processing other things, might result in "choppy" look-and-feel of GUI itself.  


***

### UINT sil_setLog(char *logname, BYTE flags)

Set global logging parameters.

**Input:**
| parameter           | description |
|---------------------|-------------------------------------------------------------------------------------|
|char *logname  | Filename of the logs. When set to "NULL", stdout will be used|
|flags          | Flag(s) (use '\|' to combine ) what to send to this log |


Loggingflags can be
|flags   | type | logmessage prefix |
|--------|------|-------------------|
|LOG_INFO|    Errors and Warnings| "ERR:" and "WARN:" |
|LOG_VERBOSE|other non-critical information | "INF:" |
|LOG_DEBUG | debugging information | "DBG:" |

Setting no flags ("0") will disable all logging.

**Return Values:**

SILERR_ALLOK (0) when there is no error, above 0 will be error.

**Note:** 

Since this is the initialization of logging itself, you can't use _log_lasterr()_ for this function.

***

### void sil_quitLoop()

Ends the [_sil_mainLoop()_](#void-sil_mainloop). The mainloop will still handle the event it is working on, but will not take in new events and returns. Using this function, you can "stop" or "pause" the processing of events inside handlers. Doing this you can set a key to stop the program (other then being killed by the user itself, like pressing alt+f4 or closing window or windowsserver, depending on target environment).
It can also be used to do some regular cleanup or checks, when used within a timer handler. 
