# Creating a Menu

Before a menu can become visible, some py code must be added manually into the app.py file e.g.:

`self.mainmenu =  menu = builder.get_object('Menu_1')      # Menu_1 = std name`

`e=self.set_menu(menu)  `

`e=builder.connect_callbacks(self) `


To create a menu, you can use the following widgets: Menu, Menuitem.Command, Menuitem.Checkbutton, Menuitem.Radiobutton, Menuitem.Submenu and Menuitem.Separator.

See the following example:

![menu_01](https://user-images.githubusercontent.com/8467919/158724836-8fc1230f-cb98-4e2c-8e9d-61faf27bec18.png)

Interface file: [menu.ui](examples/menu.ui)

## Adding the menu to the main window

```python

    # menu.py
    import tkinter as tk
    from tkinter import messagebox
    import pygubu
  
    class MyApplication(pygubu.TkApplication):
  
        def _create_ui(self):
            #1: Create a builder
            self.builder = builder = pygubu.Builder()
  
            #2: Load an ui file
            builder.add_from_file('menu.ui')
  
            #3: Create the widget using self.master as parent
            self.mainwindow = builder.get_object('mainwindow', self.master)
  
            # Set main menu
            self.mainmenu = menu = builder.get_object('mainmenu', self.master)
            self.set_menu(menu)

    if __name__ == '__main__':
        root = tk.Tk()
        app = MyApplication(root)
        app.run()
```

## Reacting to menu clicks

To respond to menu actions, you must set the callback function name on the **command** property of the Menuitem widget.

Remember to call the function **connect_callbacks** on the builder object to connect the callbacks defined.

Additionally, for Menuitems, there is an additional property called **command_id_arg**. If it is set True, the callback function is called with the widget **Id** as an extra argument. No extra argument is added to the call if it is set False.

_Example 1_, configuring callback function with extra argument:

![menu_02](https://user-images.githubusercontent.com/8467919/158724878-a7a5a00c-561f-45f6-bb6d-676512ea8efe.png)

Code:

```python

    ...
    class MyApplication(pygubu.TkApplication):
        def _create_ui(self):
            ...
            # Configure callbacks
            builder.connect_callbacks(self)

        def on_mfile_item_clicked(self, itemid):
            if itemid == 'mfile_open':
                messagebox.showinfo('File', 'You clicked Open menuitem')

            if itemid == 'mfile_quit':
                messagebox.showinfo('File', 'You clicked Quit menuitem. Byby')
                self.quit();
    ...
```

_Example 2_, configuring callback function with no additional arguments:

![menu_03](https://user-images.githubusercontent.com/8467919/158724918-3588c044-165c-4eaf-8cc2-440ea19120f6.png)

Code:

```python

    ...
    class MyApplication(pygubu.TkApplication):
        def _create_ui(self):
            ...
            # Configure callbacks
            builder.connect_callbacks(self)

        def on_about_clicked(self):
                messagebox.showinfo('About', 'You clicked About menuitem')
    ...
```

Full example code: [menu.py](examples/menu.py)
