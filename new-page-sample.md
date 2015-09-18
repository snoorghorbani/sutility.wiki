```javascript
 scope.fn.successSignin = function () {
        scope.fn.closeSidebars();

        if (window["megamenus"]) {
            megamenus.login && megamenus.login.close();
            if (!megamenus['userprofile'])
                if (window['megamenuPlugin']) {
                    var __node = document.querySelector('#userprofileMenuHandler')
                    new megamenuPlugin('userprofile', __node);
                }
            _.css('#SignUpHolder', { display: 'none' });
        }
        _.mediaHandler.is.phablet() && location.reload();
    };
```