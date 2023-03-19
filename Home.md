import subprocess
from tkinter import Tk, Button, Label, Entry, Text, Menu, messagebox

window = Tk()
window.title('Mark Popov')
window.geometry("500x500")
window.iconbitmap("app.ico.ico")
window.resizable(True, True)

def execute_command():
    command = e1.get()
    result = subprocess.run(command, shell=True, capture_output=True , text=True)
    txt.delete(1.0, "end")
    txt.insert(1.0, result.stdout)

def exit_program():
    if messagebox.askokcancel("Exit", "Do you want to exit?"):
        window.destroy()

# create menu bar
menubar = Menu(window)
window.config(menu=menubar)

# create File menu
file_menu = Menu(menubar, tearoff=0)
menubar.add_cascade(label="File", menu=file_menu)
file_menu.add_command(label="Exit", command=exit_program)

# create Help menu
help_menu = Menu(menubar, tearoff=0)
menubar.add_cascade(label="Help", menu=help_menu)
help_menu.add_command(label="About")

# create execute button
btn1 = Button(window, text='Execute', fg="green", command=execute_command)
btn1.place(x=315, y=5)

# create command label
lbl1 = Label(window, text="Command:")
lbl1.place(x=5, y=5)

# create command entry
e1 = Entry(window, width=35)
e1.place(x=70, y=5)

# create text box
txt = Text(window)
txt.place(x=5, y=35, width=500, height=500)

window.mainloop()
