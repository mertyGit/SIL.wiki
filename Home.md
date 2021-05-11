# Simple Interactive Layers programming documentation

* **[[Programming with SIL]]**
  * Compiling
  * Basic Structure
  * Working with Events & Handlers
  * Timers
* **API Reference**
  * [[SIL]]
    * Creating and Destroying : _sil_initSIL & sil_destroySIL_
    * Logging: _sil_setLog_
    * Errors: _sil_setErr, sil_getErr, sil_err2Txt_
    * Loops: _sil_mainLoop, sil_quitLoop_
    * Timers: _sil_setTimeval, sil_getTimeval, sil_setTimerHandler_
  * [[Layer]]
    * Creating and destroying layers: _sil_addLayer, sil_mirrorLayer, sil_PNGtoNewLayer, sil_addCopy, sil_addInstance, sil_destroyLayer_
    * Working with Pixels on layers: _sil_putPixelLayer, sil_blendPixelLayer, sil_getPixelLayer, sil_clearLayer_
    * Layer stacking: _sil_getBottom, sil_getTop, sil_toAbove, sil_toBelow, sil_toTop, sil_toBottom, sil_swap_
    * Flags: _sil_setFlags, sil_clearFlags, sil_checkFlags_
    * Views: _sil_setView, sil_resetView_
    * Altering layers: _sil_resizeLayer, sil_setAlphaLayer_
    * Placing and moving: _sil_placeLayer, sil_moveLayer_
    * Handlers: _sil_setKeyHandler, sil_setClickHandler, sil_setHoverHandler, sil_setDragHandler_
    * Spritesheets: _sil_initSpriteSheet, sil_nextSprite, sil_prevSprite_
    * Displaying Layers: _sil_hide, sil_show_
  * [[Groups]]
    * Creating & destroying groups: _sil_createGroup, destroyGroup_
    * Using groups : _sil_addLayerGroup, sil_removeLayerGroup, sil_checkLayerGroup_
    * Manipulating all layers inside a group : _sil_hideGroup, sil_showGroup, sil_moveGroup, sil_nextSpriteGroup, sil_prevSpriteGroup, sil_setSpriteGroup, sil_resetViewGroup, sil_topGroup, sil_bottomGroup_
  * [[Text]]
    * Creating and destroying fonts : _sil_loadFont, sil_destroyFont_
    * Drawing text with fonts : _sil_drawText, sil_setAlphaFont_
    * Get dimensions of text : _sil_getTextWidth_
    * Get Font parameters : _sil_getPixelFont, sil_getCharFont, sil_getKerningFont, sil_getOutlineFont, sil_getHeightFont_
  * [[Drawing]]
    * placing PNG in layers: _sil_PNGintoLayer_
    * painting layers: _sil_paintLayer_
    * using colors: _sil_getBackgroundColor, sil_setBackgroundColor, sil_getForegroundColor, sil_setForegroundColor_
    * saving single or all layers: _sil_saveDisplay, sil_saveLayer_
    * Drawing Lines: _sil_drawLine, sil_drawLineAA_
    * Drawing Circles: _sil_drawCircle, sil_drawCircleAA_
    * Drawing Rectangles: _sil_drawRectangle_
    * Drawing Pixels: _sil_drawPixel, sil_blendPixel_
    * width of drawinglines: _sil_setDrawWidth, sil_getDrawWidth_
    * Scaling Layers: _sil_rescale_
  * [[Filters]]
    * Cropping: _sil_cropAlphaFilter, sil_cropFirstpixelFilter_
    * Adjust brightness : _sil_brightnessFilter_
    * Blur layer: _sil_blurFilter_
    * Create a border: _sil_borderFilter_
    * Set background pixels: _sil_alphaFirstpixelFilter_
    * Flipping image over x or y axis: _sil_flipxFilter, sil_flipyFilter_
    * Colors: _sil_rotateColorFilter, sil_reverseColorFilter, sil_grayFilter_
  * [[Framebuffers]]
    * Creating and Destroying : _sil_initFB, sil_destroyFB_
    * Using Pixels: _sil_putPixelFB, sil_getPixelFB_
    * Clearing : _sil_clearFB_
  * [[Logging]]
    * Initializing and closing : _log_init, log_close_
    * ASCII art: _log_box_off, log_box_on, log_div_
    * Hex dump : _log_dump_
    * Log message : _log_debug, log_err, log_info, log_verbose, log_warn, log_fatal_
    * Logging flags: _log_set_f, log_has_f_
  * [[Display]]
    * Creating and Destroying display: _sil_initDisplay, sil_destroyDisplay_
    * Retrieving events from Display : _sil_getEventDisplay_
    * Update display : _sil_updateDisplay_
    * Retrieving framebuffer type for display : _sil_getTypefromDisplay_ 
    * Capture whole screen : _sil_screenCapture_

