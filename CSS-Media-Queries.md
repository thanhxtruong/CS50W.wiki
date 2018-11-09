1. **Background:**<br/>
   CSS2 introduced the `@media` rule making it possible to define different style rules for different media types (computer screens, printers, hand-held devices, tv-type devices, etc.). However, these media types never got a lot of support by devices, other than the print media type.<br/>
   CSS3 extended the media type idea by looking at the capabilities of the device rather than the type of device.<br/>
   Used to check for width/height of viewport/device, orientation, resolution.<br/>
2. **Syntax** consists of a media type and one or more expressions resolving to either true or false. The result of the media query is true if the specified media type matches the type of device the document is being displayed on and all expressions in the media query are true. When the media query is true, the corresponding style sheets/rules are applied following the normal cascading rules.<br/>
   `@media not|only mediatype and (expressions){
        CSS-Code;
    }`<br/>
3. **Media Types:** `all`, `print`, `screen`, `speech`. <br/>
