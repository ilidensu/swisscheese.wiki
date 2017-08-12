To make sure your window is persistent when creating it as a panel or palette you need to include this global. However for dialog windows they will maintain their persistence till you close the process. Window that is made as dialog objects will not allow you to interact with indesign. 

    #targetengine 'persistentRequired';
    var win = new Window("palette");

or

    #targetengine 'persistentRequired';
    var win = new Window("window");

or

    var win = new Window("dialog");



