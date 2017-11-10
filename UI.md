## Screen layouts
https://ninjamock.com/s/S9RGFWx
## Usage diagram (not finished)
![](http://www.gravizo.com/svg?https://g.gravizo.com/source/svg?;%20%20%20%20@startuml;%20%20%20%20[*]%20--%3E%20MainMenu;%20%20%20%20MainMenu%20:%20editor;%20%20%20%20MainMenu%20:%20gallery;%20%20%20%20MainMenu%20:%20login;%20%20%20%20MainMenu%20:%20settings;%20%20%20%20MainMenu%20:%20some%20random%20model%20as%20screen%20filler;%20%20%20%20MainMenu%20--%3E%20Settings;%20%20%20%20Settings%20:%20the%20name%20explains%20itself;%20%20%20%20Settings%20--%3E%20MainMenu;%20%20%20%20MainMenu%20--%3E%20NewModelDialog;%20%20%20%20NewModelDialog%20:%20setting%20up%20model%20for%20editing;%20%20%20%20NewModelDialog%20--%3E%20Editor;%20%20%20%20Editor%20:%20model%20editing;%20%20%20%20Editor%20:%20saving%20to%20local%20gallery;%20%20%20%20Editor%20:%20export%20as%20a%20file;%20%20%20%20Editor%20:%20sharing%20to%20online%20gallery%20%28needs%20logging%20in%29;%20%20%20%20Editor%20:%20physical%20model%20order;%20%20%20%20Editor%20:%20exit%20to%20main%20menu;%20%20%20%20Editor%20--%3E%20MainMenu;%20%20%20%20Editor%20--%3E%20OrderModelDialog;%20%20%20%20MainMenu%20--%3E%20Gallery;%20%20%20%20Gallery%20:%20view%20models%20in%20an%20editor-like%20environment;%20%20%20%20Gallery%20:%20order%20models;%20%20%20%20Gallery%20:%20load%20model%20and%20edit;%20%20%20%20Gallery%20--%3E%20Editor;%20%20%20%20Gallery%20--%3E%20OrderModelDialog;%20%20%20%20Gallery%20--%3E%20MainMenu;%20%20%20%20MainMenu%20--%3E%20MyModels;%20%20%20%20MyModels%20:%20like%20Gallery%20but%20contains%20only%20local%20models;%20%20%20%20MyModels%20--%3E%20Editor;%20%20%20%20MyModels%20--%3E%20OrderModelDialog;%20%20%20%20MyModels%20--%3E%20MainMenu;%20%20%20%20MainMenu%20--%3E%20[*];%20%20%20%20@enduml;)
## Diagram source:
```UML
https://g.gravizo.com/source/svg?
    @startuml;
    [*] --> MainMenu;
    MainMenu : editor;
    MainMenu : gallery;
    MainMenu : login;
    MainMenu : settings;
    MainMenu : some random model as screen filler;
    MainMenu --> Settings;
    Settings : the name explains itself;
    Settings --> MainMenu;
    MainMenu --> NewModelDialog;
    NewModelDialog : setting up model for editing;
    NewModelDialog --> Editor;
    Editor : model editing;
    Editor : saving to local gallery;
    Editor : export as a file;
    Editor : sharing to online gallery (needs logging in);
    Editor : physical model order;
    Editor : exit to main menu;
    Editor --> MainMenu;
    Editor --> OrderModelDialog;
    MainMenu --> Gallery;
    Gallery : view models in an editor-like environment;
    Gallery : order models;
    Gallery : load model and edit;
    Gallery --> Editor;
    Gallery --> OrderModelDialog;
    Gallery --> MainMenu;
    MainMenu --> MyModels;
    MyModels : like Gallery but contains only local models;
    MyModels --> Editor;
    MyModels --> OrderModelDialog;
    MyModels --> MainMenu;
    MainMenu --> [*];
    @enduml;
```