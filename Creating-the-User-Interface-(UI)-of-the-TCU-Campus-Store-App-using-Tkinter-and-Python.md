# Introduction
The user interface (UI) is a crucial aspect of any application, as it determines how users interact with the app. In this section, we'll discuss how to code the UI for our TCU Campus Store App using the Tkinter library in Python.

# Requirements
Before we start coding the UI, we need to ensure that we have the necessary tools and software installed. For this project, we will need:
* Python 3.x installed on our system
* Tkinter, which is included with Python
A text editor or IDE of your choice (e.g., PyCharm, VS Code, Sublime Text)

# Designing the UI
Before we start coding, it's important to have a clear idea of what we want the UI to look like. We can use wireframes or mockups to help us visualize the UI. For this project, we'll keep the UI simple and intuitive, with a main window that includes:
* A label that displays the name of the app
* A text input field where users can enter the name of the item they're searching for
* Radio buttons that allow users to select their location in the store (e.g., "Ground Floor", "First Floor", "Second Floor")
* Checkboxes for each item in the store that users can select to indicate which items they want to buy
* A "Search" button that initiates the search and displays the location of the selected items on the store map

#Coding the UI
Now that we have a clear idea of what we want the UI to look like, we can start coding it using Python and Tkinter. Here's an example code snippet to get started:
***
import tkinter as tk
from tkinter import messagebox
from PIL import Image, ImageTk


class MyGUI:

    def __init__(self, master):
        self.master = master
        self.container = tk.Frame(self.master)
        self.master.title("TCU Campus Store App")
        self.master.config(bg= "#B2A4D4")
        

        # Create the header frame and set the background color to TCU's purple
        self.header_frame = tk.Frame(self.master, bg="#4d1979")
        self.header_frame.grid(row=0, column=0, columnspan=2, sticky="nsew")

        # Load the logo image and resize it
        logo_image = Image.open("client_logo.jpg")
        logo_image = logo_image.resize((80, 80), Image.ANTIALIAS)

        # Convert the logo image to a PhotoImage and add it to the logo canvas
        self.logo_image = ImageTk.PhotoImage(logo_image)
        self.logo_canvas = tk.Canvas(self.header_frame, width=self.logo_image.width(), height=self.logo_image.height(), bg="#4d1979", highlightthickness=0)
        self.logo_canvas.pack(side="left", padx=10, pady=10)
        self.logo_canvas.create_image(0, 0, anchor="nw", image=self.logo_image)

        # Load the first map image and resize it
        map1_image = Image.open("campus store map.png")
        map1_image = map1_image.resize((700, 250), Image.ANTIALIAS)

        # Convert the first map image to a PhotoImage and add it to the first canvas
        self.map1_image = ImageTk.PhotoImage(map1_image)
        self.map1_canvas = tk.Canvas(self.master, width=self.map1_image.width(), height=self.map1_image.height())
        self.map1_canvas.grid(row=1, column=0, padx=10, pady=10)
        self.map1_canvas.create_image(0, 0, anchor="nw", image=self.map1_image)

        # Add other widgets to the GUI
        self.label = tk.Label(self.master, text="Welcome to TCU's Campus Store!", bg = "#fff0f5", font=("Arial", 12, "bold"))
        self.label.grid(row=2, column=0, padx=10, pady=10, columnspan=2)

        self.button = tk.Button(self.master, text="Find my way!", bg="#d0f0c0", fg="black", font=("Arial", 10, "bold"), bd=3, relief="raised", width=10, height=2, command=self.on_button_click)
        self.button.grid(row=3, column=0, padx=10, pady=10, columnspan=2)