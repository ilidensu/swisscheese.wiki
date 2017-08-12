Window object can be type **palette**, **window **and **dialog**. Dialog does not require the #targetengine to persist on the screen. However it does not allow you to select or interact with the rest of indesign program. Both Palette and Window require the targetengine and will allow interaction with the rest of indesign.

    #targetengine 'persistentRequired';
    var win = new Window("palette");
    win.show();

or

    #targetengine 'persistentRequired';
    var win = new Window("window");
    win.show();

or

    var win = new Window("dialog");
    win.show();


